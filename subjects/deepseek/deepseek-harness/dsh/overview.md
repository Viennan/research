# DeepSeek Harness 研究导览

本目录研究固定 revision `dsh-v0.2.1-rc.3` 中的 [DeepSeek Harness](../sources/deepseek-harness/README.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。Cordis 基础研究已经完成，DSH 本体研究重新从整体导航开始。

本文不承担具体设计分析的职责。它回答三个问题：DSH 是什么，应该沿什么顺序理解，以及每一阶段需要产出怎样的研究报告。

## 研究材料的形式

DSH 的代码量已经不适合靠逐行阅读建立整体认知。每篇研究报告应尽量重建产生代码所需的设计信息：

1. 系统要解决的问题和约束；
2. 解决方案中的领域实体、服务与统一语言；
3. 这些实体和服务如何组成主工作流与数据流；
4. 实现如何承接设计，包括关键源码、伪代码和注释；
5. 哪些失败、边界和代价来自该设计。

报告不按 `user-guide`、`implementation` 或 `cross-module` 固定分类。使用说明和实现说明只是两类内容；它们可以在同一篇报告中，也可以按读者路径拆分。模块、父模块和跨模块系统同样只是研究范围，不是目录模板。

## DSH 是什么

DSH 是建立在 [Cordis](../sources/deepseek-harness/docs/cordis-primer.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> 之上的 agent harness。它把模型适配、会话历史、Agent 控制、工具、执行环境、持久化、安全策略和产品界面都放进一棵可配置的 [plugin tree](../sources/deepseek-harness/docs/architecture.md#L15)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->。

因此，DSH 的设计不能只从一个“核心类”理解。至少有五个相互约束的层面：

| 层面 | 核心问题 | 典型对象 |
|---|---|---|
| 组合与启动 | 一个产品 profile 如何成为运行中的 Host 和 Client 插件树？ | [profile](../sources/deepseek-harness/packages/boot/app-boot/src/profile.ts#L89)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[bundle](../sources/deepseek-harness/packages/bundle/README.md#L10)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[patch](../sources/deepseek-harness/vendor/include/src/index.ts#L57)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[Loader](../cordis/loader.md)（[源码](../sources/deepseek-harness/vendor/loader/src/index.ts#L77)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->） |
| 状态与历史 | 什么事实定义了 Session，模型历史如何从事实派生？ | [Session](../sources/deepseek-harness/packages/core/session/src/index.ts#L522)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、event、projection、persistence |
| Agent 控制 | 一条用户输入如何经过 turn、step、模型请求和工具调用继续推进？ | [AgentLoop](../sources/deepseek-harness/packages/core/agent-loop/src/index.ts#L341)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[inbox](../sources/deepseek-harness/packages/core/agent/src/runtime-types.ts#L48)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[scope](../sources/deepseek-harness/packages/core/scope/src/index.ts#L105)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> |
| 模型与能力 I/O | 一次请求由哪些 prompt、schema、消息和 provider 组成？ | [system prompt](../sources/deepseek-harness/packages/core/system-prompt/src/index.ts#L429)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[LLM](../sources/deepseek-harness/packages/llm/llm/src/index.ts#L354)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、[tools](../sources/deepseek-harness/packages/core/tools/src/index.ts#L808)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} --> |
| 执行与产品边界 | 能力在哪里执行，Host 状态如何成为不同产品 surface？ | filesystem、shell、sandbox、[Web Client](../sources/deepseek-harness/docs/subsystems/web-client.md#L1)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->、SDK、ACP、Desktop |

这些层面之间最重要的关系不是“目录相邻”，而是所有权和状态交接：

- profile、bundle 和 patch 决定装入什么；
- package resolution 和 Loader 决定模块从哪里来、何时可以 activate；
- Session 把运行事实变成可重建的历史；
- AgentLoop 依据 Session 和可用能力推进下一步；
- 具体 provider 决定模型和外部能力怎样实现；
- Host/Client 边界决定同一产品语义怎样到达不同界面。

具体报告必须先把上述关系展开为可逐项说明的领域实体、服务和统一语言，再解释主工作流。本文只提供导航，不提前替代这些分析。

## Cordis 基础

Cordis 是 DSH 的运行时底座。DSH 中反复出现的 Context、Service、Fiber、effect、Loader 和 scope 都需要先掌握。

已有研究：

- [Cordis 用户使用手册](../cordis/user-guide.md)：从插件作者角度解释 plugin、Service、inject、配置、事件、生命周期、隔离和应用装配。
- [Cordis Loader 设计报告](../cordis/loader.md)：解释配置 entry、模块导入、Fiber 映射、普通/volatile 更新、文件型树和 readiness 边界。
- [Cordis 实现分析](../cordis/implementation.md)：解释生命周期状态机、依赖 epoch、Context 解析、服务视图、撤销栈和 Loader 边界。

这三篇是后续 DSH 报告的运行时前提。DSH 报告不重复解释 Cordis；需要时链接回这些研究。

## 研究路线

研究按可理解的设计单元推进，而不是按包目录逐项巡览。每个阶段都应先建立领域模型与统一语言，再解释主工作流，最后连接源码实现。

### 第一阶段：DSH 系统组合与启动

**研究问题**

一个 `dsh <profile>` 如何从产品配置变成可运行的 Host 插件树，并在 Web 场景下继续生成 Client 插件树？

**必须先建立的领域模型**

- profile、bundle、bundle patch、用户 patch；
- patch 层、entry row、Include、group；
- runtime package resolution；
- Loader entry、activation、readiness；
- Host tree、Client roster、boot graph；
- 失败分类：来源缺失、配置错误、optional activation failure、required startup failure。

**主工作流**

```text
launcher invocation
→ profile source
→ ordered patch composition
→ effective rows
→ package topology
→ Host Loader activation
→ startup audit
→ surface readiness
→ optional Client roster/graph boot
```

**需要回答的设计问题**

- 为什么 profile 不保存最终插件树，而要每次组合？
- 为什么 package resolution 和 service activation 是两张图？
- patch 覆盖为何是字段级替换而不是深合并？
- startup audit 为什么必须晚于 Loader settle？
- 哪些变化只需重组合，哪些需要重启？

### 第二阶段：Session 历史模型

**研究问题**

为什么 Session 能成为模型可见事实的唯一来源，并同时支撑 resume、fork、持久化、UI 和 telemetry？

**领域模型重点**

- Session、Session event envelope、event map；
- surface、surface replacement、derived message；
- request header、tool history；
- projection；
- persistence、flush、resume、fork、format migration；
- durability checkpoint 和 interrupted-turn repair。

**主工作流**

```text
typed event append
→ frozen durable event
→ surface/projection update
→ derive model messages
→ persistence checkpoint
→ resume/fork replay
```

### 第三阶段：Agent 控制与 turn/step

**研究问题**

一条用户输入如何进入 Agent，经过 inbox、turn、step、模型流和工具调用，最终稳定地结束或继续下一轮？

**领域模型重点**

- Agent、AgentHandle、AgentFactory；
- inbox、next-turn/next-step 输入；
- turn、step、request series；
- pre-step decision；
- assistant stream settlement；
- cancellation、retry、error recovery；
- agent-scoped registration。

### 第四阶段：Prompt、LLM 与 Tools

**研究问题**

一次模型请求由哪些部分组成，provider 如何流式返回结果，工具调用如何被保护、执行和回写？

**领域模型重点**

- prompt section、runtime context、tool schema；
- model route、adapter、prepared call；
- stream chunk、block assembly、assistant attempt；
- tool definition、guard、execution pipeline、result；
- approval、timeout、parallel/exclusive dispatch。

### 第五阶段：执行世界与 capability seams

**研究问题**

同一套 agent 能力如何通过可替换的 filesystem、shell、subprocess、sandbox、MCP、LSP、skill 和 remote providers 在不同环境执行？

**领域模型重点**

- Service Definition / Provider / Consumer；
- local、sandbox、SSH execution world；
- path identity、workspace root、permission mode；
- tool-to-capability translation；
- failure containment and redaction。

### 第六阶段：长任务与多 Agent

**研究问题**

compaction、goal、schedule、jobs、subagent 和 workflow 如何复用同一 Session 与 AgentLoop 模型，而不各自形成互不兼容的运行时？

**领域模型重点**

- context budget and compaction；
- durable goal；
- delegated child identity 和 parent relation；
- fork vs spawn；
- background job ownership；
- workflow execution and checkpointing。

### 第七阶段：产品 surfaces

**研究问题**

Web、headless、SDK、ACP 和 Desktop 如何共享 Host 语义，同时拥有不同的输入输出、生命周期和 Client 组合？

**领域模型重点**

- profile bundles per surface；
- Host/Client split；
- Typert Remote；
- Client module graph；
- Session follow and reconnect；
- headless/SDK/ACP process contracts；
- Desktop carrier and packaged runtime。

### 第八阶段：整体设计复盘

在主要子系统分析完成后，回到全局回答：

- DSH 用哪些概念解决 agent harness 的不确定性？
- 哪些设计承诺贯穿 Session、AgentLoop、capability seam 和 surface？
- 哪些复杂度来自必要的协调，哪些是当前实现债务？
- 新能力应该落在哪一层，何时需要新的领域实体、服务或 protocol，而不是继续增加条件分支？

## 单篇报告的完成标准

每篇 DSH 报告至少应做到：

1. 开头说明它解决的问题和适用读者；
2. 逐个定义关键领域实体和服务，包括字段、身份、所有权、生命周期、操作和关系；
3. 画出或写出主工作流和数据流；
4. 使用缩减源码、伪代码或图，把设计与实现连起来；
5. 在主干建立后再解释失败、并发、取消、恢复和兼容性；
6. 结尾用概念关系收束全文，并给出源码阅读入口。

报告可以同时包含使用、设计和实现内容。只要读者能沿一条清晰的认知路径前进，就不需要为了“分类正确”拆成固定的两类文档。

跨模块或父模块报告完成前，必须补齐或校准其主路径上承载核心实体或服务的子模块报告。跨模块实体或服务第一次作为实质内容出现时，应优先链接到对应的子模块报告，同时保留固定 revision 的源码定义作为证据。

## 当前状态与下一步

- Cordis 基础研究：已完成。
- DSH 本体研究：重新开始，旧的启动组合和子模块报告已退役。
- 下一篇报告：DSH 系统组合与启动。

下一篇报告的第一任务不是列出 app-boot、launcher、Loader 或 client-modules 的目录，而是逐个建立这组领域实体与服务，再用具体操作案例说明它们的协作。领域模型可用后，再沿 launcher 到 Host/Client tree 的主流程展开源码证据。
