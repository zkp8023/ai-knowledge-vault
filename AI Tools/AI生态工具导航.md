# AI 生态工具导航

更新时间：2026-06-10

这份笔记用于整理当前 AI 工具生态里值得关注的开源项目、网关、编程辅助工具和内容生产工具。筛选原则是：有明确官网或 GitHub 来源、能解决具体工作流问题、适合后续接入本地或团队工作流。

## 专题笔记索引

这一组专题笔记按大类放在子文件夹里，优先收录开源、免费、GitHub 星标高且用途清晰的 AI 工具；闭源商业产品只在它能代表关键能力或作为对照时保留。

### 基础设施

| 专题                                     | 主要解决的问题                                                     | 优先关注                                                              |
| -------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------- |
| [[AI Tools/基础设施/01-模型与供应商.md]]         | 底层模型从哪里来、能做什么、如何接入                                          | 开放权重模型、模型平台、商业 API 对照                                             |
| [[AI Tools/基础设施/02-模型路由与API网关.md]]     | 多模型、多供应商、多 API Key 的统一入口                                    | LiteLLM、New API、One API、LocalAI、9Router                           |
| [[AI Tools/基础设施/03-本地模型与自托管界面.md]]     | 本机/内网运行模型并提供可用界面                                            | Ollama、Open WebUI、vLLM、SGLang、omlx、GPT4All、LibreChat、LobeHub           |
| [[AI Tools/基础设施/04-AI编程与软件工程Agent.md]] | AI 读写代码、运行命令、修 bug、处理工程任务                                   | Gemini CLI、OpenCode、Aider、Crush、Qwen Code、CodeWhale、Trae Agent、oh-my-pi、Cline、Roo Code、OpenHands、Hermes Agent |
| [[AI Tools/基础设施/05-AI编程工具配置与切换.md]]    | 管理多个 AI 编程工具的 provider、MCP、Prompt、Skills、模型切换和 Codex App 增强 | CC Switch、cc-switch CLI、Claude Code Router、9Router、Codex++        |
| [[AI Tools/基础设施/06-Agent工作流与RAG平台.md]] | 构建 Agent、RAG、知识库和业务工作流                                      | Dify、Langflow、RAGFlow、LlamaIndex、OpenAI Agents SDK、LangGraph、Agno、Microsoft Agent Framework、Pydantic AI、Flowise             |
| [[AI Tools/基础设施/07-MCP插件与工具调用.md]]     | 让 AI 标准化连接文件、数据库、浏览器、GitHub 等工具                             | MCP Registry、Context7、GitHub MCP Server、Serena、n8n-mcp、Chrome DevTools MCP、FastMCP、Composio |


### Agent效率工具

| 专题 | 主要解决的问题 | 优先关注 |
|---|---|---|
| [[AI Tools/Agent效率工具/01-用量成本与配额监控.md]] | 统计 token、成本、额度、会话和历史任务 | ccusage、CodexBar、onWatch、agent-sessions |
| [[AI Tools/Agent效率工具/02-提示词规则与Skill库.md]] | 复用 prompt、rules、skills、workflow 和领域能力 | Compound Engineering Plugin、Taste Skill、google/skills、academic-research-skills、ECC、addyosmani/agent-skills、mattpocock/skills、antigravity-awesome-skills、scientific-agent-skills、Anthropic-Cybersecurity-Skills、Codex skills |
| [[AI Tools/Agent效率工具/03-上下文记忆与资料注入.md]] | 跨会话记忆、项目上下文、外部资料注入 | supermemory、claude-mem、agentmemory、OpenMemory、memorix、Context7、Serena |
| [[AI Tools/Agent效率工具/04-Token节省与路由压缩.md]] | 降低 token 浪费、复用额度、CLI 转 API、路由压缩 | Headroom、CodeGraph、Understand-Anything、CLIProxyAPI、9Router、OmniRoute、AIClient2API |
| [[AI Tools/Agent效率工具/05-输出约束与工作流模板.md]] | 让 Agent 输出更明确、可验证、少跑偏 | Archon、promptfoo、directional-prompting、Guardrails、Instructor、PydanticAI |

### Agent工作流

