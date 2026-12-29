# Cordis HMR：从文件变化到局部插件替换

本文研究固定 revision `dsh-v0.2.1-rc.3` 中的 vendored [`@deepseek-ai/cordis-plugin-hmr`](../sources/deepseek-harness/vendor/hmr/package.json#L2)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。研究范围是 `vendor/hmr/` 本身：它如何监听源码、读取 Node 模块图、判断哪些 Loader 插件受影响、逐出模块缓存，并替换插件运行时。

`packages/boot/hmr` 中的 `@deepseek-ai/dsh-hmr` 是下游应用特化包。它通过 Profile、队列和包重组合增加了 DSH 的产品语义，但这些不是 vendor HMR 的领域模型。本文只在最后的应用案例中说明这层关系。

固定源码里有两处版本证据：

- vendor 来源表把 `hmr/` 固定到上游 `@cordisjs/plugin-hmr` 1.0.15、commit `abb0a307...`：[来源表](../sources/deepseek-harness/vendor/README.md#L24)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->；
- 实际 vendored [`package.json`](../sources/deepseek-harness/vendor/hmr/package.json#L4)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 报告包版本为 1.0.20。

本文以固定 `vendor/hmr/src/` 的实际代码为准，并把版本差异标记为待核对的来源事实，而不是推断哪一侧错误。

## 阅读路线

1. [HMR 要解决什么问题](#hmr-1)
2. [先建立 vendor HMR 的领域语言](#hmr-2)
3. [启动：能力检查、模块图和 watcher](#hmr-3)
4. [一次文件变化如何分类](#hmr-4)
5. [局部重载的主流程](#hmr-5)
6. [失败、并发和事件边界](#hmr-6)
7. [DSH 如何把 vendor HMR 用作应用基础](#hmr-7)
8. [设计承诺与验证范围](#hmr-8)

<a id="hmr-1"></a>
## 1. HMR 要解决什么问题

Loader 管理的插件不是一个可随时替换的普通对象。一个插件文件被 `import()` 后，Node 会以文件 URL 缓存模块；Loader 还会为这条配置 Entry 建立长期身份、Context 和当前 Fiber。只重新 import 文件可能拿到旧缓存；删除 Entry 再重建又会丢失原配置和树中身份。

vendor HMR 的目标因此是：

- 只替换依赖已变化源码的 Loader 插件，而不是重启整个进程；
- 保留 Entry 的父 Context、位置和当前配置；
- 在重新求值前清掉 ESM/CommonJS 的相关模块缓存；
- 导入失败时保住旧插件，避免一次语法错误终止整个应用；
- 对不属于插件边界的框架模块调用 `loader.exit()`，把完整重启交给宿主。

它不负责 Profile patch、包安装、应用就绪状态或服务成功判定。这些属于 Loader、Node 或上层应用。HMR 只拥有“文件 URL → 受影响插件 runtime → 新插件实现”的局部收敛。

<a id="hmr-2"></a>
## 2. 先建立 vendor HMR 的领域语言

### 2.1 `Hmr` 服务：一次监听器和局部重载的所有者

[`Hmr`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L50)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是 Cordis Service，公开服务键为 `ctx.hmr`。它通过装饰器依赖 Loader 和 timer：[依赖声明](../sources/deepseek-harness/vendor/hmr/src/index.ts#L48)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。Loader 提供 Entry、plugin runtime 和模块缓存；timer 提供结束于 HMR 生命周期的 `ctx.debounce()`。

它的关键字段不是同类对象：

```ts
class Hmr extends Service {
  baseDir: string
  // 由 config.base 相对 ctx.baseUrl 解析；构造后作为路径基准。

  internal: ModuleLoader
  // Node 内部 ESM loader，提供 loadCache、resolve 和 ModuleJob。

  watcher: FSWatcher
  // 初始化时创建，服务销毁时关闭。

  externals: Set<string>
  // process entry 的本地依赖 URL；变化时请求宿主退出。

  accepted: Set<string>
  // 本轮应逐出并重新求值的 URL。

  declined: Set<string>
  // 本轮明确不进入局部重载的 URL。

  stashed: Set<string>
  // watcher 已收到、等待 debounce 和依赖分析的缓存模块 URL。
}
```

这些集合是**运行中的分类状态**，不是持久化实体。`accepted` 和 `declined` 在每次 `analyzeChanges()` 开始时重建；`stashed` 跨 watcher 通知保留，只有一次成功的局部重载才会整体清空。`externals` 在初始化时建立一次，`internal` 和 `baseDir` 在构造时固定，`watcher` 在 `Service.init` 中产生并最终关闭。

### 2.2 `Hmr.Config`：编译期接口与运行时默认值

配置类型 [`Hmr.Config`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L403)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 扩展 Chokidar options：

```ts
interface Config extends ChokidarOptions {
  base?: string
  root: string[]
  debounce: number
  ignored: string[]
}
```

运行时 Schemastery schema 给 `root` 默认 `['.']`，`ignored` 默认排除 `node_modules`、点目录、`cache` 和 `data`，`debounce` 默认 100 ms：[schema](../sources/deepseek-harness/vendor/hmr/src/index.ts#L411)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。因此 `root` 在 TypeScript 接口里是必填，但省略配置时仍可由运行时补值；两者回答的是不同层的问题。

`base` 为空时 `baseDir` 取 Context 的 `baseUrl`；存在时按其相对路径解析。模块 watcher 随后使用 `realpath(baseDir)` 的规范化拼写作为 `cwd`，以与 Node 模块缓存中的真实路径一致。

### 2.3 `ModuleJob` 和 `loadCache`：HMR 看到的模块图

HMR 不自己解析 JavaScript import。它通过 Loader 暴露的 [`ModuleLoader`](../sources/deepseek-harness/vendor/loader/src/internal.ts#L101)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 读取 Node 内部 ESM loader：

- `loadCache` 以 URL 保存 [`ModuleJob`](../sources/deepseek-harness/vendor/loader/src/internal.ts#L21)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->；
- `ModuleJob.linked` 给出静态链接的模块；
- `ModuleJob.module.getNamespace()` 暴露已求值模块的 namespace；
- `resolve` / `resolveSync` 按 Node 版本形态把已有 Entry 的 specifier 解析为 URL。

[`loadDependencies()`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L30)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 递归收集这组链接，跳过 `node:` builtins 和 URL 中包含 `/node_modules/` 的模块。因此 vendor HMR 的源码边界是“应用的本地模块图”，框架依赖不参与插件局部替换。

`_resolve()` 分成 old/new Node loader 两种调用形状：[实现](../sources/deepseek-harness/vendor/hmr/src/index.ts#L89)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。这不是普通 JavaScript API 的稳定抽象，而是对 Node 内部 loader 的适配；Loader 自身按实际拥有的 API 分类 v1/v2，而不是只按版本号猜测。

### 2.4 Entry、Plugin runtime 与 `Reload`：谁来承接新模块

一个 Loader Entry 可以跨多次 HMR 保留，同一个 Entry 可以先后关联多个 Fiber，每个 Fiber 对应一次插件挂载。 [Loader 报告](loader.md#loader-2) · [Cordis 核心运行时](modules/core/plugin-lifecycle.md#plugin-fiber-model)

vendor HMR 在 Entry 之上选出的重载单位是**插件入口文件和它的共享 runtime**：

- Entry 提供配置树中的 [`options.name`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和该 EntryTree Context 的 `baseUrl`；
- HMR 把 `name` 与 `baseUrl` 交给 Node resolver，得到实际 URL；
- `loadCache.get(url)` 再用 URL 找到加载过的 `ModuleJob`；
- `unwrapExports()` 把 namespace 归一成 Cordis Plugin；
- `registry.get(plugin)` 找到同一 callback 的共享 [`Plugin.Runtime`](../sources/deepseek-harness/vendor/cordis/src/registry.ts#L322)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，其中包含所有 Fiber。

这里的 `options.name` 正是 [`EntryOptions.name`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L12)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，其 Loader 契约是“由 EntryTree import 的 module specifier”，不是 URL 或文件路径类型。Loader 在初始化 Entry 时把这个字符串原样交给 [`EntryTree.import()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L111)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->：

- `./plugin.ts`、`../shared/plugin.js` 是相对 specifier，以当前 EntryTree 的 `baseUrl` 为父 URL；
- `@scope/package`、`package/subpath` 是 bare specifier，由 Node package resolution、`exports` 等规则解析；
- `file:` 等 URL specifier 的可用性由当前 Node 版本与其 resolver 决定；
- `cordis:` 是 Loader 自己的 builtin 前缀，不走文件模块解析。

因此源码层没有“必须是 URL”或“必须是文件路径”的约束，只有 `string` 类型和“可被当前 Node resolver 解析”的运行约束。对 HMR 还有额外条件：解析结果必须在 `loadCache` 中有已加载 `ModuleJob`，并能 unwrap 成 Plugin；否则候选会被跳过。真正能被文件监听热替换的主要是解析到可观察文件 URL 的模块，而不是 builtin、不可观察 URL 或未被加载的模块。

局部重载成功后发布的事件使用 [`Reload`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 记录：

```ts
interface Reload {
  filename: string
  runtime?: Plugin.Runtime
}
```

它没有独立生命周期；它只是 `hmr/reload` 的 value record。`filename` 是旧插件入口 URL，`runtime` 是替换前找到的共享 runtime。runtime 可能为 `undefined`，此时重载计划虽然存在，真正替换阶段没有可更新的 Fiber。

### 2.5 三种变化类别

vendor HMR 用一个持续 watcher 把文件 URL 分成三类：

| 类别 | 状态 | 设计后果 |
|---|---|---|
| 框架依赖 | `externals` | 调用 `loader.exit()`，等待宿主进程重启 |
| 已缓存的用户模块 | `stashed` → `accepted` / `declined` | 进入插件依赖分析，可能做局部替换 |
| Include 文件 | 直接识别嵌套树 | 调用 `Include.refresh()` |
| 其他文件 | 无内部处理者 | 发出 `hmr/change` |

同一处 Context/Events 声明把服务暴露为 `ctx.hmr`，并定义 `hmr/change(url)` 与 `hmr/reload(Map<Plugin, Reload>)`：[模块扩展](../sources/deepseek-harness/vendor/hmr/src/index.ts#L15)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。前者报告未处理的文件，后者报告已经登记的插件替换。

`accepted` 和 `declined` 是一次分析中的边界，不表示文件永久可热更新。某文件在本轮被 declined 后，下一次模块图或 Entry 集合变化仍可能重新分类。

<a id="hmr-3"></a>
## 3. 启动：能力检查、模块图和 watcher

### 3.1 没有内部 loader 就不启动 HMR

[`Hmr` 构造器](../sources/deepseek-harness/vendor/hmr/src/index.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 首先检查 `ctx.loader.internal`。没有 Node 内部模块 loader 时直接抛错，而不是启动一个只能观察文件、不能替换模块的残缺服务。构造器随后保存 `internal` 并计算 `baseDir`。

这使 `vendor/hmr` 的能力前提非常明确：Cordis Loader 和 timer 可注入，且运行时能取得 Node module internals。缺少任一前提，HMR 服务不会完成激活。

### 3.2 先建立 externals，再开放 watcher

[`Service.init`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L96)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 的顺序是：

1. 登记关闭 watcher 的 disposer；
2. 编译 ignored matcher；
3. 对 `baseDir` 做真实路径规范化；
4. 从 `process.argv[1]` 找到 process entry 的 `ModuleJob`；
5. 计算其本地依赖闭包并写入 `externals`；
6. 创建 Chokidar watcher 和 `partialReload` debounce；
7. 等 watcher 报 ready，或在 ready 前报告启动错误。

源码刻意在 watcher 前完成 externals 分类：[初始化顺序](../sources/deepseek-harness/vendor/hmr/src/index.ts#L110)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。否则 ready 后第一个文件事件可能早于分类集合建立。

如果 process entry 不在 ESM cache 中，`externals` 是空集。`root: []` 时 watcher 不等待 ready；非空 root 则等待 Chokidar ready。

### 3.3 debounce 只合并通知，不建立串行队列

watcher 的 change 处理器把 cached URL 放入 `stashed`，然后调用 [`ctx.debounce()`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L127)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。timer 的实现会在每次调用时取消前一个 timer，再安排一次延迟回调：[TimerService.debounce](../sources/deepseek-harness/vendor/timer/src/index.ts#L139)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。

这优化了“连续保存只处理最后一次”的触发频率，却不等待上一轮 `partialReload()` 完成。watcher 的 async handler 和 debounce callback 的 Promise 都被 EventEmitter/timer 忽略。因此 vendor HMR 没有 `runExclusive()` 那样的串行事务，后一轮仍可能在前一轮导入或激活期间开始。

<a id="hmr-4"></a>
## 4. 一次文件变化如何分类

[`watcher.on('change')`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L129)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 依次执行：

```ts
const filename = resolve(watchBaseDir, path)
const configuredFilename = resolve(baseDir, path)
const url = pathToFileURL(filename).href

if (externals.has(url)) return loader.exit()
if (loadCache.has(url)) {
  stashed.add(url)
  return partialReload()
}

if (url belongs to an Include subtree) return include.refresh()
emit('hmr/change', url)
```

这个顺序表达三条设计规则。

第一，**框架依赖优先于局部重载**。即使某个框架模块也在 `loadCache` 中，`externals` 判断先命中并请求进程重启。

第二，**只有已缓存模块进入插件替换**。watcher 收到一个尚未进入 `loadCache` 的 change 路径时，不会直接触发局部求值，而是落到 `hmr/change` 或 Include 路径。模块根 watcher 也只订阅 `change`，新增和删除路径不会直接触发源码局部重载。

第三，**Include 是 Loader 配置树的一种文件载体**。HMR 不为它重新发明文件解析；它同时比较 canonical 与 configured 路径，找到对应 subtree 后，把配置刷新交回 [`Include.refresh()`](../sources/deepseek-harness/vendor/include/src/index.ts#L279)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。

`hmr/change` 是最后一个出口，不表示错误。它告诉外部消费者：“该文件变化没有被 HMR 的模块替换或 Include 刷新吸收。”

<a id="hmr-5"></a>
## 5. 局部重载的主流程

### 5.1 先从变化 URL 找出受影响插件

[`analyzeChanges()`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L196)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 以 `stashed` 初始化 accepted，以 `externals` 初始化 declined。它沿 `ModuleJob.linked` 迭代传播这两个集合；没有收敛结论的 URL 最终进入 declined。

但仅沿 changed module 的 linked 关系还不足以找到“谁运行了这个 helper”。`partialReload()` 因此扫描 Loader Entry：

1. 按 `entry.parent.tree.ctx.baseUrl` 分组 `entry.options.name`；
2. 对每个 name 调用 `_resolve()`，得到当前文件 URL；
3. 从 `loadCache` 取 `ModuleJob`，再 unwrap 成 Plugin；
4. 对每个候选插件计算其非 `node_modules` 依赖闭包；
5. 若闭包包含任何 accepted URL，就把整个闭包加入 accepted，并登记该插件为 reload candidate。

对应实现从 [`nameMap`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L257)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 开始。

例如，`app.ts` import 了已修改的 `helper.ts`：

```text
stashed  = { helper.ts }
candidate app.ts dependency closure = { app.ts, helper.ts }
=> accepted  = { helper.ts, app.ts }
=> reloads   = { appPlugin -> { filename: app.ts, runtime: oldRuntime } }
```

这保留了局部性：同一应用里的另一个 `other.ts` 只要不依赖 accepted URL，就不会重启。代价是分析只看静态 `ModuleJob.linked` 和 Loader Entry 名称；动态 import、Worker 和未在 Node cache 中体现的模块图不进入这条判断。

### 5.2 先备份并逐出两类模块缓存

在导入新插件前，[`partialReload()`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L296)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 为 accepted 中的每个 URL 建立回退：

- 从 ESM `loadCache` 取 `ModuleJob` 并删除 URL；
- 若是 `file:` URL，再从 `require.cache` 取 CommonJS module 并删除文件路径。

删除 ESM cache 时使用 `Map.prototype.get/delete/set`，而不是直接调用 cache 实例的 `delete()`。原因是 Node 24 的 `LoadCache` 在一个 URL 下按模块类型保存 job，实例方法可能只清掉一个 type slot；直接操作 Map 才能删掉整个 URL entry。

`esmBackup` 和 `cjsBackup` 只在本次调用中存在。两者构成回退值对象，不是持久缓存。成功替换后它们被丢弃；失败时 `rollback()` 把旧 ModuleJob 和旧 CommonJS module 放回原 cache。

### 5.3 先导入新实现，再停止旧 runtime

清缓存后，HMR 先为每个 reload candidate 执行 `loader.import(filename)`，并把 unwrap 后的新 Plugin 放进 `attempts`：[预导入](../sources/deepseek-harness/vendor/hmr/src/index.ts#L342)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。

这个顺序解决的是“语法错误不应该先停旧插件”：

```ts
const rollback = backupAndEvict(accepted)

try {
  attempts = import all replacement entry files
} catch (error) {
  reportBuildError(error)
  rollback()
  return
}

// 到这里，新模块至少已经成功求值，才开始旧 runtime 的替换
```

注意，新模块的顶层副作用在旧 runtime 停止前已经发生。HMR 保证的是“导入失败不先停旧插件”，而不是新旧模块求值阶段的完全隔离。

### 5.4 用旧 Fiber 的位置、Context 与配置创建新 Fiber

进入替换阶段后，对每个旧 Plugin runtime：

1. `registry.delete(oldPlugin)` 停止旧 runtime；
2. 对新 Plugin 调用旧 Fiber 的 parent registry 的 `plugin()`；
3. 把新 Fiber 的 `entry` 指向旧 Entry，并回写 `entry.fiber`；
4. 对 runtime 中每个旧 Fiber 重复一次。

替换实现见 [`reload()`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L353)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。传入的配置是旧 Fiber 的 `_config`，因此 HMR 改变代码而保留当前原始配置；延迟配置解析仍由新 Fiber 在依赖就绪后完成。

这保持了 Entry 是长期身份、Fiber 是一次执行的关系。HMR 不创建新 Entry，也不改变它在配置树中的位置。它替换的是 Entry 当前指向的插件实现和 Fiber。

这里还有一个重要的时序缺口：[`RegistryService.delete()`](../sources/deepseek-harness/vendor/cordis/src/registry.ts#L252)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 会立即删除 runtime 记录并调用每个旧 Fiber 的 `dispose()`，但不等待返回的清理 Promise。vendor HMR 也没有等待旧 Fiber 停稳，而是在删除后立刻登记新 Fiber。因此新旧插件不一定在清理边界上完全互斥；旧 effect 的异步 cleanup 可能与新 `apply()` 并行。

### 5.5 成功后发布 `hmr/reload`

所有同步替换步骤完成后，HMR 发出 [`hmr/reload`](../sources/deepseek-harness/vendor/hmr/src/index.ts#L398)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，payload 是 `Map<旧Plugin, Reload>`，随后清空 `stashed`。

这里的“reload”需要精确理解：`registry.plugin()` 返回的是带 Fiber 的 thenable；vendor HMR 没有等待 Fiber 激活，没有等待旧 Fiber 清理完成，也没有调用 `loader.await()`。事件发生在替代 Fiber **已登记**之后，却不一定发生在新插件 `apply()`、依赖和服务 effect 全部就绪之后。

如果消费者需要“新插件已稳定运行”的保证，必须自行观察 Fiber 或 Loader readiness。`hmr/reload` 本身不是该保证。

<a id="hmr-6"></a>
## 6. 失败、并发和事件边界

### 6.1 导入失败：旧代码继续运行

任一 replacement entry 导入失败时，HMR：

- 用 [`handleError()`](../sources/deepseek-harness/vendor/hmr/src/error.ts#L11)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 记录普通错误或带 code frame 的 esbuild 错误；
- 恢复 ESM/CommonJS cache；
- 保留旧 runtime，因为旧 runtime 尚未被删除；
- 不发出 `hmr/reload`。

错误通过 logger 记录，`partialReload()` 本身以正常返回结束。调用 watcher 的代码没有得到 rejection；它只能从日志或下一次修复后的成功事件观察结果。

### 6.2 替换调度失败：尝试恢复缓存和旧插件

旧 runtime 删除后，如果创建新 Plugin 的同步步骤抛错，HMR 会：

1. 恢复模块 cache；
2. 删除此次已经调度的新 Plugin；
3. 用旧 Plugin 和旧 runtime 的 Fiber 状态重新挂载旧实现；
4. 记录恢复错误，但不再向 watcher 抛出。

这提供的是**调度层回退**。它不能保证异步激活后的插件错误仍被 `try/catch` 捕获，因为替换函数没有 await 新 Fiber。新插件的延迟加载失败会留在 Fiber 状态和 Cordis 日志中，而不是让这一次 HMR 调用整体回滚。

### 6.3 失败后 `stashed` 保留，可能形成下一次重试

成功路径在最后执行 `this.stashed = new Set()`。导入失败和替换失败路径没有清空它，所以同一批失效 URL 可以在后续 watcher 通知中再次参与分析。

这使错误保存了“需要重试”的意图，但没有为失败建立单独的 retry 对象。重试是否发生仍取决于新的文件事件或其他再次进入 `partialReload()` 的路径；失败本身不会自动安排一次延迟重试。

### 6.4 并发 watcher 通知可能污染或丢失一轮变化

vendor HMR 的 accepted、declined、stashed 是 Hmr 实例上的共享字段；`partialReload()` 不是串行的。若第一轮替换尚未结束时又收到 change：

- 新一轮写入同一个 `stashed`；
- 两轮可能同时重建 `accepted` 和 `declined`；
- 第一轮成功结束时用新的空 Set 覆盖 `stashed`，可能一并清掉第二轮刚加入的 URL；
- debounce 只能取消尚未触发的 timer，不能取消已经在执行的 `partialReload()`。

源码没有锁、generation id 或 single-flight 保护。因此当前实现的目标是快速局部刷新，而不是强事务性；高频率编辑和慢速模块激活下，事件合并语义存在竞态窗口。

### 6.5 框架模块与持久配置不属于局部替换

框架依赖命中 externals 时，HMR 只调用 `loader.exit()`。它不自行重启进程，也不保证调用之后继续处理文件事件。宿主如何退出、是否重新启动、新进程如何加载配置，都由上层负责。

Include 文件刷新也不属于插件模块替换。HMR 把操作交给 Include，由它更新自己的 EntryTree；HMR 只在文件不是 cached module 且不是 Include 时发出 `hmr/change`。

### 6.6 模块格式与模块图限制

- 依赖分析只沿 Node 已记录的静态 `linked` 边，动态 `import()` 和 Worker 内模块不在同一判断中。
- `node_modules` 与 `node:` builtins 被显式排除，不能通过源码 watcher 热替换。
- ESM 和由 `import()` 加载的 CommonJS 模块可能同时出现在两个 cache；只清一个会留下旧实例。
- Node 22/23 与 Node 24 的 LoadCache 形状不同；源码用 Map 原型方法和 loader shape 包住差异。
- 模块根 watcher 只监听 `change`，新增和删除文件不直接触发源码局部重载。
- vendor HMR 不保存 Entry 的原始 module namespace，也没有“同名 Entry 对应多个已加载 namespace”的身份模型；后续再次解析 Name 时，模块入口移动可能影响后续重载。

### 6.7 TypeScript 面与实际保证

这个包是 TypeScript，但类型层只描述配置和事件形状。`Hmr.Config.root` 在接口中必填，运行时 schema 才提供默认值；`hmr/reload` 的 `Map<Plugin, Reload>` 只描述 payload，不能表达“新 Fiber 已稳定激活”。错误处理使用 `any` 和运行时判别，Node loader shape 也是结构性假设。理解行为必须回到模块 cache、Loader Entry 和 Fiber 生命周期，而不能从类型签名推出运行保证。

<a id="hmr-7"></a>
## 7. DSH 如何把 vendor HMR 用作应用基础

这一节是消费案例，不属于 vendor HMR 的核心领域模型。

DSH 的 host 侧 [`@deepseek-ai/dsh-hmr`](../sources/deepseek-harness/packages/boot/hmr/package.json#L2)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 继承了 vendor HMR 的核心动作：监听源码、分析模块依赖、逐出 cache、替换插件运行时，并保留 `ctx.hmr`、`hmr/change` 和 `hmr/reload` 兼容面。它加入的是应用层协调：

- 用 [`runExclusive()`](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L268)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 把文件重载、配置更新和 Plugin Manager 操作串行化；
- 等待 `appReady` 后才应用运行期 Profile 编辑；
- 把 launcher 提供的 [`ProfileContext`](../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L15)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 当作应用输入，用于定位 profile/home patch 与包 manifest；它不是 vendor HMR 的实体；
- 增加精确配置 watcher、模块 namespace 身份、文件身份账本、package manifest 失效和 Profile 重组合；
- 在新 Fiber 上等待 Loader 收敛，并把无法替换的模块映射为应用级 `pending` / `restartReason`。

因此，研究 vendor HMR 时应使用的核心词汇是 `externals`、`stashed`、`accepted`、`declined`、`ModuleJob`、Entry、Fiber 和 Plugin.Runtime。`ProfileContext`、bundle patch、Plugin Manager 和 runtime resolution 属于 DSH 应用如何调用 HMR，不应提前成为 vendor 模块的领域对象。

<a id="hmr-8"></a>
## 8. 设计承诺与验证范围

### 8.1 vendor HMR 的四条核心承诺

1. **只重载 Loader 拥有的插件边界。** 变化先映射到已缓存 ModuleJob，再映射到 Entry 和 Plugin.runtime；框架依赖走完整重启。
2. **先分析依赖闭包，再改 cache。** changed URL 本身不是重载单位；插件文件及其本地静态依赖闭包才是。
3. **先导入后停旧，失败恢复 cache。** 导入阶段失败时旧插件不被主动停止；替换阶段的同步失败尝试恢复旧实现。
4. **Entry 保持不变，Fiber 与插件实现更新。** 当前原始配置和 Entry 位置被传给新 Fiber，HMR 替换的是一次执行，而不是配置身份。

这些承诺解释了 vendor HMR 为什么比“文件变化后重新 import”多出依赖分析、双 cache 备份和 runtime 替换。它们也说明了它的边界：没有串行事务、没有等待旧 Fiber 清理或新 Fiber 激活、没有 Profile 语义，也没有跨 Worker 的模块同步。

### 8.2 验证范围

本文直接核对了固定 revision 的 vendor HMR、Cordis、Loader、timer、Include 源码，以及 vendor 来源和修改记录。固定源码树中没有 `vendor/hmr/tests/`；因此本文没有把下游 `packages/boot/hmr/tests/` 的结果直接当作 vendor 包已经执行的测试。

下游测试可以在 DSH 应用案例中说明扩展后的行为，但不能覆盖 vendor HMR 自身的事件时序和并发限制。固定源码副本也没有安装 workspace 依赖，所以本次没有运行 Vitest、构建或真实文件监听实验。

### 8.3 源码入口

- HMR 服务、watcher、依赖分析、cache 逐出与 runtime 替换：[vendor/hmr/src/index.ts](../sources/deepseek-harness/vendor/hmr/src/index.ts#L48)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- 导入错误和 code-frame 输出：[vendor/hmr/src/error.ts](../sources/deepseek-harness/vendor/hmr/src/error.ts#L6)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- 包说明和使用示例：[vendor/hmr/README.md](../sources/deepseek-harness/vendor/hmr/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- Node loader 形状与分类：[vendor/loader/src/internal.ts](../sources/deepseek-harness/vendor/loader/src/internal.ts#L101)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- 插件 runtime 与 Fiber 创建：[vendor/cordis/src/registry.ts](../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- timer debounce 生命周期：[vendor/timer/src/index.ts](../sources/deepseek-harness/vendor/timer/src/index.ts#L138)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- vendor 来源、版本固定和本地修改：[vendor/README.md](../sources/deepseek-harness/vendor/README.md#L24)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
