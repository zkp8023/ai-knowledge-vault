# AI 编程与软件工程 Agent

更新时间：2026-06-05

> 这类工具解决的是“让 AI 读写代码、理解仓库、运行命令、修 bug、写测试、处理 issue/PR”的问题。优先关注开源免费、可接本地模型或自带 BYOK 的工具；闭源 IDE/订阅工具作为能力参考。GitHub 星标为 2026-06-02 查询快照。

## 一句话选型

| 如果你想要 | 优先看 | 原因 |
|---|---|---|
| 开源终端 AI 编程助手 | Gemini CLI、OpenCode、Aider、Crush、Qwen Code、CodeWhale、Trae Agent、oh-my-pi | 适合命令行、Git 工作流、BYOK |
| VS Code 内 Agent | Cline、Roo Code、Continue | 能读写文件、执行命令、接多模型 |
| 自主软件工程代理平台 | OpenHands | 更接近“给任务，让它在沙箱里做完” |
| 长期运行和自我学习 Agent | Hermes Agent | GitHub 约 176.8k stars，MIT，最新 release 2026-05-29；支持 CLI、消息网关、skills、memory 和定时任务 |
| 企业/团队代码检查和规则化 AI | Continue | 配置可版本化，适合团队治理 |
| 当前最高完成质量 | Codex、Claude Code、Cursor、Windsurf | 闭源/订阅为主，但能力强，作为对照 |

## 分类地图

| 子类 | 解决的问题 | 代表工具 |
|---|---|---|
| 终端结对编程 | 在 CLI 里改文件、提交 diff、解释代码 | Gemini CLI、OpenCode、Aider、Crush、Qwen Code、CodeWhale、Trae Agent、oh-my-pi、Claude Code、Codex |
| IDE Agent | 在编辑器里规划、改文件、跑命令 | Cline、Roo Code、Continue、Cursor、Windsurf |
| 软件工程 Agent 平台 | 自动处理 issue、功能、测试、PR | OpenHands、SWE-agent 类项目 |
| 长期运行 / 自我学习 Agent | 跨 CLI、消息平台、skills、memory 和定时任务调度工程工作 | Hermes Agent |
| 配置与模型切换 | 管理 provider、MCP、prompt、路由 | 详见 [[AI Tools/基础设施/05-AI编程工具配置与切换.md]] |

## 代表工具对比

