# Cordis 插件如何随依赖激活、重载和撤销

研究对象是 DeepSeek Harness `dsh-v0.2.1-rc.3`（`1f81c047fc48fa190a683e469daa699857e9afe8`）内的 `@deepseek-ai/cordis`。源码是 TypeScript，包以 ESM 发布。下文中的类型声明用于说明编译期约束，运行时行为以同一版本的 TypeScript 实现所执行的 JavaScript 语义为准。[包入口](../../../sources/deepseek-harness/vendor/cordis/package.json#L2)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [核心导出](../../../sources/deepseek-harness/vendor/cordis/src/index.ts#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

范围和关联研究见 [Cordis 报告索引](../../overview.md)。第 3 节可以直接用于追踪一次挂载，第 4 至 7 节沿这次操作展开实现和失败路径。

## 1. 提供者何时可用，消费者何时可以执行

应用会挂载一个服务提供者和若干消费者。提供者可能还在初始化，也可能在运行过程中被撤销或更换。消费者需要在服务就绪后才安装自己的行为，在服务失效时收回监听器、子插件和外部资源，并能在依赖恢复时重新执行。同一个服务名还可以在不同作用域内选中不同的提供者。

从核心实现可以还原出三个约束。挂载需要在依赖暂缺时保留实例的身份。判断依赖变化需要知道当前实现由谁提供。资源需要归到能决定其何时结束的插件，包括经由别的插件所提供的服务方法登记的资源。[挂载入口](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [依赖检查与状态转换](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L597)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [服务调用时绑定上下文](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

<a id="plugin-fiber-model"></a>

## 2. 插件定义、挂载实例与作用域

### 2.1 插件定义共享 Runtime，每次挂载各有一个 Fiber

`Plugin` 是调用者交给注册表的定义。它可以是函数、构造器或带 `apply` 的对象，分别以函数自身、构造器自身和 `apply` 函数作为 callback。callback 的对象身份决定注册表中的 `Plugin.Runtime`，重复传入同一个 callback 会复用记录。`name` 和可选的配置 schema `Config` 来自创建记录时的定义，`fibers` 随单次挂载与移除增减，最后一个成员离开时记录移除。每次挂载各自读取定义中的 `inject`。`provide` 和 `intercept` 也是定义可携带的元数据，发布服务和消费拦截配置各自还有相应的运行时操作。[Plugin、Base 与 Runtime](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L91)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [按 callback 查找或创建记录](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [移除成员](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L265)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [服务发布](../../../sources/deepseek-harness/vendor/cordis/src/service.ts#L42)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

以下为 `Plugin.Runtime` 的缩减声明。

```ts
interface Runtime {
  callback: globalThis.Function  // 单个应用内的注册表键
  name?: string                   // 创建记录时取自定义，供诊断使用
  Config?: StandardSchemaV1       // 该 callback 下各次挂载共用的校验器
  fibers: DisposableList<Fiber>   // 含尚待依赖的挂载
}
```

`Fiber` 是一次挂载。应用内的序号 `uid` 从注册表分配，重载沿用这次挂载，最终销毁时置为 `null`。`parent` 是发起挂载的 Context，父 Fiber 持有撤销这次挂载的 effect。`ctx` 是此次挂载产生的 Context。根 Fiber 是启动时创建的特例，`uid` 为 `0`，`runtime` 为 `null`，初始即处于 `ACTIVE`。[Fiber 字段与构造参数](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [子 Fiber 初始化](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L234)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [根 Fiber 初始化](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L320)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [注册表计数器](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L195)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Context](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

下面用 TypeScript 的缩减声明展示 Fiber 的状态。`_store` 随依赖检查更新，`store` 在一次执行开始时由它浅拷贝，并接收本 Fiber 发布的服务。后者沿当前执行保留到清理结束。`_config` 保存挂载或更新传入的原始值，`config` 保存解析后的值。`state` 描述外部可见的生命周期，`inertia` 引用当前 load 或 unload 的 Promise，`_disposables` 持有待撤销的工作。[Fiber 声明](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [依赖快照](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L597)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [执行期 store](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L646)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [写入本 Fiber 的服务](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L277)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
class Fiber {
  uid: number | null
  readonly ctx: Context
  parent: Context
  runtime: Plugin.Runtime | null
  inject: Dict<any>                       // 键是必需服务名，值携带可选的 intercept
  _config: any
  config: any
  state = FiberState.PENDING
  inertia: Promise<void> | undefined
  private _store: Dict<Impl>               // 下一轮执行可用的实现
  store: Dict<Impl> | undefined           // 本轮可供属性读取的实现
  readonly _disposables: DisposableList<Disposable>
  readonly dispose: () => Promise<void>
  // 省略其他字段与方法。
}
```

### 2.2 Context 派生服务视图，Fiber 持有资源

`Context` 是插件进行能力查询和资源登记的入口。`new Context()` 建立根代理、根 Fiber 和共用的注册表、反射、事件与日志服务。`extend(meta)` 通过原型链派生对象，将 `meta` 的属性描述符定义到新对象上。单独派生 Context 会继承 Fiber，挂载插件才会为派生 Context 绑定新的 Fiber。同一棵应用树中的两个派生 Context 因此可以共享资源归属，同时按不同作用域解析某个服务。[Context 开放接口](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L16)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [根对象](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L71)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [派生操作](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L99)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [挂载时绑定 Fiber](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L234)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
interface Context {
  root: this
  baseUrl?: string                 // 可由外部运行时设置，根初始化为 undefined
  fiber: Fiber                      // 派生时继承，挂载时绑定新实例
  [symbols.isolate]: Dict<symbol>  // 服务名对应的作用域标签
  [symbols.intercept]: Dict        // 按服务名附加的配置
  // 省略根服务与其转发方法。
}
```

服务的**隔离标签**是 Context 内按服务名索引的 symbol，也是根实现池的查找键。首次发布会为该名字补上默认标签。`ctx.isolate(name)` 派生视图并为该名字写入新 symbol。对同一服务名传入同一个显式 symbol 可以共享这一作用域。`ctx.intercept(name, config)` 也派生视图，写入的是服务配置，它与标签各自沿原型继承。以对象形式给出 `inject` 时，非空值还会在新 Fiber 的 Context 上形成一层 intercept。例如 `{ journal: null }` 只要求依赖可用，`{ journal: { prefix: 'audit' } }` 同时携带配置。配置的解释权在服务侧。[isolate 与 intercept](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L109)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [默认标签](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L286)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Inject.resolve](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L63)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [挂载时派生拦截配置](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L238)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [服务合并 intercept](../../../sources/deepseek-harness/vendor/cordis/src/service.ts#L86)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 2.3 服务名通过 Impl 指向拥有它的 Fiber

`ReflectService` 在应用根维护 `props` 和 `store`。`props` 以名字区分服务名称和计算属性，`store` 以隔离标签保存 `Impl`。`Impl` 的身份来自一次 `provide()` 登记，保存提供者 `fiber`、当前 `value` 和可选 `check`。提供者可以替换 `value`。`check` 由依赖检查读取，返回假值或抛错都会让该次检查视依赖为缺失，抛错时记录日志。撤销登记会从实现池移除该记录，服务名的属性声明没有随之删除。[Property 与 Impl](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L93)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [根服务存储](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L208)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [发布、写入与撤销](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L254)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [可用性检查](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L597)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
interface Impl {
  name: string
  fiber: Fiber          // 注册和撤销均归该 Fiber
  value?: any           // 默认 undefined，可由提供者改写
  check?: () => boolean // 可省略，由依赖者检查时调用
}
```

发布普通对象可以直接使用 `ctx.provide(name, value)`。`Service` 基类用构造时的 `ctx` 登记实例，保存 `name` 并写入 `Tracker`，使框架能给方法绑定调用上下文。类可以实现 `[Service.check]` 参与依赖检查，也可以实现 `[Service.init]`，由 Fiber 在构造后运行初始化。`Service<T>` 的 `declare [symbols.config]: T` 给 `InjectKey` 等类型提供 intercept 配置的约束。运行时通过显式调用 `Service.resolveConfig` 对应的 symbol 方法合并配置，优先级依次是 `base`、祖先至当前的 intercept、`head`。服务可提供 `Config.merge`，否则执行浅合并。[provide](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L277)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Service 协议与构造](../../../sources/deepseek-harness/vendor/cordis/src/service.ts#L11)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Tracker](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L42)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [类插件初始化](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L247)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [InjectKey](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L21)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [配置合并](../../../sources/deepseek-harness/vendor/cordis/src/service.ts#L86)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 2.4 Effect 和监听器记录各自归谁

`Effect` 在这里指产生清理动作的执行结果，也用于指由 `ctx.effect(setup, label?)` 管理的一次登记。Fiber 以包装函数的身份持有这次登记，包装函数同时是调用者得到的 disposer。`Disposable` 是每项资源的撤销函数。一次 setup 可以交回单个 disposer、其 Promise，或逐项产生 disposer 的同步或异步可迭代对象。`EffectMeta` 记录诊断标签和被收进该 effect 的子项，标签默认是 `anonymous`，可经 `fiber.getEffects()` 查看。[Effect、Disposable 与 EffectMeta](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L64)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [effect 登记](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L418)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [getEffects](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L568)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
type Disposable<T = any> = () => T
type Effect<T = any> =
  | Disposable<T>
  | Iterable<Disposable<T>, void, void>
  | Promise<Disposable<T>>
  | AsyncIterable<Disposable<T>, void, void>

interface EffectMeta {
  label: string
  children: EffectMeta[]
}
```

应用的 `EventsService` 按事件名维护常规监听器。每次注册产生一条 `Hook`，`ctx` 是注册位置，`callback` 是用该 Context 包装后的监听函数。同一个原始函数注册两次会产生两条记录。`prepend` 决定前插或后插，`global` 决定是否跳过派发时的上下文过滤，两项默认均未开启。常规记录由注册 Fiber 的 effect 移除。[EventOptions 与 Hook](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L111)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [EventsService](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L131)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [常规注册与撤销](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L254)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [包装回调](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L288)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
interface Hook extends EventOptions {
  ctx: Context
  callback: (...args: any[]) => any
  // EventOptions 提供可选的 prepend 和 global。
}
```

## 3. 一次挂载如何经过等待、使用与恢复

### 3.1 调用者能观察到的返回值和状态

`ctx.plugin(plugin, config?)` 接收定义和原始配置，返回可以同步访问 `ctx`、`state` 等属性的挂载句柄。`await mount` 返回真正的 Fiber，等待当前已经开始的转换，并抛出记录的启动错误。缺少依赖且没有在途工作时，它可以立即返回 `PENDING`。`ctx.inject(deps, apply)` 把同样的挂载协议用于依赖回调，父级卸载也会撤销它。无效的插件形状会在挂载调用中同步报错，配置校验与插件体的错误则发生在启动的转换中。[公开签名与配置类型推断](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L148)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [inject 与 plugin 实现](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L300)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [启动错误](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L646)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [等待当前转换](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L704)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

`FiberState` 的稳定状态有 `PENDING`（仍挂载，等待依赖）、`ACTIVE`（本轮启动完成）、`FAILED`（本轮启动失败，清理后记录错误）和 `DISPOSED`（挂载已永久移除）。`LOADING` 与 `UNLOADING` 是执行转换的状态。`await fiber.dispose()` 用于等待非根 Fiber 及其所持有的资源清理，`await fiber.restart()` 用于清理后以当前配置和依赖快照尝试重新启动。调整配置的 `fiber.update(config, noSave?)` 返回 `void`，普通路径可随后调用 `fiber.await()` 等待已经启动的重载。[FiberState](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L147)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [dispose](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L265)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [稳定状态](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L574)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [await、restart 与 update](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L698)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

需要持续依赖一项服务时，消费者在 `inject` 中声明服务名，再通过 `ctx.<name>` 使用它。临时探测用 `ctx.get(name)`，它按当前作用域查询，默认只接受 `ACTIVE` 提供者，查不到返回 `undefined`。这次查询不会添加依赖，也不会管理调用者之后持有的旧引用。提供者可以用 `ctx.set(name, value)` 更换现有记录的值，依赖者仍沿用该次挂载。用 `ctx.on()` 注册监听器或用 `ctx.effect()` 包住自建资源，可以把撤销动作交给当前 Fiber。[Context 服务操作](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L9)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [get 与 set](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L233)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [监听注册](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L89)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [effect 入口](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L402)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 3.2 先挂载消费者，再换掉底层服务

下面是按公开接口构造的 TypeScript 案例。`Journal` 是普通对象服务，`Reporter` 依赖它，消费者依赖 `Reporter`。声明合并只让 TypeScript 认识服务属性和事件的参数类型。实际的服务登记发生在 `provide()` 和 `super()` 中，实际的启动条件来自 `inject`。[可扩充的 Context 接口](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L9)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [可扩充的 Events 接口](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L329)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Service 构造函数](../../../sources/deepseek-harness/vendor/cordis/src/service.ts#L42)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
import { Context, FiberState, Service } from '@deepseek-ai/cordis'

interface Journal {
  append(message: string): void
}

declare module '@deepseek-ai/cordis' {
  interface Context {
    journal: Journal
    reporter: Reporter
  }
  interface Events {
    'report/message'(message: string): void
  }
}

class Reporter extends Service {
  static inject = ['journal']

  constructor(ctx: Context) {
    super(ctx, 'reporter')
  }

  attach() {
    this.ctx.journal.append('attach')
    this.ctx.on('report/message', message => this.ctx.journal.append(message))
  }
}

const root = new Context()
const received: string[] = []
const consumer = await root.plugin({
  inject: ['reporter'],
  apply(ctx) {
    ctx.reporter.attach()
  },
})
const reporter = await root.plugin(Reporter)
console.assert(consumer.state === FiberState.PENDING)
console.assert(reporter.state === FiberState.PENDING)

function mountJournal(prefix: string) {
  return root.plugin({
    apply(ctx) {
      ctx.provide('journal', {
        append: (message: string) => { received.push(prefix + message) },
      })
    },
  })
}

const first = await mountJournal('A:')
await reporter.await()
await consumer.await()
root.emit('report/message', 'one')

await first.dispose()
root.emit('report/message', 'absent')

const second = await mountJournal('B:')
await reporter.await()
await consumer.await()
root.emit('report/message', 'two')
console.log(received) // ['A:attach', 'A:one', 'B:attach', 'B:two']

await consumer.dispose()
await reporter.dispose()
await second.dispose()
```

第一次 `await root.plugin(...)` 完成时，消费者有 Fiber，监听器还未登记。`journal` 的提供者进入 `ACTIVE` 后，`Reporter` 启动并发布 `reporter`，消费者随后运行 `attach()`。这次调用通过 `Reporter` 的依赖取得 `journal`，监听器的撤销责任则属于消费者。`first.dispose()` 驱动两层依赖者卸载，`absent` 派发时已没有该监听器。第二个 Journal 挂载后，两个原有依赖者的 Fiber 重新执行，`Reporter` 实例和监听器重新创建。两个显式的 `await()` 将输出观察点放在两层依赖各自的转换结束之后。[跨 ACTIVE 状态通知](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L581)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [撤销与等待依赖者](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L297)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [绑定提供者与调用者](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [监听器的 effect](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L254)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

<a id="mount-and-activation"></a>

## 4. `ctx.plugin()` 如何把依赖变化变成执行轮次

### 4.1 先让父级拥有子 Fiber，再发布挂载

`ctx.plugin()` 由反射层的 `mixin()` 转发给 `RegistryService.plugin()`。注册表验证入口与父 Fiber，解析 callback，创建或复用 Runtime，把 `inject` 归一成服务名至配置的映射，然后创建新 Fiber。注册表可以通过 `get()` 查询某个定义的 Runtime，通过 `values()` 检查该应用的挂载。`registry.delete(plugin)` 移除整个 callback 的记录并发起各 Fiber 的销毁，返回记录本身。需要等待单次挂载清理时使用该 Fiber 的 `dispose()`。[核心方法转发](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L213)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [mixin 绑定当前 Context](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L364)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [查找、删除与迭代](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L216)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [注册入口](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

返回类型 `Fiber & PromiseLike<Fiber>` 允许 TypeScript 在同一个值上接受两类操作。JavaScript 实现以真实 Fiber 为原型创建包装对象，把 `then` 接到真实实例的 `await()`。包装对象与实例有不同的对象身份，`mount.ctx.fiber` 可同步取得实例。[公开签名](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L185)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [thenable 包装](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L330)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

以下按构造器实际顺序缩减。`internal/plugin` 是挂载或销毁通知。挂载通知中的观察者可以看到 `PENDING`，也可以在初次依赖检查前补写 `inject`。父 Fiber 此时已经持有撤销函数，因而观察者在通知中销毁父级或子级时，清理仍有入口。[登记、通知与检查的顺序](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L265)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [事件声明](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L329)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
this.dispose = parent.fiber.effect(() => {
  const remove = runtime.fibers.push(this)
  return async () => {
    this.uid = null
    // 省略销毁通知和从 Runtime 移除本成员的代码。
    this._setEpoch(INACTIVE)
    // 省略 PENDING 清理和等待转换完成的代码。
  }
}, 'ctx.plugin()')

try {
  this.context.emit('internal/plugin', this)
} catch (error) {
  // 同步发布失败时，通过已经登记的撤销入口发起回滚。
  void Promise.resolve(this.dispose()).catch(reason => this.ctx.logger.error(reason))
  throw error
}

if (this.uid !== null && parent.fiber.state !== FiberState.UNLOADING) {
  for (const name of Object.keys(this.inject)) {
    this._checkImpl(name)
  }
  this._refresh()
}
```

### 4.2 服务状态改变后重算依赖，并等待当前转换落定

`ctx.provide()` 在根实现池与提供者自己的 `store` 写入同一条 `Impl`。当提供者已经是 `ACTIVE`，登记会立即调用 `ctx.reflect.notify()`。在启动过程中登记的实现则由 Fiber 跨入 `ACTIVE` 时通知，普通消费者默认只接受已经处于该状态的提供者。退出 `ACTIVE` 也触发通知。`notify(names, filter?)` 扫描注册表中声明相应注入的 Fiber，默认只检查与通知位置标签相同的消费者。它按名字调用 `_checkImpl()`，然后调用 `_refresh()`，返回本次刷新过的 Fiber。[发布与通知](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L277)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [状态变化时通知](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L581)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [按 ACTIVE 和 check 筛选实现](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L597)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

**epoch** 是 Fiber 内部保存的字符串目标，由 `_refresh()` 从 `_store` 得出。以案例中的 `Reporter` 为例，假设当前 Journal 提供者的 `uid` 是 `3`，目标就是 `':3'`。更换成 `uid` 为 `4` 的提供者后变为 `':4'`。多项注入按键的遍历顺序拼接，任一缺失则得到 `INACTIVE`，零项依赖对应空串。这个字符串让 `_setEpoch()` 判断一轮已经运行的装配是否需要清理。`ctx.set()` 只改同一条 `Impl.value`，依赖者下次读取可看到新值。提供者标识不随之变化，也没有自动通知。`Service.check` 同样在依赖检查发生时才求值，谓词所读取的状态变更本身不会触发检查。[INACTIVE](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L176)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [依赖与 epoch](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L597)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [修改服务值](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L254)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

以下缩减代码保留了转换的入口条件。转换期间如果目标变化，赋值会先记录新目标，再让在途任务继续结算。[转换入口](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L625)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [加载与卸载结算](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L646)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
private _setEpoch(epoch: string) {
  const oldEpoch = this._runner.epoch
  if (epoch === oldEpoch) return
  this._runner.epoch = epoch
  if (this.inertia) return

  this._updateState(() => {
    if (epoch !== INACTIVE && oldEpoch === INACTIVE) {
      this.inertia = this._reload()
      return FiberState.LOADING
    }
    this.inertia = this._unload()
    return FiberState.UNLOADING
  })
}
```

`_reload()` 先建立本轮的 `store`，然后让出一个微任务。若期间目标已失效，会跳过插件体并转入清理。否则以当前 Context 派发 `internal/config`，对结果执行 `Config['~standard'].validate()`，再用有效配置执行插件。没有 schema 时沿用配置钩子的输出。返回校验问题会产生 `ValidationError`，返回 Promise 也会报错，因为这条路径只接受同步校验。插件体抛错会记录错误、将目标置为 `INACTIVE`，再走卸载，稳定后为 `FAILED`。`_unload()` 收尾时，若期间已有可执行的目标，则发起下一轮加载。[配置校验与错误](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L16)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [配置事件](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L335)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [配置解析、启动检查与收尾](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L641)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

执行普通函数或构造器时，实际分支取决于 `isConstructor()`。类和通常带 `prototype` 的普通函数会进入 `new` 分支，构造后由 Fiber 处理实例的初始化钩子和 `[Service.init]()`。箭头、异步函数以及生成器进入直接调用分支，返回值由 effect 执行器处理。案例中的对象方法 `apply(ctx) { … }` 也走直接调用分支。需要为自建资源登记撤销时，显式调用 `ctx.effect()` 可以让该行为独立于入口函数的 JavaScript 形状。[构造判断](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L75)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [执行分支](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L247)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [解释执行结果](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L356)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 5. `ctx.reporter.attach()` 如何用提供者的依赖登记消费者的资源

### 5.1 服务属性、查询与隔离有不同的解析路径

普通派生 Context 的原型链最终到达根 Reflect Proxy。直接读取 `ctx.reporter` 时，代理先处理真实属性与 accessor，再解析服务。对插件 Context，默认从当前 Fiber 的 `store` 查找，可以沿父 Fiber 链继承服务。若当前层声明了该依赖但快照里没有实现，读取以 inactive context 报错。继续向父级查找还受隔离标签比较约束。具体到该版本，默认分支用根代理 `target` 上的标签与下一父级的标签比较，从而阻断向标签不匹配的父级继续查找。正常同级消费者通过 `inject` 把对应隔离作用域的实现放入自己的快照。[原型派生](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L99)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [属性读取与父链查找](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L135)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [填充依赖快照](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L597)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

`ctx.get('reporter')` 通过 `_getImpl()` 用当前 Context 的隔离标签直接查询根实现池。它默认检查提供者是否 `ACTIVE`，可显式传入 `false` 放宽检查。`get()` 本身不调用 `Impl.check`。根 Context 的普通服务属性读取走宽松查询，因此同一个应用里根读取与插件依赖快照可能在启动期间观察到不同结果。`'reporter' in ctx` 也只反映属性声明或真实属性是否存在。[根读取分支](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L135)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [has trap](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L199)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [get 与 _getImpl](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L233)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [谓词调用位置](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L597)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

提供者用 `ctx.provide()` 占用该隔离标签，已有实现或同名 accessor 时抛错。例如在两个不同 `root.isolate('journal')` 视图下各挂载服务，对应的消费者会检查各自的实现。派生第二个视图时若传入前者所用的同一显式 symbol，两次挂载就会竞争同一个实现槽位。`ctx.accessor()` 登记计算属性，`ctx.mixin()` 利用 accessor 将内置服务方法绑定到当前 Context，两种登记也由 effect 撤销。[派生隔离视图](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L121)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [重复登记检查](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L277)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [accessor 与 mixin](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L345)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 5.2 成员调用同时携带服务的 origin 和当前调用者

访问 `ctx.reporter` 时，`getTraceable()` 根据服务的 `Tracker` 返回绑定消费者的代理。调用 `proxy.attach()` 时，`createShadowMethod()` 检查实际 `this` 是否为取到方法时的 receiver，并替换为带临时 Context 的 receiver。源码把服务实例创建时的 Context 保存在 `symbols.shadow` 中，这是下文所说的 **origin**。它决定该方法从哪个 Fiber 的服务快照开始读取依赖。临时 Context 的原型则是调用者的 Context，`this.ctx.fiber` 继承消费者 Fiber，因而 `this.ctx.on()` 产生的监听器随消费者移除。[shadow 协议键](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L49)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [代理入口](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L117)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [绑定 origin 和 receiver](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [从 origin 的 Fiber 读取](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L153)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

以下缩减摘录保留了 origin 和 receiver 的判断。属性取值时，getter 也会拿到这一层 receiver。普通服务经其他服务方法再次取出时会剥掉上一层 shadow，以便沿用调用者并为新服务建立自己的 origin。[建造 shadow 与方法包装](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [嵌套调用与 getter](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L165)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
function createShadow(ctx: Context, target: any, property: string | undefined, receiver: any) {
  if (!property) return receiver
  const origin = Reflect.getOwnPropertyDescriptor(target, property)?.value
  if (!origin) return receiver
  // 依赖从 origin 解析，资源归调用者的 Fiber。
  return withProp(receiver, property, ctx.extend({ [symbols.shadow]: origin }))
}

function createShadowMethod(ctx: Context, value: any, outer: any, shadow: {}) {
  return new Proxy(value, {
    apply: (target, thisArg, args) => {
      // 只有保持接收者的成员调用才注入此调用视图。
      if (thisArg === outer) thisArg = shadow
      return getTraceable(ctx, Reflect.apply(target, thisArg, args))
    },
  })
}
```

因此，把 `proxy.attach` 取出后裸调用会失去这个 receiver。把某次 `this.ctx` 长期保存在服务字段中，则会保留那次调用者的 Fiber。普通字段写入仍通过服务代理落到共享实例，两位消费者调用同一实例上的计数方法会共同更新计数。携带 `Tracker.noShadow` 的内置服务可以保留原来的 shadow。比如可调用的 `ctx.logger()` 读取其中的 Fiber 来决定默认日志名。`Service.invoke` 的调用协议由代理的 `apply` trap 转发给对应的 symbol 方法。[noShadow、字段写入与可调用对象](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L165)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Service.invoke](../../../sources/deepseek-harness/vendor/cordis/src/service.ts#L18)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [日志代理](../../../sources/deepseek-harness/vendor/cordis/src/logger.ts#L203)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [默认日志名](../../../sources/deepseek-harness/vendor/cordis/src/logger.ts#L252)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 5.3 从登记方的 Context 进入事件回调

`ctx.on()` 通过 `ctx.reflect.bind()` 把监听函数的 `this` 和可追踪参数绑定到登记方的 Context。它先以 `internal/listener` 尝试替代登记。普通监听器随后进入事件名对应的 Hook 列表，以当前 Fiber 的 effect 保存移除动作。`ctx.once()` 在第一次调用用户回调前解除注册。派发先形成当前回调列表，若派发方带有 `Context.filter`，便从登记 Context 筛选监听器，`global` 监听器可以跳过这一检查。案例中 `root.emit()` 没有传入筛选用的 `thisArg`，因此会调用当前已登记的 `report/message` 监听器。[绑定回调参数](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L402)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [筛选与收集回调](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L165)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [注册与撤销](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L254)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [on 和 once](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L288)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

类型层的 `Events` 声明约束事件名与监听签名，生产者调用的派发方法才决定执行策略。`emit()` 同步调用，监听器同步抛错会中止这一轮，返回的 Promise 不参与结算。`parallel()` 等待各监听器完成，并用 `AggregateError` 汇集拒绝。`serial()` 逐项等待，`bail()` 直接消费同步返回值，两者只把 `null`、`undefined` 和 `false` 当作继续信号。`0` 和空字符串也能短路。`waterfall()` 把监听器和默认操作串成 `next()` 链，返回最外层结果。监听器调用 `next()` 才会继续到内层，首个监听器在最外层，可用 `prepend` 调整顺序。[终止值定义](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L13)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [类型层签名](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L34)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [五种派发实现](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L183)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

这些方法还承载核心钩子。`ctx.reporter` 的属性读取与服务属性赋值在当前版本分别派发 `internal/get` 和 `internal/set`。两处实现都把 Context 作为事件名之后的普通参数。`internal/listener` 则把 Context 作为 `thisArg`，并传入 `EventOptions` 对象，与接口声明末项 `prepend: boolean` 有出入。另一个可观察差异是 `parallel()` 调用 `dispatch('emit', args)`，因此通过 `internal/dispatch` 观察时，其模式上报为 `emit`。[读属性钩子](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L153)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [写属性钩子](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L191)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [模式上报](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L165)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [注册钩子实参](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L288)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [内置事件类型](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L329)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 6. `dispose()` 如何等待自己和下游的清理

### 6.1 撤销提供者时，下游可以先结束本轮执行

调用 Journal 的 `first.dispose()` 会清空该 Fiber 的 `uid` 并从注册表移除挂载，使它进入卸载。提供者跨出 `ACTIVE` 时触发依赖刷新。`Reporter` 的目标随后失效，它的卸载会再触发消费者清理。普通调用者还能用 `ctx.provide()` 返回的 disposer 单独撤销一项服务。下面是这个 effect 的清理代码。[挂载销毁路径](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L265)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [退出 ACTIVE 的通知](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L581)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [服务撤销](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L294)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
return async () => {
  delete this.store[key]           // 后续查询不能再选中这一实现
  const fibers = this.notify([name])
  await Promise.allSettled(fibers.map(fiber => fiber.await()))
  delete this.ctx.fiber.store![name] // 等消费者结算后再撤掉提供者本地视图
}
```

这段代码保留了卸载期间提供者自己的访问路径。例如 Journal 的部分清理逻辑仍可经本地 `store` 引用自己的实现。所等待的是 `notify()` 刷新到的 Fiber 当前工作。依赖者进入 `PENDING` 后，本轮 effect 已撤销，挂载仍可在新提供者出现时重新执行。服务撤销会等待这些 Fiber 的拒绝和成功一并结算。[本地 store 查找](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L153)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [服务撤销与等待](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L297)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [清空本轮 store](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L675)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 6.2 `ctx.effect()` 在运行 setup 前就登记清理入口

通过 `ctx.effect()` 建立定时器、连接等自建资源时，setup 立即运行。Fiber 把本次收集到的清理项放进该 effect，同时从 Fiber 顶层集合移除已被收进来的 disposer。比如外层生成器 `yield ctx.on(...)` 时，监听器的撤销由该生成器对应的 effect 统一持有。手动调用 disposer 或卸载 Fiber 都可以开始清理。公开类型按同步和异步 setup 提供两个重载，异步句柄可等待 setup 并取得 disposer。同步清理在运行时可以直接结束并返回 `undefined`，源码回归用例也以此断言。[effect 重载与实现](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L402)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [收集子项](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L444)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [异步句柄](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L550)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [同步清理用例](../../../sources/deepseek-harness/packages/extensions/tool-cordis/tests/cordis-lifecycle.spec.ts#L86)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

会触发重入的例子是 setup 内启动了所属 Fiber 的 `restart()`。此时卸载需要等待 setup 产出 disposer。否则卸载快照会错过仍在执行的 effect。以下源码按原顺序缩减，保留了包装函数、入栈和回滚相衔接的部分。[等待 setup 的屏障](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L467)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [清理在途状态](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L485)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [包装函数先于 setup 入栈](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L504)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
const wrapper = defineProperty(() => {
  if (!runner.epoch) return setupFailed ? inFlight : undefined
  runner.epoch = false
  return finalizeDisposal(() => {
    if (executing) return disposeAfter(waitForSetup())
    return task ? disposeAfter(task) : dispose()
  })
}, symbols.effect, meta) as AsyncDisposable
effectInertia.set(wrapper, () => inFlight)

removeWrapper = this._disposables.push(wrapper)
try {
  task = this._execute(runner)
} catch (reason) {
  executing = false
  setupFailed = true
  runner.epoch = false
  let cleanup: void | Promise<void>
  try {
    // setup 同步失败时也要收回此前已经产生的资源。
    cleanup = finalizeDisposal(dispose)
  } finally {
    rejectSetup?.(reason)
  }
  // 省略异步清理失败的日志处理。
  throw reason
}
executing = false
if (setupBarrier) {
  Promise.resolve(task).then(resolveSetup, rejectSetup)
}
```

正常清理只执行一次，重复直接调用包装函数通常得到 `undefined`。异步清理进行中，包装函数仍可供结构上的所有者发现，内部 `runDisposable()` 可通过 `effectInertia` 加入已启动的 Promise。于是父 Fiber 可以等待已经由手动 `child.dispose()` 开始的子清理。`PENDING`、`LOADING` 可以登记 effect，`UNLOADING` 及 `uid === null` 的 Fiber 会以 `INACTIVE_EFFECT` 拒绝普通 effect 登记。销毁 `PENDING` Fiber 时，构造器登记的清理会显式启动卸载，以收回发布通知期间附加的资源。[内部加入在途清理](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L110)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [父级销毁与 PENDING 回收](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L265)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [登记限制](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L418)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [保留在途清理](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L485)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 6.3 逆序启动的顶层清理可以并发完成

`fiber.dispose()` 和 `fiber.restart()` 最终进入 `_unload()`。`DisposableList.clear()` 倒序取出并清空顶层列表，`_unload()` 用 `Promise.all` 等待这些动作。顶层清理按逆序启动，异步完成顺序取决于各自的工作。单个 effect 内以逆序执行收集的清理项，遇到异步结果后通过 `then()` 串接余项。某项拒绝可能中断它所在的串行清理链，顶层卸载在每条链外各自捕获并记录错误。如果两步都必须执行且有先后要求，可以在一个 disposer 内用 `try/finally` 显式表达。[顶层快照顺序](../../../sources/deepseek-harness/vendor/cordis/src/utils.ts#L27)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [单个 effect 的撤销顺序](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L424)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [顶层等待与错误处理](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L675)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

销毁时的 `internal/plugin` 通知按观察者捕获同步异常与 Promise 拒绝，并继续调用其他观察者。观察者返回的 Promise 只接入日志错误处理。需要纳入 `dispose()` 等待范围的资源，要由 Fiber 的 effect 持有。[销毁通知的异常隔离](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L119)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [销毁等待范围](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L265)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 7. 原始配置、有效配置与显式更新

`ctx.plugin(plugin, raw)` 会先保存原始配置，由每轮激活在注入快照就绪后解析，接着把 schema 输出传给插件体。`fiber.update(raw, noSave = false)` 同样先保存原始值。尚未 `ACTIVE` 的 Fiber 会清掉本轮启动错误并重新根据依赖快照安排转换，等加载时校验。`ACTIVE` 的 Fiber 先同步解析和验证候选，再通过 `internal/update` 让监听器决定是否继续执行默认的 `restart()`。若校验同步报错，当前执行仍在运行，但新的原始值已保存。未调用 `next()` 也会保留当前执行，后续激活仍可能重新解析刚写入的原始值。`noSave` 由监听器消费，核心负责传递该参数。[每轮激活解析原始配置](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L641)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [更新写入顺序](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L736)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [update 事件签名](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L339)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

`fiber.update()` 以目标 Fiber 为 `thisArg` 派发。通过 `ctx.on('internal/update', ...)` 注册且未设 `global` 的监听器进入登记 Fiber 的私有列表 `_hooks`，登记分支返回列表的删除函数。这条分支绕过普通监听 effect。事件服务内置的全局桥接监听器读取派发目标的私有列表，把它接到全局 waterfall 的 `next()`。调用者可以在默认重启已经启动后用 `fiber.await()` 等待转换。若监听器推迟调用 `next()`，`update()` 本身丢弃 waterfall 的返回值，`fiber.await()` 只等待调用时能观察到的转换。[Fiber 私有钩子字段](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L202)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [私有 update 钩子与桥接](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L140)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [替代登记返回值](../../../sources/deepseek-harness/vendor/cordis/src/events.ts#L288)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [等待转换](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L704)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [更新派发](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L736)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

[Loader 配置报告](../../loader.md)中的 Entry 在创建挂载时保存真正的 Fiber，并通过 `internal/plugin` 补充配置里的 `inject`，通过 `internal/config` 在依赖就绪后解析 Entry 的配置。这是外部模块使用核心协议的实例。配置持久化和 volatile 字段原地提交的条件见该报告的更新章节。[Entry 创建挂载](../../../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L223)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [配置解析与更新监听](../../../sources/deepseek-harness/vendor/loader/src/index.ts#L104)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [补充依赖声明](../../../sources/deepseek-harness/vendor/loader/src/index.ts#L129)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 8. 用可观察状态定位故障

| 观察结果 | 首先检查的状态 |
|---|---|
| `await mount` 已返回，`apply()` 没运行 | `fiber.state` 是否为 `PENDING`。逐项核对 `inject` 对应的作用域、提供者状态与可用性检查。 |
| 替换服务值后，消费者未重新执行 | 写入是否只调用了 `ctx.set()`。只换值时，消费者保留本轮执行，之前保存的值也不会自动更新。 |
| 服务方法添加的监听器消失或残留 | 查看调用时的 receiver，以及调用者 Fiber 的 `getEffects()`。注册位置决定清理归属。 |
| 配置更新后启动报错 | 对照 `_config` 与 `config`，并区分 `update()` 的同步校验错误与激活时由 `fiber.await()` 抛出的错误。 |

这些诊断对应挂载的三种标识，各自能解释不同变化。同一 callback 找到共享定义，同一 Fiber uid 跟踪一次挂载，隔离标签选择一项服务的实现槽位。替换该槽位的提供者可以触发原有消费者重新执行。资源的清理则通过持有它的 effect 收敛到对应 Fiber。[callback 到 Runtime](../../../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [实现与目标状态](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L597)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [实现槽位](../../../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L277)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [effect 清理入口](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L504)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

本文以固定版本源码作静态分析。用例源码核对了 setup 内重入重启、同步失败后的回滚、发布前登记、`PENDING` 子 Fiber 的清理、父级加入已启动的子清理，以及销毁通知的异常隔离。文中 `Journal` / `Reporter` 为说明契约而构造，示例和 Vitest 套件均未运行。[effect 所有权用例](../../../sources/deepseek-harness/packages/extensions/tool-cordis/tests/cordis-lifecycle.spec.ts#L9)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [子 Fiber 发布与清理用例](../../../sources/deepseek-harness/packages/extensions/tool-cordis/tests/cordis-lifecycle.spec.ts#L163)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [vendored 本地修改记录](../../../sources/deepseek-harness/vendor/README.md#L31)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->
