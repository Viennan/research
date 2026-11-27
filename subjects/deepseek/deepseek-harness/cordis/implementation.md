# Cordis 实现分析：插件实例如何变成可撤销的依赖图

这份报告面向需要修改 Cordis、排查插件生命周期问题，或者想在不逐行阅读源码的情况下把握实现结构的读者。

阅读 Cordis 实现最容易走的一条弯路，是先从 `Context` 的 Proxy trap 开始，逐个解释 `ReflectService`、`Fiber`、`EventsService` 和 `RegistryService`。这些类确实都很重要，但它们不是并列的五套机制。沿着一次插件实例的真实执行路径观察，可以看到更小的内核：

1. Registry 把一个插件入口归一成 callback，并为 callback 维护共享 runtime；
2. 每次 `ctx.plugin()` 创建一个 Fiber，也就是一次插件挂载；
3. Fiber 根据它注入的服务实现计算 epoch；
4. epoch 变化触发生成或撤销 effect；
5. Context 和 traceable proxy 在 effect 执行期间负责“从哪个作用域找能力”以及“副作用归谁”；
6. Events 为这一过程提供拦截面和松耦合调用面。

因此，Cordis 的实现可以看成一个很小的状态收敛器：**依赖实现的集合决定目标状态，加载/卸载负责把实际状态收敛到目标状态，effect 是实际资源与该状态之间的可逆差值。**

## 目录