| 工具 | 类型 | 能做什么 | 优势 | 不足 | 适合场景 | 开源/免费情况 |
|---|---|---|---|---|---|---|
| Gemini CLI | 开源终端 AI agent | 在终端中使用 Gemini 处理代码理解、文件修改、命令执行和 MCP 工具调用 | Apache-2.0，GitHub 约 104.9k stars，Google 官方项目，更新活跃 | 默认能力和额度依赖 Gemini 账号/API；大型仓库仍要控制权限和验证范围 | 想在 CLI 中使用 Gemini、需要开源终端 agent、需要 MCP 集成 | Apache-2.0，开源免费 |
| OpenCode | 开源 coding agent | 终端里读写代码、运行命令、使用工具完成开发任务 | GitHub 约 168k stars，开源定位清晰，适合 BYOK | 生态和稳定性要按版本实测 | 终端开发、替代闭源 coding agent、接本地/第三方模型 | MIT，开源免费 |
| Qwen Code | 开源终端 AI coding agent | 面向 Qwen / OpenAI-compatible 模型的终端代码代理，支持读写文件和工程任务 | Apache-2.0，GitHub 约 24.8k stars，中文模型生态友好，更新活跃 | 相比 Gemini CLI / Claude Code 仍需实测复杂仓库能力和工具调用稳定性 | 中文开发工作流、Qwen 模型优先、想用开源 CLI agent | Apache-2.0，开源免费 |
| Crush | 终端 AI coding agent / TUI | 在终端里管理项目会话、读写文件、执行 shell、接 LSP、MCP 和多模型 provider | GitHub 约 25k stars；最新稳定 release v0.75.0 为 2026-06-02，2026-06-05 仍有 nightly；支持 Windows PowerShell、WSL、macOS、Linux 等 | 当前 license 为 `FSL-1.1-MIT`，有竞争性使用限制，未来转 MIT；会读取项目文件、执行命令和调用 MCP，权限边界要先审 | 想要终端 TUI、会话管理、LSP 诊断、MCP 扩展和多模型 BYOK 的 coding agent | FSL-1.1-MIT，内部使用和非竞争用途较友好，商用分发需审 license |
| Trae Agent | 研究友好型终端 software engineering agent | 用 CLI 执行自然语言软件工程任务，支持文件编辑、bash、sequential thinking、trajectory 记录和多 LLM provider | MIT，GitHub 约 11.6k stars；ByteDance 开源，README 标注仍在积极开发；适合研究 agent 架构和复现实验 | GitHub releases 页面暂无正式 release；需要 `uv` 和 API key，生产稳定性、沙箱和 Windows 体验需实测 | 想研究可修改、可观测、可记录轨迹的软件工程 agent，或做 benchmark/ablation | MIT，开源免费 |
| CodeWhale | DeepSeek / MiMo 终端 coding agent | Rust 终端 coding agent，支持 DeepSeek + MiMo，面向命令行代码修改和审批门禁 | MIT，GitHub 约 36.8k stars；2026-01 创建，2026-06 仍在 push；Pondero 2026-05 趋势源以 DeepSeek-TUI/CodeWhale 关注它 | 新项目波动大；需要实测复杂仓库编辑能力、沙箱和 Windows 体验 | DeepSeek / MiMo 优先的终端 coding agent、想观察开源 CLI agent 新分支 | MIT，开源免费 |
| oh-my-pi | 终端 AI coding agent / Pi fork | 基于 Pi 扩展的 batteries-included 终端 coding agent，提供 hash-anchored edits、LSP、Python、浏览器、subagents、插件扩展和本地统计 | MIT，GitHub 约 10.3k stars；最新 release v15.8.3 为 2026-06-03；支持继承 `.claude`、`.cursor`、`.codex`、`.gemini` 等已有 rules、skills 和 MCP servers | 新近高热项目，需要实测稳定性、权限边界和与原版 Pi 的差异；自动继承多工具配置可能带来意外权限 | 想要可扩展、终端优先、带 subagent 和插件系统的开源 coding agent | MIT，开源免费 |
| OpenHands | 软件开发代理平台 | SDK、CLI、本地 GUI，让 agent 读写代码、运行命令、浏览网页 | GitHub 约 76k stars，适合自主软件工程任务和研究 | 权限风险高，任务失败成本高，需要沙箱和审查 | 自动修 bug、处理 issue、研究软件工程 agent | 开源，license 以仓库为准 |
| Hermes Agent | 自我学习 AI Agent / CLI 与消息网关 | 通过 CLI、Telegram、Discord、Slack 等入口运行长期任务，内置 skills、memory、cron、subagents 和多模型 provider | MIT，GitHub 约 176.8k stars；最新 release 2026-05-29；README 明确支持 Windows 原生安装 | 远程运行、消息网关和工具开启后权限面更大，必须先审安全配置 | 需要跨会话记忆、定时执行、从聊天平台调度工程任务 | MIT，开源免费 |
| Cline | VS Code Agent / SDK / CLI | 在 IDE 中规划、编辑文件、执行命令、使用浏览器/MCP | GitHub 约 63k stars，生态活跃，工具调用强 | 大任务成本高，误操作风险需要确认机制 | VS Code 内完整 agent 工作流 | Apache-2.0，开源免费 |
| Aider | 终端 AI 结对编程 | 基于 Git diff 和聊天修改代码，适合小步迭代 | GitHub 约 46k stars，简单、稳定、Git 友好 | GUI 和自主任务能力不如 IDE Agent | 终端结对编程、精确改文件、快速 bugfix | Apache-2.0，开源免费 |
| Continue | 开源 AI code assistant | IDE 助手、代码检查、规则化 AI workflows、可版本化配置 | GitHub 约 33k stars，适合团队共享配置和 CI 检查 | “全自动代理”体验不如 Cline/Roo Code 激进 | 团队 AI 编程规范、IDE 辅助、代码检查 | Apache-2.0，开源免费 |
| Roo Code | VS Code Agent | 多角色 AI agents、读写文件、运行命令、扩展工具 | GitHub 约 24k stars，Agent 体验丰富 | 功能多，配置和权限边界要管理 | VS Code 中多角色开发代理 | Apache-2.0，开源免费 |
| Codex | 闭源 coding agent | 仓库级任务、工具调用、代码修改、浏览器/桌面能力 | 当前能力强，和本机工具链结合好 | 闭源、依赖账号/订阅/环境 | 高价值开发任务、复杂仓库排障 | 商业产品 |
| Claude Code | 闭源 CLI coding agent | 长上下文代码理解、CLI 协作、仓库任务 | 代码理解和交互体验强 | 闭源订阅，模型和额度受限 | 复杂代码理解、重构、CLI 工作流 | 商业产品 |

