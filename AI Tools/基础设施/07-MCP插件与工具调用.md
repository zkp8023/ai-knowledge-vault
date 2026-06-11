# MCP 插件与工具调用

更新时间：2026-06-10

> 这类工具解决的是“让 AI 安全、标准化地连接文件、数据库、浏览器、GitHub、Slack、Obsidian 等外部工具”的问题。MCP 是当前最重要的开放协议之一；优先关注官方 SDK、官方/社区高星 server、可本地运行且权限边界清楚的项目。GitHub 星标为 2026-06-10 查询快照。

## 一句话选型

| 如果你想要 | 优先看 | 原因 |
|---|---|---|
| 理解 MCP 基本概念 | 官方文档、modelcontextprotocol/servers | 先弄清 Tools、Resources、Prompts 的边界 |
| 找现成 MCP Server | MCP Registry、awesome-mcp-servers、官方 servers、GitHub MCP Server、Smithery/Glama 类目录 | 覆盖文件、数据库、浏览器、GitHub、SaaS |
| 自己写 MCP Server | TypeScript SDK、Python SDK、FastMCP | 官方 SDK 标准，FastMCP 上手快 |
| 给 Agent 接大量 SaaS 工具 | Composio | 工具、鉴权、动作封装多 |
| 让 Agent 搭 n8n workflow | n8n-mcp | 把 n8n workflow 构建能力暴露给 Claude/Cursor/Windsurf 等 agent |
| 浏览器自动化 | Playwright MCP、Chrome DevTools MCP、browser-use、Stagehand | 适合网页操作、测试、采集和 agent 浏览 |

## 核心概念

| 概念 | 谁控制 | 做什么 | 例子 |
|---|---|---|---|
| Tools | 模型控制 | 让模型主动执行动作 | 写文件、查数据库、创建 GitHub issue、发送消息 |
| Resources | 应用控制 | 给模型提供只读上下文 | 文件内容、数据库 schema、API 文档、知识库片段 |
| Prompts | 用户控制 | 暴露可复用提示词模板 | 代码审查、会议总结、旅行规划 |
| Transport | 客户端/服务端约定 | MCP 通信方式 | stdio、HTTP/SSE、streamable HTTP 等 |

## 分类地图

| 子类 | 解决的问题 | 代表工具 |
|---|---|---|
| 协议与 SDK | 学协议、写 server/client | MCP 官方文档、TypeScript SDK、Python SDK、FastMCP |
| Server 集合 | 找文件、数据库、浏览器、GitHub 等连接器 | MCP Registry、modelcontextprotocol/servers、awesome-mcp-servers、GitHub MCP Server |
| 托管/目录平台 | 搜索、安装、管理 MCP server | Smithery、Glama、MCP.so、Composio |
| 浏览器与网页工具 | 让 AI 操作网页或提取网页数据 | Playwright MCP、Chrome DevTools MCP、browser-use、Stagehand |
| Agent 工具平台 | 给 Agent 提供鉴权和 SaaS actions | Composio、Zapier MCP 等 |
| 工作流构建 MCP | 让 Agent 创建和维护自动化流程 | n8n-mcp |
| 代码上下文工具 | 给 coding agent 提供新文档、代码语义检索和编辑能力 | Context7、Serena |

## 代表工具对比

