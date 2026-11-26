# client-modules 实现分析

本文解释 client-modules 如何实现[用户指南](user-guide.md)中的 [`dsh.client`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L81)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、[boot graph](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L94)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、bundle route 和 lazy module 使用模型。

| 用户可依赖的行为 | 实现必须回答的问题 |
|---|---|
| active Host package 若声明 [`dsh.client`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L81)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，可成为 Client row | Host 怎样发现 active sources、读取 declaration 并排除歧义来源？ |
| 浏览器得到可启动的 graph 和 bundle URLs | graph 怎样按 module dependency 排序、分 batch、绑定 revision 并提供 route？ |
| Client plugin 按依赖 lazy 到达和执行 | bundle script 与 factory materialization 怎样分离？ |
| HMR 与 Host release 不混用代码 | revision、invalidate 和 release identity 怎样约束浏览器？ |

## 1. 用户承诺怎样拆成两个进程半区

client-modules 的核心设计是 dual-face：Host 负责决定“提供哪些 Client plugins 以及它们的代码在哪里”，browser 负责“这些 code 如何到达、materialize 和进入 Client Cordis tree”。

```text
Host half
  active Loader rows
  → package declaration scan
  → WebBootGraph + bundle snapshots
  → HTML injections + /plugins route

Browser half
  script factory registration
  → lazy materialization
  → Cordis entries + Fiber lifecycle
```

这条边界避免把 Host Context 和浏览器 Context 混成一体。graph 是两半之间的显式 wire，而不是共享模块级状态。

## 2. Host 侧：增量扫描与 graph 组合

Host 的 [`ClientModuleRegistry`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L603)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是 graph composer。它不是每次全仓库扫描，而是把 Loader 的 [`internal/plugin`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L640)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 变化转成 dirty entry names：

```text
Loader row changes
  → dirty.add(entry name)
  → microtask flush
  → resolve package metadata
  → read dsh.client + ./client export
  → snapshot bundle
  → reconcile package source
  → recompose graph if table changed
```

启动时的首轮扫描复用同一路径：把所有当前 entry names 放入 dirty set，再同步 flush。这种设计保证“初始组合”和“后续 HMR/plugin changes”不是两套 graph 规则。

一个 package 出现在多个 active Loader source 下是 composition error，因为 browser module id 是 package name，不允许多个来源争用同一个 module identity。反过来，某个 Loader name 不声明 `dsh.client` 或没有 [`./client`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L195)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> export，就不产生 Client row。

## 3. Graph 不是 Host tree 的副本

[`compose()`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L774)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 只从已接受的 Client package records 构造 graph。graph 的 entry 顺序来自 module dependency graph，而不是 Host rows 的 YAML 顺序。每个 entry 至少携带：

- package/module id；
- revisioned bundle URL；
- [`inject`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L52)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> package edges；
- [`external`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L52)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> module requests；
- 是否属于立即预取；
- Host [`release`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L85)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> identity。

graph 的 [`rev`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L94)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是整个 entry/batch 组合的一致性锚点。bundle bytes 和 source maps 在 Host 侧按 revision 提供，浏览器只有在被请求时 materialize script body。

## 4. Boot injection 解决“loader 不能加载自己”的循环

module system 是加载 Client plugins 的机制，因此它不能像普通 plugin 一样等待自己来加载。client-modules 用一个 bootstrap exception 打破循环：

1. HTML 先安装一个 pending registration facade；
2. parser preload application batches，并在 blocking phase 安排 bootstrap bundle；
3. bootstrap bundle 执行时只注册 factory；
4. shell 创建 module system 时，先从 pending queue materialize bootstrap factory；
5. module system 接管 facade，之后到达的 bundle 都注册到 live table，已到达的 application factories 继续 lazy materialize。

[`bootInjections()`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L559)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 把这个顺序编码成 head scripts 和 graph global。它解释了为什么 module system 是 shell 的启动设施，而不是普通 Cordis entry 的自举结果。

## 5. Browser 侧：注册 factory 与执行 module body 分离

[`ClientModuleSystem`](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L95)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的设计可以压缩成两个状态表：

```text
factories:  module id -> factory(require -> exports)
loadCache:  module id -> { exports, styles, edges }
```

bundle script 到达后只执行 register：

```text
register(id, factory):
  reject duplicate factory without invalidation
  factories[id] = factory
```

第一次 import/require 才执行 module。materialization 还使用 [`materializing`](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L110)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 集合检测递归：

```text
materialize(id):
  if loadCache[id] exists: return exports
  if materializing[id] exists: throw require cycle
  exports = factories[id](require)
  record exports, styles and observed edges
  return exports
```

factory-form CJS 无法交付 partial exports，因此 materialization 用 `materializing` 集合把 require cycle 变成明确错误。module 的 CSS 副作用也在这里被归属到 owner id，供 Client HMR 清理。

## 6. Resolution 顺序体现“平台种子、已加载模块、动态 package”

一次 [`import(specifier)`](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L380)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 需要区分共享平台模块、已经 materialize 的模块和 graph row：

```text
seed module
  → loadCache exports
  → graph row: arrive dependencies, register factories, materialize
  → registered factory: materialize
  → otherwise: loud MISS
```

`external` 请求先于 consumer materialize 到达；`inject` package rows 也先到达，因为 Cordis entry 需要对应 factory 才能导入。bundle 请求允许多个 row 共享一个 batch transport，并按 revision 选择 reload target；一个 batch 的 transport/registration failure 会回退到单 row URL。

这里的设计重点是 code arrival 与 plugin lifecycle 分工：

- ClientModuleSystem 只维护 factories、cache、edges 和 bundle transports；
- Cordis Loader 只使用 module system 的 [`import`](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L380)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，继续拥有 entry、inject、Fiber、update 和 teardown；
- [`ctx.modules`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L37)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是浏览器 Context 中的 module system handle，不是 Host service 的代理。

## 7. HMR 与 release 身份

Host 在 artifact 的 mtime/ctime/size 改变后生成新 revision，重新 snapshot bundle，并 recompose graph。浏览器用 revisioned URL 重新到达 row；[`invalidate()`](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L469)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 清除该 row 的 factories/loadCache 和 owned styles，下一次 import 再 materialize 新代码。

release identity 是另一道边界：页面只应用与 boot release 相同的 graph/rebuild。不同 version 或 commit 的 Host 不能让页面混用另一个构建的 Client code。

## 8. 概念综合

client-modules 的设计可以概括为：

```text
Host Loader rows
  → ClientModuleRegistry scan
  → WebBootGraph
  → browser ClientModuleSystem
  → factory/materialization
  → Client Loader entries
```

四个概念必须保持分离：

- Host active row 与 Client module availability；
- package identity 与 module revision；
- `inject` activation edge 与 `external` module edge；
- bundle factory registration 与 module body materialization。

这四项分离共同构成“Host 决定提供什么 Client code，浏览器决定怎样加载和激活”的设计。

## 9. 源码阅读顺序

1. [`manifest.ts`](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L52)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：wire 类型与 `dsh.client` 声明。
2. [`ClientModuleRegistry`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L603)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：扫描、graph、bundle route。
3. [`bootInjections()`](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L559)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：bootstrap 顺序。
4. [`ClientModuleSystem`](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L95)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：factory arrival、materialization、cache 和 HMR invalidation。

本文依据 pinned source 和现有测试整理，没有运行测试；pinned source 没有构建产物或 `node_modules`。需要执行验证时使用 doctidex Worktree。
