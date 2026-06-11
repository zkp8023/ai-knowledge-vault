# Token节省与路由压缩

更新时间：2026-06-04

> 这类工具解决的是“如何减少 token 浪费、复用免费额度、压缩上下文、把多个 CLI/订阅转换成统一 API”的问题。它们往往和模型路由、API 网关、CLI 代理有关，能提升 Agent 使用效率，但也最容易涉及账号、代理、服务条款和安全边界。

## 一句话选型

| 如果你想要 | 优先看 | 原因 |
|---|---|---|
| 把多个 CLI 包装成兼容 API | CLIProxyAPI | GitHub 约 35.8k stars，支持 Gemini CLI、Antigravity、ChatGPT Codex、Claude Code、Grok Build 等 |
| 压缩工具输出、日志和 RAG chunks | Headroom | Apache-2.0，GitHub 约 10.1k stars，支持 library、proxy、MCP server 和 agent wrap |
| 减少代码探索 token 和工具调用 | CodeGraph、Understand-Anything | CodeGraph 偏本地符号/调用图 MCP；Understand-Anything 偏跨 Agent 的代码库知识图谱、dashboard 和 onboarding |
| 多工具免费网关和压缩 | 9Router、OmniRoute | 支持多 provider、fallback、token 压缩或节省策略 |
| 客户端请求模拟成 API | AIClient2API | 支持 Gemini CLI、Antigravity、Codex、Grok、Kiro 等客户端请求转换 |
| 正规多模型网关和成本控制 | LiteLLM、New API、One API | 更偏通用 LLM gateway，详见 [[AI Tools/基础设施/02-模型路由与API网关.md]] |

## 分类地图

| 子类           | 解决的问题                                      | 代表工具                            |
| ------------ | ------------------------------------------ | ------------------------------- |
| CLI 转 API    | 把 CLI/客户端能力包装成 OpenAI/Gemini/Claude 兼容 API | CLIProxyAPI、AIClient2API        |
| 多工具路由压缩      | 多 AI 编程工具统一 endpoint、fallback、token 压缩     | 9Router、OmniRoute               |
| 企业级网关控费      | 预算、限流、日志、fallback、成本统计                     | LiteLLM、Portkey、New API、One API |
| Prompt/上下文压缩 | 减少重复上下文、复用规则、技能和代码结构索引 | Headroom、CodeGraph、Understand-Anything、skill、memory、摘要缓存 |

## 代表工具对比

