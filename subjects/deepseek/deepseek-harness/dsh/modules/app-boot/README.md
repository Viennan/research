# app-boot：profile 来源如何成为经过审计的 Host 树

研究版本 `dsh-v0.2.1-rc.3`。[组合与启动](../../composition-and-startup.md) · [app-cli](../app-cli/README.md) · [Cordis Loader](../../../cordis/loader.md)

首次阅读 Web 或浏览器术语时，可先看[基本概念说明](../README.md#web-basics)。

## 1. 从 profile 来源到可用的 Host

app-boot 读取 profile，确定模块来源与配置，再让 Loader 运行插件。profile 文件非法时启动中止，单个 bundle 加载失败时记录原因并继续读取其余 bundle。挂载后，Host 审计决定是否接受当前插件树。[来源加载](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L740)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [启动审计](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1153)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

| 入口 | 输入与结果 |
|---|---|
| `loadProfile()` | 给定名称、home 和安装入口，按需初始化模板并返回 `Profile`。 [profile 加载](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L789)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |
| `createRuntimeResolution()` | 给定安装入口和可选 `Profile`，返回模块解析快照。 [模块解析](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L449)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |
| `boot()` | 给定根配置、patch 和可选 `prepare`，启动 Loader，运行准备回调，挂载并审计。 [Host 启动](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |
| `recomposeProfile()` / `reconcileProfilePatches()` | 对运行中的树应用新 patch。前者也计算和发布可接受的模块解析变更。 [运行期重组](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L307)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |

### 1.1 配置项如何进入 Loader

源码注释和本文中的 **row** 是一个工作术语，指有序 entry list 中的一条 [`EntryOptions`](../../../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L10)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 记录：

```ts
interface EntryOptions {
  id: string
  name: string
  config?: unknown
  group?: boolean | null
  disabled?: boolean | null
  inject?: Inject | null
  isolate?: Dict<true | string> | null
}
```

row 是配置/装配数据，不是 Loader 的运行时 [`Entry`](../../../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L43)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，也不是 [`Fiber`](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。生命周期是：

```text
PatchOptions 变换 rows
→ Include 把有效 EntryOptions[] 写入 EntryTree
→ Loader 按 row id 创建或更新 Entry
→ 已导入插件获得 Fiber 与服务
```

因此 “effective rows” 只覆盖前半段：patch composition 已完成，但 import 和 activation 还未发生。

## 2. Profile 记录目录、bundle 和用户覆盖

### 2.1 `ProfileManifest` 与 `Profile`

[`ProfileManifest`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L49)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是 `package.json` 的结构子集，核心字段是 `dependencies`/`peerDependencies` 与 [`dsh.profile.bundles`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L746)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。

[`Profile`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是加载后的来源对象：

```ts
interface Profile {
  name: string
  // profile 目录 basename；诊断和 profileContext 的身份。

  dir: string
  // 绝对目录；root Include 的解析锚点。

  layers: ProfileLayer[]
  // 成功解析的 bundle 层，保持选择顺序。

  patchPath: string
  // 用户 patch 文件位置，不随某次应用结果改变。

  patches: PatchOptions[]
  // 当前读取到的 profile 用户层。

  skippedBundles: SkippedBundle[]
  // 未贡献 layer 的选择项及原因。
}
```

每次装配都依据这些来源重新生成 `EntryOptions[]`。

### 2.2 Profile 自己的 `node_modules` 在哪里

`dsh plugin --profile <name> add …` 在 `$DSH_HOME/profiles/<name>/` 执行 pnpm。该项目的 `pnpm-workspace.yaml` 设定 hoisted 安装布局和 peer 安装策略。已安装的直接依赖进入 `localPackageNames`，解析这些名字时优先走 profile 项目中的真实 `node_modules`。匹配解析快照的包可由逻辑父路径 `$DSH_HOME/profiles/node_modules` 拦截解析。[安装布局与本地包](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [解析拦截](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/resolver.ts)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 2.3 `ProfileLayer`

[`ProfileLayer`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L77)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 表示一个 bundle 对组合的贡献：

```ts
interface ProfileLayer {
  packageName: string
  packageDir: string
  patchPaths: readonly string[]
  patches: PatchOptions[]
}
```

`packageName` 是 profile 选择的身份；`packageDir` 是安装解析结果；`patchPaths` 保留 bundle manifest 声明的顺序；`patches` 是这些文件解析后的列表。bundle patch 文件可以包含多个顶层 patch，因此 `ProfileLayer` 不是一条 row。

### 2.4 `SkippedBundle`

[`SkippedBundle`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L105)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 只包含 `packageName` 和 `reason`。这不是第四种运行时状态，而是来源诊断：该 bundle 的 layer 缺失，profile 中的选择没有被删除。

[`loadProfileDirectory()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L740)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 捕获单 bundle 的解析、manifest、版本兼容和 patch-loading 错误。profile manifest 错误和用户 patch 错误不在这个 catch 内，因此它们是启动级配置错误。

## 3. `loadProfile()`/`readProfilePatches()`：从 profile 文件到有效 rows

CLI 经 `prepareProfile()` 调用 `loadProfile()`，随后用 `readProfilePatches()` 拿到本次启动的 patch 列表。已有配置目录的应用可从 `loadProfileDirectory()` 开始。[CLI 准备](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L194)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [展开 patch](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L74)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 3.1 `loadProfile()` 拥有 profile 初始化与加载

launcher 的常规路径调用 [`loadProfile()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L789)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。缺失的 shipped profile 先初始化；已有 profile 先规范化，再加载目录：

```ts
export function loadProfile(
  binName: string, name: string, installAnchor: string, home = resolveDshHome(),
  options: { userLayer?: boolean } = {},
): Profile {
  const dir = resolveProfileDir(name, home)
  if (!existsSync(join(dir, 'package.json'))) {
    const template = PROFILE_TEMPLATES[name]
    if (template === undefined) throw new Error(/* actionable profile error */)

    // shipped profile 首次使用时创建 package project。
    initProfile(dir, template.bundles)
  }

  // 旧 link projection 和旧 shipped bundle tuple 在 layer 加载前规范化。
  removeLinkProjections(dir)
  normalizeShippedProfile(name, dir, readProfileManifest(binName, dir))
  return loadProfileDirectory(binName, dir, installAnchor, options)
}
```

副作用和返回结果都属于 public contract。`loadProfile()` 可能创建文件并重写过期的 shipped bundle tuple；最终 `Profile` 包含成功 layers、profile user patch 和 `skippedBundles` 诊断。application-owned profile 直接调用 [`loadProfileDirectory()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L740)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，因为初始化和生命周期属于 application。

### 3.2 `loadProfileDirectory()` 为每个 bundle 到达 `resolveBundleDir()`

`dsh.profile.bundles` 在 `loadProfileDirectory()` 中变成 layers。缩减后的实现展示了每个 bundle 周围的错误边界：

```ts
const manifest = dropRetiredBundles(dir, readProfileManifest(binName, dir))
for (const packageName of manifest.dsh?.profile?.bundles ?? []) {
  try {
    // 先查 installation anchor，再查 profile package 目录。
    const packageDir = resolveBundleDir(binName, packageName, installAnchor, dir)
    const bundleManifest = readProfileManifest(binName, packageDir)
    const bundle = bundleManifest.dsh?.bundle
    if (bundle === undefined) throw new Error(/* not a bundle */)

    // bundle 失败只跳过该 layer；profile/user 错误仍使整个加载失败。
    const patchPaths = bundlePatchPaths(packageDir, bundle)
    const patches = patchPaths.flatMap(path => loadOverlayPatches(binName, path))
    layers.push({ packageName, packageDir, patchPaths, patches })
  } catch (error) {
    skippedBundles.push({ packageName, reason: String(error) })
  }
}
```

[`resolveBundleDir()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L714)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 从 launcher 的 installation anchor 查找 bundle，再回退到 profile 自己的 `node_modules`。第一个命中获胜。这样 `dsh-base`、`dsh-web-app` 等随运行版本交付的 bundle 不会被 profile 中的同名副本悄悄替换。

对每个成功 bundle，[`bundlePatchPaths()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L73)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 把 `dsh.bundle.patch` 展开为绝对路径，随后 [`loadOverlayPatches()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L540)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 解析每个顶层数组。

### 3.3 五个来源依次应用

[`readProfilePatches()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L74)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的顺序是：

```text
bundle layers in Profile.layers order
→ Profile.patches
→ $DSH_HOME/cordis.patch.yml
→ ProfileContext.overlays from --patch
→ derived telemetry-disable patch
```

`ProfileContext` 保存启动级位置和覆盖，而不是 Loader rows：

```ts
interface ProfileContext {
  name: string
  packageManager?: ProfilePnpmInvocation
  dir: string
  patchPath: string
  installAnchor: string
  cwd: string
  home: string
  startedBundles: readonly string[]
  overlays: readonly PatchOptions[]
  telemetryDisabledEnv?: string
}
```

它由 [app-cli](../app-cli/README.md)的 `runProfile()` 构造并提供给 Host。

### 3.4 Patch 是 row identity 上的字段变换

app-boot 不自带另一套 patch merge。它使用 Cordis Include 的 [`applyEntryPatches()`](../../../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：

- 无 `id` 的 `insert` 追加到根；
- 有 `id` 的 `insert` 追加到目标 group；
- 普通 patch 用 `id` 找 row；
- 可选 `name` 是匹配断言；
- 其余字段逐字段覆盖；
- `config` 是普通字段，因此替换整个 config；
- 新插入 row 立即进入索引，后续 patch 可以继续修改。

这使层顺序有意义，同时避免文本级 YAML merge 的歧义。

### 3.5 Compatibility admission 发生在导入前

[`prepareProfilePatches()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/compatibility-preflight.ts#L171)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 先把完整 patch composition 应用到空根，得到 rows，再由 [`prepareProfileEntries()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/compatibility-preflight.ts#L63)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 做 DSH requirement admission。

检查发生在插件导入前。发现不兼容时，预检只在本次启动使用的配置副本里标记 `disabled: true`，不改 profile 文件或 bundle manifest。模块无法解析时则留给 Loader 报告导入错误。

对配置中直接列出的 Group，预检会逐项检查子配置。某个子项不兼容时只禁用该子项，Group 保留，兼容的兄弟项仍可加载。例如下面的 `allowed` 会加载，`denied` 会被禁用。

```yaml
- id: extensions
  name: cordis:group
  group: true
  config:
    - id: allowed
      name: '@acme/compatible-plugin'
    - id: denied
      name: '@acme/incompatible-plugin'
```

`cordis:include` 的 row 把文件路径和可选覆盖放在自己的 `config` 中。被引用文件本身是顶层 entry list，子项不是写在这个 `config` 里。下面展示根配置、被引用文件和它再引用的文件。[`Include.Config`](../../../sources/deepseek-harness/vendor/include/src/index.ts#L143)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

`$DSH_HOME/profiles/web/cordis.patch.yml`：

```yaml
- insert:
    - id: web-plugins
      name: cordis:include
      config:
        path: ./includes/web-plugins.yml
```

`$DSH_HOME/profiles/web/includes/web-plugins.yml`：

```yaml
- id: formatter
  name: '@acme/dsh-formatter'

- id: legacy-plugins
  name: cordis:include
  config:
    path: ./legacy-plugins.yml
```

`$DSH_HOME/profiles/web/includes/legacy-plugins.yml`：

```yaml
- id: legacy-adapter
  name: '@acme/dsh-legacy-adapter'
```

profile patch 插入的 `web-plugins` row 由根 Include 挂载，所以 `./includes/web-plugins.yml` 相对于 profile 根目录 `profiles/web/`。第二层的 `./legacy-plugins.yml` 则相对于 `web-plugins.yml` 所在目录，即 `profiles/web/includes/`。Include 会把被加载文件的目录设为子树解析基准。[Include 路径与 baseUrl](../../../sources/deepseek-harness/vendor/include/src/index.ts#L178)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

兼容性预检只静态扫描字面 `.yml`、`.yaml` 或 `.json` 路径：读取并解析 entry list，应用该 Include 自己的 `patches`，再递归检查结果。若文件不存在但配置带有 `initial`，则检查 `initial`。动态路径或无法解析为 entry list 的内容没有预检结论，后续交给实际 Include 加载路径处理。

假设 `legacy-adapter` 的 package manifest 声明了不兼容的 DSH 要求。递归扫描会发现它，但 Include 启动时仍会自行读取原文件。预检既不会改写文件，也不会把修改过的内存副本传给 Include，因此只能禁用根配置中的整个 `web-plugins` row，`formatter` 也随之不加载。其他独立的 Include 不受影响。

这一区别由测试分别验证：Group 保留兼容兄弟项，含不兼容项的静态 Include 整体跳过。[Group 与 Include 预检用例](../../../sources/deepseek-harness/packages/boot/app-boot/tests/compatibility-preflight.spec.ts#L138)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 4. `createRuntimeResolution()` 确定模块来源

app-cli 在 `boot()` 到达 root Include 之前，从 [`composeProfile()`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L224)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 调用这个 operation。它刻意独立于 profile row parsing：输入是已经加载的 `Profile`、installation anchor 与 Harness home，输出是不可变 package 表。

[`RuntimeResolution`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的字段：

```ts
interface RuntimeResolution {
  profilesDir: string
  profileDir?: string
  localPackageNames: readonly string[]
  entries: readonly RuntimeResolutionEntry[]
  linkedRoots: readonly LinkedRoot[]
}

interface RuntimeResolutionEntry {
  name: string
  packageDir: string
  version: string | undefined
  declarer: string
  scope: 'installation' | 'profile'
}
```

[`createRuntimeResolution()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L449)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 从 installation manifest 做依赖与 peer 的广度优先遍历，再补充 selected-profile bundle closure 和 profile local packages。先解析到的同名 package 获胜。

[`PluginPackages`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts#L60)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 把 resolution 安装到 Node 的 ESM/CommonJS resolver，并为 Harness-owned Workers 注册同一 generation。它不创建 fallback symlink；profile local package 与 installation mapping 的优先级由 resolver 表表达。

这张图只回答“同一个 bare specifier 从哪个 package 读取”。它不回答插件何时 active。服务依赖和 pending 状态属于 Loader。

## 5. `boot()` 挂载并审计 Host

### 5.1 根 Include

[`mountRootInclude()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L731)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 注册 `cordis:include` 和 `cordis:group` builtins，创建固定 `id: 'include'` 的 root row，并把 compatibility-prepared patches 放到 `Include.Config.patches`。

根文件通常是 `[]`。Include 读取文件并应用 patches，得到自己的 EntryTree。root Include 是 app glue，不是 profile 选择的一行；因此它失败始终是 startup failure。

### 5.2 Host 准备、挂载与结算

`boot()` 在 Loader 安装后执行 launcher 的 `prepare()`，确保插件导入时可以读取环境、模块解析和产品参数。根 Include 挂载后，Loader 先等待本轮工作结算，DSH 再判定是否接受这棵树。[缩减摘录](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

```ts
let stage = 'host preparation failed'
try {
  ctx.baseUrl = pathToFileURL(dirname(absoluteConfigPath)).href + '/'
  await ctx.plugin(Loader)
  await prepare?.(ctx)

  // 越过此赋值后，失败属于 config rows，而不是 Host setup。
  stage = 'plugin tree failed to load'
  await mountRootInclude(ctx, absoluteConfigPath, patches, bareModuleBaseUrl, binName)

  // 产品可能提前退出，并在 settle 期间 dispose 这棵树。
  await ctx.get('loader')?.await()
  if (ctx.get('loader') === undefined) return ctx

  // settle 不等于接受：在此执行 DSH required-entry 策略。
  await auditStartupEntries(ctx, binName)
  return ctx
} catch (cause) {
  await ctx.fiber.dispose()
  // StartupError 保留激活元数据；其他失败补上当前阶段标签。
  throw cause
}
```

`loader.await()` 等待树中尚未完成的 Entry 导入任务和 Fiber 生命周期转换，并在任务结束后重新检查整个嵌套树。Provider 与 consumer 都属于这棵树时，即使 consumer row 排在前面，provider 激活也会通知 consumer；consumer 新启动的 Fiber 转换会进入下一轮等待。因此普通 row 顺序不会让 Loader 在 provider 仍加载时提前结束。[EntryTree.await()](../../../sources/deepseek-harness/vendor/loader/src/config/tree.ts#L35)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [provider 状态变化通知依赖者](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L581)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [consumer row 先于 provider 的用例](../../../sources/deepseek-harness/packages/boot/app-boot/tests/user-patches.spec.ts#L205)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

如果产品提前退出并撤销 Loader，`boot()` 直接返回当时的 Context。仍挂载的树才经过启动审计。[提前退出检查](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1233)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 5.3 启动审计

[`auditStartupEntries()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1153)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 通过 [`inactiveEntries()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1042)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 收集所有：

- import failure；
- disabled expression failure；
- failed Fiber；
- pending service；
- 其他非 active state。

[`requiredStartupEntryIds`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L951)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 定义跨 surface 的应用策略。root Include 和存在且启用的 required row 必须 active；缺失或显式禁用的 required id 不影响判断。

必需项失败时，审计构造 `StartupError`，汇总所有未激活项及其失败原因。`boot()` 撤销 Host 后补上配置路径和启动日志，再抛出该错误。只有可选项失败时，审计发出警告，已激活的插件继续运行。[审计结果](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1153)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [清理与日志](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1238)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

有一个较窄的异步竞态需要区分。`inactiveEntries()` 按 Entry 逐项收集状态；遇到无 Fiber 或失败 Fiber 时会异步读取导入错误或启动错误。若某个 required Entry 已被记录为 `PENDING`，随后外部且不受 Loader 跟踪的异步工作在收集期间提供了服务，审计不会回头刷新先前记录的状态，仍可能用旧的 pending 结果抛出 `StartupError`。服务若只在审计完成后才发布，则 required Entry 启动失败符合当前准入规则。此竞态不由同一 Loader 树内的普通 row 顺序触发，相关用例覆盖了 consumer-first 加载和 required pending 拒绝，未覆盖审计期间的外部服务发布。[状态收集](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1042)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [required pending 用例](../../../sources/deepseek-harness/packages/boot/app-boot/tests/app-boot.spec.ts#L819)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 6. 具体案例：一个 optional greeter 与 pending provider

假设 profile patch 插入：

```yaml
- insert:
    - id: greeter
      name: '@acme/dsh-greeter'
      inject: [translator]
      config: {}
```

`greeter` package 在 runtime resolution 中可解析，模块也可 import。如果 `translator` service 从未出现：

```text
package topology: resolved
module import: success
Fiber: PENDING
missing service: translator
startup audit: optional warning
```

以后另一个 provider row 发布 `translator`，Cordis 会让 greeter 重新满足依赖并 active。如果把 greeter 改成 required id，startup audit 会在 settle 后失败并 dispose Host。

同一路径也能区分 package failure：

```text
package topology miss → module import error → Entry without Fiber
package success + missing service → Fiber PENDING
```

两者都不能用“插件配置错了”笼统概括。

## 7. `recomposeProfile()` 更新运行中的 profile

[`recomposeProfile()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L289)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是 DSH profile 装配层的重组操作。它本身不调用 Cordis 的 `ctx.hmr`、`hmr/reload` 或源码模块替换 API，而是通过根 Include 的 Loader `Entry.update()` 应用完整有序 patch，再由 Loader 更新子 Entry、停止旧 Fiber、启动新 Fiber 并结算。[重组实现](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L386)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [Loader Entry.update()](../../../sources/deepseek-harness/vendor/loader/src/config/entry.ts#L117)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

profile patch 或 bundle manifest 的文件监听由 DSH 自己的 `@deepseek-ai/dsh-hmr` 调用 `recomposeProfile()`。源码模块变化时，这个服务还会先规划受影响的插件、逐出 Node 模块缓存并停止对应 runtime，然后调用 profile 重组，让 Loader 从磁盘重新导入代码。因此两条路径都以 Loader 的 Entry/Fiber 生命周期完成激活，模块缓存替换和 profile 配置重组则由 DSH HMR 服务负责协调。[配置变更调用链](../../../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L384)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [源码变更调用链](../../../sources/deepseek-harness/packages/boot/hmr/src/index.ts#L925)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

调用方提交完整的有序 patch，并可指定必须启用的目标和本次变更前曾运行的 Entry。主顺序如下：

```text
读取之前的 inactive 状态
→ 计算 successor RuntimeResolution
→ 停止下一 generation 中不存在的 rows
→ 在旧 packages 仍有映射时等待 disposal
→ 发布 successor resolution
→ 执行 compatibility preflight
→ 更新 root Include generation
→ 重启失效或原本运行的 entries
→ 等待 Loader
→ 判断新引入的失败
→ emit `app-boot/config-reload`
```

前置 stop 很重要：旧 package mapping 还在时，旧 row 的 async disposer 仍能找到自己的依赖。

[`ProfileRuntimeResolution.computeLatestResolution()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L517)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 重新读取 profile 和 packages。successor 不能改变 profile scope，不能移动 retained profile mapping，也不能改变 installation mapping/version/declarer；这些情况由 [`ResolutionRestartRequired`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/resolver.ts#L121)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 要求重启。

即使 successor 发布成功，旧 Node module cache 也不会自动消失。runtime resolution 的 publication 和 plugin code replacement 是两项不同工作。

### 7.1 部分失败恢复

generation 应用前失败时，已停止 rows 按原位置恢复并重启。应用后的外部副作用不能自动回滚；此时保留实际配置变化，把新 activated failure 报告给调用者。

`reconcileProfilePatches()` 是较轻量的对应操作：应用 patch generation 并判断 inactive entries，但不重算或发布 runtime resolution，也不主动 retry 之前 import failed 的 rows。Config Editor 使用它，因此编辑一个 config 不必假装完成了 package topology migration。

## 8. 源码与验证

1. [`profile.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L37)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：profile、bundle layer 和 resolution。
2. [`profile-context.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L14)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：launch facts 与 patch 顺序。
3. [`compatibility-preflight.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/compatibility-preflight.ts#L63)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：import 前 admission。
4. [`profile-resolution/resolver.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/resolver.ts#L825)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：ESM/CJS 解析拦截。
5. [`index.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：boot、audit 和 recomposition。

依据固定版本源码、包说明与测试断言审查。启动与重组测试未运行。