- [1 运行时真正保存了哪些状态](#impl-1)
- [2 一次 `ctx.plugin()` 到底创建了什么](#impl-2)
- [3 依赖 epoch：实现里的“目标状态”](#impl-3)
- [4 Context 解析：原型链是作用域，Proxy 只是根入口](#impl-4)
- [5 服务注册：一次 effect 同时维护四份视图](#impl-5)
- [6 `ctx.service.method()`：traceable 与 shadow 的完整路径](#impl-6)
- [7 effect：撤销栈为什么会重入安全](#impl-7)
- [8 Events 如何接进生命周期](#impl-8)
- [9 Loader 与 Cordis 的边界](#impl-9)
- [10 设计中的核心不变量](#impl-10)
- [11 最值得警惕的实现风险](#impl-11)
- [12 验证范围](#impl-12)
- [13 建议的源码阅读顺序](#impl-13)
- [14 源码范围](#impl-14)

<a id="impl-1"></a>
## 1 运行时真正保存了哪些状态

把实现中反复出现的对象先按“谁拥有、按什么键、什么时候变化”分开，后面的代码会容易读很多。

| 状态 | 存放位置 | 作用 |
|---|---|---|
| 应用根 | 根 Context | 所有子 Context 的原型和隔离标签根源 |
| 服务实现池 | `ctx.reflect.store` | 以隔离标签为键，保存 `Impl{name,fiber,value,check}` |
| 属性声明 | `ctx.reflect.props` | 名字是服务还是 accessor |
| 插件共享记录 | `RegistryService._internal` | callback → `Plugin.Runtime` |
| 插件实例集合 | `Plugin.Runtime.fibers` | 同一 callback 的所有 Fiber |
| 当前实例 | Fiber | uid、Context、配置、依赖、effect、在途转换 |
| 依赖快照 | `fiber._store` | 当前注入名到实现记录的内部映射 |
| 已发布服务视图 | `fiber.store` | 加载期间对外可见的实现快照 |
| 撤销栈 | `fiber._disposables` | 当前实例拥有的 effect |
| 事件 listener 表 | `EventsService._hooks` | 单个根应用内的事件总线 |
| fiber 私有 update 钩子 | `fiber._hooks` | `internal/update` 的实例级监听器 |

有两个命名很容易混淆：

- `reflect.store` 是应用级实现池，同一个服务名在隔离作用域中可能对应不同标签，标签再映射到实现；
- `fiber.store` 是某个插件实例当前可用的服务快照，它同时包含该实例注入的服务和它自己注册的服务。

还有一个关键事实：Context 树、Fiber 树和 Registry runtime 树不是同一棵树。Context 通过原型链表达作用域，Fiber 通过 parent 关系表达所有权，runtime 则以 callback 身份聚合同一插件的多个实例。

<a id="impl-2"></a>
## 2 一次 `ctx.plugin()` 到底创建了什么

Registry 首先把三种插件写法归一成同一个 callback：

```ts
function resolve(plugin) {
  if (typeof plugin === 'function') return plugin
  if (plugin 是带 apply 的对象) return plugin.apply
}
```

函数插件使用自身，对象插件使用 `plugin.apply`，类插件也使用构造器本身。这个 callback 是 runtime 的 Map 键，因此：

- 同一 callback 的多次挂载共享名字、配置 schema 和实例集合；
- 每次挂载仍创建独立的 Fiber、Context、依赖快照和撤销栈。

`RegistryService.plugin()` 的骨架可以简写成：

```ts
const callback = resolve(plugin)
const runtime = existingRuntime ?? {
  name: plugin.name,
  callback,
  Config: plugin.Config,
  fibers: new DisposableList(),
}
const fiber = new Fiber(parentCtx, config, Inject.resolve(plugin.inject), runtime)
return thenableWrapper(fiber)
```

返回值不是 Fiber 本身，而是一个以 Fiber 为原型的 thenable 包装。同步调用可以立即拿到 `ctx`、`dispose` 和状态；`await` 时才进入 `fiber.await()`。

### 2.1 Fiber 构造过程中的顺序

Fiber 构造器完成的事情可以压缩成下面这条链：

```text
uid = registry.counter
ctx = parent.extend({ fiber })
若 inject 带配置，则为该实例建立 intercept 影子层
在 parent.fiber 上登记「销毁这个子实例」的 effect
发布 internal/plugin
允许观察者补写 inject
逐个检查依赖
_refresh() 决定是否启动
```

这里的顺序不是装饰性的：

- 子 Fiber 必须先让父 Fiber 拥有自己的 disposer，再对外发布。否则 `internal/plugin` 观察者立即 dispose 子插件或父插件时，回收路径还不存在。
- `internal/plugin` 必须在依赖检查之前发出。Loader 正是利用这个通知，把 entry 元数据挂到 Fiber 上，并补充 entry 声明的 `inject`。
- `PENDING` 或 `LOADING` 的 Fiber 已经可以拥有 effect。观察者可能在插件体执行前就向这个 Context 登记资源，因此卸载路径不能只清理“已激活插件产生的东西”。

这些是当前 vendored 版本针对重入问题所做的本地加固。对应回归用例覆盖了同步发布失败回滚、观察者提前登记、依赖补写以及 PENDING 子实例清理。

<a id="impl-3"></a>
## 3 依赖 epoch：实现里的“目标状态”

Fiber 不会为每个依赖建立单独订阅。它把“当前依赖由谁提供”编码成一个字符串：

```ts
_refresh() {
  let epoch = ''
  for (const name of Object.keys(this.inject)) {
    const impl = this._store[name]
    if (!impl) {
      epoch = INACTIVE
      break
    }
    epoch += ':' + impl.fiber.uid
  }
  this._setEpoch(epoch)
}
```

若干细节决定了这个表示的含义：

- 字符串中记录的是提供者 Fiber 的 `uid`，不是服务值的版本；
- 同一个实现对象通过 `ctx.set()` 换值不会改变 epoch，因此不会重启依赖者；
- 提供者被换成另一个挂载实例时，Fiber uid 必然变化；
- 某个依赖缺失时，epoch 直接变成 `INACTIVE`；
- 注入顺序变化会导致字符串变化，即使提供者集合相同。

`_checkImpl()` 在拼接 epoch 之前完成依赖检查：

```ts
const impl = reflect._getImpl(name, true)
if (!impl) delete this._store[name]
else if (impl.check?.call(getTraceable(this.ctx, impl.value)) === false)
  delete this._store[name]
else
  this._store[name] = impl
```

`check` 是一个**拉取式谓词**。它在初始化和后续 notify 时被调用，并不是一个会被 Cordis 自动观察的响应式源。服务内部状态改变后，如果可用性需要重算，提供者必须通过通知路径让依赖者再次检查。

### 3.1 `inertia` 如何避免状态互相覆盖

`_setEpoch(newEpoch)` 只做三件事：

1. 比较新旧 epoch；
2. 更新目标 epoch；
3. 如果没有在途转换，则启动 `_reload()` 或 `_unload()`。

如果已经有 `inertia` 正在运行，它只更新目标 epoch，不启动第二条并发转换。正在运行的转换结束后会把 `inertia` 清空，然后重新检查 epoch；若目标又变化，再启动下一轮。

所以 Fiber 的状态更新更接近一个串行 reconciler，而不是事件处理器的直接回调集合：

```text
外部变化 → 更新目标 epoch
         → 当前转换结束
         → 比较目标与实际
         → 再启动必要的加载/卸载
```

`await fiber` 循环等待 `inertia`，最后再抛出启动错误。这也是为什么在重入场景下，仅看 Promise 的调用时机不够，必须同时看 epoch、`inertia` 和 `_disposables` 的组合状态。

<a id="impl-4"></a>
## 4 Context 解析：原型链是作用域，Proxy 只是根入口

子 Context 不是通过复制属性构造的，而是：

```ts
const self = Object.create(getTraceable(this, this))
for (const key of Reflect.ownKeys(meta)) {
  Object.defineProperty(self, key, descriptor)
}
```

普通子对象本身不再套一层新 Proxy，但它的原型链中间会有根 Context 的 Reflect Proxy。子对象自有属性（例如插件的 `fiber`）可以直接读取；继承属性在查到根代理时仍会进入 handler，由真实属性分支、accessor 分支或服务解析分支继续处理。

`extend()` 还会折叠 shadow：

- 如果当前 Context 是一条 shadow，`getTraceable(this, this)` 会把基底先还原出来；
- 新子 Context 继承这个基底；
- 若有 origin shadow，再在更外层补回 `[symbols.shadow]` 指针。

因此 `extend()` 不会让一条调用链反复嵌套多个 shadow 层。

TypeScript 面与运行时面在这里是分开的。`context.ts` 中的 `class Context` 提供根对象和派生方法，同名的 `interface Context` 则是供核心和插件声明合并的开放类型面。类不会自动生成所有插件声明的属性，这些属性由 Reflect handler 在运行时解析。

`Context.is` 也没有使用普通 `instanceof`。它把函数对象本身同时用作 `Symbol.toPrimitive` 载体和全局 symbol 键，从而在 Proxy、多个 Cordis 副本和不同 realm 中识别 Context。协议键普遍使用 `Symbol.for(...)` 换取跨副本稳定性，而 `unique symbol` 让同一批键进入 TypeScript 类型系统。

### 4.1 Proxy `get` 的判定顺序

Reflect handler 的顺序本身就是设计：

```text
1. symbol、then、prototype、数字串、_ 开头       → 直接 Reflect.get
2. 原型链上已有真实属性                         → getTraceable
3. accessor 声明                                → 以当前 ctx 为 this 计算
4. 根 Context                                   → 宽松读取服务
5. 普通插件 Context                             → internal/get waterfall
   └─ 从 ctx 或 shadow origin 的 Fiber 开始
      └─ 查 fiber.store
         ├─ 命中                         → getTraceable
         ├─ 名字在 inject 但快照中没有   → inactive context 错误
         ├─ 没有声明且隔离标签变化       → without inject 错误
         └─ 继续向父 Fiber 查找
```

这里值得特别注意三点。

第一，`ctx.service` 的普通服务解析只沿父 Fiber 的 `store` 查看。一个插件没有声明 `inject` 时，祖先提供的同名服务不会因为存在于全局 `reflect.store` 就自动可见。

第二，`ctx.get(name)` 走的是另一条路径。它直接按当前隔离标签查 `reflect.store`，默认只返回提供者处于 `ACTIVE` 的实现。因此它既能绕过 `inject` 要求，也不会让消费插件因依赖变化而重启。

第三，真实属性和 accessor 不经过服务依赖检查。`ctx.events`、`ctx.logger`、`ctx.fiber` 是核心对象；`ctx.on`、`ctx.plugin` 等则是 mixin 生成的 accessor，最终转发到对应服务。

### 4.2 isolate 的本质

每个 Context 继承一张 `symbols.isolate` 映射。解析开始时先取出：

```ts
const key = target[symbols.isolate][prop]
```

然后沿 Fiber 链向上查 `fiber.store[prop]`，同时要求上下级 `isolate[prop]` 仍然是同一个 key。隔离标签不同就停止，不使用祖先实现。

这比“按 Context 对象子树查服务实例”更便宜：切换隔离作用域只是创建一个新映射并写入一个服务名，解析时主要是对象查找和标签比较。

<a id="impl-5"></a>
## 5 服务注册：一次 effect 同时维护四份视图

`ctx.provide()` 本身创建 effect。effect 执行时依次：

1. 声明 `reflect.props[name] = { type: 'service' }`；
2. 给根 Context 的隔离映射补上默认标签；
3. 写入 `reflect.store[label] = impl`；
4. 把同一 impl 写进提供者自己的 `fiber.store`；
5. 如果提供者已经 ACTIVE，立即 notify；
6. 返回撤销函数。

撤销函数的顺序也值得解释：

```ts
delete reflect.store[key]
const fibers = notify([name])
await Promise.allSettled(fibers.map(fiber => fiber.await()))
delete providerFiber.store[name]
```

它先让依赖者失活并等待其卸载，最后才从提供者自己的快照中删掉服务。这样在依赖者的清理阶段，提供者仍然可以访问自己刚刚撤销的服务，完成“先停止使用者，再关闭自身能力”的顺序。

### 5.1 `set` 为什么不会传播

`ctx.set(name, value)` 只检查当前 Fiber 是不是提供者，然后替换 `impl.value`。它不 notify，也不改变实现所属 Fiber 的 uid。

这是刻意区分：

- 换提供者 = 依赖图发生变化；
- 换同一个实现内部的值 = 依赖图不变。

需要通知消费者重新读取内容时，应由服务自己的 API 或事件完成，而不是假设 `ctx.set()` 会重载所有消费者。

服务的 intercept 配置类型也有类似边界。`Service<out T>` 上的 `[symbols.config]: T` 是只存在于类型中的幻影成员，`InjectKey` 依据它筛选可以精确标注配置的服务名；运行时只保存实际的 Context、intercept 映射和普通字段。类型能提高调用点精度，但不能保证服务真的解释或校验了某个 intercept 字段。

### 5.2 服务的第二身份：可调用对象

普通 Service 实例是一个对象。实现 `[Service.invoke]` 的服务则会在基类构造阶段被替换成函数对象：

```ts
if (self[Service.invoke]) {
  self = createCallable(
    name,
    joinPrototype(Object.getPrototypeOf(this), Function.prototype),
    tracker,
  )
}
```

这一步只迁移**原型链**，不会迁移 `super()` 返回前已经写入实例的自有字段。服务构造函数随后重新写入 `ctx` 和 `name`，派生类字段则在 `super()` 返回后落到新的函数对象上。

调用可调用服务时，Proxy 的 `apply` trap 找到 `[Service.invoke]`，并以 traceable proxy 作为该方法体里的 `this`。这就是 `ctx.logger('name')` 既能调用、又能保留服务方法的原因。

### 5.3 类装饰器上的依赖

`@Inject('service')` 有两种实现路径：

- 类装饰器把依赖写入 `inject` 的原型链，并用 `checkProto` 标记需要沿原型链合并；
- 方法装饰器在实例初始化时挂载一个临时的 `ctx.inject(...)` 子插件，依赖就绪后才调用原方法。

方法装饰器不是静态注入一个字段，而是**在实例内动态创建一个带依赖的小 Fiber**。方法里的 `this.ctx` 也被替换为这个子 Context。这样依赖消失时，方法运行的局部效果可以独立撤销，而不必重启整个服务实例。

<a id="impl-6"></a>
## 6 `ctx.service.method()`：traceable 与 shadow 的完整路径

这是实现中最绕的一段。按一次正常调用拆开：

```text
callerCtx.greeter
  ├─ Reflect 找到 Impl
  ├─ getTraceable(callerCtx, impl.value)
  └─ 得到 traceable proxy P

P.greet
  ├─ 找到服务原型上的函数
  ├─ 创建 shadowCtx = callerCtx.extend({ shadow: service.ctx })
  └─ 返回 createShadowMethod(P, greet, shadowCtx)

P.greet()
  ├─ 若 thisArg === 读取方法时的 receiver，替换为 shadow
  ├─ 调用原方法
  └─ 方法返回值再过 getTraceable
```

### 6.1 `getTraceable` 的四个出口

```ts
if (!isObject(value)) return value
if (Object.hasOwn(value, symbols.shadow)) {
  return Object.getPrototypeOf(value)
}
const tracker = value[symbols.tracker]
if (!tracker) return value
return createTraceable(ctx, value, tracker)
```

四个出口分别表示：

- 原始值没有身份需要绑定；
- value 本身是 shadow，剥一层回到调用者；
- 普通对象没有 tracker，保持原样；
- 带 tracker 的服务需要生成绑定到当前 `ctx` 的新 Proxy。

### 6.2 shadow 到底是什么

`createShadow()` 从服务实例的自有字段 `ctx` 取出 origin，然后构造：

```ts
callerCtx.extend({
  [symbols.shadow]: service.ctx,
})
```

并用 `withProps(receiver, 'ctx', shadowCtx)` 包住 traceable proxy。方法正常调用时，函数体里的 `this` 就是这个外层包装。

因此准确说法不是“把当前服务实例注入 Context”。实现保存的是服务创建时的 Context：

- 依赖解析从 `service.ctx.fiber` 开始，得到服务提供者自己的依赖视角；
- Context 原型链仍继承 callerCtx，因此 effect、子插件和事件注册归调用者；
- 身份敏感服务可以从 `[symbols.shadow]` 找回 origin。

### 6.3 为什么普通服务要剥掉 shadow

`createTraceable()` 开头有：

```ts
if (ctx[symbols.shadow] && !tracker.noShadow) {
  ctx = Object.getPrototypeOf(ctx)
}
```

服务 A 调用服务 B 时，B 的 Proxy 不应该继续以 A 的 shadow 作为自己的“调用者基底”。否则 A 内部注册的副作用会继续被 B 继承，归属链会越套越深。剥掉 shadow 后：

- B 的依赖解析仍从 B 自己的 origin 开始；
- B 方法里的注册仍然回到最初调用插件的 Context。

`noShadow` 服务反其道而行，保留 shadow。Logger 用它读取 origin Fiber，从而把日志归属到真正产生日志的服务，而不是偶然触发它的调用方。

### 6.4 get 分支中“值属性”和“访问器”为什么要分开

对数据属性，实现可以通过原型描述符直接拿到函数或字段，不需要先造 shadow。只有函数调用时才延迟生成 shadow。

对访问器，getter 必须执行，而且需要正确的 `this`，因此：

```ts
shadow = createShadow(ctx, target, tracker.property, receiver)
innerValue = Reflect.get(target, prop, shadow)
```

这里 `target` 决定读取哪个原型属性，`shadow` 只决定 getter 里的 `this`。这使 getter 内部的 `this.ctx` 具有与被调用服务方法一致的上下文语义。

### 6.5 方法被拆开时为什么失效

`createShadowMethod` 只在：

```ts
thisArg === outer
```

时替换 `this`。`outer` 是读取方法时的 receiver。`proxy.method()` 满足这个条件；把方法拆成裸函数后调用，`this` 是 `undefined` 或显式给的对象，不满足条件，框架不会替调用者猜归属。

### 6.6 写入仍然落在共享实例

set trap 最终执行：

```ts
Reflect.set(target, prop, value, shadow)
```

对普通数据属性，shadow 只改变写入时的 receiver 视角。属性定义仍沿 traceable proxy 落回共享服务实例。框架保证的是上下文归属，不是状态隔离。

### 6.7 `associate` 是一条少用的转发通路

Service 的 tracker 带有 `associate: name`。如果 Context 上声明了 `name.prop` 这样的属性，服务 Proxy 读取 `service.prop` 时会转发到 `ctx['name.prop']`。

Loader 为自己声明了这条通路的 metadata。当前核心与产品代码没有明显的 `associate` 消费面，因此它更像预留扩展，而不是主路径。理解主路径时不必先掌握它。

<a id="impl-7"></a>
## 7 effect：撤销栈为什么会重入安全

### 7.1 两种 effect 层级

`ctx.effect()` 不是简单地把一个 disposer 推进 Fiber 栈。它实际建立两层 ownership：

```text
fiber._disposables
  └─ effect wrapper
       └─ 本次 effect setup 产出的 disposers
```

setup 可以是：

- 一个 disposer；
- 一个同步迭代器；
- 一个 Promise<disposer>；
- 一个异步迭代器。

执行过程中收集到的 disposer 会先从 Fiber 顶层栈里删掉，再放进当前 effect 自己的数组。这样嵌套 effect 的清理顺序由外层 effect 决定，而不是散落在 Fiber 的全局并发清理中。

### 7.2 wrapper 先入栈，再执行 setup

当前实现先：

```ts
removeWrapper = this._disposables.push(wrapper)
task = this._execute(runner)
```

然后才运行用户提供的 setup。这个顺序允许 setup 内部同步触发父 Fiber 的 restart 或 dispose：owner 已经能看见这个 effect，并会等待 setup 完成后再执行清理。

如果 setup 同步抛错，实现会：

- 标记 setup 失败；
- 清空已经收集的 disposer；
- 从 owner 栈删除 wrapper；
- 把原始错误抛给调用者。

### 7.3 单次 dispose 与外部 owner 的并发

公开 disposer 是单次的，但同一 cleanup 可能已经被 owner unload 启动。`effectInertia` 保存 wrapper 当前的清理 Promise，结构 owner 通过 `runDisposable()` 加入已经启动的清理，而不是再次执行。

因此有两套看似相同、实际不同的问题：

- “我再次调用公开 disposer，会不会重复清理？”——不会；
- “owner 已开始清理，另一个结构 owner 能不能等这个清理结束？”——可以。

### 7.4 顶层卸载的执行方式

`_unload()` 先取逆序快照：

```ts
const disposers = this._disposables.clear()
await Promise.all(disposers.map(disposeOne))
```

所以：

- 顶层 effect 按登记顺序的逆序启动；
- 不同顶层 effect 的 async cleanup 并发；
- 单个 effect 内部如果已经形成异步链，则后续 disposer 会接在前一个 Promise 后面；
- 一个 cleanup 抛错只记录日志，不阻止其他 cleanup。

这条规则解释了为什么“相关拆解步骤要放进同一个 effect”是运行时约束，而不只是风格建议。

### 7.5 重入边界为何复杂

一个 effect 的 setup、cleanup、owner dispose 和 Fiber restart 可以互相触发。当前实现的主要边界是：

- setup 中触发 restart 时，restart 必须等 setup 完成并执行 cleanup；
- setup 同步失败时，已经收集的 cleanup 仍需回滚；
- cleanup 期间禁止创建新 effect，防止新登记逃出当前 unload 快照；
- PENDING 和 LOADING 仍允许登记 effect，因为内部观察者和类插件初始化需要它们；
- 父 Fiber 卸载必须等待已经展开的子 Fiber cleanup。

这些都是实现级不变量。只看“effect 返回 disposer”这一层 API 文档，无法推出它们。

<a id="impl-8"></a>
## 8 Events 如何接进生命周期

### 8.1 一次 dispatch

`dispatch()` 先处理可选 `thisArg`，再取事件名：

```ts
const thisArg = firstArg 是对象或函数 ? args.shift() : null
const name = args.shift()
if (!name.startsWith('internal/')) {
  emit('internal/dispatch', type, name, args, thisArg)
}
const callbacks = hooks.filter(scopeFilter).map(cb => cb.bind(thisArg))
```

`internal/dispatch` 在 listener 过滤之前发出，因此可以观察“事件被尝试派发给了哪个模式”，而不是只看到最终执行的 listener。

五种模式不共享同一个执行器：

- `emit()` 同步循环，忽略返回值；
- `parallel()` 用 `Promise.allSettled()`，最后汇总拒绝；
- `serial()` 逐个 await 并检查 bail 值；
- `bail()` 同步调用并检查 bail 值；
- `waterfall()` 把 listener 数组做成惰性调用链，最后的 `next` 是默认行为。

`isBailed()` 只把 `null`、`false`、`undefined` 视为继续，其他值都终止，包括 `0`、空字符串和 Promise 对象。这不是 JavaScript 真值判定。

### 8.2 listener 注册本身也是可拦截事件

`ctx.on()` 的流程是：

```text
assertActive
reflect.bind(listener) // 追踪 this 和参数
bail(ctx, 'internal/listener', name, listener, options)
  ├─ 返回 disposer → 使用替代注册方式
  └─ 没有结果       → 正常写入 _hooks，并登记 fiber effect
```

`reflect.bind()` 让 listener 的 `this` 和参数也经过 traceable 包装。这样监听器拿到的服务参数和派发参数仍保留调用归属。

### 8.3 `internal/update` 为什么要绕过普通表

普通事件按全局 listener 表过滤。`internal/update` 需要按“正在更新的 Fiber”分组，但目标 Fiber 不是事件 payload，而是 dispatch 的 `thisArg`。

EventsService 构造时建立了两个特殊 listener：

1. `internal/listener` 拦截非 global 的 `internal/update` 注册，把 listener 放进 `fiber._hooks['internal/update']`；
2. 一个 global、prepend 的 `internal/update` listener 作为桥接器，从目标 Fiber 的私有列表中构造局部 `next` 链，连接到外层全局链。

桥接器里的 `this` 是目标 Fiber，因为它由 `waterfall(this, 'internal/update', ...)` 绑定。最容易误读的地方是 EventsService 构造函数里写的函数并不以 EventsService 为运行时 `this`。

### 8.4 事件实现的几个粗糙边界

当前代码有三处接口或注释与运行时不完全一致：

- `internal/listener` 的实现把完整 `EventOptions` 传给 listener，内部 listener 还读取 `.global`；`Events` 接口却把最后一个参数写成 `prepend: boolean`；
- `internal/get` / `internal/set` 的实现把 Context 作为 dispatch 的 `thisArg`，接口却把 Context 写成了普通参数；
- `internal/service` 的注释写“无核心生产者”，但 `ReflectService.notify()` 实际上会派发该事件。

这些 hook 在当前产品代码中几乎没有监听者，因此没有形成明显运行故障。但它们说明：核心类方法大量使用 `any` 实现签名，`interface Events` 的声明并不总能由 TypeScript 自动核对到真实派发参数。

<a id="impl-9"></a>
## 9 Loader 与 Cordis 的边界

Loader 不是核心解析器的一部分，但当前 revision 的三个行为会直接影响实现理解。Loader 自身的配置树、模块导入、Fiber 映射和更新模型见 [Cordis Loader 报告](loader.md)。

### 9.1 Fiber 身份

`ctx.plugin()` 返回 thenable 包装，而真实 Fiber 在包装的原型上。Loader 当前保存的是：

```ts
entry.fiber = entry.ctx.registry.plugin(plugin, config, getOuterStack).ctx.fiber
```

它避免了把临时 PromiseLike 包装当成生命周期对象；后续 `update()`、`dispose()` 和服务 notify 必须操作同一个 Fiber。

### 9.2 配置延迟解析

Fiber 保存原始 `_config`，在依赖齐备后调用：

```ts
config = internal/config waterfall(rawConfig)
config = runtime.Config['~standard'].validate(config)
```

这样配置表达式可以在依赖服务就绪后再求值，也让 provider replacement 重新解析同一份原始配置。

### 9.3 volatile-only 更新

普通配置变化走 Fiber 卸载和重载。Loader 在当前版本增加了一个例外：

```text
只改 config
→ 普通字段的有效值相等
→ 重新解析并校验候选配置
→ 提交 volatile 引用
→ 派发 loader/volatile-update
```

这条路径只在目标 Fiber 已经是 ACTIVE，且 entry Context 没有被重新 patch 时成立。无效候选只记录日志，运行中的引用保持不变；普通有效值若变化，仍退回正常更新生命周期。

<a id="impl-10"></a>
## 10 设计中的核心不变量

从实现可以提炼出以下不变量。它们比 API 名称更接近 Cordis 的运行规律。

### 10.1 按 callback 共享 runtime，按挂载创建 Fiber

同一插件入口的元数据只需要一份，但每次挂载的依赖、作用域和清理必须独立。Registry 用 callback 作为 runtime 键，用 Fiber 保存实例状态。

### 10.2 按提供者 Fiber uid 判断依赖是否变化

依赖变化的关键不是对象内容，而是“由谁提供”。uid 同时覆盖提供、替换、撤销和重新激活。

### 10.3 按 Context 原型链和隔离标签解析能力

Context 是视图而不是全局服务表。插件看到的服务取决于挂载位置、自己的 inject 快照以及服务的隔离 key。

### 10.4 依赖读取属于服务 origin，注册属于调用者

shadow 把这两件事分开。服务的 `inject` 只保证服务自己的依赖可访问；调用方触发的效果只随调用方消失。

### 10.5 注册即 effect，effect 必须可重入

服务、listener、子插件、timer 等最终都进入撤销栈。恢复一致性不能只依赖成功路径；setup 失败、cleanup 重入、父 Fiber 提前卸载都必须能收敛。

### 10.6 provider 失效时先唤醒消费者，再关闭自身能力

服务撤销先删除全局实现并通知依赖者，等待依赖者卸载，最后才从提供者自己的 store 中删除。这为清理阶段保留了必要的 self-access。

### 10.7 频道与总线分离

服务用于直接能力调用，事件用于同一流程上的多插件扩展。`internal/*` 再把框架自身动作暴露成可观察、可拦截的通道，但只应由对应生产者派发。

<a id="impl-11"></a>
## 11 最值得警惕的实现风险

1. **把 `ctx.set()` 当成重新装配。** 它不改 uid，也不 notify，消费者不会自动重启。
2. **把 `check` 当成响应式谓词。** 它只在下一次依赖检查时生效。
3. **把服务方法拆成裸函数。** shadow 只在正常成员调用时注入。
4. **把 traceable 当成状态隔离。** 它只改变上下文归属，字段仍写在共享服务上。
5. **在模块作用域缓存一次性状态。** 插件会重新执行，effect 会被回收，但模块级闭包不会。
6. **并发清理所有顶层 effect 时假设顺序。** 顶层清理是逆序启动、并发完成；顺序清理必须放进同一 effect。
7. **在 `UNLOADING` 中创建新 effect。** 当前实现会抛 `INACTIVE_EFFECT`，防止资源逃出快照。
8. **把 Loader 的配置更新等同于普通 Fiber update。** volatile-only 路径不执行 `apply()`。

<a id="impl-12"></a>
## 12 验证范围

本文关于 effect 重入、PENDING/LOADING 登记、发布失败回滚和父 Fiber 等待子清理的结论，直接对照了本地实现与 `packages/extensions/tool-cordis/tests/cordis-lifecycle.spec.ts` 中的回归用例。

当前源码副本没有安装依赖，因此本次没有运行 Vitest 或构建。事件接口与运行时不一致、`associate` 的实际使用率、自引用 callable 在更多 JavaScript 环境中的行为，以及对高插件数量下 Proxy/epoch 字符串拼接的性能影响，均未做动态测量。

<a id="impl-13"></a>
## 13 建议的源码阅读顺序

如果要从实现进入，推荐顺序是：

1. `registry.ts` 的 `plugin()`：先看 runtime 和 Fiber 如何创建；
2. `fiber.ts` 构造器与 `_checkImpl/_refresh/_setEpoch`：理解依赖收敛；
3. `reflect.ts` 的 Proxy handler 与 `provide()`：理解服务池和作用域；
4. `utils.ts` 的 `getTraceable/createShadow/createTraceable`：理解调用归属；
5. `fiber.ts` 的 `effect()` 和 `_unload()`：理解资源撤销与重入；
6. `events.ts`：理解事件派发以及 `internal/update` 如何复用同一套事件系统；
7. `loader/src/config/entry.ts`：理解配置、identity 和 volatile 更新如何接入核心。

<a id="impl-14"></a>
## 14 源码范围

- 固定源码：[deepseek-harness](../sources/deepseek-harness)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Registry 和插件形状：[registry.ts](../sources/deepseek-harness/vendor/cordis/src/registry.ts#L195)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Context 派生与隔离：[context.ts](../sources/deepseek-harness/vendor/cordis/src/context.ts#L71)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - 服务解析与注册：[reflect.ts](../sources/deepseek-harness/vendor/cordis/src/reflect.ts#L133)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Service 构造与可调用服务：[service.ts](../sources/deepseek-harness/vendor/cordis/src/service.ts#L42)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Fiber 生命周期：[fiber.ts](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - traceable/shadow 与辅助函数：[utils.ts](../sources/deepseek-harness/vendor/cordis/src/utils.ts#L117)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Events 派发与特殊监听：[events.ts](../sources/deepseek-harness/vendor/cordis/src/events.ts#L131)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Logger 的 shadow/identity 用法：[logger.ts](../sources/deepseek-harness/vendor/cordis/src/logger.ts#L194)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - Loader entry 更新与 volatile：[entry.ts](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - 重入与所有权回归测试：[cordis-lifecycle.spec.ts](../sources/deepseek-harness/packages/extensions/tool-cordis/tests/cordis-lifecycle.spec.ts#L9)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
  - 本地修改清单：[vendor/README.md](../sources/deepseek-harness/vendor/README.md)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
