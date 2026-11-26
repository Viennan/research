# app CLI 用户指南

本文是 [`@deepseek-ai/dsh` CLI](../../../sources/deepseek-harness/apps/cli/README.md#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 的模块用户报告。它的用户包括终端用户、自动化脚本、开发工具，以及把 DSH 启动封装进 Desktop 或 SDK carrier 的 application。模块实现见[实现分析](implementation.md)。

## CLI 在系统中扮演什么角色

CLI 不负责应用功能。它负责把一个操作请求解析成四种工作之一：

- boot 一个 named profile；
- 管理 profile 的 packages 和版本豁免；
- 输出组合后的 YAML config；
- 输出组合后插件的 config schema。

最重要的用户概念是 [`Profile`](../../../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->。用户通过 `dsh <name>` 或 `dsh --profile <name>` 选择它，但 profile 内部怎样组合由 app-boot 负责。CLI 的用户模型是“选择和管理一个组合来源”，不是“直接操作 Cordis Context”。

## 参数为什么分成两组

CLI 只拥有有限的一组 launcher 参数：

- [`--profile`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L168)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 选择 profile；
- [`--patch`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L170)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 增加当前调用的 overlay；
- [`--from-default-profile`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L169)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 用 shipped template 重建自定义 profile；
- [`--dump-config`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L171)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} -->、[`--dump-default-config`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L173)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 和 [`--dump-config-schema`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L172)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 进入诊断模式。

一旦遇到 launcher 不认识的 token，后面的参数属于被 boot 的 application。这样 Web 可以拥有 `--port`，headless 可以拥有 task positional，未来 surface 可以拥有自己的 flags，而不需要 CLI 预先理解它们。

```sh
dsh --profile web --port 8080
dsh web --no-open
dsh --profile headless "summarize this repository"
```

前两行都把启动后的参数交给 Web application；`--profile web` 和 `web` 只是同一种 profile 选择。

## 运行模式

| 用户想做什么 | 调用形式 | 结果 |
|---|---|---|
| 启动产品 surface | `dsh <profile> [app-args...]` | 启动 profile；app 参数进入 [`ctx.cmdlineArgs`](../../../sources/deepseek-harness/packages/boot/cmdline/src/index.ts#L84)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> |
| 管理 profile packages | `dsh plugin --profile <name> ...` | 将 package 操作交给 pnpm，并维护 profile manifest |
| 检查组合结果 | `dsh --profile <name> --dump-config` | 输出组合后的 YAML，不启动插件 |
| 检查插件 schema | `dsh --profile <name> --dump-config-schema` | 导入可信插件并输出 config schema |

[`plugin`](../../../sources/deepseek-harness/apps/cli/src/args.ts#L187)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> 是管理命令，不是第五种 application。[`desktop`](../../../sources/deepseek-harness/apps/desktop/README.md#L1)<!-- doctidex: {cross-boundary-point: ../../../sources/deepseek-harness} --> profile 由 Electron application 拥有，普通 CLI 不能启动或 dump 它；Desktop 自己启动时仍复用同一 profile runner。

## 进程和退出契约

CLI 启动的 application 拥有以下用户可见规则：

- 配置或启动失败必须以非零码退出；
- supervisor 的 SIGTERM 记录普通停止码 0；
- 用户中断 SIGINT 记录 130；
- graceful teardown 有时限，第二次 interrupt 会强制退出；
- readiness 只应在 Host tree 成功 settle 并完成 required audit 后出现。

应用参数和 profile 参数不能混写在没有边界的位置。用户若把 application flag 放在 launcher flag 之前，CLI 可能把它当作未知起点并交给 profile；这是有意的两阶段所有权，而不是“所有 flags 都属于同一个 parser”。

## 外部使用模型

CLI 向用户承诺的是一套稳定的启动与管理入口，而不是应用内部 API。用户可以选择/重建 profile、叠加配置、运行特定 surface 或管理 profile packages；具体插件树怎样形成、何时 ready、怎样重组合，则由 [app-boot 用户指南](../app-boot/user-guide.md)和各个 surface 模块承担。

实现如何保证参数边界、dispatch、readiness 和 shutdown，见[实现分析](implementation.md)。
