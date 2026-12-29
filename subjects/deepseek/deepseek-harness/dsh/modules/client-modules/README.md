# client-modules：Host 如何把浏览器需要的代码和插件清单交给页面

研究版本 `dsh-v0.2.1-rc.3`。[组合与启动](../../composition-and-startup.md) · [Web 基本概念](../README.md#web-basics) · [web-app](../web-app/README.md) · [client-web](../client-web/README.md)

本文解释浏览器为什么需要一份启动清单，以及 Host 如何生成和发送这份清单。阅读时可以把它看成一条“代码运输线”：Host 先决定浏览器要启动哪些 package，再把代码文件和清单放进 HTML，浏览器最后按清单创建自己的 plugin tree。

## 1. 浏览器为什么不能直接使用 Host 的 Loader

Host 和浏览器是两个运行环境：

- Host 可以读 profile 文件、访问 Node 的 `node_modules`、使用 Node 的文件系统和网络 API。
- 浏览器只能请求 URL、执行页面收到的 JavaScript，并不能访问 Host 的磁盘或 Node module cache。
- Host 中的 Cordis Context 和浏览器中的 Cordis Context 是两个对象，不能直接共享。

因此 Host 需要把“浏览器应该加载什么”编码成一份清单，再把清单和代码 URL 发送给浏览器：

```text
Host Loader entries
  → ClientModuleRegistry 扫描
  → WebBootGraph
  → HTML 中的脚本和 __DSH_BOOT__
  → 浏览器 module system
  → 浏览器 Loader entries
```

这也是为什么 Host 的 plugin row 不会自动变成浏览器 plugin。只有 package 声明了 `dsh.client`，并且 Host 能找到它的 `./client` 导出，才会进入浏览器清单。[Host 扫描](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L633)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [来源筛选](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L1001)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 2. 先认识四个浏览器术语

### 2.1 package、module 和 JavaScript bundle 是三个层次

**package** 是可安装和发布的代码项目，例如 `@acme/dsh-goal-ui`。它可以提供多个导入入口，其中 `./client` 是供浏览器使用的入口。构建工具会把这些入口的代码编译成 JavaScript bundle，浏览器再通过 URL 下载，例如：

```text
/plugins/?@acme/dsh-goal-ui/client.js&rev=abc123
```

这里的 package 是项目，bundle 是传输给浏览器的文件，module 是代码中的可导入单元。一个 bundle 可以包含多个 module。浏览器下载 bundle 只代表文件已到达，不代表其中的 module 已执行。

### 2.2 module 是模块系统按名称查找的代码单元

本文中的 module 指 DSH 模块表中以名称索引、可由 factory 执行的代码单元。一个 module 可以导入其他 module，例如 UI package 会导入共享的 `react` 或另一个 Client package；模块系统负责把导入名称对应到相应代码。

### 2.3 factory 是创建 module 的函数

`ClientModuleSystem` 不直接保存“已经执行完的 module”，而是先保存 factory：

```text
module name → factory(require, exports, module)
```

factory 注册表示“代码已经到达”。只有某个 plugin 真正导入该 module 时，factory 才会执行，产生供其他代码使用的 exports，并缓存 module。[factory 注册与执行](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L251)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 2.4 module system 是浏览器内的模块查找器

`ClientModuleSystem` 负责：

1. 找到静态预置的 module；
2. 请求尚未到达的 bundle；
3. 注册 bundle 中的 factory；
4. 按 module name 执行 factory 并缓存 exports；
5. 报告找不到 module 或循环导入。

它随后被安装到浏览器 Loader 的 `loader.internal`，所以浏览器 Loader 可以用同一套 Entry/Fiber 生命周期启动 Client plugins。[module system 导入](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L380)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 3. `WebBootGraph` 是 Host 发给浏览器的启动清单

```ts
interface WebBootGraph {
  rev: string
  release?: WebBootRelease
  entries: WebBootEntry[]
  batches: WebBootBatch[]
}
```

- `rev` 用来判断清单和脚本批次是否属于同一次组合。
- `release` 标识 Web build 版本，避免新旧页面混用代码。
- `entries` 是浏览器应启动的 package roster。
- `batches` 是页面第一次加载脚本的分组。[清单类型](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L94)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

每个 `WebBootEntry` 主要包含：

```ts
interface WebBootEntry {
  id: string
  url: string
  rev: string
  inject?: string[]
  immediately?: boolean
  external?: string[]
}
```

这里有两种不同的“依赖”字段：

| 字段 | 说明 |
|---|---|
| `inject` | 其他 package 的名称。若这些 package 也在启动清单中，模块系统会先让它们的代码到达，再执行当前 package 的 module；manifest parser 也会保留它。 |
| `external` | bundle 中代码实际请求的 module 名称，例如 `react` 或 `@acme/shared/client`。Host 根据它安排动态 package 的到达顺序；如果名称对应静态共享 module，则不需要动态 package。 |

这两个字段描述代码包和 module 的加载关系。Cordis Loader 的 [`EntryOptions.inject`](../app-boot/README.md)列出 Entry 等待的 service。`parseBootManifest()` 保留 Web graph 的 `inject` 字段，`ClientModuleSystem` 用它安排 package factory 到达；`ClientEntries.create()` 向 Loader 创建 Entry 时传入 `{ name: id }`。两种 `inject` 分别由模块系统和 Cordis Loader 读取。[manifest 字段](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L49)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [清单解析](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L229)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [package 到达](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L252)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Entry 创建](../../../sources/deepseek-harness/packages/client/modules/src/client/entries.ts#L180)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

浏览器收到原始 graph 后，`parseBootManifest()` 会检查重复 id、非法依赖、未知 batch 和没有 batch 的 entry，再投影成模块 rows 与 plugin rows。[清单解析](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L237)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 4. Host 如何发现 Client packages

`ClientModuleRegistry` 是 Host service。它监听 Loader 的 `internal/plugin`，把有 Fiber 且未禁用的 Entry 加入扫描范围，再读取该 package 的 `dsh.client` 声明和 `./client` export。

启动时它先注册监听器，再把已有 Loader entries 放入同一个 dirty set，最后同步 flush。后续某个 Host plugin 启用、禁用或卸载时，也走同一条 flush 路径。这样初次清单和运行中更新使用同一套规则。[初次扫描与监听](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L633)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

同一个 package 如果由多个活动 Host source 提供，registry 会报告 composition error。某个 package 的声明错误或缺少 `./client` 导出会影响该 package 的清单记录。运行中单个 package 错误只产生警告，仍可服务的旧清单会继续保留。[package 对账](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L1042)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 5. Host 如何把清单放进 HTML

浏览器需要先拿到一个可以接收 bundle 注册的入口，否则 module system 无法加载自己。`bootInjections()` 使用固定顺序：

```text
1. inline queue：先建立 factory 注册队列
2. application preload：只预先下载普通 Client bundle，不执行其中代码
3. bootstrap script：阻塞解析，提供 module-system 实现
4. __DSH_BOOT__：写入完整 WebBootGraph
```

“阻塞解析”表示浏览器解析 HTML 时先执行 bootstrap script。`script-preload` 只是让浏览器提前下载资源，不能执行 JavaScript，也不会注册 factory。之后 module system 的 `prefetch()` 或 `import()` 才会通过脚本请求执行 bundle，并把 factory 放进 queue 或 module table。等 module system 创建时，它会接管已经建立的 queue。[HTML 注入顺序](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L559)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [preload 的页面处理](../../../sources/deepseek-harness/packages/client/web/src/apply-injections.ts#L18)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

这个顺序解决了一个自举问题：负责加载 module 的代码本身也需要先到达。浏览器先得到一个最小注册入口，再得到真正的 module system。

## 6. `ClientModuleRegistry.graph()` 如何组成批次

Host 先根据 `external` module edges 排序。supplier 必须先于 consumer 到达。循环依赖会被拒绝，因为当前 factory 形式不能向循环中的 module 提供可靠的半成品 exports。[模块图排序](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L508)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

随后 registry 将 package 分成：

- `bootstrap`：包含 module-system 实现的启动批次。
- `application`：普通 Client package 的批次。

每个 batch 还会受 URL 大小限制拆分。graph 的 `rev` 会覆盖 entry 和 batch 描述，用来判断页面是否拿到同一代清单。

## 7. 浏览器取得代码后如何执行

### 7.1 静态预置 module

React、`@deepseek-ai/cordis` 等基础 module 通过 `getStaticModules()` 预置。它们在页面创建 module system 时已经存在，所有动态 bundle 取得的是同一份实例，避免页面出现两个 React 或两个 Cordis。[platform seed](../../../sources/deepseek-harness/packages/client/web/src/seed.ts#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 7.2 动态 module

动态 package 的 factory 先注册，`import()` 时才 materialize：

```text
import('@acme/dsh-goal-ui/client')
→ 找到 graph row
→ 先让依赖 bundle 到达
→ 找到 factory
→ 执行 factory
→ 缓存 exports
```

`prefetch()` 只负责让代码到达并登记 factory，不等于执行 plugin。`import()` 才会继续 materialize module。[导入和预取](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L380)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 8. `ClientEntries` 把清单变成浏览器 Loader entries

`ClientEntries.start()` 为每个 graph plugin row 调用 Loader，保存 Entry identity，并等待 Loader。之后的 `sync()`、`retry()` 和 `reload()` 继续使用这些 Entry，而不是每次创建一套新身份。[页内 Entry](../../../sources/deepseek-harness/packages/client/modules/src/client/entries.ts#L84)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```text
WebBootGraph.entries
→ ClientEntries.start()
→ browser Loader Entry
→ ClientModuleSystem.import()
→ module factory materialize
→ Cordis plugin Fiber
```

代码的 module graph 顺序只保证代码能到达。某个 Client plugin 是否 active，仍由它自己的 Cordis service `inject` 决定。

同 release 的 graph 更新会串行处理新增、删除、revision 变化和失败重试。不同 release 不会混进当前页面，页面保留旧 roster 并要求刷新。[graph 同步](../../../sources/deepseek-harness/packages/client/modules/src/client/entries.ts#L102)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 9. 一个 package 从 Host 到浏览器的例子

假设 Host row 已启用：

```yaml
- id: goal-ui
  name: '@acme/dsh-goal-ui'
```

package manifest 声明：

```json
{
  "name": "@acme/dsh-goal-ui",
  "exports": { "./client": "./lib/client.js" },
  "dsh": {
    "client": {
      "platform": "web",
      "external": ["@deepseek-ai/dsh-client-ui-slots"]
    }
  }
}
```

完整路径是：

```text
Host row 有 Fiber
→ ClientModuleRegistry 读取 dsh.client
→ WebBootEntry 记录 bundle URL 和 external
→ Host 把 graph 注入 HTML
→ 浏览器注册 factory
→ ClientEntries 创建浏览器 Entry
→ import() materialize module
→ Cordis 激活 Fiber
```

## 10. 失败和限制

| 阶段 | 失败 | 结果 |
|---|---|---|
| Host 扫描 | 声明格式错误、缺少 `./client`、同一 package 有多个来源 | 启动时报告 composition error，运行中警告并保留旧 graph。 |
| graph 组合 | `external` 自引用或循环 | 拒绝新 graph。 |
| HTML 到达 | bundle 请求或 factory 注册失败 | 浏览器在 module import 或 Client audit 阶段报告。 |
| materialize | module 找不到或 require 循环 | 返回明确的 module-table error。 |
| Client activation | import 失败、service 缺失或 apply 失败 | [client-web](../client-web/README.md) 的严格审计阻止 UI mount。 |
| release 变化 | Host 和页面不是同一 Web release | 页面不应用新 graph，等待刷新。 |

## 11. 源码与验证

依据固定版本源码、包说明与测试断言整理。浏览器及 Loader 测试未运行。[Host registry](../../../sources/deepseek-harness/packages/client/modules/src/index.ts#L617)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [module system](../../../sources/deepseek-harness/packages/client/modules/src/client/system.ts#L380)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Client entries](../../../sources/deepseek-harness/packages/client/modules/src/client/entries.ts#L84)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->
