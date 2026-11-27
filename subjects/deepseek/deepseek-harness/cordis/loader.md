# Cordis Loader：从配置 entry 到活的插件树

本文研究固定 revision `dsh-v0.2.1-rc.3` 中的 [Loader](../sources/deepseek-harness/vendor/loader/src/index.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。它不是 Cordis 核心与 DSH 启动流程之间的附注，而是一套独立的设计：把可持久化的配置行，持续映射成一组可导入、可启停、可更新并在失败后仍可诊断的插件实例。

本文默认读者已经理解 [Context](../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Service](../sources/deepseek-harness/vendor/cordis/src/service.ts#L11)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Fiber](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 与 effect 的基本关系；这些概念由 [Cordis 实现分析](implementation.md#impl-2)解释，本文只重述 Loader 改变其使用方式的部分。

## 问题：静态挂载为何不足以支撑配置驱动应用

如果应用只由代码启动，作者可以直接 import 插件并调用 [`ctx.plugin()`](../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。应用一旦需要产品 profile、用户配置、按行启停、热更新和稳定的失败定位，直接调用就缺少四样东西：

1. 一条配置行的稳定身份。用户修改 `config` 时应更新同一个逻辑入口，而不是把“删除旧插件、创建新插件”当成唯一模型。
2. 从配置文本到模块 specifier 的解析边界。相对路径、包名和 `cordis:` 内建项必须相对于正确的配置树解析。
3. 一个可等待的装配过程。启动方需要区分“导入尚未完成”“正在等待服务”“已经失败”“已经稳定”。
4. 一棵可嵌套、可持久化、可反向写回入口列表的树。应用配置文件、内嵌 group 和程序创建的行必须能共存。

Loader 的直接消费者不是终端用户本人，而是配置文件、应用启动器、HMR、Client 启动器、测试和嵌入 DSH 的产品载体。例如 DSH 的 app-boot 安装 Loader，再通过一个根 Include 挂载 profile 配置；[`boot()`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 在 [Loader 安装](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1229)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 后创建 [根 Include entry](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L784)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，随后等待 Loader 并执行 DSH 自己的启动审计。这些上层调用决定了 Loader 必须提供什么，而不能只由 `ctx.plugin()` 的局部语义推导。

对 Loader 的消费者而言，最重要的承诺可以先用一句话概括：**entry 的身份是配置事实，Fiber 的身份是一次运行尝试；Loader 维护两者之间的当前映射，但不把所有运行失败都变成 `await()` 的 rejection。**

## 概念空间：配置 entry、树和运行时实例

Loader 的模型由一条持久化行和一棵运行中的树共同组成。下面这些概念必须一起理解，单独看任何一个类都会丢掉关键关系。

| 概念 | 自身持有的状态 | 身份 | 与其他概念的关系 |
|---|---|---|---|
| [Loader](../sources/deepseek-harness/vendor/loader/src/index.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 根 `EntryTree`、`baseUrl`、`builtins`、Node internal module loader、Loader 事件实现 | Context 上的服务名 `loader` | 是所有 entry 树的入口；监听 Cordis 的插件、配置和更新事件，把树状态与 Fiber 生命周期接起来 |
| [EntryOptions](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | `id`、`name`、`config`、`group`、`disabled`、`inject`，以及隔离扩展字段 | `id`；在同一棵树内稳定 | 是文件或程序 API 提交的持久化输入；`Entry` 将其解释为当前运行状态 |
| [Entry](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 当前 options、Entry Context、原始 `moduleNamespace`、Fiber、父组、可选 subgroup/subtree | 自身 `id`；若位于另一个文件树，则以 `parentId:childId` 暴露 | 把配置节点变成一次插件导入和一次 Fiber 挂载，并保留更新所需的上下文 |
| [EntryTree](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L7)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | root `EntryGroup`、`store`、树的 `baseUrl`、持久化接口 | 树本身不属于 entry；其 entry 由局部 `id` 定位 | 提供 create/update/remove、递归 entry 遍历、任务等待和模块 import；Include 与 Loader 都实现它 |
| [EntryGroup](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L6)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 有序的 `EntryOptions[]` | group 由包含它的 entry id 标识；子行仍用各自 id | 按 id 对比旧、新行，创建、更新或删除对应 Entry；嵌套 Group 共享同一 EntryTree |
| [Include](../sources/deepseek-harness/vendor/include/src/index.ts#L159)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 配置文件路径、解析后的数据、patch 列表、写回队列 | 自身也是 Loader tree 中的一个 entry | 是 `EntryTree` 的文件型实现，把 YAML/JSON 数组转换成 EntryGroup 更新，并把树变化写回文件 |
| [Fiber](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 插件运行状态、依赖、effect 和撤销栈 | 每次 `ctx.plugin()` 的新 Fiber，不因 entry id 稳定而稳定 | 是 Entry 的当前执行体；普通生命周期更新会替换它，volatile 配置更新可以保留它 |
| [Realm](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L26)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 服务名到隔离 symbol 的映射 | entry 局部 realm，或由字符串 label 标识的共享 realm | 决定某个 Entry 看到哪个同名服务实现，是 Entry Context 的一部分 |

### 一条 entry 实际携带什么

`EntryOptions` 看起来像普通配置对象，但它同时定义了持久化身份、模块来源和运行策略。源码中最关键的字段可以缩减为：

```ts
interface EntryOptions {
  id: string       // 跨更新保持的稳定身份
  name: string     // 模块 specifier 或 cordis: builtin
  config?: any     // 原始插件配置，可能仍含 !!js 表达式
  group?: boolean  // 当前行是否承载子 entry 列表
  disabled?: boolean // 停止运行，但保留在树中
  inject?: Inject  // 为插件补充装配级依赖
}
```

这是依据 [源码类型定义](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 缩减的说明，不是逐字 excerpt。Loader 的隔离插件还通过模块声明为 entry 增加了 `intercept` 和 `isolate` 字段，因此一条 entry 不只是“加载哪个模块”，还规定了插件看到什么服务上下文。

`id` 的作用不是给日志加标签，而是更新算法的主键。[`EntryTree.update()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L97)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 先解析目标 entry，再决定它是否仍在原 group；[`EntryGroup.update()`](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L48)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 则先从旧、新行列表中建立 id 映射，整批创建与删除子行。没有稳定 id，配置刷新只能退化成“全部卸载再重建”，也无法保留 volatile 配置引用或实现精确的局部定位。

`disabled` 也不只是布尔标志：它可以是 YAML 的 `!!js` 表达式，在 Entry Context 中求值；有效 disabled 还会沿父 entry 向上检查。唯一的特殊项是 group carrier，它本身被视为可运行，以便仍能生成子行；停用语义因此落在具体子 entry 上，而不是靠删除整组配置表达。

### Entry、Fiber 和树不是同一层对象

Entry 是持久配置节点；Fiber 是一次执行生命周期。Entry 可以暂时没有 Fiber，例如 [disabled](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L76)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、模块导入失败或尚未初始化；Fiber 也可以已经进入 PENDING，因为插件声明的服务还不存在。反过来，Entry 会在普通配置变化后换成新的 Fiber，但 `Entry.parent`、持久化 `options` 和外部可解析的 id 仍然存在。

Entry 的 `subgroup` 和 `subtree` 表达了两种不同的嵌套：

- `subgroup` 来自 [Group 插件](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L75)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，本质上是同一 `EntryTree` 中另一组有序行。子行仍由同一 `store` 管理。
- `subtree` 来自 Include 这类自己的 `EntryTree`。它拥有新的 root、store 和 `baseUrl`，因此从外层解析时使用 `outer:inner` 这样的路径。

这就解释了为什么“配置里有层级”不等于“运行时另起一棵 Context 树”。Group 改变的是父 EntryGroup 和隔离作用域；Include 改变的是标识命名和持久化边界。

## 主流程：从一次 create 到一棵已装配的树

Loader 的启动路径可以看作一条从内容到运行时的桥：

```text
配置数组 / create(options)
        ↓ 生成或使用稳定 id
EntryTree + EntryGroup
        ↓ import(name)
module namespace
        ↓ unwrapExports
plugin 定义
        ↓ patch Entry Context
isolate / intercept / baseUrl 视图
        ↓ registry.plugin(...)
Fiber: PENDING / LOADING / ACTIVE / FAILED
```

入口通常不是直接调用每个 entry 的 `create`。在 DSH 中，app-boot 先注册 `cordis:include` 和 `cordis:group` 两个 builtin，再创建一个带固定 id 的 [根 Include 配置行](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L779)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。Include 读取文件后，把顶层数组交给自己的 `root.update()`；每个数组元素随后进入 Loader 的 entry 创建路径。这样，磁盘配置、用户 patch、程序和热更新最终都汇聚到同一组 Entry 操作。

### import 不是一个普通函数调用

Loader 的 [`import()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L112)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 有三条解析路径：`cordis:` 前缀从 [Loader.builtins](../sources/deepseek-harness/vendor/loader/src/index.ts#L87)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 取插件；有 Node internal loader 时使用当前环境的 ESM 导入；否则相对 name 通过当前树的 `baseUrl` 转成 URL。`baseUrl` 随 EntryTree 一起继承，所以同一个相对 specifier 在不同 Include 中可以落到不同文件。

拿到 module namespace 后，Loader 并不总是直接挂载 namespace。[`unwrapExports()`](../sources/deepseek-harness/vendor/loader/src/index.ts#L201)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 统一 ESM、CJS 和 default export 的差异。这个归一化是 Loader 特有的消费契约：插件作者如果导出了 default，同时又在模块命名空间上声明 `inject` 或 `Config`，被 unwrap 后可能只剩 default 函数，从而丢失元数据。项目已有 [配置丢失事故分析](../sources/deepseek-harness/docs/postmortem/0001-acp-default-export-drops-inject.zh.md#L39)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 记录了这一边界。

### 一个 entry 如何获得自己的 Context

Entry 构造时调用 `loader.ctx.extend({ [Entry.key]: this })`，所以插件不是直接挂在 Loader 的 Context 上，而是挂在当前 entry 的派生 Context 上。这个 Context 同时拥有 entry 身份、树继承的 `baseUrl` 以及可被 [`loader/patch-context`](../sources/deepseek-harness/vendor/loader/src/index.ts#L41)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 修改的 intercept/isolate 视图。

在挂载插件前，Loader 执行一次 context patch，再通过 Cordis [RegistryService.plugin()](../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 创建 Fiber。源码可缩减为下面这段带说明的桥：

```ts
// name 先经过 tree 的 import 边界，builtin 和普通模块不会在调用者处混在一起。
const moduleNamespace = await this.parent.tree.import(this.options.name, this.getOuterStack)

// Loader 消费的是插件定义，而不是模块包装层。
const plugin = this.loader.unwrapExports(moduleNamespace)

// isolate/intercept 必须在插件体看到 Context 之前安装。
this._patchContext([])

// registry.plugin() 返回 thenable 包装；Entry 保存真正的 Fiber，
// 这样后续 update、dispose 和 await 操作的都是同一个生命周期对象。
this.fiber = this.ctx.registry.plugin(plugin, this.options.config, this.getOuterStack).ctx.fiber
this.moduleNamespace = moduleNamespace
```

这段是依据 [`Entry._init()`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L223)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 缩减并重注释的流程，不是原样复制。它揭示了两个容易混淆的事实：`moduleNamespace` 保存的是未经 unwrap 的导入结果，方便 HMR 之后识别原始模块；真正的运行状态由 `fiber` 持有。

### 为什么 entry 会在 `internal/plugin` 通知里被补上

Loader 监听 Cordis 的 [internal/plugin](../sources/deepseek-harness/vendor/loader/src/index.ts#L129)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。Fiber 创建时先发布这个通知，Loader 从当前 Context 继承的 entry 标记把 Fiber 关联回 Entry，并把 `options.inject` 合并到插件的 `inject` 集合中。

这解释了一个设计分工：插件作者声明“这个模块需要哪些普通服务”，配置作者可以在某一行补充“在这个应用里还需要哪些服务”。Entry 的 `inject` 不是替代插件 `inject`，而是为一次装载增加约束。Loader 必须先发布 entry 信息再执行依赖检查，否则配置层追加的依赖无法参与第一次挂载。

### `await()` 等待的是安静，不是成功

[`EntryTree.getTasks()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L36)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 收集当前可见 entry 的 `_initTask` 和 `fiber.inertia`；[`await()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 反复获取任务快照，直到当前树没有正在进行的导入或卸载。它使用 `Promise.allSettled`，所以等待本身不会把单个插件失败变成 Loader rejection。

这不是实现疏漏，而是分层设计：Loader 负责让每个 entry 到达一个可观察状态，应用负责判断该状态是否构成自己需要的应用。DSH 在 Loader [`await()` 之后执行启动审计](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1153)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，只有此时它才会把根 Include 或 required entry 的 inactive 状态提升成 `StartupError`。

另外，[`Entry.init()`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L210)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 在任务清空后会通过 [`reflect.notify(['loader'])`](../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L314)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 唤醒依赖 Loader 的消费者；但 Loader 作为服务是否暂时不可用，还取决于 [`Service.check`](../sources/deepseek-harness/vendor/loader/src/index.ts#L175)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。只有消费者通过 `loader: { await: true }` 请求等待时，任务未清空才会让它保持 PENDING。普通调用者如果只注入 `loader`，得到的是“Loader 对象已经存在”这一层语义，而不是“树已经完整可用”。

## 更新流程：变化影响配置身份还是运行实例

Loader 的更新不是“改 options 后重新启动”，而是先判断变化会破坏哪一层关系。这个判断构成本报告最重要的控制流。

### 普通选项、disabled 与 Fiber

[`Entry.update()`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L118)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 先合并新 options，再把 `id`、`name`、`config` 按稳定顺序整理。随后：

- 如果 entry 自己或祖先处于 disabled 状态，当前 Fiber 被 dispose，配置行仍保留；
- 如果 entry 还没有活动 Fiber，则执行 import 和第一次挂载；
- 如果 Fiber 已存在且 options 有变化，则发出 [`loader/partial-dispose`](../sources/deepseek-harness/vendor/loader/src/index.ts#L28)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，通过 `loader/patch-context` 更新 Entry Context；变化涉及 `config` 或 group carrier 时，还会调用 [`Fiber.update()`](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L736)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 让 Cordis 重新计算依赖与 effect；
- 直接调用 `Entry.update(..., force=false)` 且新旧 options 没有实际变化时，更新直接收敛，不产生一次无意义的重启；group/Include 的强制重算会另行决定是否需要 context patch。

`loader/partial-dispose` 的语义是“当前运行关系要变化”，不是“entry 被删除”。这给隔离插件和其他观察者一个机会，在 Context 原型和 Fiber 被替换前释放已经失效的局部状态；等 entry 真正移除时，[`EntryGroup.remove()`](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L37)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 发出的是 inactive 的同类通知，并删除 `store` 项。

### volatile 配置为什么可以原地提交

如果唯一的差别是 `config`，当前 Fiber 处于 [`FiberState.ACTIVE`](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L147)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，Context 没有被重新 patch，而且 [`equalExceptVolatile()`](../sources/deepseek-harness/vendor/loader/src/config/diff.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 判断普通有效字段没有变化，Loader 走 volatile-only 快路径。它不是“跳过配置校验”：[`_commitVolatile()`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L164)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 仍会经过 [`internal/config`](../sources/deepseek-harness/vendor/loader/src/index.ts#L104)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> hook 和插件 schema，再把新值写入已有的 volatile reference，最后只向该 Fiber 派发 [`loader/volatile-update`](../sources/deepseek-harness/vendor/loader/src/index.ts#L34)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。

```ts
// 只有“配置值可原地更新”时才免于重挂载。
const volatileOnly = changes.length === 1
  && changes[0] === 'config'
  && this.fiber.state === FiberState.ACTIVE
  && Object.getPrototypeOf(this.ctx) === this.parent.ctx
  && equalExceptVolatile(legacy.config, this.options.config, this.fiber.runtime?.Config)

// 解析和有效值比较仍会发生；失败时保留旧 reference，但新原始配置留给下一次激活。
const pending = volatileOnly && this._commitVolatile() ? [] : changes
if (!pending.length && !force) return

// 只要进入普通生命周期，就先通知观察者，再 patch Context，让它们看到旧关系。
this.context.emit('loader/partial-dispose', this, legacy, true)
this._patchContext(pending)
```

上面的代码依据 [Entry.update 源码](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L143)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 缩减。快速路径的收益不是省一次函数调用，而是保留插件已建立的对象图和服务注册：监听 `loader/volatile-update` 的插件可以只刷新自己的派生状态，不必重新执行 [`apply()`](user-guide.md#guide-2)。

这个优化有明确边界。`equalExceptVolatile()` 只按 schema 元数据识别固定对象路径上的 volatile 字段，刻意不执行表达式、validator 或 `internal/config` hook；父表达式、未知字段、递归 schema 和普通值仍走保守比较。只要普通字段的有效值不同，更新就退回普通重挂载。`URL`、`Date` 之外的 class transform 可能每次都产生新对象，因此即使语义相同也可能触发重启；这是设计选择的代价，不是 volatile 语义的失效。[配置比较回归](../sources/deepseek-harness/scripts/loader-config-diff.spec.ts#L6)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 覆盖了这些边界，[volatile 更新回归](../sources/deepseek-harness/scripts/loader-volatile-update.spec.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 则验证了整 config reference、局部路径、无效候选和事件 receiver。

### 延迟配置表达式使“更新”依赖 Context

`entry.options.config` 保存的是原始配置，[`resolveConfig(..., internal/config waterfall(raw))`](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L50)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 才生成有效值。普通挂载时也一样：Fiber 保存 `_config`，直到依赖服务可用、Context 完成 patch 后才解析 `!!js` 表达式。这样 provider 替换后可以用同一份原始配置重新求值，而不是复用旧服务上的结果。

树载体是例外。Loader 的 `internal/config` hook 对 Group/Include 保持字面配置，因为它们的 `config` 中存放的是子 entry 列表，而子行的 `!!js` 应该属于子行自己的 Context。这个区分让“树配置”和“插件配置”共享 YAML 语法，却不会把子节点的表达式提前按父节点求值。

## Include：文件持久化如何接入 EntryTree

[Include](../sources/deepseek-harness/vendor/include/src/index.ts#L159)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是 Loader 生态里最清楚的“用户模块”例子。它本身是一个插件 entry，注入 `loader`，但运行后成为一个新的 `EntryTree`。配置文件中的顶层数组由它读取、校验、施加 patch，再交给 [`root.update()`](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L48)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。

文件到内存的主路径是：

```text
cordis.yml / cordis.json
        ↓ read + schema/array validation
raw EntryOptions[]
        ↓ applyEntryPatches(detach root, ordered field patches, inserts)
effective rows
        ↓ Include.root.update()
individual Entry create/update/remove
```

[`applyEntryPatches()`](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 先克隆根数组，再按 `id` 建立索引；patch 可以插入 root 或某个 group，也可以按字段覆盖目标行。它故意不做 deep merge：一个 patch 替换 `config` 就是替换整份插件配置，后续层若要修改嵌套字段，必须自己表达完整目标。这样做使“文件内容 + 有序 patch 层”能重复计算而不累积历史修改。

写回方向则把 EntryTree 变成有状态的适配器。Include 的 [`write()`](../sources/deepseek-harness/vendor/include/src/index.ts#L337)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 发出 [`loader/config-update`](../sources/deepseek-harness/vendor/loader/src/index.ts#L26)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，把 root data 排入单线程写队列；实际写入使用临时文件加 rename，并在 `EACCES`、`EBUSY`、`EPERM` 等竞争错误上重试。这个队列保证同一个 Include 内不会并发出两份彼此覆盖的写入，但外部编辑器与 DSH 之间不存在跨进程锁。

文件缺失和热更新失败被有意分开：首次读取时，如果文件不存在且有 `initial`，Include 写出初始数组；已经存在但解析不是数组则立即失败。运行时 [`refresh()`](../sources/deepseek-harness/vendor/include/src/index.ts#L279)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 遇到暂时不可解析的编辑中间态只记录警告并保留上一份可用树，避免热更新把一个运行中的应用打崩。这个“启动失败 loud、运行更新保留最后好状态”的分界，应由理解插件树的人明确知道。

## 隔离：entry 还决定服务视图

Loader 的隔离不是为了复制服务状态，而是把同一服务名映射到不同 symbol。`isolate` 值为 `true` 时使用该 entry 独有的 [LocalRealm](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L49)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->；为字符串时使用共享的 [GlobalRealm](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L60)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。父 Context 的映射通过原型继承，因此子树可以使用自己的 `shell`、`llm` 或其他服务，而不修改外界。

[`loader/patch-context`](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L96)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 把这件事接入 Entry 生命周期：先生成新的 isolate map，识别哪些服务 symbol 发生变化；然后替换 Context 的 isolate/intercept 原型，继续执行 Loader 的 context patch；最后把已存在的实现转移到新 symbol，并通知受影响的 Fiber 重新计算依赖。`intercept` 则随 Entry 的隔离视图进入 Context，让某个插件子树追加或覆盖服务配置，而不改写全局服务对象。

这也说明一个 Entry 的 Context 不只是 `ctx.plugin()` 的普通子 Context。它携带了“这条配置行希望看到哪一组服务”的策略，而隔离策略在配置更新时也必须参与 `loader/patch-context` 的顺序，否则插件会在错误的服务实现上运行。

## 失败、热更新和收尾边界

### 导入失败不会变成 `create()` 失败

`Entry._init()` 在 import 处捕获错误、写日志并返回；调用方仍可能拿到 entry id 和一棵没有该 Fiber 的树。这样做让一个可选插件失败不至于让 Loader API 本身崩掉，也保留 entry 供后续修复和重试；代价是调用者必须检查 entry 是否有活跃 Fiber，而不能再把“create 返回 id”误认为“插件已经成功运行”。DSH 的 [启动审计](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1042)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 正是为这种应用级判断补上策略。

### `await()` 的 quiescence 不是事务提交

`getTasks()` 只枚举当前 `store` 和嵌套 subtree 中的 entry，`await()` 只等待这些 entry 的 `_initTask` 或 `fiber.inertia`。因此：

- 一个缺少依赖而停在 PENDING 的 Fiber 可以没有 `inertia`，树会对 `await()` 表现为安静；
- `remove()` 会在异步 disposer 完成前先从 store 删除 entry，被删除的 Fiber 不再出现在下一次 `getTasks()` 快照中；
- 单个导入或卸载失败通过日志和 Fiber 状态体现，`await()` 使用 `allSettled`，不会替上层抛出统一错误。

这不是让 Loader “不可靠”，而是把可靠性的判定放在正确的层级。DSH 重组合 profile 时会先保存 [当前 Fiber 快照](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L344)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，再执行树更新，最后同时等待旧 Fiber 和当前 Loader 任务；这样即使 entry 已经从 store 消失，旧 Fiber 的清理仍不会被漏掉。

### 代码热替换和配置快路径是两条路

[`loader/volatile-update`](../sources/deepseek-harness/vendor/loader/src/index.ts#L34)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 只处理配置值，不重新执行插件代码。代码热替换由 DSH HMR 另外完成：它遍历 Loader entry 找到插件 module，清理 ESM/CJS cache，重新 [`loader.import()`](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L661)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，继而替换对应 Fiber 并恢复 entry 关联；失败时回滚 cache 和旧插件。[HMR 的替换与 entry 回写](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L680)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 依赖 Loader 暴露的 entry 列表、`unwrapExports()`、`moduleNamespace` 和 Fiber 绑定，因此 Loader 的 entry 身份也成为了热更新的外部接口。

### 配置更新失败时的状态

volatile 候选经过 hook/schema 校验但失败时，Loader 记录警告并保留运行中的 reference；原始 `_config` 仍保留新内容，下一次激活会再次尝试。`loader/volatile-update` 的 listener 抛错也不会回滚已提交的值，因为所有 reference 在事件派发前已经更新；这个事件是通知，不是两阶段提交协议。相反，普通的配置或结构变化会走 Fiber 的卸载/重载生命周期，失败会体现在 Fiber 状态和上层审计中。

## 设计收束

Loader 的设计可以压缩成两张相互投影的账本：

```text
持久配置账本                         活运行时账本
─────────────────                    ─────────────────
EntryTree.store[ id ]  ──映射──▶      Entry.options
      │                                  │
      ├── EntryGroup 有序数据             ├── Entry Context
      │                                  ├── import → moduleNamespace
      │                                  └── registry.plugin → Fiber
      │                                                 │
      └── Include 文件 / Group 嵌套             effects / inject / isolate
                  ▲                                      │
                  └────────── write-back / events ───────┘
```

四种关系共同支撑这个模型：

1. **身份与执行分离。** `id` 让配置文件中的位置可追踪，Fiber 让一次实际装配可撤销；普通更新可以替换 Fiber，但不必丢弃 Entry。
2. **树与作用域分离。** `EntryTree` 管理持久化和递归定位，`EntryGroup` 管理列表顺序，Context 的 isolate/intercept 才决定插件看到哪些服务。
3. **内容与生命周期分离。** `moduleNamespace` 保留导入结果，配置 `_config` 保留原始表达式，只有 Fiber 在依赖和 Context 就绪后解释有效配置。
4. **装配与成功判定分离。** Loader 提供 create、update、remove、await 和事件；应用必须把 import 失败、PENDING、required entry 等状态转成自己的启动策略。

因此，理解 Loader 的关键不是记住它调用了哪些函数，而是知道它始终在维护一条可解释的映射：**哪个配置行现在对应哪个插件定义、哪个 Context 和哪个 Fiber；当这条映射不能继续成立时，应该保留 entry、替换 Fiber、发出哪一类事件，还是把失败留给上层。** 这也解释了为什么 DSH 的启动代码在 Loader 安装之后还要建立根 Include、等待树安静并执行 required-entry 审计：Loader 负责建立运行树，DSH 才负责宣布这棵树足以作为产品启动。

## 验证范围与源码入口

本次结论依据固定 revision 的 Loader、Include、Cordis core、DSH app-boot 和 HMR 源码交叉核对；`loader-volatile-update.spec.ts` 与 `loader-config-diff.spec.ts` 提供了 volatile 更新和 schema 比较的回归证据。由于固定源码副本没有安装依赖，本次没有运行 Vitest 或构建流程；文中没有把测试断言直接冒充为已执行结果。

- Loader 服务与导入：[index.ts](../sources/deepseek-harness/vendor/loader/src/index.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- Entry 生命周期与 volatile 快路径：[entry.ts](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L118)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- EntryTree、等待与模块 import：[tree.ts](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L7)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- 配置行组与嵌套 Group：[group.ts](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L6)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- 文件型 EntryTree 与 patch：[Include index.ts](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- 隔离和 Context patch：[isolate.ts](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L26)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- DSH 根 Include 与启动审计：[app-boot index.ts](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L743)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- HMR 的模块替换：[HMR index.ts](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L580)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
