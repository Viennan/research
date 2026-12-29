# web-app：Host 如何把 `dsh web` 变成浏览器可以访问的服务

研究版本 `dsh-v0.2.1-rc.3`。[组合与启动](../../composition-and-startup.md) · [app-cli](../app-cli/README.md) · [client-modules](../client-modules/README.md)

本文先解释 Web 的基本参与者，再解释源码中的服务。这里的 Web Host 是运行 `dsh web` 的 Node.js 进程。浏览器访问 Host 提供的 URL 时，会发送 HTTP 请求；Host 接收请求并返回页面或 JavaScript 文件。HTML 描述页面结构，浏览器把它转换成 DOM（页面元素的对象树），再由 JavaScript 启动 Client plugins 和 UI。[Web 基本概念](../README.md#web-basics) · [Web bundle 配置](../../../sources/deepseek-harness/packages/bundle/web-app/cordis.patch.yml#L167)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 1. 浏览器和 Host 各自负责什么

```text
命令行
  → Host 解析参数并启动监听器
  → Host 打印 URL
  → 浏览器请求 URL
  → Host 返回 HTML / JavaScript
  → 浏览器启动 Client plugins
  → 浏览器显示 UI
```

| 对象 | 运行位置 | 在本模块中的作用 |
|---|---|---|
| `web-startup` | Host | 读取 `--port`、`--host`、TLS 和公开 URL 等参数。 |
| `webStartup` | Host Context service | 保存这次启动的 Web 参数，供其他 Host plugins 注入。 |
| `webserver` | Host | 打开端口并提供 `webServer` service。 |
| `connection` | Host | 检查请求来源和启动 token，保护 HTTP/RPC 连接。 |
| `web-runtime` | Host | 计算对外公布的 URL，提供 `webApp`，并安排页面文件返回。 |
| `client-modules` | Host + browser | Host 生成浏览器清单，浏览器取得并执行 JavaScript。 |

profile 文件由 Host 读取；浏览器通过 HTTP/HTTPS 接收 Host 返回的页面、脚本和数据。

## 2. 从命令行参数得到 `webStartup`

运行：

```sh
dsh web --port 8080
```

launcher 把 `--port 8080` 交给 Web profile。`web-startup` 读取后发布：

```ts
interface WebStartupValues {
  openBrowser: boolean
  host?: string
  port?: number
  publicUrl?: string
  trustedHosts: string[]
  tls?: TlsConfig
}
```

[参数类型](../../../sources/deepseek-harness/packages/bundle/web-app/src/startup.ts#L25)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [参数解析](../../../sources/deepseek-harness/packages/bundle/web-app/src/startup.ts#L84)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

`webStartup` 保存这次启动的 Host 参数。它的默认值由使用它的 row 决定：

```yaml
- id: webserver
  name: '@deepseek-ai/dsh-host-webserver'
  inject: [webStartup]
  config:
    host: !!js ctx.webStartup.host ?? '127.0.0.1'
    port: !!js ctx.webStartup.port ?? 3080
```

因此 `--port 8080` 最终会让 Host 监听 `127.0.0.1:8080`。如果参数不合法，`web-startup` 请求 `appExit`，不会发布 `webStartup`，依赖它的 rows 也不会开始监听。[startup plugin](../../../sources/deepseek-harness/packages/bundle/web-app/src/startup.ts#L16)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 3. 三个容易混淆的 Web 概念

### 3.1 listener 是 Host 正在监听的地址

`host` 和 `port` 决定 Host 绑定哪个网络接口。默认通常是 `127.0.0.1:3080`。浏览器只有在这个 listener 成功打开后，才可能建立连接。`webServer` 表示这个 listener 已经可用，并提供 `getOrigin()` 等能力。

### 3.2 advertised URL 是告诉用户去哪里的地址

Host 监听地址和用户看到的地址可能不同。例如 Host 监听本机端口，但反向代理让用户从 `https://example.test/dsh/` 访问。`webApp.getAdvertisedUrl()` 返回配置的 `publicUrl`，没有配置时返回 listener 自己的 origin。origin 是协议、主机名和端口组成的基础地址，例如 `http://127.0.0.1:3080`。[`WebApp`](../../../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L30)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [创建 `webApp`](../../../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L186)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

`publicUrl` 只是对外公布的地址，不会自动把该主机加入 Connection 的信任列表。每个浏览器请求都带有请求目标主机信息（Host）和发起页面的来源信息（Origin）。Connection 检查这些值是否符合 loopback、监听主机或 `trustedHosts` 规则。

### 3.3 启动 token 是连接认证信息

终端显示的 `dsh web:` URL 会在公布前调用 `connection.authenticatedUrl(webUrl)`，因此它带有启动 token。`webApp.getAdvertisedUrl()` 和 `DSH_WEB_URL` 保持干净，不包含 token。[URL 发布](../../../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L218)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 4. Web rows 如何组成服务链

Web bundle 的 patch 把普通 Loader rows 连接成下面的服务关系：

```text
cmdlineArgs
  → web-startup
  → webStartup
  → webserver
  → webServer
  → web-runtime
  → webApp
  → frontend-static

webStartup
  → connection
  → HTTP/RPC 请求认证
```

row 的文件顺序不是激活顺序。`inject` 表达依赖，服务真正可用后，Cordis 才激活消费者。[Web rows](../../../sources/deepseek-harness/packages/bundle/web-app/cordis.patch.yml#L167)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

`frontend-static` 负责把构建好的 `index.html` 交给 Web server。`client-modules` 通过 Web server 的页面注入事件，把浏览器需要的启动脚本和 `__DSH_BOOT__` 清单放进 HTML。这里的 HTML 是浏览器首先收到的页面文件，JavaScript 会在页面加载过程中继续请求或执行。[静态页面插件](../../../sources/deepseek-harness/packages/host/frontend-static/src/index.ts#L24)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 5. 一次 `dsh web --port 8080` 的完整过程

### 5.1 Host 端

```text
dsh web --port 8080
→ launcher 保存 ['--port', '8080']
→ web-startup 发布 webStartup
→ webserver 监听 127.0.0.1:8080
→ web-runtime 提供 webApp
→ frontend-static 准备 index.html
→ client-modules 生成浏览器启动清单
→ connection 和 required Host rows 就绪
→ 打印 dsh web URL
```

`web-runtime` 不会只因为自己的 `apply()` 执行完就打印 URL。它会等待 Loader 当前工作结算，执行 Host required-entry audit，再确认 `webServer` 和 `connection` 仍存在。[readiness 实现](../../../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L218)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 5.2 浏览器端

用户在浏览器打开 URL 后，浏览器请求 HTML。HTML 中的脚本依次建立 module system、读取 `__DSH_BOOT__`、加载 Client bundles，并在页面内创建另一个 Cordis Loader。这个过程由 [client-modules](../client-modules/README.md) 和 [client-web](../client-web/README.md) 负责。

所以终端出现 URL 只表示 Host 可以接受请求。它不表示浏览器已经下载全部 JavaScript，也不表示 UI 已经显示。

## 6. Web readiness 的四个时点

| 时点 | 表示什么 | 仍可能发生什么 |
|---|---|---|
| Host Loader settled | 当前 Host 插件的导入和生命周期任务已结算 | required audit 仍可能失败。 |
| Host required audit passed | 必需 Host rows 已 active | 浏览器还没有请求页面。 |
| Web URL published | listener、Connection 和 Web runtime 已可用 | 浏览器 Client plugins 还未启动。 |
| Browser renderer mounted | 浏览器 Client roster 已 active，UI renderer 接管 DOM | 页面运行期仍可能发生插件更新或请求失败。 |

把这四个时点都叫“ready”会隐藏失败发生在哪一层。

## 7. 失败时先看哪一层

| 现象 | 应检查 |
|---|---|
| 参数错误、URL 不打印 | `web-startup` 的参数校验和 `appExit`。 |
| 端口绑定失败 | `webServer` 是否出现，TLS 文件是否可读。 |
| URL 已打印，浏览器无法连接 | listener 地址、Connection 的 Host/Origin 检查、`trustedHosts` 和代理配置。 |
| 页面能打开但停在启动页 | `__DSH_BOOT__`、Client bundle 导入、Client Entry 是否 `ACTIVE`。 |
| 页面显示但接口请求失败 | Connection token、Cookie、Host/Origin 和 API route。 |

## 8. 源码与验证

本文依据固定版本源码、包说明与测试断言整理。Web 端到端测试未运行。[Web startup](../../../sources/deepseek-harness/packages/bundle/web-app/src/startup.ts#L84)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Web runtime](../../../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L186)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Web 配置](../../../sources/deepseek-harness/packages/bundle/web-app/cordis.patch.yml#L167)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->
