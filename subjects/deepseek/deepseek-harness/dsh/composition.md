# DSH 启动组合：从 profile 到 Host/Client 插件树

本文是一篇跨模块实现报告，研究对象是固定 revision `dsh-v0.2.1-rc.3` 中的 [`dsh`](../sources/deepseek-harness/apps/cli/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> profile 启动路径。它解释一次启动如何穿过 launcher、profile 加载、bundle patch、runtime package resolution、Cordis [Loader](../sources/deepseek-harness/docs/cordis-primer.md#L37)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 Web Client 组合。

读者有两条入口。想配置或排查 profile 的读者，可以先看[启动后的使用后果](#composition-usage)，再沿 [app-cli 用户指南](modules/app-cli/user-guide.md)和 [app-boot 用户指南](modules/app-boot/user-guide.md)下钻；想修改启动机制的读者，应沿全文阅读，再用 app-cli、app-boot 和 client-modules 的实现分析核对设计。

## 目录

- [1. 一条命令在系统里走了多远](#composition-1)
- [2. Profile 是配方，不是成品](#composition-2)
- [3. Patch 如何把来源变成 Loader rows](#composition-3)
- [4. Rows 如何成为经过验证的 Host 应用](#composition-4)
- [5. 不同 surface 如何复用同一套启动机制](#composition-5)
- [6. Web 为什么要启动两棵插件树](#composition-6)
- [7. 失败、重载与关闭](#composition-7)
- [8. 启动路径给用户和消费者的实际规则](#composition-usage)
- [9. 概念地图与模块 handoff](#composition-concepts)

<a id="composition-1"></a>
## 1. 一条命令在系统里走了多远

launcher 通过 [`--profile`](../sources/deepseek-harness/apps/cli/src/args.ts#L168)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 选择组合。以 `dsh --profile web --port 8080` 为例，启动并不存在一份最终 [`cordis.yml`](../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L80)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 等待 Loader 读取。系统按以下顺序构造运行环境：

```text
dsh launcher
→ load profile sources and patch layers
→ create runtime package resolution
→ boot a Cordis Host Context
→ mount root Include and compose rows
→ Loader settles and startup audit decides success
→ Host surface publishes readiness
→ Web Host scans enabled client packages
→ browser creates its own Client Context and Loader tree
```

[`dsh`](../sources/deepseek-harness/apps/cli/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是唯一受支持的 Node 应用 launcher。[`bin.ts`](../sources/deepseek-harness/apps/cli/src/bin.ts#L26)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 读取版本和 argv，再动态加载选中的 profile runner。launcher 只解析自己的参数；第一个不认识的 token 之后的全部内容交给已启动应用。[`parseDshArgs()`](../sources/deepseek-harness/apps/cli/src/args.ts#L146)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 负责这条边界，所以 `dsh --profile web --help` 打印 Web 应用自己的帮助。

这一条路径最重要的不是函数调用数量，而是三种状态停留在不同层：

- profile 和 patch 是磁盘上的来源状态；
- package resolution 和 Loader rows 是装配状态；
- [Context](../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Fiber](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 [Session](../sources/deepseek-harness/packages/core/session/src/index.ts#L522)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是运行状态。

后续失败、重载和用户操作之所以不能使用同一种处理方式，就是因为它们修改的不是同一种状态。

<a id="composition-2"></a>
## 2. Profile 是配方，不是成品

一个 [`Profile`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是 `$DSH_HOME/profiles/<name>` 下的组合来源。它持有有序 [bundle](../sources/deepseek-harness/packages/bundle/README.md#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 列表、profile 依赖和用户 [patch](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。典型目录如下：

```text
$DSH_HOME/profiles/<name>/
├── package.json
├── cordis.patch.yml
├── pnpm-workspace.yaml
└── cordis.yml
```

[`initProfile()`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L262)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 只在文件不存在时创建这些内容。shipped profile 第一次使用时自动初始化；[`--from-default-profile`](../sources/deepseek-harness/apps/cli/src/args.ts#L169)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 可以用 shipped template 替换自定义 profile，[`dsh plugin`](../sources/deepseek-harness/apps/cli/src/args.ts#L187)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 则管理 profile 包。

| Profile | 初始 bundle 顺序 |
|---|---|
| `web` | [`dsh-base`](../sources/deepseek-harness/packages/bundle/base/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->, [`dsh-web-app`](../sources/deepseek-harness/packages/bundle/web-app/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> |
| `headless` | dsh-base, [`dsh-headless`](../sources/deepseek-harness/packages/bundle/headless/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> |
| `sdk` | dsh-base, [`dsh-sdk-app`](../sources/deepseek-harness/packages/bundle/sdk-app/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> |
| `acp` | dsh-base, [`dsh-acp-app`](../sources/deepseek-harness/packages/bundle/acp-app/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> |
| `sdk-minimal` | [`dsh-sdk-minimal`](../sources/deepseek-harness/packages/bundle/sdk-minimal/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> |

`sdk-minimal` 的差异最值得注意：它不是 base 加几处 override，而是单个 bundle 声明完整的 standalone tree。

每次启动前，[`prepareProfile()`](../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L194)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 会把 profile 的 `cordis.yml` 重写为 `[]`。根文件保留下来，是因为 Cordis [Include](../sources/deepseek-harness/vendor/include/src/index.ts#L158)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 需要真实文件和 [`baseUrl`](../sources/deepseek-harness/vendor/include/src/index.ts#L188)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->；把最终 rows 写回它，则会让下一次启动重复插入已经装配过的内容。

**核心洞察：profile 保存“选择与覆盖”，不保存“已经长成的树”。** 这使 bundle 升级、用户覆盖和配置热重载都能重新组合，而不会把某一次运行的产物误当成源配置。

更完整的 profile、runtime resolution、boot 和 recomposition 消费契约见 [app-boot 用户指南](modules/app-boot/user-guide.md)。

<a id="composition-3"></a>
## 3. Patch 如何把来源变成 Loader rows

[`bundlePatchFiles()`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L58)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 [`bundlePatchPaths()`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L73)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 先展开每个 bundle 的 [`dsh.bundle.patch`](../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L69)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。Web bundle 自己就是一个多层来源：主 patch 后接 `standard`、`ptc`、`minimal`、`cordis` 四个 preset patch 文件。[web-app/package.json](../sources/deepseek-harness/packages/bundle/web-app/package.json#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 的顺序决定这些文件的应用顺序。

[`loadProfileDirectory()`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L740)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 按 [`dsh.profile.bundles`](../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L75)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 顺序读取 bundle。package 先由 dsh installation、再由 profile 解析，所以 in-box bundle 不会因为 profile 中存在同名副本而悄悄换实现。[`resolveBundleDir()`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L714)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是这条两段查找的拥有者。

读取失败被局部化在 bundle 边界：无法解析、manifest 不合法、缺少 [`dsh.bundle`](../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L69)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、版本不兼容或 patch 非法，都会跳过该 bundle，并把原因记录到 [`skippedBundles`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L101)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。profile manifest 或用户 patch 出错则使启动失败，因为那已经不是“某个可选来源不可用”。

[`readProfilePatches()`](../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L74)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 把实际层顺序串成一份 list，其中 [`--patch`](../sources/deepseek-harness/apps/cli/src/args.ts#L170)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 属于当前调用：

```text
bundle layers, in dsh.profile.bundles order
→ profile/cordis.patch.yml
→ $DSH_HOME/cordis.patch.yml
→ --patch overlays, in argv order
→ optional telemetry-disable patch
```

最后一项由 [`resolveTelemetryPatch()`](../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L52)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 根据有效树是否包含 [`session-telemetry-otel`](../sources/deepseek-harness/packages/bundle/base/cordis.patch.yml#L218)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 [`DSH_TELEMETRY_DISABLED`](../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L48)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 生成。任何非空值都表示关闭，包括字符串 `0` 和 `false`。

真正应用 list 的是 [`applyEntryPatches()`](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。它把 rows 克隆后逐个执行 patch：

- 无 [`id`](../sources/deepseek-harness/vendor/include/src/index.ts#L130)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 的 [`insert`](../sources/deepseek-harness/vendor/include/src/index.ts#L131)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 把新 rows 追加到根列表。
- 有 id 的 insert 把 rows 追加到目标 [group](../sources/deepseek-harness/vendor/loader/src/config/group.ts#L6)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 的 [`config`](../sources/deepseek-harness/vendor/include/src/index.ts#L134)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。
- 普通 patch 按 id 找目标；[`name`](../sources/deepseek-harness/vendor/include/src/index.ts#L130)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是匹配断言，不匹配就跳过。
- 匹配成功时逐字段覆盖目标；配置字段是普通字段，所以新 `config` 整体替换旧配置，不深合并。
- patch 新插入的 row 立即进入 id 索引，所以后续层可以修改它。

这解释了用户覆盖的实际规则：后层确实优先，但只对 patch 中出现的字段优先。若只想改一个配置键，必须重述整个 `config`，否则省略的键会消失。

[`prepareProfilePatches()`](../sources/deepseek-harness/packages/boot/app-boot/src/compatibility-preflight.ts#L180)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 在导入任何插件前对组合后的 rows 做 DSH 版本准入。拒绝会修改 launcher 这份组合，但不会改写 profile 文件。[`--dump-config`](../sources/deepseek-harness/apps/cli/src/dump-config.ts#L32)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 复用同一 patch 算法，能显示配置结果，却不等于完成了导入和激活审计。

这一段真正的分界是：bundle 读取决定“哪些 patch 来源存在”，patch 应用决定“最终 rows 是什么”。两者都还没有证明插件能启动。

<a id="composition-4"></a>
## 4. Rows 如何成为经过验证的 Host 应用

在加载 rows 前，[`createRuntimeResolution()`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L449)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 建立不可变 package table。[`PluginPackages`](../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts#L60)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 把它安装到 Node 的 [ESM/CommonJS resolution](../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/resolver.ts#L829)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，并为 Harness-owned [Workers](../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/resolver.ts#L1066)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 准备同一份数据。

这解决“同名 package 从哪里 import”的问题，不解决“哪个插件先启动”的问题。Loader 仍通过 [`inject`](../sources/deepseek-harness/docs/cordis-primer.md#L11)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和服务可用性激活 plugin。包里能解析却一直 [`PENDING`](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，通常说明 service 拓扑没有闭合，而不是 package resolution 出错。

[`boot()`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 的顺序是：

```text
create Host Context and Loader
→ run launcher prepare callback
→ mount root Include
→ await Loader settlement
→ audit startup entries
```

prepare callback 在任何 config-tree entry 挂载前放入 [`profileContext`](../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L15)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、冻结的 [launch environment](../sources/deepseek-harness/packages/util/launch-environment/src/index.ts#L37)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[`pluginPackages`](../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts#L19)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 [`cmdlineArgs`](../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L84)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。根 Include 使用固定 [`id: 'include'`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L769)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，并注册 [`cordis:include` 和 `cordis:group`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L743)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> builtins。

Loader settle 之后，[`auditStartupEntries()`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1153)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 才回答“应用是否可用”。optional failure 和 pending service 产生警告，成功的 siblings 继续运行；根 Include 失败或存在且启用的 required row 失败则使启动失败。

[`requiredStartupEntryIds`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L951)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 是 DSH 的应用策略，不是 Cordis Loader 的普遍规则。required id 若根本不在 profile 中，或被显式禁用，就不参与这项检查。

失败时抛出 [`StartupError`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1007)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，并先 dispose 已经启动的 Context。launcher 只有在 root Fiber active、Loader 仍存在且启动期间未被中断时才提交 [readiness](../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L43)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。

**核心洞察：row 顺序主要决定“谁覆盖谁”，service 依赖决定“谁先启动”，startup audit 决定“这棵树能不能算应用”。** 把这三件事分开后，配置错误、依赖等待和 required failure 就不再混成同一种“启动问题”。

每一步的状态所有权和 recomposition 细节见 [app-boot 实现分析](modules/app-boot/implementation.md)。

<a id="composition-5"></a>
## 5. 不同 surface 如何复用同一套启动机制

| Profile | Bundle 栈 | Surface 关键 rows | 与 base 的关系 |
|---|---|---|---|
| `web` | base + web-app（五个 patch 文件） | [web server](../sources/deepseek-harness/packages/host/webserver/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[web runtime](../sources/deepseek-harness/packages/bundle/web-app/src/index.ts#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Remote controllers](../sources/deepseek-harness/packages/api/session-controller/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[browser roster](../sources/deepseek-harness/packages/bundle/web-app/cordis.patch.yml#L221)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[agent preset](../sources/deepseek-harness/packages/preset/agent-preset/src/index.ts#L12)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 重述 surface config，插入 Web Host 和 Client roster，并把部分 agent tools 降到 preset |
| `headless` | base + headless | [one-shot runner](../sources/deepseek-harness/packages/bundle/headless/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 保留核心 Agent，移除 Web server/browser，禁用 interactive credentials 等 |
| `sdk` | base + sdk-app | [SDK JSON-RPC server](../sources/deepseek-harness/packages/sdk/server/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 保留 base，替换应用入口和 stdio transport |
| `acp` | base + acp-app | [ACP stdio bridge](../sources/deepseek-harness/packages/acp/acp/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 保留 base，固定自动化 provider/model |
| `sdk-minimal` | sdk-minimal only | 完整显式 minimal tree、[persistent shell](../sources/deepseek-harness/packages/terminal/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 不继承 base，逐项声明需要的 LLM、Session、Agent、tools 和 filesystem |

Web bundle 是最好的对照。它不只“加一个 UI”：它重述 base 的 surface config，插入 transport 和 Client rows，再把一部分工具从 Host 全局层移到 Session 可选的 preset。因此同一个 patch 可以影响 Host 行为、Client roster，或两者同时影响。

`headless`、`sdk` 和 `acp` 通常仍保留完整 base，只替换应用入口与 transport。`sdk-minimal` 则拥有另一棵完整树，把它解释成“base 的几处差异”会掩盖实际设计。

<a id="composition-6"></a>
## 6. Web 为什么要启动两棵插件树

Web profile 首先启动 Node [Host 树](../sources/deepseek-harness/docs/architecture.md#L49)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。Host 中的 dual-face `modules` row 由 [`@deepseek-ai/dsh-client-modules`](../sources/deepseek-harness/packages/client/modules/src/index.ts#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 的 Node half 实现。它扫描 active Loader entries 中的 [`dsh.client`](../sources/deepseek-harness/packages/client/modules/src/index.ts#L2)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 声明，形成 [`WebBootGraph`](../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L94)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。

Host 把 graph 注入为 [`window.__DSH_BOOT__`](../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L93)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，并同样提供 loader facade 和 `/plugins` bundle route。浏览器加载 graph 后创建自己的 [module system](../sources/deepseek-harness/packages/client/modules/README.md#L12)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Context](../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 Loader tree。[Web boot kernel](../sources/deepseek-harness/packages/client/web/README.md#L12)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 等全量 Client entries settle 后才展示完整 UI。

Host 与 Client 不共享进程内 Context。Client 通过 transport、[Typert Remote](../sources/deepseek-harness/packages/typert/registry/src/service.ts#L496)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和显式事件投影取得 Host 状态。Host 拥有权威业务状态和持久化，[Client models](../sources/deepseek-harness/docs/subsystems/web-client.md#L33)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 保存可重建的本地视图。

编译层也保持分离。Host 和 Client 是两个 [TypeScript aggregate](../sources/deepseek-harness/docs/development.md#L39)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->；两边对同名 Context key 做不同的 [declaration merge](../sources/deepseek-harness/docs/development.md#L47)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，放进同一 Program 会产生冲突。

**核心洞察：Host 决定“哪些 Client plugins 被提供”，浏览器决定“它们如何运行”。** profile patch 地址的是 Host rows；这些 rows 是否 active，会改变扫描出的 Client roster，但不会让 Host service 直接出现在浏览器 Context 中。

Client module graph、bundle route、factory/materialization 和 browser boot 的更细语义见 [client-modules 用户指南](modules/client-modules/user-guide.md)与[实现分析](modules/client-modules/implementation.md)，不在跨模块报告重复展开。

<a id="composition-7"></a>
## 7. 失败、重载与关闭

启动失败首先按发生层分类：

| 层 | 典型失败 | 所有权与结果 |
|---|---|---|
| bundle 来源 | 解析、manifest、bundle 版本、patch 文件 | 跳过该 bundle，保留选择并报告 |
| profile 组合 | profile manifest 或用户 patch 不可读、非法 | 终止启动 |
| row 激活 | import、schema、expression、[`apply()`](../sources/deepseek-harness/docs/cordis-primer.md#L9)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、service 缺失 | optional row 警告；required row 导致 [`StartupError`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1007)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> |
| process | 未吸收的 rejection 或 uncaught exception | fail-loud 诊断并退出 |

进程级失败由 [`installFailLoud()`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L884)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 接管。它先报告原始状态，再给 surface 一个固定时限的 release hook，最后以失败码退出。它不会恢复失败操作，因为只有抛出位置知道哪些状态仍未损坏。

[`dsh-base`](../sources/deepseek-harness/packages/bundle/base/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 默认挂载 [`dsh-hmr`](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L210)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，但 module [`root`](../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L56)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 默认是 `[]`。因此默认重载关注 profile manifest、profile patch 和 home patch，不扫描源码目录。HMR 等待应用 readiness，并与 [Plugin Manager](../sources/deepseek-harness/packages/boot/plugin-manager/README.md#L12)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 共用串行队列。

配置重载会重新读取完整来源，并调用 [`recomposeProfile()`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L307)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->：停止不再出现的 rows，等待 disposal，发布新的 [`RuntimeResolution`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L149)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，应用 generation，重启受影响 entries，再审计激活。非法 live patch 会保留最后一次好的运行树，新的合法修正可以继续应用。

不是所有变化都能无重启生效。host module 被 Node cache 固定、package 移到另一目录、当前运行时不支持 module cache 比较，或打包 runtime 不支持完整替换时，需要重启而不是继续假装 reconfiguration 成功。

正常退出和 SIGTERM/SIGINT 最终汇入 [`ProcessShutdown`](../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L7)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。第一次 signal 开始 graceful disposal，超过 [5 秒](../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L4)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 强制退出；第二次 interrupt 立即升级。SIGTERM 作为 supervisor 停止请求记录 0，SIGINT 记录 130。

<a id="composition-usage"></a>
## 8. 启动路径给用户和消费者的实际规则

即使只使用 DSH、不修改源码，这条跨模块路径也产生了几条必须知道的使用规则。

修改已有 row 时，patch 的 `config` 是整体替换。只写想改的键会把 bundle 原来的其他配置删掉；必须重述完整 config。

选择 bundle、修改 profile patch、修改 home patch 和传入 `--patch` 是不同层级的操作。后三者都改变有效组合，但 profile patch 会持久化在 profile 中，home patch 影响所有 profile，`--patch` 只属于当前调用。

看到 `skippedBundles` 时，不能假定剩余树仍提供所需能力。必需 rows 可能因为 provider 缺失而 pending，最终由 startup audit 拒绝启动。bundle skip 是来源缺失，不是应用已经安全降级。

`--dump-config` 用于查看组合后的 rows；[`--dump-config-schema`](../sources/deepseek-harness/apps/cli/src/args.ts#L172)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 会导入插件读取 schema，只应对可信 profile 使用。两者都不能替代实际启动验证。

这些规则之所以跨模块，是因为用户改的是 profile 文件，影响却经过 patch、runtime resolution、Loader 和 startup audit 才到达最终应用。更完整的嵌入与重载契约见 [app-boot 用户指南](modules/app-boot/user-guide.md)。

<a id="composition-concepts"></a>
## 9. 概念地图与模块 handoff

启动组合的六个核心概念可以放在同一条因果链上理解。

[`Profile`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 选择 bundle 和用户层。bundle 贡献 [patch](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，patch 生成 Loader entry rows。[`RuntimeResolution`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L149)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 决定 rows import 时落到哪里，Loader 决定 rows 何时激活，[`StartupError`](../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1007)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->/required audit 决定整棵树是否构成可用应用。Web Host 再从 active rows 生成 [`WebBootGraph`](../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L94)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，开启浏览器自己的 Client tree。

```text
Profile
  → bundle patch layers
  → effective entry rows
  → RuntimeResolution + Loader
  → Host Context / Fiber tree
  → startup audit
  → Host application
  → WebBootGraph
  → Client Context / Loader tree
```

模块 handoff 目前是：

- [app-cli](modules/app-cli/)：参数所有权、mode dispatch、profile runner、process lifecycle 和 package management。
- [app-boot](modules/app-boot/)：profile 加载、patch list、runtime resolution、boot admission、startup audit 和 recomposition。
- [client-modules](modules/client-modules/)：Host graph、bundle route 和 browser module system。
- Cordis Include/Loader 由已有的 [Cordis 用户指南](../cordis/user-guide.md)和 [实现分析](../cordis/implementation.md)承接。

这四项覆盖了当前启动路线的主要概念。若后续启动路径加入新的 load-bearing module，必须先补其 user/implementation 报告并更新[模块索引](modules/README.md)，再宣称这篇 cross-module 报告完成新阶段。

源码阅读顺序：

1. [app-cli 实现分析](modules/app-cli/implementation.md)：launcher 和 process carrier。
2. [app-boot 实现分析](modules/app-boot/implementation.md)：profile、patch、resolution、boot 和 recomposition。
3. [`web-app/cordis.patch.yml`](../sources/deepseek-harness/packages/bundle/web-app/cordis.patch.yml#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->：surface rows 和 Client roster。
4. [client-modules 实现分析](modules/client-modules/implementation.md)：Host graph 到 browser boot。

本文依据 pinned source 和现有测试断言整理，没有运行 DSH 测试。pinned source 没有 `node_modules` 或构建产物；需要执行验证时，应通过 doctidex Worktree 运行 app-boot 和 Web profile 的对应测试。