| 专题 | 主要解决的问题 | 优先关注 |
|---|---|---|
| [[AI Tools/Agent工作流/01-Superpowers-gstack-ECC与Skills工作流对比.md]] | 多套 Agent workflow / skill pack 同时使用时的冲突、组合和选型 | Superpowers、gstack、ECC、mattpocock/skills、Compound Engineering、BMAD、Agent Skills 标准 |

### 内容生成

| 专题 | 主要解决的问题 | 优先关注 |
|---|---|---|
| [[AI Tools/内容生成/01-视频生成.md]] | 文字、图片、脚本或素材生成视频 | Wan、HunyuanVideo、CogVideoX、FramePack、LTX-Video、HyperFrames、MoneyPrinterTurbo、ComfyUI |
| [[AI Tools/内容生成/02-图像生成与视觉工作流.md]] | 图片生成、修图、局部重绘和视觉 pipeline | ComfyUI、A1111、Fooocus、Diffusers、FLUX |
| [[AI Tools/内容生成/03-语音合成与语音克隆.md]] | 文本转语音、声音克隆和配音 | VoxCPM、CosyVoice、Fish Speech、F5-TTS、GPT-SoVITS、IndexTTS、Piper |
| [[AI Tools/内容生成/04-语音识别与会议转写.md]] | 音频转文字、字幕、会议纪要 | Whisper、whisper.cpp、FunASR、WhisperX |
| [[AI Tools/内容生成/05-音乐与音频生成.md]] | 歌曲、伴奏、音效和视频配乐 | AudioCraft、Riffusion、Suno、Udio |
| [[AI Tools/内容生成/06-数字人与虚拟主播.md]] | 数字人口播、视频翻译、口型同步 | HeyGen、Synthesia、LivePortrait、Wav2Lip、SadTalker |

### 知识工作

| 专题 | 主要解决的问题 | 优先关注 |
|---|---|---|
| [[AI Tools/知识工作/01-搜索研究与知识库.md]] | 搜索、抓网页、学术研究和资料问答 | Firecrawl、Crawl4AI、Scrapling、last30days-skill、Agent-Reach、PageIndex、Tavily、Exa、NotebookLM |
| [[AI Tools/知识工作/02-PPT文档与办公自动化.md]] | 文档转换、PPT 生成、办公自动化 | MarkItDown、Docling、Marker、OpenDataLoader PDF、Marp、Gamma |
| [[AI Tools/知识工作/03-数据分析表格与BI.md]] | 表格分析、数据可视化、BI 报表 | Data Formulator、PandasAI、Evidence、Julius |
| [[AI Tools/知识工作/04-评测观测安全与成本管理.md]] | LLM 评测、观测、安全和成本治理 | Langfuse、promptfoo、DeepEval、OpenAI Evals、Ragas、Phoenix、garak、Helicone |
## 分类总览

| 分类 | 解决的问题 | 代表工具 |
|---|---|---|
| 模型路由与 API 网关 | 把不同模型、供应商、账号、额度和调用格式统一到一个入口 | 9Router、OpenRouter、LiteLLM、Portkey、Claude Code Router |
| AI 编程工具配置与切换 | 管理 Claude Code、Codex、Gemini CLI、OpenCode 等工具的 provider、MCP、Prompt、Skills | CC Switch、cc-switch CLI |
| Agent 效率工具 | 提升 Agent 使用效率，包括用量监控、skill 库、记忆、token 节省和输出约束 | ccusage、Compound Engineering Plugin、Taste Skill、google/skills、academic-research-skills、ECC、addyosmani/agent-skills、mattpocock/skills、claude-mem、agentmemory、supermemory、Headroom、CodeGraph、Understand-Anything、CLIProxyAPI、Archon、promptfoo |
| Agent 工作流组合 | 比较多套 coding agent workflow、skill pack 和规则系统能否叠加使用 | Superpowers、gstack、ECC、mattpocock/skills、Compound Engineering、BMAD、Agent Skills 标准 |
| Agent / 工作流平台 | 搭建可复用的 Agent、RAG、自动化流程、软件开发代理或业务工作流 | Dify、Langflow、n8n、OpenHands、OpenAI Agents SDK、LangGraph、Agno、Microsoft Agent Framework、Pydantic AI、CrewAI、LlamaIndex |
| 本地模型与自托管界面 | 在本机或内网运行模型，并提供团队可用的聊天、知识库和 API 接入层 | Ollama、Open WebUI、SGLang、GPT4All、LibreChat、LobeHub |
| 内容生产与视觉工作流 | 自动生成短视频、图片、Stable Diffusion 工作流和素材管线 | MoneyPrinterTurbo、ComfyUI、Stable Diffusion WebUI |

