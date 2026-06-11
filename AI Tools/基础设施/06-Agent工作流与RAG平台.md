# Agent 工作流与 RAG 平台

更新时间：2026-06-10

> 这类工具解决的是“如何把模型变成可复用应用、业务流程、知识库问答或多 Agent 系统”的问题。优先关注开源免费、可自托管、社区活跃的项目；闭源托管功能只作为生产部署选项。GitHub 星标为 2026-06-10 查询快照。

## 一句话选型

| 如果你想要 | 优先看 | 原因 |
|---|---|---|
| 可视化搭 LLM 应用和知识库 | Dify、Langflow、RAGFlow、Flowise | 上手快，适合非纯代码工作流 |
| 文档解析、RAG、数据 Agent | LlamaIndex、Haystack、RAGFlow | 文档和检索链路更专业 |
| 代码级可控 Agent 编排 | OpenAI Agents SDK、LangGraph、Microsoft Agent Framework、Google ADK、Pydantic AI、Agno、AutoGen、CrewAI | 适合开发者自定义复杂流程 |
| 业务系统自动化 + AI 节点 | n8n | 集成多，适合跨系统流程 |
| 多角色协作 Agent | Microsoft Agent Framework、CrewAI、AutoGen | 适合生产编排、研究、分析、写作、任务分工 |

## 分类地图

| 子类 | 解决的问题 | 代表工具 |
|---|---|---|
| 可视化 LLM 应用平台 | 用拖拽方式做工作流、Chatflow、RAG、Agent | Dify、Langflow、Flowise、RAGFlow |
| RAG / 文档智能框架 | 文档解析、索引、检索、问答、抽取 | LlamaIndex、Haystack、RAGFlow |
| Agent 编排框架 | 状态机、多步骤、工具调用、人审、持久化 | OpenAI Agents SDK、LangGraph、Microsoft Agent Framework、Google ADK、Pydantic AI、Agno、AutoGen、CrewAI |
| 业务自动化平台 | 连接 SaaS、数据库、Webhook、AI 节点 | n8n |

## 代表工具对比

