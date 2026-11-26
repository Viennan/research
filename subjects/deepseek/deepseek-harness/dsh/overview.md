# DeepSeek Harness 研究总图

本目录研究固定 revision `dsh-v0.2.1-rc.3` 中的 [DeepSeek Harness](../sources/deepseek-harness/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，并建立在已完成的 [Cordis](../sources/deepseek-harness/docs/cordis-primer.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 研究之上。本文给出一张研究与阅读路线，不替代跨模块报告和模块报告。

这套材料分成三层：

| 层级 | 回答的问题 | 当前入口 |
|---|---|---|
| 研究总图 | DSH 由哪些研究路线组成，应该按什么顺序读？ | 本文 |
| 跨模块报告 | 一项系统能力如何穿过多个模块并形成外部使用模型？ | [启动组合](composition.md) |
| 模块报告 | 单个模块向消费者承诺什么，内部又如何实现？ | [模块索引](modules/README.md) |

## 怎么读

不同读者不需要以同一顺序消费全部材料。

- **第一次了解 DSH**：先读本文，再读[启动组合](composition.md)；遇到 CLI、app-boot、patch 或 Client modules 概念时，打开对应模块报告补足细节。
- **要配置或运维 DSH**：从[启动组合](composition.md)的 profile、patch、失败和重载部分开始，再读 [app-cli 用户指南](modules/app-cli/user-guide.md)和 [app-boot 用户指南](modules/app-boot/user-guide.md)。
- **要修改或排查启动机制**：读[启动组合](composition.md)后，继续读 app-cli、app-boot 和 client-modules 的实现分析，最后按源码阅读顺序下钻。
- **要评审整体设计**：先看本文的概念地图，再沿跨模块报告阅读模块 handoff，最后用模块实现报告核对关键不变量。

跨模块报告既有实现路径，也有“只有跨越多个模块才成立”的用户知识。例如“user patch 为什么能覆盖 bundle 插入的 row”无法只靠一个模块讲清；它同时涉及 profile 层加载、patch 应用顺序、runtime resolution 和 Loader 激活。模块报告负责把每一段讲实，跨模块报告负责把它们接成可运行的路径。

## DSH 的工作模型

一个正在运行的 DSH Host 是配置组合出来的 [plugin tree](../sources/deepseek-harness/docs/architecture.md#L15)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。[profile](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 选择 [bundle](../sources/deepseek-harness/packages/bundle/README.md#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，bundle 提供 [patch](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，patch 最终改写 Loader rows。这个来源链解决“启动时装配什么”，却不等于运行时已经可用。

运行时真正的活动对象是 [Context](../sources/deepseek-harness/vendor/cordis/src/context.ts#L42)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Service](../sources/deepseek-harness/vendor/cordis/src/service.ts#L11)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 [Fiber](../sources/deepseek-harness/vendor/cordis/src/fiber.ts#L184)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。Loader 先把每行配置变成 entry，再根据 service injection 决定 activation。[app-boot](../sources/deepseek-harness/packages/boot/app-boot/README.md#L12)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 在这一层之上加入 profile 组合、package resolution 和 DSH 自己的 required-startup 判定。

模型可见的事实最终汇入 [Session](../sources/deepseek-harness/packages/core/session/src/index.ts#L522)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->；[AgentLoop](../sources/deepseek-harness/packages/core/agent-loop/src/index.ts#L341)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 从 inbox、[turn 和 step](../sources/deepseek-harness/docs/architecture.md#L79)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 推进请求，调用 [LLM](../sources/deepseek-harness/packages/llm/llm/src/index.ts#L354)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 [tools](../sources/deepseek-harness/packages/core/tools/src/index.ts#L808)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，再把结果写回 Session。能力替换通过 [capability seam](../sources/deepseek-harness/docs/architecture.md#L130)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 表达，Agent 级差异通过 [scope](../sources/deepseek-harness/packages/core/scope/src/index.ts#L105)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 和 preset 表达。

这里最容易形成的误解是把“同一套 package”当成“同一棵树”。Web Host 和 [Web Client](../sources/deepseek-harness/docs/subsystems/web-client.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 实际运行在两个进程环境、两个 Context 和两个 Loader 中；Host 生成 [boot graph](../sources/deepseek-harness/packages/client/modules/src/client/manifest.ts#L94)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->，浏览器再用自己的插件树解释它。

**核心洞察：DSH 的可扩展性来自“来源、装配、运行时状态”三层分离。** Profile 和 patch 是来源层，Loader rows 和 module resolution 是装配层，Context、Fiber 和 Session 是运行状态层。大多数看起来相似的“加载失败”，实际发生在不同层。

## 研究路线

研究按垂直切片推进。每个切片先写一篇跨模块报告，再补足沿途最影响理解的模块用户报告和实现报告；模块报告会反过来增强下一篇跨模块报告，而不是等到全部模块写完再开始综合。

“不必一次完成所有模块”只限制整仓库的进度，不降低单篇跨模块报告的完整性标准。当一篇跨模块报告宣称完成时，其主干上的 load-bearing modules 必须已经有 user/implementation 报告，或在模块索引中说明由哪个已有研究承接。

| 顺序 | 跨模块问题 | 模块重点 | 当前状态 |
|---|---|---|---|
| 0 | [Cordis](../sources/deepseek-harness/docs/cordis-primer.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 如何提供 plugin、Context、Service、Fiber、effect 和 Loader？ | Cordis 核心运行机制 | 已完成独立研究 |
| 1 | [`dsh`](../sources/deepseek-harness/apps/cli/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> [`<profile>`](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 如何变成 Host/Client 插件树？ | [CLI](../sources/deepseek-harness/apps/cli/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、app-boot、[Include](../sources/deepseek-harness/vendor/include/src/index.ts#L158)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->/[Loader](../sources/deepseek-harness/docs/cordis-primer.md#L37)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[client-modules](../sources/deepseek-harness/packages/client/modules/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 启动组合和三个启动模块报告已完成首轮 |
| 2 | Session 如何成为模型历史的唯一事实源？ | [session](../sources/deepseek-harness/packages/core/session/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[projection](../sources/deepseek-harness/packages/session/session-projection/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[persistence](../sources/deepseek-harness/packages/session/session-persistence/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[migration](../sources/deepseek-harness/packages/session/session-format/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 待开始 |
| 3 | 用户输入如何经过 AgentLoop 形成 turn/step 和 tool loop？ | [agent](../sources/deepseek-harness/packages/core/agent/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[agent-loop](../sources/deepseek-harness/packages/core/agent-loop/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[inbox](../sources/deepseek-harness/packages/core/agent/src/runtime-types.ts#L48)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[scope](../sources/deepseek-harness/packages/core/scope/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 待开始 |
| 4 | prompt、LLM stream 和 tool schema 如何组成一次请求？ | [system-prompt](../sources/deepseek-harness/packages/core/system-prompt/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[llm](../sources/deepseek-harness/packages/llm/llm/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[tools](../sources/deepseek-harness/packages/core/tools/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 待开始 |
| 5 | 工具如何受策略约束并影响外部世界？ | [fs](../sources/deepseek-harness/packages/fs/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[shell](../sources/deepseek-harness/packages/shell/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[subprocess](../sources/deepseek-harness/packages/subprocess/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[sandbox](../sources/deepseek-harness/packages/sandbox/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[approval](../sources/deepseek-harness/packages/interaction/user-approval/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 待开始 |
| 6 | 长任务、多 Agent 和工作流如何复用单 Agent 机制？ | [compaction](../sources/deepseek-harness/packages/compaction/compaction/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[subagent](../sources/deepseek-harness/packages/subagent/subagent/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[goal](../sources/deepseek-harness/packages/goal/goal/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[workflow](../sources/deepseek-harness/packages/workflow/workflow/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[jobs](../sources/deepseek-harness/packages/jobs/jobs/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 待开始 |
| 7 | Web、headless、SDK、ACP 和 Desktop 如何共享 Host 语义？ | [API](../sources/deepseek-harness/packages/api/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Remote](../sources/deepseek-harness/docs/subsystems/web-client.md#L28)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Client plugins](../sources/deepseek-harness/docs/subsystems/web-client.md#L5)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[surface bundles](../sources/deepseek-harness/packages/bundle/README.md#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> | 待开始 |
| 8 | DSH 的整体设计有哪些边界、代价与可扩展点？ | 综合跨模块与模块报告 | 待开始 |

顺序不是“先读完全部包再综合”。更有效的方式是每次选择一个可观察操作，例如一次 profile 启动、一轮模型请求或一次工具调用；先形成跨模块路径，再判断哪几个模块的概念已经成为理解瓶颈，立即补写对应模块报告。

## 当前启动切片

当前跨模块报告是[启动组合](composition.md)。它回答一条系统路径：从 launcher 读取 profile，到 bundle/patch 形成 rows，再到 Host Loader 激活和 Web Client 树生成。

启动切片的 load-bearing modules 已经有对应模块报告：

- [app-cli 用户指南](modules/app-cli/user-guide.md)和[实现分析](modules/app-cli/implementation.md)：launcher 参数、dispatch、profile runner、退出和 package management。
- [app-boot 用户指南](modules/app-boot/user-guide.md)和[实现分析](modules/app-boot/implementation.md)：profile、patch、runtime resolution、boot admission 与 recomposition。
- [client-modules 用户指南](modules/client-modules/user-guide.md)和[实现分析](modules/client-modules/implementation.md)：Host Client roster、WebBootGraph、bundle route 和 browser module system。
- Cordis Include/Loader 由已有的 [Cordis 用户指南](../cordis/user-guide.md)和[实现分析](../cordis/implementation.md)承接。

跨模块报告只保留这些模块之间的 handoff 和用户需要知道的组合规则，模块内部概念由对应报告展开。后续即使启动路径继续扩展，也先更新这些模块报告，再反向校准 composition，而不是继续把细节堆回总图。

## 概念地图

DSH 的概念关系可以由四个问题串起来。

**谁决定装什么？** Profile 持有 bundle 顺序和用户 patch；bundle 分发 patch 与代码；patch 生成 entry rows。这个问题属于来源层。

**谁让 rows 真正运行？** Runtime resolution 决定 import 落到哪个 package，Loader 决定 entry 何时 activate，app-boot 的 startup audit 决定这棵树是否构成可用应用。这个问题属于装配层。

**运行时事实保存在哪里？** Session 保存输入、模型输出、工具结果和生命周期事件；projection 从 Session 派生可读状态；AgentLoop 从 Session 派生下一次请求。这个问题属于状态层。

**能力如何到达模型和外部世界？** AgentLoop 通过 LLM adapter 发请求，通过 tool registry 执行能力；filesystem、shell、sandbox、subagent 等通过 capability seam 替换实现。这个问题属于能力层。

```text
profile + bundle + patch
        ↓ source layer
runtime resolution + Loader + startup audit
        ↓ assembly layer
Host Context / Service / Fiber
        ↓ runtime layer
AgentLoop → LLM / tools → Session facts
        ↓
Client boot graph → browser Client tree
```

这张图不是完整架构，而是本目录的阅读导航：先理解每一层的一个可观察操作，再用模块报告补足层内概念，最后回到跨模块报告解释层与层之间的交接。

## 下一轮工作

下一篇跨模块报告应进入 Session。Session 是启动之后的第一条持久状态链，也是 AgentLoop、compaction、resume、fork、UI 和 telemetry 的共同基础。与 Session 同步推进的模块报告至少包括 session 本体、projection 和 persistence；如果读代码时发现 AgentLoop 对 Session 的读取规则已成为理解瓶颈，就提前补写 AgentLoop 的模块用户报告。

当前不预建空的模块目录。只有在真实概念需要独立承载时，才在 [modules](modules/) 下创建模块文件夹和两份报告，并同步更新本总图与模块索引。
