# DSH 模块研究索引

本目录保存 DSH 模块级研究报告。跨模块的启动、会话、AgentLoop 和 surface 报告负责系统关系；这里负责把沿途出现的关键模块讲清楚，让读者能够真正掌握模块概念、消费者契约和实现约束。

每个实质模块使用一个文件夹：

```text
modules/<module>/
├── user-guide.md       # 模块构建的外部使用模型；内部模块的 user 是消费者模块
└── implementation.md   # 模块内部的数据、状态、生命周期和失败边界
```

模块可以是一个 package，也可以是一组只有合在一起才形成同一使用模型和实现边界的 packages。跨模块报告应在概念需要深入时链接到这里的 user guide；实现报告再承担 runtime、ownership 和 trade-off 的细节。

## 当前模块报告

| 模块 | 当前跨模块路线 | 报告 |
|---|---|---|
| [app-cli](app-cli/) | launcher 参数、dispatch、profile runner、退出和 package management | [用户指南](app-cli/user-guide.md)、[实现分析](app-cli/implementation.md) |
| [app-boot](app-boot/) | 启动组合、profile 加载、patch 组合、Loader 激活和重载 | [用户指南](app-boot/user-guide.md)、[实现分析](app-boot/implementation.md) |
| [client-modules](client-modules/) | Host Client roster、boot graph、bundle route 和 browser module system | [用户指南](client-modules/user-guide.md)、[实现分析](client-modules/implementation.md) |

Cordis Include、Loader 和 plugin runtime 已由 subject 中的 [Cordis 用户指南](../../cordis/user-guide.md)和 [Cordis 实现分析](../../cordis/implementation.md)覆盖；在本轮启动路线中把它们视为 Loader/Include 模块的现有报告，不复制一份新目录。

## 后续队列

以下模块由现有启动路线直接暴露，但本轮不一次性展开。它们的报告应在继续深化对应跨模块文档时补齐；未建立报告前，不创建空文件夹。

| 模块 | 需要回答的核心问题 | 主要消费者 |
|---|---|---|
| Session | 事件日志、projection、persistence 和 migration 如何共同保持可重建历史？ | AgentLoop、API、Client Session views |
| AgentLoop | inbox、turn/step、request series 和 tool continuation 如何组织控制流？ | tools、LLM、subagent、UI |

模块报告写到 `user-guide.md` 和 `implementation.md` 后，再在此表加入文档链接。DSH 已完成的 Cordis 总体研究仍保留在 `cordis/`，不复制成空的模块占位文档。