| 工具 | 类型 | 能做什么 | 优势 | 不足 | 适合场景 | 开源/免费情况 |
|---|---|---|---|---|---|---|
| Model Context Protocol 官方文档 | 协议文档 | 定义 MCP server、tools、resources、prompts、transports | 标准源头，所有实现都应先看它 | 文档不等于安全配置，落地还要看客户端实现 | 学 MCP、设计工具边界 | 开放标准 |
| MCP Registry | 官方/半官方目录入口 | 汇总可安装的 MCP server，并展示 publisher、用途、安装入口和热度 | 当前能快速发现 Context7、Chrome DevTools MCP、Playwright、GitHub、Serena 等高价值 server | 目录热度不等于安全可信；安装前仍要审查权限、publisher 和仓库 | 快速发现和比较 MCP server | 免费目录 |
| modelcontextprotocol/servers | 官方/参考 server 集合 | 提供文件、GitHub、数据库等 server 参考实现 | GitHub 约 87k stars，官方入口，适合学习和复用 | 不代表每个 server 都适合生产直接用 | 本地工具接入、参考实现 | 开源，license 以仓库为准 |
| TypeScript SDK | 官方 SDK | 用 TS 写 MCP server/client | 前端/Node 生态友好，GitHub 约 13k stars | JS 运行环境和包供应链要管 | Node 工具、桌面插件、Web 服务集成 | 官方开源 |
| Python SDK | 官方 SDK | 用 Python 写 MCP server/client | Python 数据、AI、自动化生态友好，GitHub 约 23k stars | Python 环境依赖和权限要管理 | 数据库、脚本、ML 工具、Obsidian/文件工具 | MIT，开源免费 |
| FastMCP | Python MCP 框架 | 更快写 MCP server/client，封装样板代码 | GitHub 约 25k stars，开发体验好 | 抽象层要跟随协议变化 | 快速封装内部工具和数据源 | Apache-2.0，开源免费 |
| awesome-mcp-servers | 社区目录 | 汇总大量 MCP server | GitHub 约 88k stars，找工具最快 | 目录质量不等，需逐个审查 | 选型、发现 server | MIT，开源免费 |
| GitHub MCP Server | GitHub 官方 MCP server | 把 GitHub 仓库、issue、PR、code search、workflow 等能力暴露给 MCP 客户端和 coding agent | MIT，GitHub 约 30.5k stars；2026-06-09 仍有 push；官方来源清楚，适合替代来源不明的第三方 GitHub MCP server | 权限面很大，token scope、组织访问、写 issue/PR 和 workflow 操作必须最小化；不要给默认全仓库写权限 | 让 Claude Code / Codex / Cursor 等 Agent 查询仓库、处理 issue/PR、读取 GitHub 上下文 | MIT，开源免费 |
| Composio | Agent 工具平台 | 1000+ 工具包、鉴权、工具搜索、沙箱 workbench | GitHub 约 29k stars，SaaS 工具接入多 | 托管和鉴权边界要评估 | Agent 接 Gmail、GitHub、Slack、Notion 等 | MIT 仓库，平台能力另看官方 |
| n8n-mcp | n8n workflow MCP server | 让 Claude Desktop / Claude Code / Windsurf / Cursor 等通过 MCP 构建和维护 n8n workflows | MIT，GitHub 约 21.5k stars；2026-06 仍在 push；近期 GitHub/社区趋势源反复提到 n8n + MCP 自动化 | 会触达真实业务自动化流程，必须限制 n8n credential、workflow 激活和写入权限 | 用 agent 辅助搭建 n8n 自动化、把业务流程从描述转成 workflow 草稿 | MIT，开源免费 |
| Context7 | 文档上下文 MCP / CLI | 给 coding agent 注入当前版本的库文档和代码示例，减少过期 API 幻觉 | MIT，GitHub 约 57.1k stars；最新 release `ctx7@0.5.1` 为 2026-06-05；支持 CLI + Skills 和 MCP 两种模式 | 托管模式会把查询发到 Context7；私密项目需评估自托管、索引边界和 API key 暴露 | 编码时查新文档、减少废弃 API、补齐模型训练数据缺口 | MIT，开源免费 + 托管服务 |
| Serena | 代码语义检索与编辑 MCP | 通过 symbol 级检索、引用关系和编辑工具给 coding agent 类 IDE 能力 | MCP Registry 显示约 24.7k stars，适合大仓库减少整文件读取和低级搜索替换 | 依赖语言服务器/项目索引；首次配置和信任边界要管理 | 大仓库代码导航、语义改动、长期 agent 工作流 | 开源免费，license 以仓库为准 |
| browser-use | 浏览器 agent 工具 | 让 AI agent 操作网页和自动化在线任务 | GitHub 约 97k stars，浏览器任务生态热 | 网页操作风险高，稳定性受页面变化影响 | 网页自动化、采集、测试、表单流程 | MIT，开源免费 |
| Playwright MCP | 浏览器 MCP Server | 把 Playwright 浏览器自动化暴露给 AI | MCP Registry 显示约 33k stars，适合测试和可复现浏览器操作 | 权限高，可能操作真实账号 | 本地网页测试、截图、点击、表单验证 | 通常开源免费，按具体仓库确认 |
| Chrome DevTools MCP | 浏览器调试 MCP / CLI | 让 coding agent 控制和检查真实 Chrome，读取 console、network、截图和 performance trace | Google/Chrome DevTools 官方项目，适合前端调试和性能分析 | 权限很高；连接已有浏览器时可能读取真实账号和页面内容 | 前端排障、性能分析、浏览器状态核对 | 开源免费，license 以仓库为准 |
| Stagehand | AI 浏览器自动化 SDK | 把自然语言动作、结构化抽取和代码式 Playwright/CDP 自动化组合起来 | MIT，GitHub 约 22.8k stars，适合把探索性网页操作转成可复用流程 | 最佳体验通常依赖 LLM key 和 Browserbase；生产流程仍要缓存和兜底 | 网页采集、表单自动化、AI browser agent 原型 | MIT，开源免费 + 托管服务 |

## 具体怎么用

1. 先定义工具的输入输出 schema。
2. 区分只读 Resources 和可写 Tools。
3. 用 Python SDK / TypeScript SDK / FastMCP 封装。
4. 如果接 n8n-mcp 这类 workflow 工具，先禁用自动激活和高权限 credential，生成草稿后人工审核。
5. 在客户端里限制目录、环境变量、API Key 和可调用动作。
6. 加日志和 dry-run，避免模型误操作。

## 注意事项

- MCP 的风险主要来自工具权限：模型一旦能写文件、查数据库、发消息，就必须加边界和确认。
- Prompt injection 会通过网页、文档、数据库内容进入模型，不能让外部内容直接决定高权限动作。
- 名称相似的 MCP server 很多，安装前要核对来源、star、最近更新和权限说明。
- 本地 stdio server 也可能执行本机命令，安装前要看源码或只用可信项目。

## 资料来源

- [MCP 官方文档](https://modelcontextprotocol.io/docs/learn/server-concepts)
- [MCP Registry](https://github.com/mcp)
- [MCP 官方 servers](https://github.com/modelcontextprotocol/servers)
- [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [FastMCP](https://github.com/PrefectHQ/fastmcp)
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Composio](https://github.com/ComposioHQ/composio)
- [n8n-mcp](https://github.com/czlonkowski/n8n-mcp)
- [Context7 GitHub](https://github.com/upstash/context7)
- [Context7 Docs](https://context7.com/)
- [Serena](https://github.com/oraios/serena)
- [GitHub MCP Server](https://github.com/github/github-mcp-server)
- [browser-use](https://github.com/browser-use/browser-use)
- [Playwright MCP](https://github.com/microsoft/playwright-mcp)
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [Stagehand](https://github.com/browserbase/stagehand)
