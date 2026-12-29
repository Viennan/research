# client-web：浏览器页面如何从启动清单走到界面

研究版本 `dsh-v0.2.1-rc.3`。[组合与启动](../../composition-and-startup.md) · [client-modules](../client-modules/README.md) · [web-app](../web-app/README.md)

浏览器页面从 HTML 启动。浏览器读取 HTML 后，会建立代表标题、按钮和根元素等内容的 DOM 对象树，JavaScript 可以检查和更新它。Host 注入的 `__DSH_BOOT__` 全局值列出 Client packages、代码 URL 和版本。页面以这份清单下载 bundle、导入其中的 module，并创建自己的 Loader 与 Context。profile 由 Host 读取，浏览器启动所需内容由 Host 经 HTML 和清单提供。[Web 基本概念](../README.md#web-basics) · [浏览器入口](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L23)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [启动清单类型](../../../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L93)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 1. 页面启动的目标

浏览器收到 HTML 和脚本后，会把 HTML 中的元素表示为 DOM。页面还预留一个根元素，供 UI renderer 创建可见界面。启动目标是：

```text
HTML
  → browser module system
  → browser Cordis Loader
  → every Client Entry active
  → uiRenderer.mount(container)
  → visible application UI
```

中间任何一步失败，页面都保留无需 React 的启动页，使 UI renderer 发生错误时仍能呈现诊断信息。[`AppWebEntry`](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L22)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 管理这条流程。

## 2. `AppWebEntry` 持有哪些东西

```ts
class AppWebEntry {
  container: HTMLElement
  page: BootPage
  ctx?: Context
  modules: ClientModuleSystem
  manifest: BootManifest

  run(onFailure?): Promise<void>
  dispose(): Promise<void>
}
```

- `container` 是 HTML 预留给应用界面的根 DOM 元素。
- `page` 是无需 React 就能显示加载和错误的启动页。React 是页面用于构建界面的 UI 库。
- `modules` 是浏览器的模块系统。
- `manifest` 是解析后的 Client 清单。
- `ctx` 是浏览器自己的 Cordis Context。[成员和生命周期](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L23)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

页面入口接收 HTML 中已经存在的根元素：

```ts
const app = new AppWebEntry(document.querySelector('#root')!)
await app.run()

// 页面关闭或测试结束时：
await app.dispose()
```

## 3. `run()` 的第一步：等待 Host 注入完成

Host 会把若干脚本和 `__DSH_BOOT__` 写入 HTML。页面可能通过同步 HTML 响应或异步 carrier 获得这些内容。`run()` 先等待可选的 `__DSH_BOOT_READY__.promise`，保证清单和注册脚本已经执行。[等待页面注入](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L49)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

随后它检查 `window.__ModuleLoader__`。这是 Host 注入的一小段 JavaScript，先用来接收稍后下载的 bundle 所注册的 factory。缺少它表示页面没有拿到完整的客户端启动材料，页面直接显示失败。[client-modules](../client-modules/README.md)

## 4. 创建 module system 并读取清单

页面调用：

```ts
window.__ModuleLoader__.create({
  boot: window.__DSH_BOOT__,
  staticModules: getStaticModules()
})
```

这个调用建立 `ClientModuleSystem`，把 Host 的原始 graph 解析成 `BootManifest`。其中：

- `modules` 描述代码文件及其到达顺序；
- `plugins` 描述浏览器要创建哪些 Loader entries。

`staticModules` 提供 React、Cordis 等基础 module 的页面级实例。这些基础 module 由浏览器 shell 的普通 JavaScript import 先行载入，再放入共享表。动态 bundle 不应再次打包它们，否则页面可能出现两个 React 或两个 Cordis。[创建 module system](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L71)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [platform seed](../../../sources/deepseek-harness/packages/client/web/src/seed.ts#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 5. 预取让代码到达，导入执行模块

页面会先预取 manifest 中标记 `immediately` 的 rows，尽早发起代码请求并登记 factory。随后 Loader 导入 Client plugin 时，模块系统才执行 factory 并获得 plugin exports。[预取](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L115)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

之后的实际导入发生在 `ClientEntries.start()` 创建 Loader Entry 时：

```text
prefetch
  → JavaScript bundle 到达
  → factory 注册

Client Entry import
  → module system materialize module
  → 得到 plugin exports
  → Cordis 执行 plugin
```

## 6. `bootClient()`：在浏览器创建第二棵 plugin tree

`bootClient()` 接收新建的浏览器 Context、module system 和 manifest：

```text
new browser Context
→ ctx.plugin(Loader)
→ loader.internal = ClientModuleSystem
→ ClientEntries.start(loader, manifest)
→ loader.await()
→ assertEntriesActive()
```

这里的 Loader 和 Host Loader 是不同实例。它们都管理 Entry、Fiber 和 service inject，但运行在不同的 JavaScript 环境中。[启动实现](../../../sources/deepseek-harness/packages/client/web/src/boot-client.ts#L36)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 7. 为什么浏览器采用“全部 Client entries active”

Host 可以允许某些 optional row 失败并继续提供服务。浏览器页面采用更严格的策略，因为 UI 可能依赖任意一个 Client service 或 slot。只启动一部分 UI 会留下难以理解的半个页面。

`assertEntriesActive()` 逐项检查：

- 没有 Fiber：模块导入失败，读取 module system 记录的错误；
- Fiber 为 `PENDING`：列出缺少的 service；
- Fiber 为其他非 active 状态：报告该状态；
- 全部 active：允许页面继续。[严格审计](../../../sources/deepseek-harness/packages/client/web/src/boot-client.ts#L66)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 8. 启动页如何帮助排错

`BootPage` 直接使用浏览器 DOM API 创建页面元素，并用 CSS 设置样式，不依赖 React。`bootClient()` 通过 `internal/status` 接收每个 Entry 的状态，页面可以显示 loading、active、pending 和 failed。最终错误包含 package id 和原因。

因此 UI renderer 自己导入失败时，启动页仍可见。`run(onFailure)` 也允许更外层的页面 owner 接管错误呈现，但不会把启动页当作已经成功。[启动页与状态更新](../../../sources/deepseek-harness/packages/client/web/src/boot-page.ts#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 9. `mountClient()`：最后才把 DOM 交给 UI

严格审计通过后，页面要求 `uiRenderer` service 把应用界面创建到 `container` 根元素中：

```ts
ctx.inject(['uiRenderer'], scope => {
  scope.effect(
    () => scope.uiRenderer.mount(container),
    'web boot: application mount'
  )
})
```

`uiRenderer` 是负责把界面元素放进 DOM 根元素的 Client service。使用依赖 Fiber 后，如果 renderer 被替换，旧挂载会清理，新 renderer 可以重新挂载。[挂载实现](../../../sources/deepseek-harness/packages/client/web/src/mount.ts#L17)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 10. 一个完整的浏览器启动例子

```text
浏览器请求 http://127.0.0.1:8080/
→ 收到 HTML、registration queue 和 __DSH_BOOT__
→ 等待 __DSH_BOOT_READY__
→ 创建 ClientModuleSystem
→ 预取 immediately bundles
→ 创建 browser Context 和 Loader
→ 为 graph.plugins 创建 Client Entries
→ 导入 bundle，执行 factory，得到 plugin
→ 等待 service inject 和 Fiber activation
→ 审计所有 Client entries
→ uiRenderer.mount(rootElement)
```

如果 Host URL 已经打印，但页面停在启动页，应从 `__DSH_BOOT__`、bundle 请求、module materialize、Client service 和 renderer 依次检查。[页面入口](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L49)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 11. 失败和清理

| 失败 | 页面行为 |
|---|---|
| 缺少 bootstrap facade 或清单格式错误 | 启动页显示 shell failure。 |
| bundle 请求或 module factory 失败 | 对应 Client Entry 失败，UI 不挂载。 |
| service 缺失 | Entry 保持 pending，审计失败并显示缺少的 service。 |
| plugin `apply()` 失败 | 显示该 Entry 的 failed 状态和错误。 |
| `uiRenderer` 挂载失败 | 页面保留启动页或交给 `onFailure`。 |

`dispose()` 会停止页面级观察器、释放浏览器根 Fiber 和启动页。通过 `ctx.effect()` 登记的 renderer mount 也随 Fiber 清理。[清理入口](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L105)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 12. 源码与验证

依据固定版本源码和测试断言整理。浏览器测试未运行。[`AppWebEntry`](../../../sources/deepseek-harness/packages/client/web/src/boot.ts#L23)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [`bootClient()`](../../../sources/deepseek-harness/packages/client/web/src/boot-client.ts#L36)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [`mountClient()`](../../../sources/deepseek-harness/packages/client/web/src/mount.ts#L17)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->
