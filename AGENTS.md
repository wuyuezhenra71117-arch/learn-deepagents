# Codex 开发指南

本仓库使用 TypeScript 学习和开发 Deep Agents。新增示例和应用代码使用 TypeScript，并以对应版本的 JavaScript/TypeScript 文档为准。

## 先读技能，再查文档

开始实现、修改或评审 Deep Agents、LangChain、LangGraph 或 LangSmith 相关代码前，先加载 LangChain Skills 插件中与任务对应的技能，阅读其指引，再用 MCP 查阅官方文档。Codex 可能会给技能名称加上 `langchain-skills:` 前缀。

| 任务 | 技能 |
| --- | --- |
| 构建或修改 Deep Agents、LangChain、LangGraph 应用 | `langchain-build-agent` |
| 使用 LangSmith 托管的 Managed Deep Agents 或 `mda` CLI | `langchain-managed-deep-agents` |
| 添加或排查 LangSmith 追踪 | `langchain-agent-tracing` |
| 配置生产监控和在线评估 | `langchain-agent-monitoring` |
| 编写离线评估器或运行、比较 LangSmith 实验 | `langchain-agent-experiments` |
| 设计基准、验证器或 Harbor 评估任务 | `langchain-eval-engineering` |

- 先用 `docs-langchain`（插件内同一服务名为 `langchain-docs`）查找 TypeScript 概念、集成指南、示例和迁移说明。<https://docs.langchain.com/mcp>
- 再用 `reference-langchain`（插件内同一服务名为 `langchain-reference`）核对包名、导出、函数签名、类型和默认行为。<https://reference.langchain.com/mcp>
- 先查看仓库已有的 `package.json`、锁文件和示例，确认使用的包与版本。当前文档与项目版本有差异时，以对应版本的文档和实际安装包的类型声明、源码为准。用 TypeScript 资料确认 API，避免照搬 Python 的导入、命名和配置。
- MCP 无法连接时，记录具体限制，继续用可访问的官方文档、已安装包的类型声明和源码核实。关键行为无法确认时，在交付说明中标明，并避免把推测写进实现。

## 实现与验证

- 优先从 Deep Agents 的 TypeScript 入口构建可运行的最小示例。按任务需要增加工具、子代理、存储或人工审批。涉及持久化时，核对状态的生命周期和会话隔离。涉及追踪时，核对目标项目和敏感数据处理。
- 遵循仓库已有的包管理器和脚本。运行适用的类型检查、构建和测试，并通过实际入口验证一条代表性的调用路径。需要外部服务或凭据时，说明实际验证到哪一步。
- 修改 API 或集成时，在交付说明中附上核对过的官方页面，并写明验证命令与结果。