## 模型路由与 API 网关

这一类工具的核心价值是“统一入口”：把 OpenAI、Anthropic、Gemini、OpenRouter、本地模型、第三方中转、多个账号或订阅额度整合到一个调用层。适合经常切换模型、需要 fallback、要控成本、要兼容多种 AI 编程工具的人。

| 工具 | 链接 | 能做什么 | 适合场景 | 注意事项 |
|---|---|---|---|---|
| 9Router | 官网：[9router.com](https://9router.com/)<br>GitHub：[decolua/9router](https://github.com/decolua/9router)<br>安装：`npm install -g 9router` | 本地 AI 路由网关。把 Claude Code、Codex、Cursor、Cline、Copilot、Gemini CLI、OpenCode 等工具接到一个 OpenAI-compatible endpoint；支持 40+ provider、100+ model、格式转换、额度跟踪、多账号轮询、自动 fallback、RTK token 压缩和可视化 dashboard。 | 多个 AI 编程工具共用一套模型路由；订阅额度经常打满；想在官方订阅、便宜 API、免费额度之间自动切换；想减少工具输出消耗的 token。 | 它涉及 provider 账号、代理、token 压缩和部分 IDE traffic intercept 能力。使用订阅或拦截类能力前，要先确认对应工具和服务条款允许这样做。 |
| OpenRouter | 官网：[openrouter.ai](https://openrouter.ai/)<br>模型文档：[Models](https://openrouter.ai/docs/guides/overview/models)<br>API 文档：[API Reference](https://openrouter.ai/docs/api-reference/overview) | 多模型 API 聚合平台。通过一个 API 访问数百个模型和供应商，提供 OpenAI 风格的请求/响应结构、模型列表、参数兼容信息和模型筛选能力。 | 想快速比较多个云端模型；产品里需要给用户切模型；不想逐个接入不同供应商 SDK；需要统一结算和调用入口。 | 它是托管服务，不是本地开源网关。生产环境要关注价格、限流、模型可用性、数据策略和供应商转发边界。 |
| LiteLLM | 文档：[docs.litellm.ai](https://docs.litellm.ai/)<br>GitHub：[BerriAI/litellm](https://github.com/BerriAI/litellm) | Python SDK + Proxy Server。把 100+ LLM provider 转成统一的 OpenAI input/output format，支持 `/chat/completions`、`/responses`、embeddings、images、audio、batches 等接口，并提供 retry、fallback、预算、项目级花费追踪和网关模式。 | 企业或团队想自建 LLM gateway；需要统一 Azure/OpenAI/Anthropic/Gemini/Ollama 等模型；要在应用层做预算、路由、fallback 和审计。 | 自托管时要认真处理鉴权、密钥、日志、版本升级和安全公告。它更偏平台层，不只是个人切模型工具。 |
| Portkey AI Gateway | 文档：[AI Gateway](https://portkey.ai/docs/product/ai-gateway)<br>GitHub：[Portkey-AI/gateway](https://github.com/Portkey-AI/gateway) | AI Gateway。支持 universal API、缓存、fallback、条件路由、自动重试、circuit breaker、负载均衡、canary test、预算限制、rate limit、guardrails 和 MCP 相关能力。 | 需要生产级 LLM 网关、模型灰度、稳定性保护、成本控制和请求治理的团队。 | 功能更偏企业级网关。个人使用可先从本地 gateway 起步，生产使用前要确认部署方式、数据留存和商业功能边界。 |
| Claude Code Router | GitHub：[musistudio/claude-code-router](https://github.com/musistudio/claude-code-router)<br>中文文档：[Claude Code Router Docs](https://musistudio.github.io/claude-code-router/zh-CN/docs/) | Claude Code 专用路由层。支持按任务路由到不同模型、多个 provider、请求/响应 transformer、`/model` 动态切换、命令行模型管理和 GitHub Actions 集成。 | 想继续用 Claude Code 交互体验，但底层模型或 provider 由自己控制；想按“后台任务、长上下文、思考任务”等不同场景切模型。 | 它和 Claude Code 强绑定。使用第三方 provider 时要关注上下文兼容、工具调用格式、账单和失败恢复。 |

## AI 编程工具配置与切换

这一类不是“模型本身”，而是管理多套 AI 编程工具的配置、账号、provider、MCP、Prompt 和 Skills。详细对比已迁移到 [[AI Tools/基础设施/05-AI编程工具配置与切换.md]]。

## Agent / 工作流平台

这一类工具负责把模型变成可落地的应用、Agent、RAG、自动化流程或软件开发代理。它们更像“AI 应用操作系统”或“业务流程编排层”。

| 工具 | 链接 | 能做什么 | 适合场景 | 注意事项 |
|---|---|---|---|---|
| Dify | 官网：[dify.ai](https://dify.ai/)<br>GitHub：[langgenius/dify](https://github.com/langgenius/dify)<br>文档：[docs.dify.ai](https://docs.dify.ai/) | 开源 LLM 应用开发平台。提供可视化 workflow、RAG pipeline、Agent、模型管理、Prompt IDE、日志观测、API 发布和后端服务能力。支持大量商业/开源模型和 OpenAI-compatible provider。 | 快速做企业知识库、客服机器人、Agent workflow、内部工具、RAG 应用，并希望从原型走到生产。 | 自托管需要 PostgreSQL、Redis、向量库、对象存储等组件。团队使用时要设计空间、权限、数据隔离和日志留存策略。 |
| Langflow | 官网：[langflow.org](https://langflow.org/)<br>GitHub：[langflow-ai/langflow](https://github.com/langflow-ai/langflow)<br>文档：[docs.langflow.org](https://docs.langflow.org/) | 可视化 Agent 和 workflow 平台。支持构建 AI agents、workflows、RAG、API 和 MCP server，把每个 workflow 变成可供应用或 MCP 客户端调用的工具。 | 需要低代码搭建 Agent/RAG，又想保留 Python 组件定制、API 发布和 MCP 接入能力。 | 可视化流复杂后仍要做代码审查、权限设计、版本固定和生产观测。 |
| n8n | 官网：[n8n.io](https://n8n.io/)<br>GitHub：[n8n-io/n8n](https://github.com/n8n-io/n8n)<br>模板：[n8n templates](https://n8n.io/workflows/) | 工作流自动化平台，带原生 AI 能力。能用可视化节点 + JavaScript/Python 连接 400+ 集成，构建 AI agent workflow、RAG、IT 运维、安全运营、CRM 自动化和数据同步流程。 | 把 AI 接入已有业务系统；让模型参与 Slack、Notion、Webhook、数据库、邮件、CRM 等自动化；低代码和代码混合。 | 不是纯开源 MIT，而是 fair-code / source-available 授权。商用、分发、企业功能和自托管规模要看 license。 |
| OpenHands | 官网：[openhands.dev](https://openhands.dev/)<br>GitHub：[OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)<br>文档：[docs.openhands.dev](https://docs.openhands.dev/) | AI 软件开发代理平台。提供 Software Agent SDK、CLI、Web GUI 和云端形态，让 agent 读写代码、运行命令、浏览网页、处理工程任务，并可本地运行或扩展到云端多 agent。 | 自动修 bug、写功能、迁移代码、跑测试、处理 issue/PR 类任务；想研究或部署自主软件工程 agent。 | 代理会执行命令和改文件，必须在隔离环境、权限边界和代码审查流程下使用。模型能力、工具权限和仓库质量会明显影响结果。 |
| LangGraph | GitHub：[langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)<br>文档：[LangGraph Docs](https://docs.langchain.com/oss/python/langgraph/) | 用图结构构建 resilient agents。适合把复杂 Agent 流程拆成节点、边、状态、循环和人工介入点，支持更可控的多步骤推理和工具调用。 | 需要自己写代码构建稳定 Agent，而不是只用可视化平台；适合长流程、多 agent、人工审批、状态恢复。 | 更偏开发框架，需要工程能力。过度设计会让简单任务复杂化，建议只在流程状态和回滚真的重要时引入。 |
| OpenAI Agents SDK | GitHub：[openai/openai-agents-python](https://github.com/openai/openai-agents-python)<br>文档：[OpenAI Agents SDK Docs](https://openai.github.io/openai-agents-python/) | OpenAI 官方多 Agent 工作流框架，支持 agents、tools、handoffs、guardrails、sessions、tracing、MCP、human-in-the-loop 和 realtime agents。 | Python 项目接入 OpenAI Responses / Chat Completions API、多 Agent 编排、工具调用、追踪和安全检查。 | 最佳体验仍贴 OpenAI API 和托管工具；要关注模型成本、数据边界和 guardrails 覆盖范围。 |
| Agno | 官网：[agno.com](https://agno.com/)<br>GitHub：[agno-agi/agno](https://github.com/agno-agi/agno)<br>文档：[docs.agno.com](https://docs.agno.com/) | Agent platform SDK / control plane，用于构建、运行和管理 agent platforms，覆盖 tracing、scheduling、RBAC、memory、permissions 和 human-review loops。 | 希望把多个 Agent 管成平台，而不是只写单个 agent 脚本；需要权限、调度、追踪和人工审核。 | 概念和部署比轻量 SDK 重，落地前要确认自托管/托管边界、权限模型和数据归属。 |
| CrewAI | 官网：[crewai.com](https://www.crewai.com/)<br>GitHub：[crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | 多 Agent 协作框架。核心是定义不同角色的 autonomous agents，让它们协同完成复杂任务，例如研究、分析、写作、自动化执行和流程编排。 | 想用“研究员、分析师、执行者、审稿人”这类角色分工来组织任务；适合原型和自动化流程实验。 | 多 Agent 容易增加 token 成本和不可控性。正式场景要加日志、评估、权限控制和失败处理。 |
| LlamaIndex | 官网/文档：[developers.llamaindex.ai](https://developers.llamaindex.ai/)<br>GitHub：[run-llama/llama_index](https://github.com/run-llama/llama_index) | 文档 Agent、RAG 和 OCR 生态。用于文档解析、索引、检索、结构化抽取、文档 Agent 和知识库问答；LlamaParse 负责复杂文档解析和 agentic OCR。 | 企业文档问答、论文/合同/财报解析、结构化信息抽取、RAG 管线和文档型 Agent。 | RAG 效果取决于解析质量、chunk 策略、索引、重排和评估。不要只接向量库就默认“知识库可用”。 |

## 本地模型与自托管界面

这一类工具适合本地推理、内网部署、隐私敏感数据处理，以及给非技术用户提供可用的聊天/知识库界面。

| 工具 | 链接 | 能做什么 | 适合场景 | 注意事项 |
|---|---|---|---|---|
| Ollama | 官网：[ollama.com](https://ollama.com/)<br>GitHub：[ollama/ollama](https://github.com/ollama/ollama) | 本地大模型运行和管理工具。可以拉取、运行、管理 Kimi、GLM、MiniMax、DeepSeek、Qwen、Gemma 等模型，提供 REST API，并可被 Claude Code、Codex、OpenCode、Open WebUI 等工具接入。 | 本地实验模型、离线/内网场景、私有数据初步处理、给 Open WebUI 或 LiteLLM 提供本地 backend。 | 本地模型质量、上下文长度和速度受硬件影响很大。不要把 Ollama 服务暴露到公网；需要额外注意端口、鉴权和防火墙。 |
| Open WebUI | 官网/文档：[openwebui.com](https://openwebui.com/)<br>GitHub：[open-webui/open-webui](https://github.com/open-webui/open-webui)<br>文档：[docs.openwebui.com](https://docs.openwebui.com/) | 自托管 AI Web 界面。支持 Ollama、OpenAI API 和 OpenAI-compatible endpoint，可做多用户聊天、知识库、RAG、函数/工具扩展和团队界面。 | 给本地模型或内部模型提供 ChatGPT 类界面；团队共享知识库；连接 Ollama、LiteLLM、OpenRouter、LM Studio 等 backend。 | 多用户环境要配置认证、权限、数据目录、备份和模型访问策略。插件和函数扩展要当作高权限代码看待。 |
| SGLang | 官网：[sglang.io](https://www.sglang.io/)<br>GitHub：[sgl-project/sglang](https://github.com/sgl-project/sglang) | 高性能 LLM/VLM serving 框架，提供低延迟、高吞吐、OpenAI-compatible API、结构化输出和多硬件部署。 | 生产推理服务、GPU 集群、DeepSeek/Qwen/Llama 等模型 serving、RL/post-training rollout backend。 | 更偏工程部署，不是普通用户聊天界面；要跟进安全公告、版本和硬件兼容。 |
| LibreChat | 官网：[librechat.ai](https://www.librechat.ai/)<br>GitHub：[danny-avila/LibreChat](https://github.com/danny-avila/LibreChat) | 自托管多模型聊天平台，支持 provider 切换、MCP、Artifacts、Code Interpreter、web search、多用户认证和会话搜索。 | 团队自托管 ChatGPT 类工作台、多模型统一入口、MCP 工具和聊天治理。 | 功能多，部署和升级要管理数据库、Redis、认证、权限和数据留存。 |

## 内容生产与视觉工作流

这一类工具更偏“输出成品”：短视频、图像、设计素材、AI 视觉流程。适合内容团队、独立创作者、自动化营销和视觉实验。

| 工具 | 链接 | 能做什么 | 适合场景 | 注意事项 |
|---|---|---|---|---|
| MoneyPrinterTurbo | GitHub：[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)<br>介绍页：[Evermx 介绍](https://evermx.com/open-source/moneyprinterturbo-ai-short-video-generation-automated-content-creation)<br>Docker：`moneyprinterturbo/moneyprinterturbo` | 一键生成高清短视频。输入主题或关键词后，自动生成脚本、寻找素材、生成字幕、添加背景音乐/配音，并合成为短视频。支持 OpenAI、DeepSeek、Gemini、Moonshot、Ollama、Qwen 等模型作为脚本生成来源。 | 批量生成短视频草稿、营销素材、资讯类视频、TikTok/抖音/Shorts 原型；想把选题到成片流程自动化。 | 生成质量依赖 LLM、素材库和字幕方案。第三方介绍提到素材多来自 Pexels/Pixabay，容易有 stock footage 风格；短视频更合适，长视频和高原创视觉需要额外人工加工。 |
| ComfyUI | 官网：[comfy.org](https://www.comfy.org/)<br>GitHub：[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 节点式 diffusion 工作流工具。通过 graph/nodes 搭建文生图、图生图、视频、ControlNet、LoRA、upscale、批处理等流程，也能作为 API/backend 使用。 | 想精细控制 Stable Diffusion / Flux / SDXL 等视觉生成流程；需要保存和复用复杂视觉 pipeline；适合研究、批处理和产品化后端。 | 学习成本比普通 WebUI 高。节点、模型、插件版本容易互相影响，生产环境要固定版本和 workflow。 |
| Stable Diffusion WebUI | GitHub：[AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)<br>Wiki：[项目 Wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki) | Gradio 实现的 Stable Diffusion Web UI。支持 txt2img、img2img、inpainting、outpainting、prompt matrix、upscale、训练、扩展生态、safetensors checkpoint 等。 | 快速上手本地图像生成；使用大量社区扩展；非节点式操作更适合普通用户。 | 项目和扩展生态庞大但环境依赖复杂。不同 checkpoint、扩展、Python/Torch 版本可能导致兼容问题。 |

## 怎么选

| 你的目标 | 优先看 |
|---|---|
| 给 Claude Code / Codex / Cursor 统一模型入口、自动 fallback | 9Router、Claude Code Router、LiteLLM |
| 给产品接入多个模型供应商 | OpenRouter、LiteLLM、Portkey |
| 管理多个 AI 编程 CLI 的配置和 MCP | CC Switch |
| 只想在 Claude Code 里一条命令切 provider | cc-switch CLI |
| 做企业知识库、RAG、Agent 应用 | Dify、LlamaIndex、Open WebUI |
| 做业务自动化和跨系统流程 | n8n、Dify、LangGraph |
| 做自主软件开发代理 | OpenHands、LangGraph、CrewAI |
| 本机跑模型 | Ollama + Open WebUI；桌面私有聊天可看 GPT4All；生产 serving 可看 vLLM / SGLang |
| 批量生成短视频 | MoneyPrinterTurbo |
| 做复杂视觉生成 workflow | ComfyUI |

## 后续可补充

这些工具也属于 AI 生态，但本版未展开，后续可以继续补：

- `aider`：命令行 AI 结对编程工具。
- `Continue` / `Cline` / `Roo Code`：IDE 内的 AI 编程代理。
- `LM Studio` / `llama.cpp`：本地模型运行与服务。
- `AnythingLLM` / `Flowise`：知识库、RAG 和低代码 LLM 应用。
- `ccusage` / `AgentsView`：Claude Code / Codex 会话、token、成本和历史查看。
- `OpenClaw`：新一代开源 AI agent 工具，但需继续审查 license、权限面和项目演进风险。

## 资料来源

- 9Router：[官网](https://9router.com/)；[GitHub](https://github.com/decolua/9router)
- OpenRouter：[Models 文档](https://openrouter.ai/docs/guides/overview/models)；[API Reference](https://openrouter.ai/docs/api-reference/overview)
- LiteLLM：[文档](https://docs.litellm.ai/)；[GitHub](https://github.com/BerriAI/litellm)
- Portkey：[AI Gateway 文档](https://portkey.ai/docs/product/ai-gateway)；[GitHub](https://github.com/Portkey-AI/gateway)
- Claude Code Router：[GitHub](https://github.com/musistudio/claude-code-router)；[中文文档](https://musistudio.github.io/claude-code-router/zh-CN/docs/)
- CC Switch：[官网](https://cc-switch.cc/en)；[GitHub](https://github.com/farion1231/cc-switch)
- cc-switch CLI：[GitHub](https://github.com/Adithya-13/cc-switch)；[npm](https://www.npmjs.com/package/@adithya-13/cc-switch)
- Dify：[官网](https://dify.ai/)；[GitHub](https://github.com/langgenius/dify)；[文档](https://docs.dify.ai/)
- Langflow：[GitHub](https://github.com/langflow-ai/langflow)；[文档](https://docs.langflow.org/)；[Context7](https://context7.com/langflow-ai/langflow)
- n8n：[官网](https://n8n.io/)；[GitHub](https://github.com/n8n-io/n8n)
- OpenHands：[官网](https://openhands.dev/)；[GitHub](https://github.com/OpenHands/OpenHands)；[文档](https://docs.openhands.dev/)
- Hermes Agent：[GitHub](https://github.com/NousResearch/hermes-agent)；[文档](https://hermes-agent.nousresearch.com/docs)
- ECC：[GitHub](https://github.com/affaan-m/ECC)；[官网](https://ecc.tools)
- CodeGraph：[GitHub](https://github.com/colbymchenry/codegraph)；[文档](https://colbymchenry.github.io/codegraph/)
- addyosmani/agent-skills：[GitHub](https://github.com/addyosmani/agent-skills)
- claude-mem：[GitHub](https://github.com/thedotmack/claude-mem)
- agentmemory：[GitHub](https://github.com/rohitg00/agentmemory)
- mattpocock/skills：[GitHub](https://github.com/mattpocock/skills)
- Compound Engineering Plugin：[GitHub](https://github.com/EveryInc/compound-engineering-plugin)；[Context7](https://context7.com/everyinc/compound-engineering-plugin)
- Taste Skill：[GitHub](https://github.com/Leonxlnx/taste-skill)；[官网](https://tasteskill.dev/)
- academic-research-skills：[GitHub](https://github.com/Imbad0202/academic-research-skills)
- google/skills：[GitHub](https://github.com/google/skills)
- last30days-skill：[GitHub](https://github.com/mvanhorn/last30days-skill)；[Context7](https://context7.com/mvanhorn/last30days-skill)
- Agent-Reach：[GitHub](https://github.com/Panniantong/Agent-Reach)
- Understand-Anything：[GitHub](https://github.com/Lum1104/Understand-Anything)；[官网](https://understand-anything.com/)
- Headroom：[GitHub](https://github.com/chopratejas/headroom)；[文档](https://headroom-docs.vercel.app/docs)
- n8n-mcp：[GitHub](https://github.com/czlonkowski/n8n-mcp)
- GitHub MCP Server：[GitHub](https://github.com/github/github-mcp-server)
- CodeWhale：[GitHub](https://github.com/Hmbown/CodeWhale)
- oh-my-pi：[GitHub](https://github.com/can1357/oh-my-pi)；[官网](https://omp.sh/)
- omlx：[GitHub](https://github.com/jundot/omlx)
- PageIndex：[GitHub](https://github.com/VectifyAI/PageIndex)
- Scrapling：[GitHub](https://github.com/D4Vinci/Scrapling)；[文档](https://scrapling.readthedocs.io/en/latest/)
- OpenDataLoader PDF：[GitHub](https://github.com/opendataloader-project/opendataloader-pdf)；[文档](https://opendataloader.org/)
- LangGraph：[GitHub](https://github.com/langchain-ai/langgraph)；[文档](https://docs.langchain.com/oss/python/langgraph/)
- OpenAI Agents SDK：[GitHub](https://github.com/openai/openai-agents-python)；[文档](https://openai.github.io/openai-agents-python/)；[Context7](https://context7.com/openai/openai-agents-python)
- Agno：[GitHub](https://github.com/agno-agi/agno)；[文档](https://docs.agno.com/)；[Context7](https://context7.com/agno-agi/agno)
- Pydantic AI：[GitHub](https://github.com/pydantic/pydantic-ai)；[文档](https://ai.pydantic.dev/)
- CrewAI：[官网](https://www.crewai.com/)；[GitHub](https://github.com/crewAIInc/crewAI)
- LlamaIndex：[文档](https://developers.llamaindex.ai/)；[GitHub](https://github.com/run-llama/llama_index)
- Ollama：[官网](https://ollama.com/)；[GitHub](https://github.com/ollama/ollama)
- Open WebUI：[官网](https://openwebui.com/)；[GitHub](https://github.com/open-webui/open-webui)；[文档](https://docs.openwebui.com/)
- SGLang：[官网](https://www.sglang.io/)；[GitHub](https://github.com/sgl-project/sglang)
- LibreChat：[官网](https://www.librechat.ai/)；[GitHub](https://github.com/danny-avila/LibreChat)
- LobeHub / LobeChat：[GitHub](https://github.com/lobehub/lobe-chat)
- GPT4All：[GitHub](https://github.com/nomic-ai/gpt4all)
- MoneyPrinterTurbo：[GitHub](https://github.com/harry0703/MoneyPrinterTurbo)；[Evermx 介绍](https://evermx.com/open-source/moneyprinterturbo-ai-short-video-generation-automated-content-creation)
- HyperFrames：[GitHub](https://github.com/heygen-com/hyperframes)；[文档](https://hyperframes.heygen.com/)
- VoxCPM：[GitHub](https://github.com/OpenBMB/VoxCPM)；[官网](https://voxcpm.net/)
- ComfyUI：[官网](https://www.comfy.org/)；[GitHub](https://github.com/Comfy-Org/ComfyUI)
- Stable Diffusion WebUI：[GitHub](https://github.com/AUTOMATIC1111/stable-diffusion-webui)；[Wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki)
- OpenAI Evals：[GitHub](https://github.com/openai/evals)
- Crush：[GitHub](https://github.com/charmbracelet/crush)；[Context7](https://context7.com/charmbracelet/crush)；[releases](https://github.com/charmbracelet/crush/releases)
- Trae Agent：[GitHub](https://github.com/bytedance/trae-agent)；[Context7](https://context7.com/bytedance/trae-agent)
- Archon：[GitHub](https://github.com/coleam00/Archon)；[文档](https://archon.diy/docs)；[releases](https://github.com/coleam00/Archon/releases)
- Microsoft Agent Framework：[GitHub](https://github.com/microsoft/agent-framework)；[文档](https://aka.ms/AgentFramework/Docs)；[Semantic Kernel 迁移说明](https://devblogs.microsoft.com/agent-framework/semantic-kernel-and-microsoft-agent-framework/)
