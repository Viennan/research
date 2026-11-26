# app CLI 实现分析

本文解释 [`dsh`](../../../sources/deepseek-harness/apps/cli/README.md#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 如何实现[用户指南](user-guide.md)中的入口、参数、诊断和生命周期承诺。CLI 的设计目标不是一个大而全的 application，而是一个很薄的 launcher：识别自己的责任，选择对应 runner，然后把 application 需要的启动事实交给 app-boot 或 package manager。

## 1. 用户承诺对应到四个设计部件

| 用户可见行为 | 实现设计 |
|---|---|
| `dsh <profile>` 与 `dsh --profile <profile>` 等价 | invocation 解析会先做 shorthand 展开 |
| application 拥有自己的 flags | launcher 在第一个未知 token 处停止解析 |
| 不同命令只加载各自 runner | [`runCli()`](../../../sources/deepseek-harness/apps/cli/src/bin.ts#L26)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 按 mode 动态 import |
| profile 启动有统一 readiness、失败和退出语义 | [`runProfile()`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L271)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是共享启动编排层 |

这四项分别落在 [`args.ts`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L146)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、[`bin.ts`](../../../sources/deepseek-harness/apps/cli/src/bin.ts#L26)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、[`profile-boot.ts`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L271)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 [`process-shutdown.ts`](../../../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L22)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。

## 2. Invocation 是一个两域模型

CLI 的 grammar 同时面对 launcher 和 application 两套参数。设计上不能把所有 flags 都交给一个统一 parser，否则 CLI 每次新增 surface 都要学习该 surface 的 flags。

概念模型如下：

```text
argv
  │
  ├─ launcher-owned prefix
  │    profile / patch / dump / plugin
  │
  └─ first unknown token
       └─ application-owned suffix
```

[`parseDshArgs()`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L146)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 使用 Commander 的 pass-through 配置保留这条边界。没有 `plugin` 子命令、且第一个 token 不以 `-` 开头时，解析器先把 `dsh web` 展开为 `dsh --profile web`。`--help` 也因此有归属差异：裸 `dsh --help` 属于 launcher，`dsh web --help` 属于 Web application。

这里的设计难点不是 parser API，而是所有权：launcher 只解释自己能够保证的字段；未知字段不能擅自用于 profile 选择。这个决定让未来的 surface 可以扩参数，而不需要修改 CLI 的 flag catalog。

## 3. Mode dispatch 是选择工作，不是启动所有组件

[`runCli()`](../../../sources/deepseek-harness/apps/cli/src/bin.ts#L26)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 先得到一种 invocation，然后只加载对应 runner。这里的 runner 包括 [`runProfile()`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L271)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、[`runPlugin()`](../../../sources/deepseek-harness/apps/cli/src/plugin.ts#L70)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、[`runDumpConfig()`](../../../sources/deepseek-harness/apps/cli/src/dump-config.ts#L32)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 [`runDumpConfigSchema()`](../../../sources/deepseek-harness/apps/cli/src/dump-config-schema.ts#L25)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：

```text
profile  → loadLayeredEnv + runProfile
plugin   → runPlugin
dump      → runDumpConfig
schema    → runDumpConfigSchema
```

这让 `dsh plugin` 不创建 Host Context，也让 config dump 不启动插件。命令模式在进入 runner 前就已经分离，后续代码不可能“不小心 boot 一下再看”。

```text
invocation = parse(argv)
switch invocation.mode:
  profile -> runProfile(profile inputs)
  plugin  -> runPlugin(package-manager inputs)
  dump    -> compose without boot
  schema  -> import schemas without activation
```

实现见 [`runCli()`](../../../sources/deepseek-harness/apps/cli/src/bin.ts#L26)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、[`runPlugin()`](../../../sources/deepseek-harness/apps/cli/src/plugin.ts#L70)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 [`runDumpConfigSchema()`](../../../sources/deepseek-harness/apps/cli/src/dump-config-schema.ts#L25)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。

## 4. Profile runner 把 launcher 事实送入 app-boot

profile 启动路径把“进程层事实”和“插件组合”接起来：

```text
load layered environment
install proxy from environment
compose profile + runtime resolution
create readiness/error/shutdown controls
boot Host Context through app-boot
prepare profileContext / environment / package resolution / cmdline
commit readiness only after boot is usable
leave process lifetime to mounted application
```

app-boot 决定插件树如何形成；CLI 只提供启动事实和进程 carrier。[`runProfile()`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L271)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 中传给 [`boot()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的 [prepare callback](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L323)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 先把 profile facts、frozen environment、[`pluginPackages`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts#L19)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 [`cmdlineArgs`](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L84)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 放进 Host Context。应用 rows 因此从第一个 entry 起就看到同一份启动快照。

readiness 也不是“进程已启动”。它要求 boot 返回的 root Fiber active、Loader 仍存在，且启动期间没有收到中断。这个条件保证 Web URL 或 headless result 不会先于 profile 树的可用性出现。

profile 细节不在 CLI 模块展开，见 [app-boot 实现分析](../app-boot/implementation.md)。CLI 与 app-boot 的 handoff 由 cross-module [启动组合](../../composition.md)统一解释。

## 5. Process lifetime 属于 launcher

app-boot 负责启动和撤销一棵 Context，但进程仍需要有界退出策略。CLI 把以下职责放在 launcher：

- 在启动前安装 fail-loud；
- 将 SIGTERM/SIGINT 转成 shutdown request；
- 让正常退出和信号退出共享一个 disposer；
- 对优雅退出设置时限；
- 第二次 interrupt 升级为强制退出。

进程 carrier 把正常退出和信号退出统一为 [`shutdown()`](../../../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L66)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：

```text
shutdown(code):
  arm deadline
  await dispose
  if signal request: force exit(code)
  else: set exitCode(code)
```

[`ProcessShutdown`](../../../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L7)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的设计把“撤销完成后自然退出”和“信号触发的强制退出”分开。signal shutdown 在 dispose 成功后仍需强制结束进程，因为应用可能启动过 detached work；正常 [`shutdown()`](../../../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L66)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 则只设置 exitCode，让 Node 有机会自然结束。

## 6. Plugin 管理复用 profile 文件模型，而不是启动应用

[`dsh plugin`](../../../sources/deepseek-harness/apps/cli/src/plugin.ts#L70)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的外部承诺是管理一个 profile 的依赖和版本豁免。它的实现不创建 Host Context，而是：

- 初始化或定位 profile；
- 解析 DSH 自己的 version-exemption 子命令；
- 将其余参数交给共享 pnpm operation；
- 使用同一 profile manifest/lockfile 写入边界；
- 在失败时返回 pnpm 或 compatibility 的非零结果。

这保持了一个重要分离：package 管理修改的是 profile 的持久来源，实际新配置通常要等下一次 profile boot 或 HMR recomposition 才进入运行中的插件树。用户指南中的“安装成功不等于当前应用已经激活新 bundle”就是这个分离的直接结果。

## 7. 概念综合

CLI 的设计可以用一条责任链说明：

```text
argv ownership
  → invocation mode
  → selected runner
  → launcher facts and process lifecycle
  → app-boot / package manager / config inspection
```

用户理解的“profile 选择、patch overlay、命令模式、退出码”分别来自这条链上的不同点。CLI 不拥有插件树，也不拥有 profile 组合；它拥有的是参数归属、运行模式选择、共享启动编排和进程退出。

## 8. 源码阅读顺序

1. [`args.ts`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L146)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：两域参数和 invocation。
2. [`bin.ts`](../../../sources/deepseek-harness/apps/cli/src/bin.ts#L26)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：mode dispatch。
3. [`profile-boot.ts`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L271)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：profile runner 与 app-boot handoff。
4. [`process-shutdown.ts`](../../../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L22)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：退出状态机。
5. [`plugin.ts`](../../../sources/deepseek-harness/apps/cli/src/plugin.ts#L70)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：source-plane package management。

本文依据源码控制流和现有测试整理，没有运行测试；pinned source 没有安装依赖或构建产物。