| 工具 | 类型 | 能做什么 | 优势 | 不足 | 适合场景 | 开源/免费情况 |
|---|---|---|---|---|---|---|
| Dify | 可视化 LLM 应用平台 | 构建 agentic workflow、Chatflow、RAG、Agent、API 发布和观测 | GitHub 约 143k stars，上手快，产品化强 | 深度定制不如代码框架；自托管组件较多 | 企业知识库、客服、内部 AI 应用、原型到生产 | 开源，license 以仓库为准 |
| Langflow | 可视化 Agent / workflow 平台 | 用可视化 builder 构建和部署 AI agents、workflows、RAG 和 API；可把 workflow 暴露为 MCP server / tool | MIT，GitHub 约 149.5k stars；最新 release v1.10.0 为 2026-06-09；Context7 有文档索引；支持主流 LLM、向量库和工具组件 | 生产治理、权限、组件版本和自托管资源仍要自己设计；可视化流复杂后需要代码审查 | 低代码 Agent/RAG 原型、把工作流发布为 API 或 MCP 工具、团队内部 AI 应用 | MIT，开源免费；托管和企业能力另看官方 |
| RAGFlow | RAG 引擎 + Agent | 文档解析、RAG、上下文层、Agent 能力 | GitHub 约 82k stars，面向高质量 RAG | 部署资源和组件复杂度高于轻量工具 | 企业文档问答、复杂 PDF/知识库 | Apache-2.0，开源免费 |
| Flowise | 可视化 Agent Builder | 拖拽构建 LLM chain、agent、工具和数据流 | GitHub 约 53k stars，低代码，LangChain 生态友好 | 大型生产治理要额外补权限、评测、监控 | 快速原型、内部工具、低代码 LLM 流程 | 开源，license 以仓库为准 |
| LlamaIndex | RAG / 文档 Agent 框架 | 文档加载、索引、检索、RAG、agent、workflow | GitHub 约 50k stars，文档数据接入能力强 | 需要写代码，效果依赖检索和解析策略 | 文档问答、结构化抽取、知识库后端 | MIT，开源免费 |
| LangGraph | Agent 编排运行时 | 图结构、状态、持久化、human-in-the-loop、长流程 agent | GitHub 约 34k stars，控制力强，适合生产级状态流 | 学习成本高，不适合简单 prompt 流 | 长流程、审批、复杂工具调用、多 Agent | MIT，开源免费 |
| OpenAI Agents SDK | 多 Agent 工作流框架 | 用 agents、tools、handoffs、guardrails、sessions、tracing、MCP 和 realtime agents 构建多 Agent workflow | MIT，GitHub 约 27k stars；OpenAI 官方项目；最新 release v0.17.4 为 2026-05-26；Context7 有文档索引 | 虽然 provider-agnostic，但最佳体验仍贴 OpenAI Responses / hosted tools / tracing；生产使用要审 API 成本、数据边界和 guardrails 覆盖 | Python 多 Agent 应用、OpenAI API 优先项目、需要 tracing / guardrails / MCP / human-in-the-loop 的工作流 | MIT，开源免费；模型和托管工具按 provider 计费 |
| Microsoft Agent Framework | 生产级 Agent / 多 Agent 工作流框架 | 用 Python 和 .NET 构建、编排和部署 agent / multi-agent workflow，支持 graph workflow、checkpoint、streaming、human-in-the-loop、OpenTelemetry、YAML declarative agents 和 Foundry hosted agents | MIT，GitHub 约 11k stars；Microsoft 官方把它定位为 Semantic Kernel / AutoGen 后续主线；最新 release `dotnet-1.9.0` 为 2026-06-03 | 更贴 Microsoft Foundry / Azure / .NET / Python 生态；第三方系统、provider 成本、数据边界和安全缓解需要自行负责 | 企业级 agent 编排、.NET / Python 团队、多 provider production workflow、从 AutoGen / Semantic Kernel 迁移 | MIT，开源免费，云部署和 Foundry 能力按 Microsoft 服务计费 |
| Google ADK | 代码优先 Agent 框架 | 用 Python 构建、评估、部署 Agent 和多 Agent 工作流，支持工具、MCP、人审和本地 Web UI | Apache-2.0，GitHub 约 20k stars，Google 官方项目，2.0 引入 workflow runtime 和 task API | 对 Gemini / Google Cloud 生态更友好；1.x 到 2.x 有破坏性变更 | Gemini 优先、代码化 Agent、需要评测和部署闭环 | Apache-2.0，开源免费 |
| Pydantic AI | Python Agent 框架 | 用 Pydantic 风格构建类型安全、模型无关的 GenAI app / agent workflow，支持多 provider、OpenTelemetry 观测、evals 和可组合能力 | MIT，GitHub 约 17.5k stars，2026-06-02 发布 v1.105.0，Pydantic 团队维护，工程类型约束清晰 | 更适合 Python 开发者；可视化和非代码用户体验不如 Dify / Flowise | Python 后端 Agent、结构化输出、类型安全工具调用、生产级可观测 Agent | MIT，开源免费 |
| Agno | Agent platform SDK / control plane | 构建、运行和管理 agent platforms，支持 tracing、scheduling、RBAC、human review、memory、permissions 和自托管控制平面 | Apache-2.0，GitHub 约 40.6k stars；最新 release v2.6.12 为 2026-06-05；Context7 有文档索引 | 更偏“平台层”和控制面，概念比轻量 SDK 重；团队要自行确认云端/自托管部署、权限和数据归属 | 想把多个 Agent 变成可管理平台、需要权限/调度/追踪/人工审核的团队 | Apache-2.0，开源免费；托管服务按官方策略 |
| AutoGen | Agentic AI 编程框架 | 多 Agent 对话、工具调用、任务编排 | GitHub 约 59k stars，微软生态，研究和原型多 | license 显示 CC-BY-4.0，商用和代码使用要仔细看 | 多 Agent 实验、研究、自动化原型 | 开源但 license 需审查 |
| CrewAI | 多 Agent 框架 | 定义角色、任务、流程，让 agents 协作 | GitHub 约 53k stars，概念直观 | 多 Agent 容易成本高和不可控 | 研究、分析、内容生产、角色分工自动化 | MIT，开源免费 |
| Haystack | AI orchestration / RAG 框架 | 生产级 RAG、检索、路由、agent、语义搜索 | GitHub 约 25k stars，工程化和检索链路清晰 | 对非开发者不如 Dify/Flowise 友好 | 可控 RAG 后端、企业搜索、LLM 应用 | Apache-2.0，开源免费 |
| n8n | 工作流自动化平台 | 连接 SaaS、数据库、Webhook、AI 节点、自动化流程 | 集成多，适合业务流程 | 不是纯开源 MIT；复杂 AI 推理需配合其他框架 | AI + 邮件/表格/CRM/数据库/Slack 自动化 | source-available，免费自托管有边界 |