| 工具 | 类型 | 能做什么 | 优势 | 不足 | 适合场景 | 开源/免费情况 |
|---|---|---|---|---|---|---|
| CLIProxyAPI | CLI 包装 API 服务 | 将 Gemini CLI、Antigravity、ChatGPT Codex、Claude Code、Grok Build 包装成 OpenAI/Gemini/Claude/Codex 兼容 API | MIT，GitHub 约 35.8k stars；符合 10k+ 收录规则；能复用 CLI/客户端额度 | 涉及客户端模拟、账号和服务条款，生产使用风险高 | 个人实验、多 CLI 统一 API、研究客户端到 API 的桥接 | MIT，开源免费 |
| Headroom | 上下文压缩层 / MCP server / proxy | 在工具输出、日志、文件、RAG chunks 和会话历史进入 LLM 前压缩，支持 Python/TypeScript library、proxy、agent wrap 和 MCP 工具 | Apache-2.0，GitHub 约 10.1k stars；GitHub daily/weekly/monthly trending；最新 release v0.22.4 为 2026-06-01；官方 README 标注 60-95% token 节省 | 真实节省率必须按任务抽样验证；压缩可能丢失调试细节；跨 agent memory 和 `headroom learn` 会改写规则文件，使用前要审权限 | 日志较长、RAG chunk 多、工具输出爆量、希望给 Claude/Codex/Cursor/Aider 包一层压缩 | Apache-2.0，开源免费 |
| CodeGraph | 本地代码知识图谱 / MCP 工具 | 为 Claude Code、Codex、Cursor、OpenCode、Hermes Agent 等预索引仓库符号、调用关系和代码结构，减少探索型工具调用 | MIT，GitHub 约 37.5k stars；GitHub monthly trending；最新 release 2026-06-01 | 需要先初始化索引；只有 agent 真实调用 CodeGraph 工具时才节省 token | 大仓库代码理解、架构问题、减少 grep/read/tool call | MIT，开源免费 |
| Understand-Anything | 代码库知识图谱 / Agent 插件 | 扫描代码库并生成 `.understand-anything/knowledge-graph.json`、dashboard、guided tour、impact analysis 和 onboarding 内容 | MIT，GitHub 约 50.1k stars；最新 release 2026-05-19；支持 Claude Code、Codex、Cursor、Copilot、Gemini CLI、OpenCode、Hermes 等 | 会生成较大的本地知识图谱；LLM 语义摘要仍需抽样核对，不能替代真实调用链审查 | 新仓库 onboarding、代码库地图、团队共享架构图、减少重复读文件 | MIT，开源免费 |
| 9Router | AI 编程本地路由 | 连接 Claude Code、Codex、Cursor、Cline、Copilot 等到统一 endpoint，支持 fallback 和 token 压缩 | MIT，GitHub 约 15.9k stars；面向 AI coding 工具效率优化 | 账号、代理、拦截类能力要审慎使用 | 多工具统一入口、额度轮询、失败切换 | MIT，开源免费 |
| OmniRoute | 免费 AI 网关 | 一个 endpoint 连接 Claude Code、Codex、Cursor、Cline、Copilot；描述中强调 RTK+Caveman 压缩节省 token | MIT，GitHub 约 5.7k stars；压缩和免费 provider 定位明显 | 未达 10k；高压缩策略可能影响输出质量；服务条款风险需核对 | 想实验 token 压缩、免费 provider 和多工具路由 | MIT，开源免费 |
| AIClient2API | 客户端到 API 转换 | 模拟 Gemini CLI、Antigravity、Codex、Grok、Kiro 等客户端请求并兼容 OpenAI API | GitHub 约 8.1k stars，覆盖多个客户端 | GPL-3.0；未达 10k；模拟客户端请求存在合规和稳定风险 | 个人实验、客户端额度转 API 的研究 | GPL-3.0，开源免费 |
| LiteLLM / New API / One API | 通用 LLM 网关 | 模型路由、预算、日志、fallback、统一 API | 更适合规范化和团队使用 | 不一定能压缩 token；需要自托管治理 | 团队控费、模型统一入口 | 多数开源，详见模型路由笔记 |

## 具体怎么用

- 合规优先：团队或生产环境优先用 LiteLLM / New API / One API 这类正规网关。
- 个人效率实验：9Router / CLIProxyAPI / OmniRoute 可作为本地实验，但要先看 README、issue 和服务条款风险。
- 降低 token：先用 [[AI Tools/Agent效率工具/01-用量成本与配额监控.md]] 找出浪费，再用 Headroom、skill、规则、摘要缓存、上下文裁剪、CodeGraph / Understand-Anything 这类代码结构索引和路由压缩处理。

## 注意事项

- “节省 token”可能牺牲输出质量，尤其是复杂代码和长上下文任务。
- Headroom 这类压缩层要先在低风险任务抽样对比原始输出和压缩输出，确认没有丢掉错误栈、路径、行号和证据链。
- CLI/客户端转 API 可能违反服务条款或导致账号风险，必须自行核对。
- 免费 provider 和额度轮询不适合承载关键生产任务。
- 统一 endpoint 会集中密钥和流量，安全风险高。

## 资料来源

- [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)
- [Headroom](https://github.com/chopratejas/headroom)
- [Headroom 文档](https://headroom-docs.vercel.app/docs)
- [CodeGraph](https://github.com/colbymchenry/codegraph)
- [Understand-Anything](https://github.com/Lum1104/Understand-Anything)
- [9Router](https://github.com/decolua/9router)
- [OmniRoute](https://github.com/diegosouzapw/OmniRoute)
- [AIClient2API](https://github.com/justlovemaki/AIClient2API)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [New API](https://github.com/QuantumNous/new-api)
- [One API](https://github.com/songquanpeng/one-api)
