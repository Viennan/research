# DSH 系统组合与启动：从 profile 到 Host 和浏览器页面

研究版本 `dsh-v0.2.1-rc.3`（`1f81c047fc48fa190a683e469daa699857e9afe8`）。[子模块索引](modules/README.md) · [Cordis 核心运行时](../cordis/modules/core/plugin-lifecycle.md) · [Cordis Loader](../cordis/loader.md)

本文面向刚接触 Web 开发的读者。先把它当成一条可观察的路线：

```text
运行 dsh web
  → Host 读取 profile 并启动插件
  → Host 打开端口并打印 URL
  → 浏览器请求 URL
  → Host 返回 HTML 和 JavaScript
  → 浏览器启动 Client plugins
  → 浏览器挂载 UI
```

Host 指运行 `dsh web` 的 Node.js 进程。浏览器指 Chrome、Firefox 等打开页面的程序。它们分别运行在 Node.js 和浏览器 JavaScript 环境中，各自拥有 Context 和 Fiber，页面所需内容通过网络请求从 Host 取得。

## 1. 先认识网页是怎样到达屏幕的

浏览器打开一个 URL 时，会向对应的 Web server 发送 HTTP 请求。server 收到请求后返回响应，响应内容可以是 HTML、JavaScript 文件、图片或数据。HTTPS 是加密传输的 HTTP。

- **HTML** 是描述页面结构的文本，例如标题、按钮和一个空的应用根元素。浏览器读取 HTML 后，会在内存中建立代表这些元素的对象树，称为 **DOM**。
- **JavaScript** 是浏览器执行的程序，可以读取 DOM、响应点击并创建或更新页面元素。
- **JavaScript bundle** 是供浏览器下载的一份 JavaScript 文件。它可以装有多个 package 的代码；下载后，模块会在导入时执行。
- **package** 是被安装和发布的代码项目。项目可以提供多个可导入的代码单元，称为 **module**。DSH 的浏览器模块系统会按需找到并执行这些 module。

在 DSH 中，Host 返回 HTML 和启动脚本；浏览器把 HTML 变成 DOM，再执行脚本、加载 Client package，最后由 UI renderer 把应用界面放进 DOM。

## 2. 先分清 Host 和浏览器

| 阶段 | Host 进程 | 浏览器页面 |
|---|---|---|
| 读取配置 | 读取 `$DSH_HOME/profiles/<name>`、bundle 和 patch | 接收 Host 发来的页面、脚本和启动清单 |
| 启动代码 | 通过 Host Loader 导入 Node plugins | 通过浏览器 Loader 导入 Client plugins |
| 网络 | 打开 HTTP/HTTPS listener，返回页面和脚本 | 请求 URL、接收响应、执行页面脚本 |
| 结果 | `webServer`、`connection`、`webApp` 等服务 | Client services 和 UI renderer |

