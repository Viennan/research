# DSH 子模块报告

本目录承载 [DSH 系统组合与启动](../composition-and-startup.md)涉及的 DSH 子模块研究。所有报告固定在同一 revision `dsh-v0.2.1-rc.3`，并由系统报告在对应模块首次实质出现处链接。

## 报告层级

| 顺序 | 子模块 | 拥有的问题 |
|---|---|---|
| 1 | [app-cli](app-cli/README.md) | argv 所有权、profile invocation、environment/command-line/exit/readiness 启动事实与 process shutdown。 |
| 2 | [app-boot](app-boot/README.md) | Profile、bundle layer、patch 组合、RuntimeResolution、Host boot audit 与重组合。 |
| 3 | [web-app](web-app/README.md) | Web 参数、Host 监听器、Connection、URL 与 Web Host readiness。 |
| 4 | [client-modules](client-modules/README.md) | Host 如何生成浏览器的 JavaScript 清单，以及浏览器如何取得这些代码。 |
| 5 | [client-web](client-web/README.md) | 浏览器页面如何启动 Client plugins、显示启动失败并交给 UI renderer。 |

## 共享前置

这些模块共享 Loader、Include、Context、Fiber、effect 和依赖激活的语义。[Cordis Loader](../../cordis/loader.md) · [Cordis 核心运行时](../../cordis/modules/core/plugin-lifecycle.md)

<a id="web-basics"></a>
## 先建立 Web 的基本画面

DSH Web 启动涉及两个运行环境。它们通过网络请求和一份启动清单交接信息。

| 名称 | 初学者可以把它理解为 | 负责什么 |
|---|---|---|
| **Host** | 运行 `dsh web` 的 Node.js 进程 | 读取 profile 文件，启动插件，打开 HTTP/HTTPS 端口，返回 HTML 和 JavaScript 文件。 |
| **浏览器页面** | Chrome、Firefox 等打开的页面 | 请求 Host 的 URL，下载 HTML/JavaScript，创建页面内的 Client plugin tree，最后显示界面。 |
| **Web server / listener** | Host 上等待网络请求的端口 | 接收浏览器请求，例如 `127.0.0.1:3080`。 |
| **URL** | 浏览器访问 Host 的地址 | 例如 `http://127.0.0.1:3080/`。带启动 token 的 URL 还包含一次连接认证信息。 |
| **HTML** | 描述页面结构的文本 | 浏览器读取后建立页面元素的 DOM 对象树。 |
| **DOM** | 浏览器内存中的页面元素对象树 | JavaScript 和 UI renderer 可以读取或更新它。 |
| **JavaScript bundle** | 发送给浏览器的一份 JavaScript 文件 | 可以包含一个或多个 Client package 的 module。浏览器先下载文件，再按需执行其中的代码。 |
| **module** | 可按名称导入的代码单元 | DSH 模块系统根据导入名称找到代码并执行。 |
| **Client plugin** | 在浏览器页面内运行的 Cordis plugin | 注册浏览器端服务、页面数据和 UI 扩展。页面启动输入由 Host 通过 HTML 和启动清单提供。 |

浏览器访问 Host 时先发出 HTTP 请求，Host 通过监听器接收请求并返回 HTML 或 JavaScript 等内容。HTML 到达后，浏览器建立 DOM；JavaScript 随后可以读取和更新 DOM。下载 bundle 让代码到达页面，导入 module 时才会执行其中的代码。

可以先记住这条路线：

```text
profile files
  → Host plugins
  → web server + HTML + JavaScript bundle
  → browser module system
  → browser Client plugins
  → UI renderer
```

Host 与浏览器分别创建自己的 Loader tree。两棵树遵循相同的 Cordis 设计，各自持有 Context、Fiber 和运行时对象。

<a id="shared-vocabulary"></a>
## 共享术语

这些词在 DSH 启动路径中频繁出现：

| 术语 | 含义 |
|---|---|
| **patch** | 对配置项进行插入、覆盖或禁用的一条操作。 |
| **layer** | 一个来源贡献的一组有序 patch，例如一个 bundle 或用户 patch 文件。 |
| **row** | 一条 `EntryOptions` 配置记录。它描述要加载哪个 plugin，还没有成为运行中的 Fiber。 |
| **Host Entry** | Host Loader 根据 row 创建的运行记录。 |
| **Client Entry** | 浏览器 Loader 根据 `WebBootGraph` 中的一项创建的运行记录。 |
| **bundle** | 一份可被 profile 选中的配置层包。它通过 `dsh.bundle.patch` 贡献 Host rows。 |
| **JavaScript bundle** | 面向浏览器的代码传输文件。profile bundle 则是 Host 的配置层来源。 |
| **module** | JavaScript 可以导入的代码单元。一个 bundle 文件可以包含许多 module。 |
| **factory** | 浏览器模块系统保存的“如何创建某个 module”的函数。首次导入 module 时，模块系统执行 factory 并缓存结果。 |
| **HTML** | 描述页面内容和结构的文本。浏览器读取 HTML 后创建页面元素。 |
| **DOM** | 浏览器中代表页面元素的对象树。DOM mount point 是 HTML 预留给应用界面的根元素。 |
| **WebBootGraph** | Host 生成并交给浏览器的启动清单，记录 Client packages、代码 URL、版本和加载批次。 |
| **roster** | `WebBootGraph.entries`，即这次页面应该启动的 Client package 列表。 |
| **readiness** | 某一层已经达到它承诺的可用状态。Host URL ready 表示浏览器可以请求页面；浏览器 UI ready 表示 renderer 已挂载界面。 |
| **generation** | 一次不可变的组合快照，例如 RuntimeResolution 或 WebBootGraph。 |

## 阅读路径

第一次阅读时，建议按下面顺序：

```text
composition-and-startup
  → app-cli / app-boot
  → web-app
  → client-modules
  → client-web
```

前两篇解释 Host 如何产生配置和插件树。后三篇再解释 Host 如何提供 Web 服务、交给浏览器清单，以及浏览器如何完成自己的启动。
