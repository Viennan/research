# Cordis Loader：配置行如何成为可运行的插件树

本文研究固定 revision `dsh-v0.2.1-rc.3` 中的 [Loader](../sources/deepseek-harness/vendor/loader/src/index.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。重点不是逐个介绍 Loader 的函数，而是先建立一套读者可以反复使用的领域语言：一条配置行是什么、它如何获得稳定身份、谁拥有它、导入插件后增加了哪些运行状态，以及 Loader 这个服务如何在这些对象上执行创建、更新、等待和删除。

Loader 通过 Context 挂载插件，并使用 Fiber 及其 effect 管理运行资源。相关术语见 [Cordis 核心运行时](modules/core/plugin-lifecycle.md#plugin-fiber-model)。[Context](../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [Service](../sources/deepseek-harness/vendor/cordis/src/service.ts#L11)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [Fiber](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

## 阅读路线

1. [为什么直接挂载插件不足以支撑配置驱动应用](#loader-1)
2. [先建立统一语言：记录、Entry 与树](#loader-2)
3. [Loader 服务：创建、导入和等待](#loader-3)
4. [更新操作：普通变化与 volatile 变化](#loader-4)
5. [Include：文件如何成为一棵 EntryTree](#loader-5)
6. [隔离：Entry 还决定服务视图](#loader-6)
7. [在主模型建立后才出现的困难路径](#loader-7)
8. [收束：两张账本和四条设计承诺](#loader-8)

<a id="loader-1"></a>
## 1. 为什么直接挂载插件不足以支撑配置驱动应用

如果应用完全由代码启动，作者可以直接 import 一个插件并调用 [`ctx.plugin()`](../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。这对固定组成的小应用足够，但一旦插件列表来自 profile 文件、用户配置或远端下发，启动代码还缺少四项能力。

第一，配置行需要稳定身份。用户只改一行的 `config` 时，系统应知道这是“同一个入口的新配置”，而不是删除旧插件再添加一个无关插件。第二，模块名需要解析边界。`./plugin.ts` 相对于哪个目录，裸包如何解析，`cordis:include` 这类内建名从哪里取得，都不能由配置作者手工计算。第三，启动方必须能观察装配进度，但也要区分“空闲”“等待服务”“导入失败”这些状态。第四，配置行需要可嵌套、可持久化，并能把程序侧变化反向写回来源。

Loader 正是为这四个问题设计的服务。它的直接用户包括 DSH app-boot、配置文件、HMR、Client 启动器和测试；终端用户通常只看到最终应用，而不会直接调用 Loader。DSH 的 [`boot()`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 会安装 [Loader](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1229)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、创建 [根 Include entry](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L784)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，等 Loader 安静后再执行自己的 required-entry 审计。这个调用顺序已经暗示了核心分工：Loader 负责建立运行树，应用负责判断这棵树是否满足产品级成功条件。

接下来不从 `Loader` 类本身开始，而先看它最少必须维护的两个对象：一条可持久化的配置记录，以及这条记录对应的运行节点。只有这两个对象清楚后，Loader 的 create、update、await 才不是抽象函数名。

<a id="loader-2"></a>
## 2. 先建立统一语言：记录、Entry 与树

Loader 里最容易混淆的，是把“配置对象”“运行节点”和“插件实例”都叫成一个 entry。源码实际分成三层：

- `EntryOptions` 是写入来源或由程序 API 提交的记录；
- `Entry` 是 Loader 为这条记录维护的长期运行节点；
- `Fiber` 是某一次插件挂载产生的可撤销执行生命周期。

三层各有不同身份和生命周期。下面按“记录 → 节点 → 拥有节点的树 → 文件适配器与服务视图”的顺序展开。

### 2.1 `EntryOptions`：一条可持久化的插件记录

[`EntryOptions`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是没有独立行为的记录。它描述“想运行什么”和“怎样限制这次运行”，本身不持有 Fiber，也不执行导入。根据源码可以还原成下面这份带说明的声明：

```ts
interface EntryOptions {
  id: string
  // 树内稳定身份。公开 create API 可省略它，此时 Loader 生成一个随机 id。

  name: string
  // 插件模块 specifier；cordis: 前缀走 Loader 的 builtin 表。

  config?: any
  // 提交给插件的原始配置；在 Entry Context 就绪前可能仍含 !!js 表达式。

  group?: boolean | null
  // true 表示这一行的 config 是子 entry 数组，而不是普通插件配置。

  disabled?: boolean | null
  // 正常配置中的布尔值；运行时也接受 YAML !!js 表达式节点。

  inject?: Inject | null
  // 在插件自身 inject 之外，为这次装载追加服务依赖。

  intercept?: Dict | null
  // 这条 Entry 及其子树使用的服务 intercept 配置。

  isolate?: Dict<true | string> | null
  // 服务名到隔离作用域的映射：true 表示局部，字符串表示共享命名域。
}
```

前六个字段在 [entry.ts](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 中声明，后两个由隔离插件通过[模块扩展](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L5)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->补充。[`id`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L12)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是更新与删除的主键；[`name`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L14)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 只在导入阶段使用；[`config`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L16)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 保留原始配置，而不是最终 schema 输出。

`group` 让同一种记录格式承载两种内容。普通行的 `config` 是一份插件配置；group 行的 `config` 是另一批 `EntryOptions`。这也是后面必须区分“树载体”和普通插件的原因。

`disabled` 的实际语义比类型声明更广。源码会识别 `{ __jsExpr: string }` 形式的 [表达式节点](../sources/deepseek-harness/vendor/loader/src/config/utils.ts#L30)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，在 Entry Context 中求值；有效 disabled 还会沿父 entry 向上检查。group carrier 本身被视为可运行，以便它仍能生成子行，因此停用判断真正作用于实际插件行。

例如：

```yaml
- id: greeter
  name: ./plugins/greeter.ts
  config:
    message: hello
  disabled: false
```

此时记录只表达意图。磁盘中的 YAML、用户 patch 和程序 API 都可以产生等价记录；下一小节的 `Entry` 才让这条意图获得运行状态。

### 2.2 `Entry`：配置身份在运行时中的长期代表

[`Entry`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是本文最关键的领域实体。它的身份由配置 `id` 决定，经历导入、Fiber 替换、禁用和重新启用，却不一定被删除。源码中的关键字段可以整理为：

```ts
class Entry {
  static readonly key = Symbol.for('cordis.entry')
  // 放进 Entry Context 的标记；Loader 用它从新建 Fiber 回找所属 Entry。

  ctx: Context
  // 长期存在的 Entry Context；module import 后、插件挂载前已经建立。

  fiber?: Fiber
  // 当前执行体。入口可以暂时没有 Fiber，也可以换成一个新 Fiber。

  moduleNamespace: unknown
  // 未经 unwrapExports 归一化的原始模块命名空间；HMR 用它识别源代码模块。

  parent!: EntryGroup
  // 当前所在的配置组；Entry 可以在组之间移动。

  options = {} as EntryOptions
  // 当前持久化记录；构造后必须尽快 update，才能形成完整 Entry。

  subgroup?: EntryGroup
  // 当这一行运行 Group 插件时，指向它承载的子行集合。

  subtree?: EntryTree
  // 当这一行运行 Include 等树载体时，指向独立的嵌套 EntryTree。

  _initTask?: Promise<void>
  // 正在进行的导入任务；EntryTree.await() 会观察它。
}
```

这些字段共同说明 Entry 不是 Fiber 的别名。`ctx` 在 Entry 创建时由 Loader Context 派生，之后普通重新挂载仍复用它；`fiber` 表示当前这次插件执行，可以被替换；`moduleNamespace` 保留代码来源；`parent`、`subgroup`、`subtree` 描述它在树中的位置。

Entry 的公开身份由 [`id` getter](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L67)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 得到。位于普通树中的 Entry 直接使用 `options.id`；位于另一个文件树的 Entry 会递归加上父树 carrier 的 id，例如 `include:greeter`。因此“树内局部 id”与“从根解析的完整 id”是同一个身份在两个层次上的表示。

Entry 的正常生命周期是：

1. Loader 创建 Entry 和它的 Context，此时 `options` 还是空占位；
2. [`Entry.update(create=true)`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L118)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 写入完整 options；
3. 若未被禁用，[`Entry.init()`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L210)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 导入模块并产生 Fiber；
4. 之后的配置或树变化通过 update 替换 Fiber、保留 Entry，或把 Entry 移到其他组；
5. 删除时先停止 Fiber，再从父组和 Loader 的 `store` 移除 Entry。

这里最重要的不变量是：**只要 Entry 还在树中，它的身份、Context 和最后一次提交的 options 就必须可解释；Fiber 则允许不存在、PENDING、ACTIVE、FAILED 或被替换。**

### 2.3 `EntryTree`：拥有 Entry 集合并提供全局操作

仅有 Entry 还不能表达顺序、定位和等待。[`EntryTree`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L7)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 持有一棵树的根组、全部运行节点和模块解析基准：

```ts
abstract class EntryTree {
  static readonly sep = ':'
  // 嵌套文件树完整 id 的分隔符，例如 include:greeter。

  ctx: Context
  // 树的 Context；继承或覆盖 baseUrl 等解析事实。

  enableLogs?: boolean
  // 是否输出 apply/reload/unload 日志；可被子树继承。

  root: EntryGroup
  // 根配置组，持有有序的入口记录。

  store: Dict<Entry>
  // id 到运行 Entry 的索引；create 和更新都以它定位现有节点。

  abstract write(): void
  // 持久化入口列表；Loader 根树是内存树，因此实现为 no-op，Include 则写文件。
}
```

构造 `EntryTree` 时，Loader 从父 Context 派生一个带 `baseUrl` 的子 Context。若这个 Context 属于某个 Loader carrier，构造函数还会把当前树挂到 carrier Entry 的 `subtree` 上。于是树既拥有自己的 Context，也知道自己被哪个 Entry 持有。

`EntryTree` 同时维护两份相关数据，这是理解整个 Loader 的关键：

- `root.data`（以及各子组的 `data`）保存有序 `EntryOptions[]`，它是可持久化、可反向写出的配置事实；
- `store` 保存 `id → Entry`，它是运行时查找索引。

创建入口时，记录先插入组的有序列表，再转换成 Entry；删除时，Entry 先从 store 和组列表移除。两份数据不是冗余副本，而是“内容顺序”和“运行身份”两个视角。`write()` 只持久化前者，但后者的变化会通过 update 推动前者同步。

同一个 EntryTree 提供三类核心能力。集合能力包括 [`create()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L82)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[`update()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L97)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[`remove()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L90)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 [`resolve()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L61)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->；模块能力由 [`import()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L112)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 承担；等待能力由下面要讲的 `getTasks()` 与 `await()` 承担。

#### `EntryGroup` 如何协调一组有序入口

[`EntryGroup`](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L6)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 表示树中的一个有序子集合。它只有三个关键字段：`data` 是 `EntryOptions[]`，`ctx` 是该组后代共享的上下文来源，`tree` 指回所属 EntryTree。组本身没有独立运行 Fiber；承载它的 Entry 才提供身份和生命周期。

组更新最直观的案例是旧列表 `[a(old), b]` 变为新列表 `[a(new), c]`。`id` 让 Loader 知道 `a` 仍然是同一个入口，只更新配置；`b` 从组中移除；`c` 新建。`EntryGroup.update()` 先建立旧、新 id 映射，再并行处理创建与删除，最后由树的 `await()` 等待所有导入和卸载收敛。

[Group 插件](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L75)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->让这种集合可以出现在普通 Entry 内部。它的 `ctx` 是当前 group Entry 的 Context，`config` 是子 `EntryOptions[]`；[`Service.init`](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L86)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->先注册停止回调，再把这份数组交给 `EntryGroup.update()`。它使用同一个 EntryTree 和 `store`，只是子行的 `parent` 指向新的 EntryGroup。因此 Group 改变的是“父组与树内位置”，没有创建新的模块解析基准。

### 2.4 `Include`：把文件保存的入口列表接入同一模型

[`Include`](../sources/deepseek-harness/vendor/include/src/index.ts#L159)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是 Loader 使用者，也是新的 EntryTree。它本身作为 Loader 的一个 Entry 被导入和运行，随后读取自己的 YAML/JSON 文件，并把文件中的数组变成自己的 `root.data`。

它拥有自己的 Context、root 和 store，所以子 entry 的完整 id 会带上一层 `include:`。它也拥有自己的 `baseUrl`，因此相对模块路径会从包含该配置文件的目录解析，而不是从外层 Loader 的目录解析。

Group 与 Include 的区别可以直接记成：

- Group 是同一棵树里的有序子组，共享 store 和解析基准；
- Include 是挂在 carrier Entry 下的独立树，拥有新的 root、store、`baseUrl` 和持久化介质。

Include 的字段、文件同步和 patch 操作会等 Entry 与 Loader 的主流程建立后再完整说明，因为那时才能看清它为什么要产生一批 Entry update。

### 2.5 `Fiber` 与 `Realm`：运行实体和服务作用域

Loader 通过 `state`、`inertia`、`_config` 和 `ctx` 操作核心运行时的 Fiber，并借助 `entry` 将它关联到配置项。Entry 可以跨多次挂载继续存在，每个 Fiber 对应其中一次挂载。 [Cordis 核心运行时](modules/core/plugin-lifecycle.md#plugin-fiber-model)

[`Realm`](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L26)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是 Loader 为隔离作用域定义的值对象。它只持有一个 `store: Dict<symbol>`，把服务名映射到隔离 symbol；`suffix` 表示该作用域的稳定标识。[`LocalRealm`](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L49)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 以 `#entryId` 结尾，[`GlobalRealm`](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L60)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 以 `@label` 结尾。它不复制服务状态，只改变“同名服务解析到哪个实现”。

### 2.6 领域对象之间的关系

到这里，Loader 的统一语言已经可以连成一张有方向的图：

```text
EntryTree
├── root / store
│   ├── EntryGroup ──有序 EntryOptions[]──┐
│   └── store[id] → Entry                 │
│                      ├── options ───────┘
│                      ├── Context
│                      ├── moduleNamespace
│                      ├── Fiber
│                      ├── subgroup → 同一 EntryTree 的另一个 EntryGroup
│                      └── subtree  → 新的 EntryTree（例如 Include）
└── Realm / isolate 决定 Entry 看到哪些服务 symbol
```

这张图也说明了后续服务的职责边界：EntryTree 负责集合、定位、导入和等待；Entry 负责配置身份、Context 与 Fiber 的对应；Loader 把这些能力包装成 Context 服务，并补充事件和持久化协调。下面开始用操作案例说明 Loader 服务，而不是再列一张概述表。

<a id="loader-3"></a>
## 3. Loader 服务：创建、导入和等待

### 3.1 Loader 的字段和职责

[`Loader`](../sources/deepseek-harness/vendor/loader/src/index.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 继承 EntryTree，因此已经拥有 `ctx`、`root`、`store` 和 `write()`。它额外增加的字段决定了整个模块加载环境：

```ts
class Loader extends EntryTree {
  envData: { startTime: number }
  // 从 CORDIS_SHARED 进程数据读取；没有时用当前时间，供启动时间相关插件使用。

  name = 'loader'
  // 在 Context 上注册的服务名，也就是插件看到的 ctx.loader。

  internal?: ModuleLoader
  // 可选地取得 Node 内部 ESM loader；HMR、resolved import 和缓存检查依赖它。

  builtins: Dict<any>
  // cordis: 前缀插件表；例如 include、group 由上层注册在这里。

  config: { baseUrl?: string }
  // 树级解析基准；constructor 会把它写入 Loader Context 的 baseUrl。
}
```

`internal` 来自 [`ModuleLoader.fromInternal()`](../sources/deepseek-harness/vendor/loader/src/internal.ts#L131)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，允许 Loader 使用当前 Node 进程实际加载模块的缓存和 resolver；没有这项能力时，普通 `import()` 仍可工作，但依赖 `loadCache` 的 HMR 能力不可用。`builtins` 则把 `cordis:include`、`cordis:group` 这类协议名从普通包名空间里隔离出来。

作为服务，Loader 对外提供的操作可以按职责分成四组：

- 管理模型：`create`、`update`、`remove`、`resolve`、`resolveGroup`、`entries`；
- 加载模块：`import`、`unwrapExports`；
- 观察运行时：`locate`、`getTasks`、`await` 和 `loader` 服务的 availability check；
- 协调外部变化：监听 Cordis 的 `internal/config`、`internal/update`、`internal/plugin`，派发 Loader 自己的生命周期事件。

Loader 继承的 [`write()`](../sources/deepseek-harness/vendor/loader/src/index.ts#L171)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是 no-op，因为根 Loader 树只存在于内存。持久化由子类或 Loader 生态中的 Include 提供，这也是“基础装配服务”和“文件适配器服务”分开的原因。

### 3.2 案例：创建 `greeter` 后，数据发生了什么

假设树初始为空，调用者提交：

```ts
{
  id: 'greeter',
  name: './plugins/greeter.ts',
  config: { message: 'hello' }
}
```

创建过程首先经过 [`EntryTree.create()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L82)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。它解析目标组、把记录插入 `group.data`、请求持久化，再交给 [`EntryGroup.create()`](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L20)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。后者用 id 从 store 中取出现有 Entry 或新建一个，设置 `entry.parent`，再用 `update(create=true, force=true)` 把记录变成运行节点。

成功时，可以用下面的状态快照理解结果：

```text
root.data = [{ id: 'greeter', name: './plugins/greeter.ts', config: {...} }]
store.greeter = Entry {
  options: 上面的记录,
  ctx: 带 greeter entry 标记的 Context,
  moduleNamespace: greeter 模块的原始 namespace,
  fiber: ACTIVE 或 PENDING
}
```

如果模块无法导入，记录和 Entry 仍然保留，但 `fiber` 为空，错误写入日志。因此 `create()` 返回值主要表示“Entry 身份已建立”，不是“插件已经成功运行”。后续 `resolve()` 和 `await()` 分别回答“节点在哪里”和“当前工作是否做完”，而不是代替应用判断可用性。

### 3.3 模块导入和插件定义归一化

Entry 的 [`import()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L112)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 接收的是配置中的 specifier，并产生模块命名空间。它有三条分支：

1. `cordis:include` 这类 name 从 `builtins` 取插件对象；
2. 存在 Node internal loader 时，通过当前环境的模块加载器 import；
3. 否则相对 specifier 用当前树 `baseUrl` 转成 URL，裸 specifier 交给平台 `import()`。

同样写成 `./greeter.ts` 的两行配置，如果分别属于根 Include 和另一个目录的 Include，解析结果不同。这个差异不是 Entry 自己计算出来的，而是由 `parent.tree.baseUrl` 决定。

取得 namespace 后，Loader 用 [`unwrapExports()`](../sources/deepseek-harness/vendor/loader/src/index.ts#L201)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 得到真正传给 Cordis Registry 的插件定义。这个操作的案例是：

```ts
// 这是普通命名空间插件：name、inject、Config 与 apply 都是同级导出。
const namespace = {
  name: 'greeter',
  inject: ['logger'],
  apply(ctx) { /* ... */ }
}

unwrapExports(namespace) // 没有 default，因此保留整个 namespace
```

如果同一模块还提供 `default`，unwrap 会优先选择一个 default 值。于是 default 可能是裸 `apply` 函数，而命名空间上的 `inject`、`Config` 不会跟随函数一起保留。项目已有 [这个事故的复盘](../sources/deepseek-harness/docs/postmortem/0001-acp-default-export-drops-inject.zh.md#L39)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。对插件作者而言，这是 Loader 使用契约的一部分，不是 Loader 内部细节。

### 3.4 案例：一次 `await()` 为什么不代表整棵树成功

Loader 将 Entry/Fiber 的进行中工作汇总为任务集合。[`getTasks()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L36)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 遍历当前树及嵌套子树，为每个 Entry 取 `_initTask` 或 `fiber.inertia`；[`await()`](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 反复获取任务快照，直到没有任务。

假设树中有三个 Entry：

```text
greeter  → import 完成，Fiber ACTIVE
shell    → 缺少 shell provider，Fiber PENDING
missing  → import 抛错，Entry 无 Fiber
```

当所有导入和卸载 promise 归零后，`await()` 返回。它不会因为 `missing` 失败而 reject，也不会把 `shell` 的 PENDING 当成“还没结束”，因为 PENDING 本身是一个稳定的等待状态。Entry 初始化结束时还会重新通知 Cordis 服务依赖；依赖方随后调用 [`Service.check()`](../sources/deepseek-harness/vendor/loader/src/index.ts#L175)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->判断 Loader 是否可用。若消费者声明了 `loader: { await: true }`，它只在任务为空后解除等待。

DSH 在 Loader settle 后调用 [启动审计](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1153)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，检查根 Include 或 required entry 是否 inactive。这层审计不属于 Loader，因为“可选插件 PENDING”可能完全合法，而“产品 required entry 失败”必须由 DSH 的启动策略解释。

<a id="loader-4"></a>
## 4. 更新操作：普通变化与 volatile 变化

前三节建立了记录、Entry、树和 Loader 服务。现在可以讨论一个已有 Entry 收到新记录时，为什么不能简单地说“重启插件”：同一条 update API 实际包含三条不同路径，分别影响身份、Context 和 Fiber。

### 4.1 普通变化：保留 Entry，更新或替换运行关系

[`Entry.update()`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L118)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 首先合并新 options，并把 `id`、`name`、`config` 按稳定顺序排列。随后根据当前状态分流：

- entry 自己或祖先 disabled：停止当前 Fiber，但保留记录；
- 当前没有活动 Fiber：重新 import 并挂载；
- options 有变化：发出 [`loader/partial-dispose`](../sources/deepseek-harness/vendor/loader/src/index.ts#L28)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，通过 [`loader/patch-context`](../sources/deepseek-harness/vendor/loader/src/index.ts#L41)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 刷新 Entry Context；若变化涉及 `config` 或 group carrier，再调用 [`Fiber.update()`](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L736)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->；
- 直接 update 且没有变化：不启动无意义的生命周期。

`loader/partial-dispose` 是 Entry 的领域事件，表示“这次运行关系即将改变”，不等同于删除。[`EntryGroup.remove()`](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L37)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 才会先停止 Fiber、从组与 store 移除 Entry，并派发 inactive 的同类通知。这个区别让隔离插件可以在 Fiber 被替换前释放旧服务映射，同时保留 Entry 身份供下一次重载。

### 4.2 volatile-only：保留 Fiber，提交配置引用

有些配置只用于运行时策略或展示，不需要重建插件对象图。Loader 对这类更新提供了快路径。只有当以下条件同时成立时才进入：

```ts
const volatileOnly =
  changes.length === 1
  && changes[0] === 'config'
  && fiber.state === FiberState.ACTIVE
  && Object.getPrototypeOf(entry.ctx) === entry.parent.ctx
  && equalExceptVolatile(oldConfig, newConfig, fiber.runtime?.Config)
```

这段条件摘自 [Entry.update() 的判断](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L143)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 后做了语义重排。它表达四件事：只有配置变、Fiber 已稳定、Entry Context 没有被重新 patch，且原始配置除 volatile 字段外的普通值相等。

接下来 [`_commitVolatile()`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L164)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 仍会执行配置 hook 和 schema 校验。成功时，它把新值写入正在运行的 volatile reference，并只向该 Fiber 派发 [`loader/volatile-update`](../sources/deepseek-harness/vendor/loader/src/index.ts#L34)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。一个数据案例是：

```text
旧运行状态: fiber.config.title.get() === 'hello', fixed === 'a'
提交新配置: { title: 'world', fixed: 'a' }
结果: fiber 不变，title reference 仍指向同一对象，.get() 变为 world，
      插件收到 loader/volatile-update([['title']])
```

如果 `fixed` 同时从 `a` 变成 `b`，普通有效值发生变化，Loader 放弃快路径并执行普通重挂载。若新 candidate 校验失败，日志记录错误，旧 reference 保持原值，但原始 `_config` 保留新内容，下一次激活仍会尝试。

这个设计解决了“频繁编辑配置不应造成插件服务上下文抖动”的问题，代价是 Loader 必须理解 schema 中的 volatile 元数据。[`equalExceptVolatile()`](../sources/deepseek-harness/vendor/loader/src/config/diff.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 只按固定对象路径识别 volatile，不执行 expression 或 validator；父表达式、未知字段、递归 schema 和非 Schemastery schema 都退回保守比较。`URL`、`Date` 等有值相等语义的类型可以避免误重启，但用户自定义 transform 每次生成新实例时仍可能触发普通重载。

### 4.3 原始配置、有效配置和树载体

Entry.options 保存原始配置，`fiber._config` 也保留原始输入；只有在 Fiber 的依赖和 Context 就绪后，Cordis 才通过 [`resolveConfig`](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L50)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和插件 schema 生成有效配置。这使 provider 替换后能用同一份原始表达式重新求值。

树载体是例外。Group 和 Include 的 `config` 包含子 Entry 记录，子行自己的 `!!js` 表达式不能在父 Context 提前求值。因此 Loader 对 [`EntryGroup` 标记](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 保持字面配置。这个例外不是语法特判，而是“父 Entry 持有子树记录，子 Entry 拥有自己的 Context”这一领域关系的直接结果。

<a id="loader-5"></a>
## 5. Include：文件如何成为一棵 EntryTree

### 5.1 Include 的文件、数据和写回状态

[`Include`](../sources/deepseek-harness/vendor/include/src/index.ts#L159)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是一个带文件持久化的 EntryTree。除了继承的 `ctx`、root、store，它保存：

```ts
class Include extends EntryTree {
  config: Include.Config
  // path、initial、patches、enableLogs。

  filename: string
  // 由 config.path 相对于父树 baseUrl 解析出的本地文件。

  type?: string
  // MIME 类型；当前支持 YAML 和 JSON，未知扩展名会在构造时失败。

  readonly: boolean
  // 文件是否允许写回。

  content?: string
  // 最近一次成功读取的文件文本，用于判断文件是否真的变化。

  data?: EntryOptions[]
  // 最近一次成功解析的顶层记录数组，也是 patch 的原始输入。

  writeTask?: NodeJS.Timeout
  pendingWrite?: EntryOptions[]
  writeQueue: Promise<void>
  // 合并短时间内的写请求，并串行执行实际写文件。
}
```

Include 通过 [`static inject = ['loader']`](../sources/deepseek-harness/vendor/include/src/index.ts#L160)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 声明它依赖已安装的 Loader；通过 [`EntryGroup.key` 标记](../sources/deepseek-harness/vendor/include/src/index.ts#L167)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 把自己声明成树载体，防止 Loader 在父节点提前插值子行配置。

`filename` 决定解析基准，所以构造 Include 后，树 Context 的 `baseUrl` 会切到配置文件所在目录。`content` 和 `data` 只在完整读取与校验成功后一起更新；这让失败的编辑中间态不会覆盖上一次好数据。`writeTask`、`pendingWrite`、`writeQueue` 三个字段共同实现：同一进程内合并写、按顺序原子替换，但不承诺与外部编辑器共享锁。

### 5.2 案例：文件、patch 和最终记录

假设 `cordis.yml` 包含：

```yaml
- id: greeter
  name: ./greeter.ts
  config: { message: hello }
- id: shell
  name: ./shell.ts
```

Include 的 `config.patches` 可以是：

```yaml
- id: greeter
  config: { message: patched }
- insert:
    - id: logger
      name: ./logger.ts
```

[`applyEntryPatches()`](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 先克隆原始数组，再按 id 建立索引；它不修改 `data`。第一个 patch 把 greeter 的整份 `config` 替换为 `{ message: patched }`，不是深合并；第二个 patch 在根组追加 logger。后续 patch 还能看到本次列表前面刚插入的 id。

最终交给 Include 的 [`root.update()`](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L48)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 的记录顺序是 `[greeter(patched), shell, logger]`。组更新再按 id 对旧、新记录做差，产生一组创建、更新和删除；树的 `await()` 负责等这些子 Entry 收敛。

### 5.3 读取、热刷新、写回和删除

Include 的首次启动在 [`Service.init`](../sources/deepseek-harness/vendor/include/src/index.ts#L245)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 中完成。它先 [`read()`](../sources/deepseek-harness/vendor/include/src/index.ts#L213)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->：文件不存在时，有 `initial` 就写出再读取，没有就报错；文件存在但不是顶层数组时直接失败。读取成功后，它把自己的 root 更新为“文件内容 + patches”的结果。

运行中的 [`refresh()`](../sources/deepseek-harness/vendor/include/src/index.ts#L279)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 遵循不同策略：解析失败只记录 warning，继续保留上一次可用的 `data` 和树。原因是首次启动如果配置错误，应快速阻止一个不完整应用；运行中的热刷新面对的是可能正在保存文件的编辑器，不能把短暂语法错误直接升级为进程级失败。

程序侧修改会沿相反方向传播。Entry 的保存监听会更新父树的记录，随后调用树的 [`write()`](../sources/deepseek-harness/vendor/include/src/index.ts#L337)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。Include 先发出 [`loader/config-update`](../sources/deepseek-harness/vendor/loader/src/index.ts#L26)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，再把 root data 排入写队列；实际写入采用临时文件加 rename，并在 `EACCES`、`EBUSY`、`EPERM` 等竞争错误上重试。[`stop()`](../sources/deepseek-harness/vendor/include/src/index.ts#L265)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 先 flush 未完成写入，再停止子 Entry 并再次 flush，避免 Include 先消失而最后一批配置没有落盘。

因此，Include 不是“加载完文件就结束”的启动器。它是一个持续存在的持久化适配器：文件与 root data 互相投影，树变化可以写回，文件变化也可以重新生成树。

<a id="loader-6"></a>
## 6. 隔离：Entry 还决定服务视图

EntryOptions 中的 `isolate` 和 `intercept` 说明，Entry 不只选择插件代码，也选择插件看到的服务世界。[`loader/patch-context`](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L96)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是这个关系的实现入口。

考虑两个 provider：`shell@team-a` 和 `shell@team-b`。某个 Entry 配置：

```yaml
isolate:
  shell: team-a
```

它的 Context 中 `shell` 会解析到 `team-a` 对应的 symbol；另一个使用 `team-a` 的 Entry 共享同一实现，而使用 `team-b` 的子树看到另一个实现。`Realm` 存储的是 symbol，不是服务状态副本，所以隔离改变的是解析目标，不会自动复制 provider 内部的业务对象。

当配置从 `team-a` 改为 `team-b` 时，context patch 按固定顺序完成四件事：

1. 生成新的 isolate map；
2. 比较旧、新服务 symbol，记录哪些实现需要转移；
3. 替换 Entry Context 的 isolate/intercept 原型；
4. 继续执行 Loader 的普通 context patch，再转移现有实现并通知受影响的 Fiber。

顺序很重要。若先更新 Fiber 再建立新服务视图，插件会以旧 symbol 重新计算依赖；若实现尚未转移就通知消费者，消费者可能看见一个已删除的旧服务。`loader/patch-context` 因此不仅是一个回调点，而是隔离状态与 Fiber 生命周期之间的同步边界。

<a id="loader-7"></a>
## 7. 在主模型建立后才出现的困难路径

到这里，Entry、EntryTree、Include、Loader 与 Fiber 的关系已经足以解释正常启动和更新。下面四个困难路径都来自同一模型在异步边界上的不完全性，而不是孤立函数中的偶发现象。

### 7.1 导入失败留下一个没有 Fiber 的 Entry

[`Entry._init()`](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L223)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 在 import 失败时记录 error 并返回，不会让 `create()` 抛出一个统一的“插件未运行”错误。Entry 仍保留在 store 中，后续可以重新 import 或由配置更新触发修复。这个选择把“记录存在”和“执行成功”分开，也把应用级失败判定交给调用者。DSH 的 [`inactiveEntries()`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1042)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和启动审计就是这层补足。

### 7.2 `await()` 等待当前快照，而不是提交整次事务

`getTasks()` 只枚举更新后仍在 store 和嵌套 subtree 中的 Entry；`await()` 只等待这些 Entry 当前可见的 `_initTask` 或 `fiber.inertia`。若一个 Fiber 因缺少服务而停在 PENDING，它可能没有 inertia；若 remove 已经删除 store 项但旧 Fiber 仍在异步 dispose，下一次任务快照也看不到它。

DSH 重组合 profile 时先保存 [旧 Fiber 快照](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L344)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，再等待旧 Fiber 与当前 Loader 两部分任务。这个补救不是因为 Loader 的 await 写错了，而是因为 Loader 的领域模型明确只拥有“当前树”，被删除的历史运行实例属于调用者正在执行的更新事务。

### 7.3 配置快路径不是代码热替换

[`loader/volatile-update`](../sources/deepseek-harness/vendor/loader/src/index.ts#L34)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 只提交配置值，不重新 import 模块。DSH HMR 处理的是另一条变化轴：它遍历 Loader Entry，重新 [`loader.import()`](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L661)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 插件代码，替换 Fiber，并通过 [`moduleNamespace` 回写](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L201)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 维持后续模块识别。

因此，同样是“热更新”，配置变化可以保留插件对象图，代码变化必须替换运行实例；两条路径不能共用“apply 是否执行”的简单判断。

### 7.4 运行中配置坏掉时保留上一棵好树

Include 的初始失败和刷新失败被有意区分。初始文件不存在且没有 initial、文件不是数组、扩展名不支持，都会阻止服务完成启动；运行中的 refresh 遇到暂时无法解析的文本则记录 warning 并保留上一份 `data`。这使编辑器保存过程中的空文件或半写文件不会立刻卸载整个应用树。

这个边界也说明 Loader 的可靠性是分阶段的：启动阶段允许 loud failure，运行阶段优先保持工作集；是否把某次热更新失败视为整体不可用，应由上层应用策略决定。

<a id="loader-8"></a>
## 8. 收束：两张账本和四条设计承诺

Loader 的最终模型可以压缩成两张相互投影的账本：

```text
持久配置账本                              活运行时账本
─────────────────                         ─────────────────
EntryGroup.data: EntryOptions[]   ──对账──→ Entry.options
       │                                      │
       ├── 顺序 / patches / 文件回写           ├── Context
       │                                      ├── moduleNamespace
       │                                      └── Fiber
       │                                             │
       └── Include 持久化适配器                  effects / isolate / intercept
```

两本账本之间的关系可以再用一张小表总结；前面的逐项定义才是完整解释，这张表只用于回看：

| 问题 | 持久配置账本 | 活运行时账本 |
|---|---|---|
| 身份 | `EntryOptions.id` 与组顺序 | `Entry`，必要时还有当前 Fiber |
| 内容 | 原始 `config`、patches、文件文本 | 有效配置、module namespace、Context 视图 |
| 生命周期 | 创建、移动、disable、删除 | import、pending/active/failed、reload、dispose |
| 谁负责 | EntryTree / EntryGroup / Include | Entry / Loader / Cordis Registry / Fiber |

四条设计承诺贯穿全文：

1. **身份与执行分离。** Entry id 让配置行跨更新保持可追踪，Fiber 负责一次实际装配；普通更新替换 Fiber，不要求替换 Entry。
2. **记录与解析分离。** options 保留原始配置，只有依赖和 Context 就绪后才解析 `!!js`、应用 schema 和生成有效值。
3. **树与作用域分离。** EntryTree 管集合、定位和持久化，EntryGroup 管顺序，Context 的 isolate/intercept 才决定服务解析。
4. **装配与成功判定分离。** Loader 提供 create、update、remove、await 和事件；应用必须把 import 失败、PENDING、required entry 等状态解释成自己的启动策略。

回到最初的问题：配置驱动应用需要的不是“一个会 import 文件的函数”，而是持久记录和运行实例之间可持续维护的对应关系。Loader 的核心价值，就是在每次创建、更新、删除和等待时保持这条对应关系可解释，并把无法由 Loader 单方面决定的失败交给上层应用。

## 9. 验证范围与源码入口

本次分析对固定 revision 的 Loader、Include、Cordis core、DSH app-boot 和 HMR 源码进行了交叉核对；`loader-volatile-update.spec.ts` 与 `loader-config-diff.spec.ts` 提供了 volatile 更新和 schema 比较的回归证据。固定源码副本没有安装依赖，因此本次没有运行 Vitest 或构建流程；测试文件中的行为是本报告的证据来源，不是已执行的测试结果。

- Loader 服务、模块导入与事件：[index.ts](../sources/deepseek-harness/vendor/loader/src/index.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- Entry 字段、生命周期与 volatile 更新：[entry.ts](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- EntryTree、EntryGroup 与等待：[tree.ts](../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L7)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- Include 文件适配器与 patch：[include/index.ts](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- 隔离 Realm 与 Context patch：[isolate.ts](../sources/deepseek-harness/vendor/loader/src/config/isolate.ts#L26)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- DSH 根 Include 与启动审计：[app-boot/index.ts](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L743)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- DSH HMR 的代码替换：[hmr/index.ts](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L580)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