Host 成功运行并打印 URL，表示浏览器现在可以发起请求。浏览器随后下载并执行 JavaScript，应用 UI 才会出现。Web Host 发布 URL 与浏览器 UI 显示是两个不同的完成时点。[Host URL 发布](../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L218)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [浏览器入口](../sources/deepseek-harness/packages/client/web/src/boot.ts#L49)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

## 3. 配置如何成为 Host 插件

### 3.1 Profile、bundle、patch 和 row

`Profile` 是一个 profile 目录的来源记录。它保存 bundle 选择和用户 patch，不保存某次启动已经生成的最终插件树。

- **bundle** 是一个 npm package，可以通过 `dsh.bundle.patch` 提供一层默认配置。
- **patch** 是对配置项的插入、覆盖或禁用操作。
- **row** 是一条 `EntryOptions` 记录，描述要导入的插件、配置和依赖。
- **Entry** 是 Loader 根据 row 建立的运行记录。
- **Fiber** 是一次插件执行实例。

```text
bundle patches + profile patch + home patch + --patch overlay
  → effective EntryOptions rows
  → Loader Entry
  → imported plugin
  → Fiber and services
```

[Profile 类型](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [Entry 类型](../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [Fiber 类型](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

### 3.2 `dependencies` 和 `dsh.profile.bundles`

两者都在 profile 的 `package.json` 中，但职责不同：

| 字段 | 它回答的问题 | 结果 |
|---|---|---|
| `dependencies` / `peerDependencies` | 这个 profile 可以从哪里解析包？ | 包进入 profile 的安装目录或 RuntimeResolution。它不会自动执行 plugin，也不会自动加入 rows。 |
| `dsh.profile.bundles` | 这个 profile 要采用哪些默认配置层？ | app-boot 按列表顺序读取每个 bundle 的 `dsh.bundle.patch`，这些 patch 才会生成 rows。 |

例如：

```json
{
  "dependencies": {
    "@acme/dsh-greeter": "1.2.3"
  },
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "@deepseek-ai/dsh-web-app"
      ]
    }
  }
}
```

`@acme/dsh-greeter` 只是可解析。要让它运行，还需要在 `cordis.patch.yml` 插入 row。`dsh-base` 和 `dsh-web-app` 则通过 bundle patch 贡献整层默认 rows。bundle 的传递依赖会进入 RuntimeResolution，但不会自动应用传递依赖的 `dsh.bundle.patch`。只有 `dsh.profile.bundles` 直接列出的 bundle 才贡献配置层。[模块解析](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L449)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [bundle 加载](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L740)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

### 3.3 Patch 顺序

profile 的 patch 顺序是：

```text
bundle patches，按 dsh.profile.bundles 顺序
→ profile/cordis.patch.yml
→ $DSH_HOME/cordis.patch.yml
→ 本次命令的 --patch 文件
→ 可选的 telemetry patch
```

`config` 是整字段替换，不是深合并。`id` 用来找到已有 row，`insert` 用来追加新 row。[patch 实现](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

## 4. 一个 `web-team` profile 案例

以下示例使用一个自定义 profile：

```sh
dsh --profile web-team --from-default-profile web
dsh plugin --profile web-team add @acme/dsh-greeter@1.2.3
dsh --profile web-team
```

目录中最重要的文件是：

```text
$DSH_HOME/profiles/web-team/
├── package.json          # dependencies 和 dsh.profile.bundles
├── cordis.patch.yml     # 本 profile 的 rows 覆盖和新增
├── node_modules/        # profile-local 包
└── cordis.yml           # 启动时重写为空根 []
```

`cordis.patch.yml` 可以写：

```yaml
- insert:
    - id: greeter
      name: '@acme/dsh-greeter'
      config:
        message: Hello from web-team
```

启动时，launcher 把 `cordis.yml` 写成 `[]`，再把 bundle patch 和用户 patch 应用到这个空根。这样 Loader 不会把上一轮已经写回的 rows 与新一轮 bundle `insert` 重复组合。[profile 加载](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L789)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [空根写入](../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L194)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

## 5. Host 如何启动

`runProfile()` 先创建 Profile、RuntimeResolution 和启动参数。`boot()` 再按下面的顺序工作：

```text
new Context
  → 安装 Host Loader
  → prepare 提供环境、包解析和命令行服务
  → 挂载根 Include
  → Include 生成 Host Entries
  → Loader 导入并激活 Fibers
  → loader.await()
  → DSH required-entry audit
  → appReady
```

`RuntimeResolution` 决定 bare package 从哪个目录导入；Cordis Loader 在运行时根据 service topology 决定 Entry 何时激活。[boot](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [RuntimeResolution](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L149)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

Host audit 会检查根 Include 和当前存在且启用的 required rows。可选 row 失败时只警告，required row 失败或等待服务时会撤销 Host 并抛出 `StartupError`。[startup audit](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1153)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

## 6. Web Host 如何准备浏览器访问

### 6.1 从 `--port` 到 listener

运行：

```sh
dsh web --port 8080
```

launcher 把 `['--port', '8080']` 交给 `web-startup`。它发布 `webStartup`，`webserver` 使用这个 service 监听 `127.0.0.1:8080`。`web-runtime` 随后提供 `webApp`，并让 `frontend-static` 准备 HTML。[web-app 子报告](modules/web-app/README.md) · [Web rows](../sources/deepseek-harness/packages/bundle/web-app/cordis.patch.yml#L167)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

这里有三个不同概念：

- **listener**：Host 实际绑定的地址和端口。
- **advertised URL**：告诉用户浏览器应该打开的地址，可能经过代理，与 listener 不同。
- **launch token**：放进终端 URL 的连接认证信息。

Connection 的信任规则由 trusted host 配置与请求信息单独决定。launch token 在终端打印 URL 前加入；普通 `webApp` service 和 `DSH_WEB_URL` 保留不带 token 的 URL。[Web runtime](../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L186)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [URL 发布](../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L218)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

### 6.2 Host 先生成浏览器清单

profile 留在 Host 一侧。Host 的 `modules` row 扫描已有 Client package，生成浏览器启动输入 `WebBootGraph`：

```ts
interface WebBootGraph {
  rev: string
  release?: WebBootRelease
  entries: WebBootEntry[]
  batches: WebBootBatch[]
}
```

`entries` 是浏览器要启动的 package 列表。`batches` 是首次传输 JavaScript 的分组。Host 把 graph、注册队列和脚本注入 HTML。[client-modules 子报告](modules/client-modules/README.md) · [WebBootGraph](../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L94)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

### 6.3 浏览器启动自己的插件树

浏览器收到 HTML 后：

```text
HTML
  → __ModuleLoader__ bootstrap facade
  → ClientModuleSystem
  → browser Context + Loader
  → ClientEntries.start()
  → 每个 Client package 变成一个 browser Entry
  → module import 和 Fiber activation
  → strict Client audit
  → uiRenderer.mount()
```

浏览器和 Host 各自创建 Loader 实例，并在各自的 JavaScript 环境中管理 Context、Entry 和 Fiber。[client-web 子报告](modules/client-web/README.md) · [浏览器 boot](../sources/deepseek-harness/packages/client/web/src/boot-client.ts#L36)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

## 7. 四个不同的 readiness

| 时点 | 含义 |
|---|---|
| Host Loader settled | Host 当前导入和 Fiber 转换已结束。 |
| Host audit passed | required Host rows 已 active。 |
| Web URL published | listener、Connection 和 Web runtime 可用，浏览器可以请求页面。 |
| Browser UI mounted | Client roster 全部 active，renderer 已接管 DOM。 |

终端有 URL 但浏览器仍在启动页，是正常可诊断状态，不表示 Host 的 URL 判断错误。它说明失败发生在 Client bundle、module system、Client service 或 renderer 阶段。

## 8. 失败定位

| 现象 | 先检查 |
|---|---|
| profile 文件或 bundle 失败 | 来源层和 patch 组合。 |
| Host Entry 没有 Fiber | package import 和 RuntimeResolution。 |
| Host Fiber 为 `PENDING` | Host service `inject` 和 provider。 |
| URL 没有打印 | Web 参数、listener、Connection 或 Host required audit。 |
| URL 已打印但页面停在启动页 | `__DSH_BOOT__`、JavaScript bundle、Client Entry 和 service。 |
| 页面显示但请求失败 | Connection token、Cookie、Host/Origin 和 API route。 |

## 9. 哪些变化需要重组或刷新

profile patch、bundle 列表和 home patch 的变化由 DSH HMR 触发 Host profile recomposition。Host 的源码变化可能先逐出模块缓存、停止受影响的 Host plugins，再让 Loader 从新代码重新导入。[重组](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L307)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [DSH HMR](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L925)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

同一 Web release 的 Client graph 可以在打开的页面中同步。不同 release 不混入当前页面，通常需要整页刷新。[Client graph sync](../sources/deepseek-harness/packages/client/modules/src/client/entries.ts#L102)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->

## 10. 验证范围

依据固定版本 TypeScript 源码、包说明和测试断言整理。Web 启动、重组和浏览器端到端测试未运行。[app-boot](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [web-app](../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L186)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> · [client-web](../sources/deepseek-harness/packages/client/web/src/boot.ts#L49)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
