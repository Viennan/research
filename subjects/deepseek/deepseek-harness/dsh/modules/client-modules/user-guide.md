# client-modules 用户指南

本文是 [`@deepseek-ai/dsh-client-modules`](../../../sources/deepseek-harness/packages/client/modules/README.md#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的模块用户报告。这里有三类用户：编写浏览器插件的 package 作者、组装 Web/Desktop application 的 Host，以及启动浏览器 Cordis tree 的 shell。模块实现见[实现分析](implementation.md)。

## 这个模块提供什么使用模型

client-modules 把一个 active Host Loader row 的 package 声明转换成浏览器可调用的 client plugin。它没有让浏览器直接复用 Host Context；它建立一条明确的数据通道：

```text
Host active rows
  → dsh.client declarations
  → WebBootGraph
  → browser module system
  → browser Cordis entries
```

因此在 Host 上“某插件 active”只意味着它有资格进入 Client roster。浏览器是否真正 materialize 它的 client bundle，仍由 boot graph、module edges 和 Cordis entry activation 决定。

## 插件作者需要声明什么

一个 Client plugin package 在其 `package.json` 中声明 [`dsh.client`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L81)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，并导出 [`./client`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L195)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> bundle。声明包含：

- [`platform: 'web'`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L81)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->；
- 可选的 [`inject`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L81)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，表示必须先到达的 Client package rows；
- 可选的 [`external`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L81)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，表示该 bundle 从共享 module table 请求的非 baseline specifier；
- 可选的 [`immediately`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L81)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，表示启动阶段就预取 factory。

`inject` 与 `external` 不同。`inject` 是 Client plugin 组合边，影响 Cordis row 何时可以 activate；`external` 是模块依赖边，影响 consumer materialize 前哪个 factory 必须已经到达。两者都可能让一条 row 依赖另一条 row，但发生在不同层。

## Host 生成什么

Host 的 `ClientModuleRegistry` 扫描 active rows，形成 [`WebBootGraph`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L94)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。graph 对用户可见的概念有：

- [`WebBootEntry`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L52)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：一条浏览器插件 row，包含 id、bundle URL、revision、inject、external 和预取标记；
- [`WebBootBatch`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L74)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：启动时的 bundle 组合脚本，分为 bootstrap 和 application phase；
- [`release`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L85)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：Host 版本和构建 commit，用来防止页面混用另一个 Host release 的 Client code。

Host 同时提供 [`/plugins`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L225)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> bundle route 和 boot injections。页面先得到 module loader facade，再执行 bootstrap/application batches，最后读到 [`window.__DSH_BOOT__`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L93)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> graph。

## 浏览器怎样消费 graph

浏览器把 graph 解析成 [BootManifest](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L136)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，得到两个视图：

- module rows：提供 bundle 到达、revision、external 和 factory materialization 所需信息；
- plugin rows：提供 Cordis entry 的 id、inject 和初始预取信息。

[`ClientModuleSystem`](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L95)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的对外模型接近一个 lazy CommonJS table。加载 bundle script 只注册 factory；第一次 import/require 时才执行 factory 并得到 exports。这个“注册”和“执行”的分离，是 Client plugin 能按依赖 lazy 到达的核心。

## 你需要知道的生命周期

Client boot 先建立 module system，再由 shell 把同一个对象作为 Loader 的 `internal` 模块表，并最终发布为 [`ctx.modules`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L37)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。Cordis 仍负责 entry、Fiber 和 inject；client-modules 只负责 code arrival 和模块 export。

Client HMR 可以发布新的 bundle revision、使某 row 的 factories/cache 失效并重新加载。bootstrap module 不能热替换，必须先 reload 页面；Host release 不同也不能直接混入当前页面。

## 消费者最容易混淆的边界

| 容易混淆 | 实际含义 |
|---|---|
| Host row active = Client plugin running | 只表示该 package 可以进入 Client roster |
| `inject` 和 `external` 都是 import dependency | `inject` 属于 Cordis activation，`external` 属于 module graph |
| bundle script 执行 = plugin 已执行 | script 通常只注册 factory，body 在 materialization 时运行 |
| graph 生成后浏览器立即有完整 UI | shell 还要创建 Client Loader、激活 entries、等待全量 roster |

实现怎样维护扫描、graph、factory、cache 和 route，见[实现分析](implementation.md)。
