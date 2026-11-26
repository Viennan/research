# app-boot 实现分析

本文解释 [`@deepseek-ai/dsh-app-boot`](../../../sources/deepseek-harness/packages/boot/app-boot/README.md#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 如何实现[用户指南](user-guide.md)中的消费承诺：一次调用把 [Profile](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 来源、launcher 事实和 [patch](../../../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> list 变成可用的 Cordis Host tree；失败时给出可诊断结果并撤销半成品；运行中的 tree 可以按同一套规则进入下一版组合。

## 1. 从用户承诺得到实现问题

用户指南给出了三项最主要的外部承诺。它们对应不同的实现问题：

| 用户可依赖的行为 | 实现必须回答的问题 |
|---|---|
| 调用方提供 profile、启动事实和 patch，得到可用 Host tree 或 [`StartupError`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1007)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> | 谁创建 Context 和 Loader，什么时候准备 Host service，怎样判定整棵树可用？ |
| bundle 顺序、用户 patch 和 home/命令行覆盖有确定优先级 | 来源怎样变成有序 patch，patch 又怎样变成 Loader rows？ |
| live profile 可以重组合，同时保留可恢复边界 | 哪些状态先停、哪些状态先发布、失败时哪些动作可逆？ |

本文不按函数调用顺序回答这些问题，而先建立三个状态层，再说明各层如何交接。

## 2. 设计模型：来源、装配和运行三个状态层

app-boot 的实现围绕三组概念展开：

- [`Profile`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 [`ProfileLayer`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L78)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 属于来源层；
- [`RuntimeResolution`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 patch 后的 entry rows 属于装配层；
- [Context](../../../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、[Loader](../../../sources/deepseek-harness/docs/cordis-primer.md#L37)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> entries 和 [Fiber](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 属于运行层。

用这些概念画出的状态迁移如下：

```text
SOURCE PLANE / 来源层
  Profile + ordered bundles + patch documents + launch facts
        │
        │ compose
        ▼
ASSEMBLY PLANE / 装配层
  effective patches → Loader rows
  dependency closure → RuntimeResolution
        │
        │ mount + activate
        ▼
LIVE PLANE / 运行层
  Context → Loader entries → Fibers
        │
        └─ audit: usable application or StartupError
```

来源层只回答“这次要装配什么以及覆盖关系是什么”。装配层回答“最终 rows 是什么，import 应落到哪里”。运行层才拥有插件实例、Fiber、service availability 和 teardown。

**核心洞察：app-boot 的许多“失败”看似都能叫加载失败，实际是三个不同状态层的失败。** 来源层丢掉一个来源，装配层产生非法或不兼容的 rows，运行层才出现 import、service 和 activation 问题。若不分层，就无法解释为什么 bundle 可以跳过、profile patch 不能跳过、optional plugin 能警告而 required entry 必须终止应用。

## 3. 从 profile 来源到有效 rows

### 3.1 Profile 定义来源图和覆盖顺序，不保存最终 tree

Profile 的对外模型是“组合来源”：

- [`dsh.profile.bundles`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L75)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 给出有序 bundle；
- bundle manifest 的 [`dsh.bundle.patch`](../../../sources/deepseek-harness/packages/util/package-manifest/src/types.ts#L69)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 给出该 bundle 的 patch 文件；
- profile 自己的 [`cordis.patch.yml`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L40)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 位于 bundle 层之后；
- home patch 和 invocation overlay 继续覆盖；
- Loader 实际挂载的根配置只是 `[]`。

这是一项有意的设计：profile 目录中的 [`cordis.yml`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L88)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 只是根 Include 的锚点，不是组合结果的持久化格式。否则一次运行的 tree 回写就会成为下一次运行的输入，bundle 的 [`insert`](../../../sources/deepseek-harness/vendor/include/src/index.ts#L131)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 将被重复应用。

来源层的伪代码如下：

```text
profile = read profile package.json
for bundleName in profile.bundles:
  bundle = resolve(installation first, profile second)
  layer = parse every dsh.bundle.patch file in order
  append layer

patches =
  all bundle layers
  + profile patch
  + home patch
  + invocation overlays
  + optional telemetry disable
```

这个模型的关键不在解析文件，而在“来源有顺序、来源可以失败、失败范围不同”。一个 bundle 的 package、manifest 或 patch 无法读取，只移除该 bundle 的 layer，选择仍保留在 profile 中；profile manifest 或用户 patch 无法读取，则是本次装配自身的配置错误，直接终止。

实现入口是 [`loadProfileDirectory()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L740)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 [`readProfilePatches()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L74)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。源码证据应在这个设计之后阅读，而不是反过来用函数名拼出设计。

### 3.2 Patch 是 row 模型上的定向变换

进入装配层后，patch 不是“合并几份 YAML”的文本操作，而是对 entry row 集合的变换：

```text
start with []
for patch in orderedPatches:
  if patch.insert without id:
    append new rows
  if patch.insert with id:
    append children to target group
  if patch identifies a row:
    verify optional name assertion
    replace listed fields
```

[`id`](../../../sources/deepseek-harness/vendor/include/src/index.ts#L130)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是跨层地址，[`config`](../../../sources/deepseek-harness/vendor/include/src/index.ts#L134)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是普通字段。于是“后层覆盖”有一个容易误判的具体含义：后层只覆盖它实际列出的字段；一旦列出 `config`，整个旧 config 被替换，而不是深合并。

insert 后立即可被后续 patch 寻址，使后层能够修改前层新增的 row。这是 profile 用户 patch 能覆盖 bundle 默认配置的基础。无法命中的 patch 会产生 warning，而不是让整棵树失败；兼容性准入则在插件导入之前把不兼容 rows 变成禁用状态。

[`prepareProfilePatches()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/compatibility-preflight.ts#L180)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 把这种行模型封装成一个可配置的准入边界：先组合出 rows，再判断哪些可以加载，最后把允许的 rows 交给 root Include。这样被拒绝的插件不会先 import 再失败，改写的也只是 launcher 这次运行中的组合副本。

## 4. 从 rows 到可激活的 Host 应用

### 4.1 Package topology 与 service topology 是两张不同的图

装配层不只产生 rows，还产生 [`RuntimeResolution`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。它回答 import 的解析目标：

```text
installation manifest
  + installation dependency closure
  + selected bundle closures not supplied by installation
  + profile-local installed packages
  → immutable package table
```

[`PluginPackages`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts#L60)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 把这张表接入 Node 的 ESM/CommonJS resolution。Loader 随后又从 rows 中读取 [`inject`](../../../sources/deepseek-harness/docs/cordis-primer.md#L11)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，形成 service availability 图。

这两张图不能混为一谈：

- package topology 决定 `import '@pkg/plugin'` 会找到哪个目录；
- service topology 决定 plugin 何时满足依赖并 activation；
- [Fiber](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 状态表示 activation 结果，不是 import 结果。

一个 row 可以 import 成功但长期 [`PENDING`](../../../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->，因为 provider service 不存在；也可以在 package resolution 之前就 import 不到。排错方向完全不同。

### 4.2 Boot 是一次 admission 过程

用户看到的 [`boot()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 不是“逐个执行 apply 函数”。更准确的设计是：创建一个 Host Context，放入 launcher 事实，挂载 root tree，等待 Loader settle，然后审计这棵树是否足以成为应用。launcher 注入的事实通过 [`prepare`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1204)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> callback 在任何 rows 挂载前固定下来。

```text
ctx = new Context
install Loader
prepare ctx with launcher-owned facts
mount root Include with effective patches
await loader.settle()
audit inactive / pending / failed rows

if required row fails:
  dispose ctx
  throw StartupError
else:
  return ctx
```

`prepare` 是一个设计边界，而不是普通回调：它保证所有 config-tree rows 看到的 [`profileContext`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L15)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、launch environment、package resolution 和 command-line snapshot 已经固定。

Loader settle 也不等于应用 ready。settle 只说明每个 row 到达当前终态；optional failure 和 waiting service 仍可能存在。startup audit 才把 Loader 状态和应用契约连接起来：存在且启用的 required id 必须 active；缺失或显式禁用的 required id 不参与判断；root Include 必须 active。

这部分的外部承诺是“`boot()` 返回的 Context 已经是可接受的应用状态，失败则不会把半成品伪装成成功”。源码对应 [`boot()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、startup audit 和 [`StartupError`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1007)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。

## 5. 从 live tree 迁移到下一版组合

recomposition 的难点来自前面的设计，而不是某个孤立函数的复杂度。source、assembly 和 live 三层不能原子替换：文件已经读了，新的 package table 可能要和旧 table 共享 Node module cache，running plugins 又持有 effect 和异步资源。

因此 [`recomposeProfile()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L307)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 采用一条有方向的状态迁移：

```text
old live tree
  → stop rows absent from next generation
  → await their disposal
  → compute/publish next RuntimeResolution
  → preflight next rows
  → apply next root Include generation
  → restart affected rows
  → audit new inactive state
```

顺序由所有权决定：

- 先停止消失的 rows，是在 package mapping 仍存在时完成旧资源释放；
- 先发布新的 resolution，是让随后 import 的新 rows 看到一致的 package topology；
- 再应用 root generation，是让 Loader 按新 rows 创建 entry；
- 最后 audit，是把旧的 activation 诊断换成新 generation 的诊断。

generation 应用前失败时，已经移除的 rows 可以按原位置放回并重启；已经应用的配置和已经发生的外部副作用不能假装回滚。于是 app-boot 的恢复策略是“尽量恢复 live tree，同时保留真实磁盘变更”，而不是承诺全系统事务。

这条路径的外部承诺见用户指南的重组合章节；实现证据集中在 [`recomposeProfile()`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L307)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 [`RuntimeResolution`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L149)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的发布逻辑。

## 6. 失败模型如何从设计中自然产生

三类失败源于三层状态：

| 失败层 | 可见结果 | 为什么这样设计 |
|---|---|---|
| source；单个 bundle | 跳过 bundle，保留选择并报告 reason | bundle 是可替换来源，其他来源仍可能构成应用 |
| source；profile/user patch | 终止启动 | 这是调用方指定的组合本身，不能静默降级 |
| assembly；不兼容 row | row 被禁用于 launch copy | 插件从未 import，避免不兼容代码先执行 |
| live；optional row | warning / pending，siblings 保留 | Cordis 允许部分能力暂不可用 |
| live；required row | dispose tree 并抛 StartupError | DSH 的应用可用性要求这些 entry 存在且 active |

app-boot 不把 bundle skip 当作安全降级的证明，也不把 Loader settle 当作应用成功。这两个边界分别属于来源层和运行层。

## 7. 概念综合与重新设计时的关键不变量

app-boot 的设计可以概括为四个不变量：

1. **Profile 只保存来源与覆盖。** 最终 rows 由 patch 在每次装配时重新产生。
2. **Package topology 先于 import。** 但 package topology 不决定 service activation。
3. **Startup audit 后于 Loader settle。** “每个 entry 已结算”与“应用所需 entry 已可用”是两件事。
4. **Recomposition 是受所有权约束的状态迁移。** 停止、发布 resolution、应用 rows、重启和审计不能任意换序。

从消费侧看，这几个不变量解释了三项用户承诺：配置覆盖可预测，boot 失败可诊断且不返回半成品，recomposition 尽量恢复 live tree 同时保留已发生的配置变更。

## 8. 源码证据与阅读顺序

先阅读[用户指南](user-guide.md)的消费模型，再沿以下顺序检查实现：

1. [`profile.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L740)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：来源层和 runtime resolution 的构造。
2. [`profile-context.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L74)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：最终 patch 顺序。
3. [`compatibility-preflight.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/compatibility-preflight.ts#L180)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：装配层上的准入。
4. [`profile-resolution/service.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts#L60)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：package topology 安装。
5. [`index.ts`](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L1200)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：boot admission 和 recomposition transaction。

本文依据 pinned source 和现有测试断言整理，没有运行测试。pinned source 没有 `node_modules` 或构建产物；需要执行验证时，应通过 doctidex Worktree 运行 [`packages/boot/app-boot/tests`](../../../sources/deepseek-harness/packages/boot/app-boot/tests/app-boot.spec.ts#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 中的对应用例。
