# app-boot 用户指南

本文是 [`@deepseek-ai/dsh-app-boot`](../../../sources/deepseek-harness/packages/boot/app-boot/README.md#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的模块用户报告。它的直接用户不是普通 DSH 用户，而是拥有进程生命周期的 application launcher、Desktop Host、嵌入式调用方和测试工具；间接用户则是所有通过 profile 启动 DSH 的人。模块实现见[实现分析](implementation.md)。

## 这个模块解决什么问题

app-boot 不直接提供模型、工具或 UI。它负责把“要启动什么”转换成一棵已经 settle 的 Cordis Host 插件树，并在无法构成可用应用时给调用方一个可诊断的失败。

这里最重要的是先分清三个概念：

- [`Profile`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是磁盘上的组合来源。它记录有序 bundle、bundle 贡献的 patch，以及用户自己的 patch。
- [`ProfileContext`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L15)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是 launcher 交给插件树的启动事实，包含 profile 位置、Harness home、bundle 起点、overlay 和遥测开关。
- [`boot()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是模块入口。它创建 Host [Context](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、安装 [Loader](../../../sources/deepseek-harness/docs/cordis-primer.md#L37)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、执行 host preparation、挂载根 [Include](../../../sources/deepseek-harness/vendor/include/src/index.ts#L158)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，并等待整棵树 settle。

这三个对象不能互换：Profile 回答“从哪里来”，ProfileContext 回答“这次启动的固定事实是什么”，boot 返回的 [Context](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 才是正在运行的插件树。

## 一次正常调用

拥有进程的调用方通常先安装 [`installFailLoud()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L884)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 保护，再调用 [`boot()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。`boot()` 的 [`prepare`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1204)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> callback 在 config-tree entry 挂载前运行：

```text
installFailLoud('my-app')
const ctx = await boot('my-app', configPath, patches, prepare)
```

[`installFailLoud()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L884)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 处理遗漏到进程顶层的 rejection 和 exception；[`boot()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 只负责它正在启动的树。

`prepare` callback 在第一个 config-tree entry 挂载前运行。调用方可以用它向 Host Context 提供启动期间固定不变的服务和事实。Profile 启动通常在这里提供 [`profileContext`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L15)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、冻结的环境快照和 [`pluginPackages`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts#L60)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。

一个容易忽略的边界是：`boot()` 返回后，进程生命周期仍由应用拥有。应用必须决定何时 dispose root Fiber、如何处理信号、何时允许自然退出。app-boot 不会因为某个插件的可选失败替你关闭仍可工作的 application。

## profile 启动需要准备什么

profile 启动方应先用 [`loadProfile()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L789)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 或 [`loadProfileDirectory()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L740)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 得到 Profile，再用 [`readProfilePatches()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L74)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 形成本次启动的有序 patch list。调用方负责确定 home patch 和命令行 overlay，app-boot 负责应用这些层并启动结果。

bundle 读取失败和 user patch 读取失败在这里属于不同层级的消费者语义。前者让该 bundle 不贡献 layer，并通过 [`skippedBundles`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L101)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 供启动方报告；后者是本次配置错误，应当终止启动。调用方不要把所有配置错误压缩成一个“插件失败”。

## 启动成功的含义

Loader settle 只说明每个 entry 已经得到当前状态，不等于应用可用。`boot()` 随后调用 [`auditStartupEntries()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1153)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：

- optional entry 失败或等待服务时产生诊断，成功的兄弟继续运行。
- 存在且启用的 required entry 失败时，启动失败。
- required id 缺失或被显式禁用时，不触发 required-startup 检查。
- 根 Include 必须激活；否则配置文件本身不可用。

如果启动失败，app-boot 会先 dispose 已创建的树，再抛出 [`StartupError`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1007)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。调用方可以把其中的 inactive entry metadata 和 startup logs 转成应用自己的诊断，但不应继续使用已经 dispose 的 Context。

## 运行中重组合

profile 配置或 bundle 选择变化时，调用方应使用 [`recomposeProfile()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L307)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，而不是自行修改 Loader rows。它把一次重载当作有顺序的事务：

1. 停止不再出现的 rows，并等待资源释放。
2. 计算并发布新的 runtime package resolution。
3. 对下一版组合做兼容性检查。
4. 更新根 Include。
5. 重新启动受影响的 entries。
6. 审计新的 inactive entries。

如果 generation 应用前失败，已停止的 rows 会被放回并重新启动。这个恢复保证属于 app-boot；调用方负责保证同一 profile 的配置写入不会互相竞争，并决定何时向用户暴露“需要重启”的结果。

如果只修改已有 row 的配置而不重新解析 packages，可以使用 [`reconcileProfilePatches()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L322)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。它仍应用完整 patch generation，但不发布新的 [`RuntimeResolution`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。

## 消费者最容易犯的错误

| 错误理解 | 实际边界 |
|---|---|
| boot 返回空或抛错就代表所有插件都工作 | optional 失败可以带警告继续；成功只要求存在的 required rows 激活 |
| 把最终 rows 写回 profile 的根 YAML | profile 的最终组合来自 patch layers；根文件只是 Include 的锚点 |
| bundle 失败与 plugin row 失败使用同一种处理 | bundle 失败移除一个配置来源；row 失败进入 startup audit |
| reachability 变化后直接改 Loader rows | 应通过 recomposition，让停止、resolution、patch 和重启保持顺序 |

## 关键概念综合

app-boot 的消费模型可以概括为：调用方提供 profile 来源、启动事实和 patch list；app-boot 把这些变成 Host Context 中的 Loader tree，再用 startup audit 判断它是否构成可用 application。返回成功时，调用方接管进程和 shutdown；返回失败时，app-boot 负责撤销已经开始启动的树。
