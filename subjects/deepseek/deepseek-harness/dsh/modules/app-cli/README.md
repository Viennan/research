# app-cli：一条 `dsh` 命令如何成为有界的 profile 进程

研究版本 `dsh-v0.2.1-rc.3`。[组合与启动](../../composition-and-startup.md) · [app-boot](../app-boot/README.md)

## 1. 谁解析哪些参数

`dsh` 解析命令模式、profile 和启动覆盖，将剩余 argv 交给 Host。产品插件用 `parseCmdline()` 处理自己的 flags、help 和 usage，并通过 `appExit` 请求退出。裸 `dsh --help` 由 launcher 处理。[launcher 语法](../../../sources/deepseek-harness/apps/cli/src/args.ts#L146)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [产品命令行接口](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

`runCli()` 分发 profile 启动、配置导出或 pnpm 转发。嵌入式调用者也可以直接将环境快照、profile、覆盖路径和产品参数交给 `runProfile()`，取得 Host Context 与关闭控制器。[命令入口](../../../sources/deepseek-harness/apps/cli/src/bin.ts)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [嵌入接口](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L242)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 2. 领域对象：Invocation、启动事实与生命周期

### 2.1 `DshInvocation` 是命令模式判别联合

[`DshInvocation`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L60)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 定义了四种命令模式。

```ts
type DshInvocation =
  | {
      mode: 'profile'
      profile: string
      fromDefaultProfile?: string
      patches: string[]
      args: string[]          // 原样交给 booted app
    }
  | {
      mode: 'dump-config'
      profile: string
      defaultOnly: boolean
      patches: string[]
    }
  | {
      mode: 'dump-config-schema'
      profile: string
      patches: string[]
    }
  | {
      mode: 'plugin'
      profile: string
      args: string[]          // 原样转发给 pnpm
    }
```

`profile` 选择配置目录，`patches` 保存本次 overlay 路径。`parseDshArgs()` 将 `dsh web --port 8080` 展开为 `dsh --profile web --port 8080`，得到 profile `web` 和产品参数 `['--port', '8080']`。launcher 不解释 `--port`，而是把它交给 Web Host 的 `web-startup` plugin；该 plugin 如何解析参数并启动 listener 见 [web-app](../web-app/README.md)。`plugin` 模式把自己的 `args` 转发给 profile 目录中的 pnpm。语法错误在 launcher 以 Commander 退出码结束。[参数解析](../../../sources/deepseek-harness/apps/cli/src/args.ts#L146)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 2.2 `LaunchEnvironmentSnapshot` 固定环境与来源

[`LaunchEnvironmentSnapshot`](../../../sources/deepseek-harness/packages/util/launch-environment/src/index.ts#L31)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 只暴露两个读取操作：

```ts
interface LaunchEnvironmentSnapshot {
  get(name: string): LaunchEnvironmentEntry | undefined
  getFrom(
    name: string,
    sources: readonly LaunchEnvironmentSource[]
  ): LaunchEnvironmentEntry | undefined
}

interface LaunchEnvironmentEntry {
  value: string
  source: 'process' | 'project-env' | 'user-env'
  path?: string
}
```

`loadLayeredEnv()` 读取启动目录和 Harness home 的 `.env`。快照复制各层值，默认查询按进程环境、启动目录 `.env`、home `.env` 的顺序取值，保留来源和文件路径。[读取环境文件](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L227)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [快照构造](../../../sources/deepseek-harness/packages/util/launch-environment/src/index.ts#L73)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 2.3 Host 的参数、退出与就绪接口

[`provideCmdline()`](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L76)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 在任何 config-tree row 挂载前提供：

```ts
interface CmdlineHost {
  args: readonly string[]
  exit: (code: number) => void
  ready?: AppReady
}
```

对应三个值：

- [`cmdlineArgs`](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L27)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：只读 inner arguments；
- [`appExit`](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L35)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：请求有界退出；
- [`appReady`](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L44)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：成功启动后的一次性通知。

产品插件可以先发布退出请求。例如 `--help` 由产品命令解析器处理，随后经 `appExit` 请求退出。Host 就绪通知由 launcher 在启动结束后提交。[产品命令行与退出](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> · [提交 appReady](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L337)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 2.4 `ProcessShutdown` 是幂等关闭控制器

[`ProcessShutdown`](../../../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L6)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 有两个操作：

```ts
interface ProcessShutdown {
  shutdown(code: number): Promise<void>
  interrupt(code: number): void
}
```

`shutdown()` 共用首次清理 Promise，成功后设置 `process.exitCode`。首次 `interrupt()` 也会先清理，随后强制退出。已有清理时再收到信号，会立即强制退出。默认宽限为 5 秒，清理失败也会触发强制退出。[关闭控制器](../../../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L22)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

## 3. `runCli()`/`runProfile()`：从 argv 到运行中的 Host

[`runCli()`](../../../sources/deepseek-harness/apps/cli/src/bin.ts#L26)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 读取 runtime version、解析 invocation，再按 mode 动态加载对应 runner。profile mode 的完整数据流是：

```text
process.argv.slice(2)
→ parseDshArgs
→ DshInvocation(mode='profile')
→ loadLayeredEnv
→ runProfile(options)
→ composeProfile
→ 准备 Host lifecycle services
→ app-boot's boot(...)
→ 条件满足时 appReady.commit()
→ 返回 root Context + ProcessShutdown
```

`runProfile()` 在挂载前按环境快照安装代理。Host root Fiber 与代理由同一个幂等清理函数撤销，供启动失败、信号和 `appExit` 共用。两项释放都会尝试执行。多项失败用 `AggregateError` 聚合，启动和清理同时失败时也保留两者。[资源归属与错误聚合](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L271)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->

### 3.1 `composeProfile()` 形成 Host 启动输入

[`composeProfile()`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L224)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 先取得 [Profile](../app-boot/README.md)，再调用 app-boot 的 `createRuntimeResolution()`，最后解析 `--patch` overlays。它的输出 `ComposedProfile` 是三项冻结输入的组合：

```ts
interface ComposedProfile {
  profile: Profile
  resolution: RuntimeResolution
  overlays: PatchOptions[]
}
```

profile 来源和 runtime resolution 的领域规则由 [app-boot](../app-boot/README.md)负责。launcher 在这里只确定“本次启动读取了哪份 profile、哪份 package topology、哪些 argv overlay”。

### 3.2 `prepare` callback 固定所有 Host 可见的启动事实

app-boot 的 `boot()` 在 Loader 安装后、root Include 挂载前运行 launcher callback。[`runProfile()` 的 prepare block](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L323)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 依次：

1. 保存当前 Host context 给 shutdown 与 fail-loud 使用；
2. 提供 [`ProfileContext`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-context.ts#L14)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->；
3. 提供 immutable launch environment；
4. 安装 [`PluginPackages`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts#L60)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->；
5. 提供 `cmdlineArgs`、`appExit` 和 `appReady`。

这个阶段失败属于 `host preparation failed`，因为任何 profile row 尚未挂载。配置表达式、插件 import 和 service activation 的失败则发生在下一阶段。

### 3.3 提交 `appReady` 的条件

`boot()` 返回后，launcher 仍检查：

```ts
!signalShutdown.signal.aborted
&& ctx.fiber.state === FiberState.ACTIVE
&& ctx.get('loader') !== undefined
```

只有条件成立才 commit `appReady`。[`appReady` 实现](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L43)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 会立即调用已经等待的 listeners，或让后续 listener 立即执行；`onReady()` 返回的 disposer 可由 owning effect 在卸载时取消等待。

Web profile 的 `web-runtime` 还拥有自己的用户可见 readiness，见 [web-app](../web-app/README.md)。launcher 的 `appReady` 不等于浏览器 UI ready，也不等于所有产品后台任务完成。

### 3.4 交给 app-boot 前安装生命周期控制

`runProfile()` 在任何 Host row 挂载前建立生命周期 owner。下面的缩减源码保留关键顺序：

```ts
const composed = await composeProfile(...)
const appReady = createAppReady()
const shutdown = createProcessShutdown(dispose)

process.on('SIGTERM', () => { interrupt(0) })
process.on('SIGINT', () => { interrupt(130) })
installFailLoud(NAME, process, async () => {
  await app.current?.fiber.dispose()
})

const ctx = await boot(NAME, rootConfig, readProfilePatches(...), async (hostCtx) => {
  app.current = hostCtx
  hostCtx.provide('profileContext', profileContext)
  hostCtx.provide(DSH_LAUNCH_ENVIRONMENT_KEY, options.environment)
  await hostCtx.plugin(PluginPackages, { resolution: composed.resolution })
  provideCmdline(hostCtx, {
    args: options.args,
    exit: code => void shutdown.shutdown(code),
    ready: appReady.service,
  })
})

if (!signalShutdown.signal.aborted
  && ctx.fiber.state === FiberState.ACTIVE
  && ctx.get('loader') !== undefined) {
  appReady.commit()
}
```

## 4. 退出时机与退出码

| 触发条件 | 行为 |
|---|---|
| `appExit(code)` | 请求有界清理，完成后让进程自然结束。 [退出回调](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L325)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |
| `SIGTERM` / `SIGINT` | 分别请求退出 0 / 130，并阻止启动后提交 `appReady`。监听器在 `boot()` 前安装。 [信号处理](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L296)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |
| ACP/SDK 的 stdin EOF | `exitOnStdinEnd()` 等待 `appReady` 后请求退出 0。 [EOF 处理](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L123)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |
| 未捕获异常或未处理的 Promise 拒绝 | `installFailLoud()` 报告异常，在有限时间内尝试释放当前 Host。 [致命错误处理](../../../sources/deepseek-harness/packages/boot/app-boot/src/index.ts#L884)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |

## 5. 源码与验证

1. [`args.ts`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L20)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：invocation union 与 launcher grammar。
2. [`bin.ts`](../../../sources/deepseek-harness/apps/cli/src/bin.ts#L26)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：命令模式分发。
3. [`profile-boot.ts`](../../../sources/deepseek-harness/apps/cli/src/profile-boot.ts#L271)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：profile 进程生命周期。
4. [`cmdline/src/index.ts`](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L27)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：inner args、exit 与 readiness services。
5. [`launch-environment/src/index.ts`](../../../sources/deepseek-harness/packages/util/launch-environment/src/index.ts#L37)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：不可变 environment snapshot。
6. [`process-shutdown.ts`](../../../sources/deepseek-harness/apps/cli/src/process-shutdown.ts#L22)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->：有界 shutdown。

依据固定版本源码与测试断言审查。CLI 端到端测试未运行。