## 具体怎么用

- 个人或小团队：先用 Dify / Langflow / Flowise 快速做一个可见应用；资料问答优先 Dify / RAGFlow / AnythingLLM。
- 开发接入：RAG 后端用 LlamaIndex / Haystack；长流程 Agent 用 OpenAI Agents SDK / LangGraph / Microsoft Agent Framework / Google ADK；类型安全 Python Agent 用 Pydantic AI；平台化管理看 Agno；多角色协作用 Microsoft Agent Framework、CrewAI 或 AutoGen。
- 团队/企业：生产前做评测，知识库做权限隔离，Agent 工作流区分读数据和写系统权限。

## 注意事项

- RAG 不是“上传文档就准确”：解析、切块、embedding、rerank、引用、评测都影响结果。
- 多 Agent 不等于更聪明，常常只是更贵、更慢、更难控。
- 可视化平台适合快速搭建，但复杂逻辑最终可能需要代码和测试。
- 自托管要考虑数据库、向量库、对象存储、队列、备份和权限。

## 资料来源

- [Dify 文档](https://docs.dify.ai/)
- [Dify GitHub](https://github.com/langgenius/dify)
- [Langflow](https://github.com/langflow-ai/langflow)
- [Langflow Docs](https://docs.langflow.org/)
- [Langflow Context7](https://context7.com/langflow-ai/langflow)
- [RAGFlow](https://github.com/infiniflow/ragflow)
- [Flowise](https://github.com/FlowiseAI/Flowise)
- [LlamaIndex 文档](https://docs.llamaindex.ai/)
- [LlamaIndex GitHub](https://github.com/run-llama/llama_index)
- [LangGraph 文档](https://docs.langchain.com/oss/python/langgraph)
- [LangGraph GitHub](https://github.com/langchain-ai/langgraph)
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)
- [OpenAI Agents SDK Docs](https://openai.github.io/openai-agents-python/)
- [OpenAI Agents SDK Context7](https://context7.com/openai/openai-agents-python)
- [Microsoft Agent Framework GitHub](https://github.com/microsoft/agent-framework)
- [Microsoft Agent Framework docs](https://aka.ms/AgentFramework/Docs)
- [Semantic Kernel and Microsoft Agent Framework](https://devblogs.microsoft.com/agent-framework/semantic-kernel-and-microsoft-agent-framework/)
- [Google ADK](https://github.com/google/adk-python)
- [Google ADK Docs](https://google.github.io/adk-docs/)
- [Pydantic AI](https://github.com/pydantic/pydantic-ai)
- [Pydantic AI Docs](https://ai.pydantic.dev/)
- [Agno](https://github.com/agno-agi/agno)
- [Agno Docs](https://docs.agno.com/)
- [Agno Context7](https://context7.com/agno-agi/agno)
- [CrewAI](https://github.com/crewAIInc/crewAI)
- [AutoGen](https://github.com/microsoft/autogen)
- [Haystack](https://github.com/deepset-ai/haystack)
- [n8n](https://github.com/n8n-io/n8n)
