# Cordis 用户使用手册

Cordis 是一个面向 TypeScript 的插件运行时。它要解决的问题不是“怎样把函数拆成插件”，而是：

- 一个插件需要的能力由谁提供？
- 提供者还没出现时，插件如何等待？
- 提供者被替换后，依赖它的插件如何重新装配？
- 插件卸载时，它注册的监听器、服务、子插件和外部资源如何完整撤销？
- 同一个服务名如何在不同的 agent、profile 或配置组中指向不同实现？

在 Cordis 里，这些不是插件作者各自处理的启动和清理逻辑，而是 Context、Service、Plugin、Fiber 与 effect 共同负责的运行时约定。

## 目录

- [1 五个对象及它们的关系](#guide-1)
- [2 编写第一个插件](#guide-2)
- [3 提供一项能力](#guide-3)
- [4 使用另一项能力](#guide-4)
- [5 服务方法里的 `this.ctx`](#guide-5)
- [6 插件配置](#guide-6)
- [7 effect 与插件生命周期](#guide-7)
- [8 事件](#guide-8)
- [9 应用装配、来源与隔离](#guide-9)
- [10 为什么 `ctx.service.method()` 需要额外机制](#guide-10)
- [11 排错](#guide-11)
- [12 常见规则清单](#guide-12)
- [13 继续查阅](#guide-13)

<a id="guide-1"></a>
## 1 五个对象及它们的关系

| 对象 | 用户需要形成的直觉 |
|---|---|
| Plugin | 一段可反复挂载和卸载的装配逻辑 |
| Context | 插件查找能力和登记归属所在的运行时视图 |
| Service | 挂在 Context 上的具名能力，例如 `ctx.tools`、`ctx.llm` |
| Fiber | 一次插件挂载的运行实例，负责依赖状态和生命周期 |
| Effect | 一次注册及其撤销函数，决定资源何时被收回 |

最常用的操作也因此可以压缩成三行：

```ts
export const inject = ['tools'] // 我需要什么
ctx.tools.register(tool)        // 通过 Context 使用什么
ctx.on('tool/finished', done)   // 注册什么，随后由 Cordis 撤销
```

服务自己的方法仍在 Context 上工作：

```ts
this.ctx.store.append(event)
```

这行代码同时使用了服务提供者的依赖视图和当前调用的归属信息。本文先说明怎样写插件、服务和消费方；最后再解释为什么 `this.ctx` 能同时承担这两类职责。

<a id="guide-2"></a>
## 2 编写第一个插件

最小插件是一个导出 `apply` 的模块：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello'

export function apply(ctx: Context) {
  console.log('hello from my first plugin')
}
```

在由 loader 管理的应用里，把它放进 `cordis.yml`：

```yaml
- name: './hello.ts'
```

启动器会先创建根 Context，再加载 Loader。Loader 读取配置行，为这一行创建一个插件实例，并调用模块导出的 `apply(ctx)`。

也可以不用 loader，直接在代码中挂载：

```ts
import { Context } from '@deepseek-ai/cordis'
import * as hello from './hello.ts'

const root = new Context()
await root.plugin(hello)
```

`apply(ctx)` 收到的 `ctx` 属于这个插件实例，并不是一个应用级全局单例。它可以读取父级已经提供的能力，同时自身是一个新的子作用域，后续挂载的子插件和登记的 effect 都以它为父级。

`ctx.plugin()` 立即返回一个 fiber，并且可以直接 `await` 到启动完成：

```ts
const fiber = root.plugin(hello)
await fiber
```

函数、对象和类都可以作为插件：

```ts
export function apply(ctx: Context) {}

export default {
  name: 'object-plugin',
  inject: ['tools'],
  apply(ctx: Context) {},
}

export class ClassPlugin {
  constructor(ctx: Context) {}
}
```

如果插件只是增加行为，函数通常已经足够。如果它要向其他插件公开能力，就应提供一个 Service。

同一个插件函数或类可以在不同 Context 中挂载多次。每次挂载都有独立的 fiber、Context 和撤销栈；如果多次挂载在同一作用域中提供同名服务，则会发生服务名冲突，除非把它们放进不同的隔离作用域。

Context 还暴露日志、事件、注册表和反射等根能力。普通插件主要使用服务和事件；`ctx.accessor()` 与 `ctx.mixin()` 更偏向框架扩展，用于声明计算属性或把服务方法转发到 Context 上。

<a id="guide-3"></a>
## 3 提供一项能力

### 3.1 声明服务类型

服务名首先要出现在 Cordis 的 `Context` 类型上：

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    greeter: GreeterService
  }
}

export class GreeterService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'greeter')
  }

  greet(who: string) {
    return `Hello, ${who}!`
  }
}
```

这里有两件必须分清的事：

- `declare module '@deepseek-ai/cordis' { interface Context { ... } }` 是 TypeScript 的声明合并。它让编译器知道 `ctx.greeter` 存在，不会在运行时注册任何东西。
- `super(ctx, 'greeter')` 才是运行时注册。它把当前服务实例以 `greeter` 这个名字放进 Context，并让注册随该服务的提供插件卸载。

如果没有声明合并，运行时服务仍然可能工作，但 TypeScript 不认识 `ctx.greeter`。如果没有 `super()`，类型存在而运行时没有服务，读取时会失败。

### 3.2 挂载服务

最常见的发布方式是再写一个函数插件来挂载服务类：

```ts
export const name = 'greeter'

export function apply(ctx: Context) {
  ctx.plugin(GreeterService)
}
```

`cordis.yml` 中加载这个模块：

```yaml
- name: './greeter.ts'
```

服务挂载后，其他插件可以通过 `ctx.greeter` 使用它：

```ts
export const inject = ['greeter']

export function apply(ctx: Context) {
  console.log(ctx.greeter.greet('world'))
}
```

服务名在同一个作用域内唯一。重复提供同名服务会报错。第三方插件应使用足够具体的前缀，避免占用 `tools`、`llm` 这样的通用名称。

### 3.3 Service 只是常用封装

函数插件也可以直接提供简单对象：

```ts
declare module '@deepseek-ai/cordis' {
  interface Context {
    clock: { now(): number }
  }
}

export function apply(ctx: Context) {
  ctx.provide('clock', {
    now: () => Date.now(),
  })
}
```

`Service` 基类额外提供上下文感知的方法调用、异步初始化、可用性判断和可调用服务等协议。大多数需要公开一组方法的能力适合使用 Service；纯数据或单函数能力可以直接 `ctx.provide()`。

<a id="guide-4"></a>
## 4 使用另一项能力

消费方不需要 import 服务的具体实现。它只声明服务名，并从 Context 上使用能力：

```ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from './greeter.ts'

export const name = 'welcome'
export const inject = ['greeter']

export function apply(ctx: Context) {
  ctx.logger.info(ctx.greeter.greet('Cordis'))
}
```

`import type {} from './greeter.ts'` 在运行时什么也不导入。它的作用是把 `greeter.ts` 中的 `declare module` 声明带进 TypeScript 程序，使 `ctx.greeter` 有类型。消费第三方服务时，同样需要引入承载声明的类型入口，例如：

```ts
import type {} from '@deepseek-ai/dsh-tools'
```

### 4.1 依赖驱动加载

`inject` 不是提示，而是运行条件：

```ts
export const inject = ['greeter']
```

只要 `greeter` 尚不可用，这个插件就停留在 `PENDING`，`apply()` 不会执行。依赖出现后，Cordis 才启动它。`cordis.yml` 中两个插件的先后顺序不影响最终结果。

依赖也不是一次性的启动检查。运行中如果 `greeter` 的提供者被卸载，依赖它的插件也会卸载；提供者恢复或被替换后，插件重新执行 `apply()`。

### 4.2 必需依赖与可选依赖

确实必须有某项能力时写进 `inject`：

```ts
export const inject = ['tools']
```

功能可以在缺少某项能力时降级时，不要声明该依赖，而在使用点显式查询：

```ts
export function apply(ctx: Context) {
  const metrics = ctx.get('metrics')
  metrics?.record('plugin_loaded')
}
```

`ctx.get()` 返回当前服务或 `undefined`，不会把插件置于 `PENDING`。已经取得的值不会自动替换或撤销；如果后续继续保存并调用它，就绕过了 Cordis 的依赖保护。

### 4.3 便于临时使用一项依赖

如果只是需要一个很小的依赖回调，可以使用 `ctx.inject()`：

```ts
ctx.inject(['tools'], childCtx => {
  childCtx.tools.register(myTool)
})
```

它等价于挂载一个只包含 `inject` 和 `apply` 的匿名插件。依赖变化时，回调会被卸载并重新执行。

<a id="guide-5"></a>
## 5 服务方法里的 `this.ctx`

服务经常要使用自己的依赖。例如审计服务依赖存储服务：

```ts
export class AuditService extends Service {
  static inject = ['store']

  constructor(ctx: Context) {
    super(ctx, 'audit')
  }

  attach() {
    this.ctx.store.ready()
    this.ctx.on('tool/finished', event => this.ctx.store.append(event))
  }
}
```

消费方调用它：

```ts
export const inject = ['audit']

export function apply(ctx: Context) {
  ctx.audit.attach()
}
```

这里需要区分两个“谁”：

| 行为 | `this.ctx` 采用谁的视角 |
|---|---|
| `this.ctx.store` 解析服务依赖 | AuditService 的提供者视角 |
| `this.ctx.on()` 登记监听器 | 调用 `attach()` 的消费插件 |
| `this.ctx.effect()` 登记资源 | 调用该方法的插件 |
| `this.ctx.plugin()` 挂载子插件 | 调用该方法的插件 |

这种拆分保证了两个契约同时成立：

- 服务只使用自己声明过的依赖，不会因为某个调用者碰巧拥有私有服务而改变行为；
- 消费者触发的监听器和子资源随消费者卸载，不会残留在服务提供者之下。

因此，`this.ctx` 不是一个可以永久保存的 Context 对象。它是当前服务方法调用的临时上下文视图。跨调用保留它，会把第一次调用者的归属信息带到后续调用中：

```ts
class BadTimer extends Service {
  savedCtx!: Context

  constructor(ctx: Context) {
    super(ctx, 'badTimer')
  }

  start() {
    this.savedCtx = this.ctx
    setTimeout(() => this.savedCtx.logger.info('tick'), 100)
  }
}
```

需要再次使用能力时，从当前调用可用的 `this.ctx` 重新读取；需要跨调用保留数据时，保存业务状态。

### 5.1 服务状态默认共享

同一作用域中的同一个服务只有一个实例：

```ts
export class Counter extends Service {
  value = 0

  constructor(ctx: Context) {
    super(ctx, 'counter')
  }

  next() {
    return ++this.value
  }
}
```

两个插件调用 `ctx.counter.next()` 会操作同一个 `value`。Context 绑定改变的是每次调用的归属视角，不是状态副本。确实需要两套状态时，应提供两个隔离作用域中的服务实例。

<a id="guide-6"></a>
## 6 插件配置

插件可以从配置行接收经过校验的配置：

```ts
import Schema from '@deepseek-ai/schemastery'

export interface Config {
  greeting: string
  targets: string[]
}

export const Config: Schema<Config> = Schema.object({
  greeting: Schema.string().default('Hello'),
  targets: Schema.array(String).default(['world']),
})

export function apply(ctx: Context, config: Config) {
  for (const target of config.targets) {
    console.log(`${config.greeting}, ${target}!`)
  }
}
```

配置写在 YAML 项中：

```yaml
- name: './config-demo.ts'
  config:
    targets: ['alpha', 'beta']
```

Schema 默认值会在 `apply()` 前补齐，因此插件总是收到完整配置。错误配置在插件体执行前导致校验失败；直接挂载时 `await fiber` 会抛出错误，loader 则报告加载失败。

Cordis 使用 Standard Schema 协议，不绑定某个校验库。本仓库以 Schemastery 为主要示例。

### 6.1 配置更新与 volatile 字段

普通配置变化通常会卸载并重新执行插件。当前 revision 还支持声明为 volatile 的字段：

```ts
import type {} from '@deepseek-ai/cordis-plugin-loader'

export const Config = Schema.object({
  greeting: Schema.string().default('Hello').volatile(),
})

export function apply(ctx: Context, config: ReturnType<typeof Config>) {
  ctx.on('loader/volatile-update', () => {
    console.log(config.greeting.get())
  })
}
```

如果改动只涉及 volatile 字段，loader 会把新值提交到正在运行的引用并派发 `loader/volatile-update`，不重新执行 `apply()`。volatile 值通过 `.get()` 读取，并可保存引用；如果保存的是某次 `.get()` 的普通值，它只代表那一次读取，不能当成持续更新的引用。

### 6.2 服务配置与 intercept

插件配置属于插件实例。服务还可能接受由装配位置附加的配置：

```ts
const scoped = ctx.intercept('loader', { await: true })
scoped.plugin(MyPlugin)

// 等价来源之一：插件依赖对象形式中的拦截配置
export const inject = {
  loader: { await: true },
}
```

intercept 不由 Cordis 自动解释成业务行为。它沿 Context 保存配置，服务自己通过 `resolveConfig` 合并并应用。它适合“同一个服务实现，在不同子树中采用不同配置”的场景。

<a id="guide-7"></a>
## 7 effect 与插件生命周期

### 7.1 注册即撤销

Cordis API 产生的注册通常已经是 effect：

```ts
export function apply(ctx: Context) {
  ctx.on('tool/finished', handler)  // 当前插件卸载时注销
  ctx.plugin(ChildPlugin)           // 子插件随父插件卸载
}
```

自建资源要显式返回撤销函数：

```ts
ctx.effect(() => {
  const timer = setInterval(tick, 1_000)
  return () => clearInterval(timer)
})
```

也可以一次登记多个撤销函数：

```ts
ctx.effect(function* () {
  yield () => cache.clear()
  yield () => socket.close()
})
```

撤销函数按登记顺序的逆序开始执行；多个异步撤销函数会并发执行。若清理步骤必须按顺序完成，应放进同一个撤销函数中依次 `await`。

### 7.2 `apply()` 必须可重复执行

依赖换实现、热替换和普通配置更新都可能让同一个插件卸载再加载。因此，插件体不能假设自己只运行一次：

```ts
let initialized = false

export function apply(ctx: Context) {
  if (initialized) return
  initialized = true
  ctx.on('tool/finished', handler)
}
```

第一次卸载会注销监听器；第二次加载因为模块级 `initialized` 仍为 `true`，监听器不会再注册。把装配状态留给 Context 和 fiber，不要在模块作用域手工维护不可逆的一次性标记。

### 7.3 Fiber 状态

每次 `ctx.plugin()` 都会创建一个 fiber。fiber 保存这一插件实例的 Context、校验后的配置、依赖状态和撤销栈。

```mermaid
stateDiagram-v2
  [*] --> PENDING: ctx.plugin()
  PENDING --> LOADING: 依赖齐备
  LOADING --> ACTIVE: 配置与插件体执行完成
  LOADING --> FAILED: 配置或启动抛错
  ACTIVE --> UNLOADING: 依赖消失 / 配置更新 / dispose
  FAILED --> LOADING: restart() 或重新满足条件
  PENDING --> UNLOADING: 激活前被 dispose
  UNLOADING --> LOADING: 清理期间依赖重新齐备
  UNLOADING --> DISPOSED: 清理完成且不再激活
  DISPOSED --> [*]
```

各状态的具体边界如下：

| 状态 | fiber 当前是什么样子 | 用户应如何处理 |
|---|---|---|
| `PENDING` | 已有 Context、fiber 和依赖声明，但插件体尚未执行 | 不能假定它提供的服务、监听器或资源存在；这是依赖暂缺的合法状态 |
| `LOADING` | 正在解析配置并执行构造或 `apply()` | 插件已经开始登记资源，但尚未完整进入运行状态 |
| `ACTIVE` | 插件体已经完成，提供的服务可被依赖者使用 | 消费方可以安全使用通过 `inject` 保证的服务 |
| `FAILED` | 配置或启动阶段记录过错误 | `await fiber` 会重新抛出启动错误；不等待时要检查日志和状态 |
| `UNLOADING` | 正在撤销当前实例拥有的一切登记 | 清理可能异步完成，不能依赖旧资源一直存在 |
| `DISPOSED` | fiber 已从父级和运行时移除 | 不能再作为活动插件使用 |

两个常用同步点：

```ts
const fiber = ctx.plugin(MyPlugin)

await fiber              // 等启动完成；启动或配置错误会在这里抛出
await fiber.dispose()    // 等当前插件与子插件的清理完成
```

### 7.4 异步初始化

类插件如果需要异步准备资源，可以让构造函数保持同步，并实现 `Service.init`：

```ts
export class StoreService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'store')
  }

  async* [Service.init]() {
    yield () => this.close()
    await this.connect()
  }

  private async connect() {}
  private close() {}
}
```

初始化过程中产出的撤销函数进入同一个 fiber 生命周期。异步初始化失败会使插件进入失败状态，而不是留下一个半初始化的活动服务。

<a id="guide-8"></a>
## 8 事件

服务适合直接调用能力；事件适合让一个流程被多个插件观察、拦截或扩展。

### 8.1 声明事件并监听

事件类型通过 `Events` 接口合并声明：

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    stats: StatsService
  }

  interface Events {
    'stats/report'(name: string, count: number): void
  }
}

export class StatsService extends Service {
  private counts = new Map<string, number>()

  constructor(ctx: Context) {
    super(ctx, 'stats')
  }

  bump(name: string) {
    const count = (this.counts.get(name) ?? 0) + 1
    this.counts.set(name, count)
    this.ctx.emit('stats/report', name, count)
  }
}
```

另一个插件监听：

```ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from './stats.ts'

export const inject = ['stats']

export function apply(ctx: Context) {
  ctx.on('stats/report', (name, count) => {
    console.log(`${name} -> ${count}`)
  })

  ctx.stats.bump('tool_call')
}
```

`ctx.on()` 注册的监听器属于当前插件，卸载时自动注销。`ctx.once()` 在第一次触发前注销自己。

### 8.2 派发模式

事件使用哪种派发模式是事件契约的一部分：

| 模式 | 派发写法 | 语义 |
|---|---|---|
| `emit` | `ctx.emit(name, ...args)` | 同步广播，不等待监听器返回的 Promise |
| `parallel` | `await ctx.parallel(name, ...args)` | 并发运行监听器并等待全部 settle；拒绝会被汇总为 `AggregateError` |
| `serial` | `await ctx.serial(name, ...args)` | 按顺序等待，遇到终止值时短路 |
| `bail` | `ctx.bail(name, ...args)` | 同步顺序调用，返回第一个终止值 |
| `waterfall` | `ctx.waterfall(name, ...args, next)` | 环绕后续流程，可加工或短路 |

`serial` 与 `bail` 的“终止值”是除 `null`、`false`、`undefined` 之外的任何值。注意这与 JavaScript 的真值判断不同：`0`、空字符串、`NaN` 也会终止派发。`bail` 不等待 Promise；异步判断必须使用 `serial`。

`waterfall` 的每个监听器都收到一个 `next()`：

```ts
ctx.on('demo/transform', async (input, next) => {
  if (input.includes('blocked')) return '** blocked **'
  return next()
})
```

调用 `next()` 表示继续，并应返回或 `await` 它的返回值；不调用表示接管并短路剩余监听器及默认行为。只负责记录、计数或旁路观察的 waterfall 监听器如果忘了调用 `next()`，会悄悄吞掉后续流程。默认按注册顺序进入链条，先注册者是更外层；`prepend: true` 用于确实需要抢到最外层的情况。

事件通常由声明该事件的服务派发，其他插件监听。监听者应使用 `ctx.on()` / `ctx.once()` 注册，派发方式由事件生产者遵循其契约。

<a id="guide-9"></a>
## 9 应用装配、来源与隔离

在 dsh 中，插件通常不是由手写的 `new Context()` 启动，而由 loader 从配置树组合。Loader 自身的 entry 身份、导入、更新和 readiness 设计见 [Cordis Loader 报告](loader.md)：

```yaml
- id: greeter
  name: './greeter.ts'

- id: welcome
  name: './welcome.ts'

- id: disabled-example
  name: './optional.ts'
  disabled: true
```

`id` 为配置项提供稳定身份，使 loader 能区分“修改这一行”和“删除后重新添加”。`disabled: true` 保留配置但不挂载插件；改回 `false` 后会重新加载插件，并唤醒因它提供的服务而处于 `PENDING` 的消费方。

### 9.1 服务隔离

同一个服务名可以在一棵子树中指向不同实现：

```yaml
- id: group-a
  name: '@deepseek-ai/cordis-plugin-group'
  group: true
  isolate:
    shell: true
  config:
    - name: '@deepseek-ai/dsh-bash-local'
    - name: './plugin-a.ts'

- id: group-b
  name: '@deepseek-ai/cordis-plugin-group'
  group: true
  isolate:
    shell: true
  config:
    - name: '@deepseek-ai/dsh-bash-remote'
    - name: './plugin-b.ts'
```

每个 group 中的 `plugin-a` / `plugin-b` 只看到本组提供的 `shell`。隔离改变的是同名服务解析到哪个实例，不会把同一实例内部的业务状态自动复制给其他调用者。

在代码中可以直接派生隔离 Context：

```ts
const agentA = ctx.isolate('shell')
const agentB = ctx.isolate('shell')

agentA.plugin(LocalShell)
agentB.plugin(RemoteShell)
```

将同一个隔离标签传给两个 `isolate()` 调用，会让它们加入同一个服务作用域。

### 9.2 热替换

Loader 或 HMR 替换插件时，先卸载旧实例及其全部 effect，再挂载新实例。服务使用方不需要修改 `import`，因为使用点一直只认识 Context 上的服务名。

<a id="guide-10"></a>
## 10 为什么 `ctx.service.method()` 需要额外机制

前面的规则已经足够编写插件。这一节解释它们为什么能透明成立。

### 10.1 Context 是一棵可派生的作用域树

根 Context 由 `new Context()` 创建。每个插件实例从父 Context 派生自己的 Context：

```ts
pluginCtx = parentCtx.extend({ fiber: pluginFiber })
```

父对象不被修改，子对象通过原型链继承父 Context。服务解析沿这条链上溯，同时比较服务的隔离标签，所以“插件挂在哪里”会影响它看到哪个实现。

### 10.2 service 不只是普通字段

Context 返回服务时，会先根据服务名找到当前实现，再通过 `getTraceable()` 把服务包装成绑定到调用者的代理：

```text
callerCtx.greeter
  → 解析 greeter 实现
  → getTraceable(callerCtx, implementation)
  → traceable proxy
```

代理上的 `.ctx` 返回调用者 Context。于是同一个底层服务实例可以在不同插件眼中表现为不同调用身份。

Context 的真实服务属性、服务解析结果，以及被 traceable 方法返回的后续服务值都会经过这一层。普通对象或没有 tracker 元数据的值保持原样。

### 10.3 方法调用需要一层 shadow

假设消费插件得到 traceable proxy `P`。正常调用 `P.greet()` 时，Cordis 会为这一层方法执行准备一个临时 Context：

```ts
shadowCtx = callerCtx.extend({
  [symbols.shadow]: service.ctx,
})
```

而方法体内的 `this` 是一个围绕服务代理构造的 shadow：

```text
shadow
├─ 普通字段与方法：继续到达共享服务实例
└─ ctx：shadowCtx
   ├─ 原型链：callerCtx
   │  └─ 注册效果归 callerCtx.fiber
   └─ [symbols.shadow]：service.ctx
      └─ 读取依赖从 service.ctx.fiber 开始解析
```

由此得到服务方法里的两个看似矛盾、实际互补的规则：

```ts
this.ctx.store.append(event)              // 按服务自己的依赖视角查找 store
this.ctx.on('tool/finished', handler)     // 监听器归调用它的插件
```

`shadow` 中保存的是服务创建时的 Context，不是服务实例对象。它标记“当前正在执行的是哪个服务作用域”，同时保留调用者作为副作用归属。

### 10.4 方法不能随意拆开

方法重绑定依赖正常的成员调用形式：

```ts
const greeter = ctx.greeter

greeter.greet('world')          // 正常：Cordis 注入 shadow
const greet = greeter.greet
greet('world')                 // 失去接收者，不会自动建立服务调用上下文
greeter.greet.call(other)      // 显式 thisArg 不是 greeter，也不会按常规重绑定
```

需要把方法交给别的 API 时，用闭包保留服务对象：

```ts
const greeter = ctx.greeter
source.on('event', () => greeter.greet('world'))
```

### 10.5 `noShadow` 是框架级例外

极少数身份敏感服务需要知道“这次调用来自哪个服务作用域”。它们可以保留 shadow，并读取 `[symbols.shadow]` 中的 origin Context。日志服务就是这种用途。

`noShadow` 不适合普通业务服务。普通服务应遵循默认规则：依赖从提供者解析，注册归调用者。

<a id="guide-11"></a>
## 11 排错

### 11.1 插件没有输出

先检查 fiber 是否停留在 `PENDING`：

```ts
for (const runtime of ctx.registry.values()) {
  for (const fiber of runtime.fibers) {
    console.log(fiber.name, fiber.state)
  }
}
```

如果 `inject` 指定了无人提供的服务，插件会一直等待。这是合法状态，不是立即崩溃。补充提供方、修正服务名或改用 `ctx.get()` 处理可选能力。

### 11.2 服务读取失败

常见原因有三类：

1. 消费插件没有声明 `inject`；
2. 服务提供者还没有进入 `ACTIVE`；
3. 当前 Context 的隔离作用下找不到该服务名。

`ctx.get(name)` 可以返回 `undefined`，但它不会让插件等待依赖，也不会在依赖替换时自动重启消费方。

### 11.3 启动失败

直接挂载时使用：

```ts
const fiber = ctx.plugin(MyPlugin, config)
await fiber
```

配置校验错误和插件体抛出的错误会从这里传回调用点。只保存 fiber 而不等待时，应检查 logger 与 `fiber.state`，并在需要错误详情时使用 `await fiber` 或相应生命周期监听；不能只凭“已经拿到 fiber”判断启动成功。

### 11.4 清理不完整

检查三类容易遗漏的问题：

- 定时器、连接、watcher 等资源是否通过 `ctx.effect()` 返回了撤销函数；
- 插件是否依赖模块级的一次性初始化，导致第二次 `apply()` 没有重新登记；
- 是否把 `this.ctx` 保存到了下一次调用，导致资源归属到了错误 fiber。

<a id="guide-12"></a>
## 12 常见规则清单

- 需要能力时优先写 `inject`，不要用 `ctx.service` 或真值判断探测依赖。
- 只在功能确实可缺省时使用 `ctx.get()`。
- `ctx.plugin()` 的挂载点就是插件解析能力的作用域。
- `Service` 子类必须在构造函数中调用 `super(ctx, name)`。
- 声明合并提供类型，服务注册提供运行时行为，两者不能互相替代。
- 服务状态默认共享；需要独立实现或状态时使用隔离作用域并配置独立提供者。
- `ctx.on()`、`ctx.plugin()` 和规范的注册 API 已经是 effect；自建资源必须自己返回撤销函数。
- `apply()`、`Service.init` 和事件回调都应假设插件可能重新加载。
- 服务方法里的 `this.ctx` 是临时调用视图，不保存到字段或跨调用返回。
- 服务方法用 `this.ctx.dependency` 使用依赖；消费点用参数中的 `ctx.service` 使用能力。
- waterfall 监听器只有真正接管决策时才不调用 `next()`。

<a id="guide-13"></a>
## 13 继续查阅

完整运行时 API 和官方示例可以继续参考固定源码中的以下文档：

- [Cordis 教程](../sources/deepseek-harness/docs/cordis-tutorial/index.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [Context API](../sources/deepseek-harness/docs/cordis-api/context.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [Service API](../sources/deepseek-harness/docs/cordis-api/service.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [Fiber API](../sources/deepseek-harness/docs/cordis-api/fiber.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [Events API](../sources/deepseek-harness/docs/cordis-api/events.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [Registry API](../sources/deepseek-harness/docs/cordis-api/registry.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [配置教程](../sources/deepseek-harness/docs/cordis-tutorial/05-config.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [事件教程](../sources/deepseek-harness/docs/cordis-tutorial/04-events.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [组合与 HMR](../sources/deepseek-harness/docs/cordis-tutorial/06-composition-and-hmr.zh.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

本文的主要实现依据：

- 固定源码：[deepseek-harness](../sources/deepseek-harness)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Context 派生：[context.ts](../sources/deepseek-harness/vendor/cordis/src/context.ts#L71)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - 服务解析：[reflect.ts](../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L135)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - traceable 与 shadow：[utils.ts](../sources/deepseek-harness/vendor/cordis/src/utils.ts#L117)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Service 注册：[service.ts](../sources/deepseek-harness/vendor/cordis/src/service.ts#L42)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - 插件挂载：[registry.ts](../sources/deepseek-harness/vendor/cordis/src/registry.ts#L316)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - 生命周期与 effect：[fiber.ts](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L222)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - volatile 配置提交：[entry.ts](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L145)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