## 相关配置工具

如果你关心的是多个 AI 编程工具的 provider、MCP、Prompt、Skills、路由和配置切换，详见 [[AI Tools/基础设施/05-AI编程工具配置与切换.md]]。

## 具体怎么用

- 终端优先：Gemini CLI、OpenCode、Aider、Crush、Qwen Code；研究可观测 agent 可看 Trae Agent；DeepSeek / MiMo 方向可观察 CodeWhale；想试 Pi 派生的可扩展终端 agent 可观察 oh-my-pi。
- VS Code 优先：Cline / Roo Code / Continue。
- 自主执行长任务：OpenHands，但必须隔离目录和权限。
- 模型不想被某个工具锁死：配合 [[AI Tools/基础设施/02-模型路由与API网关.md]]。
- 想用本地模型：先看 [[AI Tools/基础设施/03-本地模型与自托管界面.md]]，再确认工具是否支持 OpenAI-compatible API 和 tool calling。

## 注意事项

- AI 编程 Agent 会真实改文件和执行命令，必须先明确工作目录、禁止删除规则和验证标准。
- 本地模型用于代码 agent 时，要确认工具调用能力，不是所有本地模型都能稳定执行 tool call。
- 大仓库任务要优先小步验证：复现、改动、测试、diff review。
- 开源免费工具通常需要自己配置模型 API，成本转移到了模型调用或本地硬件上。

## 资料来源

- [OpenCode](https://github.com/anomalyco/opencode)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Crush GitHub](https://github.com/charmbracelet/crush)
- [Crush Context7](https://context7.com/charmbracelet/crush)
- [Crush releases](https://github.com/charmbracelet/crush/releases)
- [Crush license](https://github.com/charmbracelet/crush/blob/main/LICENSE.md)
- [Trae Agent](https://github.com/bytedance/trae-agent)
- [Trae Agent Context7](https://context7.com/bytedance/trae-agent)
- [Trae Agent releases](https://github.com/bytedance/trae-agent/releases)
- [CodeWhale](https://github.com/Hmbown/CodeWhale)
- [oh-my-pi](https://github.com/can1357/oh-my-pi)
- [oh-my-pi 官网](https://omp.sh/)
- [OpenHands 文档](https://docs.openhands.dev/)
- [OpenHands GitHub](https://github.com/OpenHands/OpenHands)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [Cline](https://github.com/cline/cline)
- [Aider](https://github.com/Aider-AI/aider)
- [Continue](https://github.com/continuedev/continue)
- [Roo Code](https://github.com/RooCodeInc/Roo-Code)




