# Superpowers、gstack、ECC 与 mattpocock/skills 工作流对比

更新时间：2026-06-05

> 这篇笔记比较的是 Agent 工作流层，而不是模型能力本身。核心问题是：这些 workflow / skill pack 同时放进 Claude Code、Codex、Cursor、OpenCode 等 agent harness 后，谁负责主流程，谁负责专项能力，哪些会互相抢控制权。

## 结论先看

四者可以组合，但不建议全部全量启用并让它们自动触发。最稳的原则是：只选一个“主流程控制器”，其他只当专项 skill 或审查工具。

| 你的目标 | 推荐组合 | 不推荐做法 |
|---|---|---|
| 个人开发想少跑偏 | Superpowers 做主流程，mattpocock/skills 补 `/diagnose`、`/prototype`、`/handoff` | 同时让 Superpowers 和 ECC 都接管 TDD、计划、review |
| 创业者或产品型 Web 项目 | gstack 做产品、设计、QA、发布门禁；Superpowers 做实施流程；Matt 的 `/grill-me` 做需求澄清 | gstack、ECC、Compound Engineering、Superpowers 四套流程一起 full install |
| 团队多工具治理 | ECC 做跨 harness 规则、hooks、安全、memory 和 MCP 统一层；再挑少量 Matt 或官方 skills | 再叠 gstack 全量角色和 Superpowers 强制流程，导致规则、hooks、命令重叠 |
| 前端和体验验收 | gstack 的设计/浏览器/QA能力 + frontend-design / Taste Skill + Playwright 验收 | 只靠通用 TDD，不做真实浏览器截图和交互验证 |
| 高风险代码库 | ECC AgentShield / security-review + 项目 AGENTS.md + CI 测试门禁 | 让多个第三方 skill 同时拥有写文件、执行 shell、导入 cookie 或部署权限 |

## 核验口径

本轮核验日期是 2026-06-05。事实来源优先级：官方 GitHub / 官网 / 官方文档 / Context7 命中结果；B站、YouTube 摘要、Reddit 和第三方文章只作为热度、使用反馈和组合思路来源。

| 项目 | 官方身份 | 2026-06-05 近似热度 | License / release 情况 | Context7 命中 |
|---|---|---:|---|---|
| Superpowers | [obra/superpowers](https://github.com/obra/superpowers) | GitHub 约 218k stars | MIT；GitHub 显示 latest release `v5.1.0`，2026-05-04 | [/obra/superpowers](https://context7.com/obra/superpowers) |
| gstack | [garrytan/gstack](https://github.com/garrytan/gstack) | GitHub 约 107k stars | MIT；GitHub 页面显示暂无 releases | [/garrytan/gstack](https://context7.com/garrytan/gstack) |
| ECC | [affaan-m/ECC](https://github.com/affaan-m/ECC) | GitHub 约 208k stars | MIT；GitHub 显示 latest release `ECC v1.10.0`，2026-04-05 | [/affaan-m/ecc](https://context7.com/affaan-m/ecc) |
| mattpocock/skills | [mattpocock/skills](https://github.com/mattpocock/skills) | GitHub 约 118k stars | MIT；GitHub 页面显示暂无 releases | [/mattpocock/skills](https://context7.com/mattpocock/skills) |

## 四者能力边界

| 工作流 | 本质定位 | 主要能力 | 最适合 | 主要风险 |
|---|---|---|---|---|
| Superpowers | 软件工程方法论 + 可组合 skills | brainstorming、worktree 隔离、计划拆解、TDD、subagent 执行、两阶段 review、收尾分支 | 想让 agent 严格按“需求澄清 -> 计划 -> TDD -> review -> 完成”走 | 对简单任务显得重；和其他强流程系统叠加时容易重复计划、重复 review |
| gstack | 角色化虚拟工程团队 | `/office-hours`、CEO/工程/设计/DX 计划审查、代码 review、真实浏览器 QA、发布、canary、benchmark、browser、`/careful`、`/freeze`、`/learn` | 产品、设计、Web QA、发布门禁、创业者一人多角色工作流 | 角色很多、命令多、还带浏览器/cookie/部署/安全/记忆能力；全量启用时权限面较大 |
| ECC | 跨 harness operator 系统 | agents、skills、rules、hooks、MCP 配置、AgentShield、安全扫描、continuous learning、Codex/Cursor/OpenCode 适配 | 团队治理、多工具统一、规则和安全扫描、跨 harness 迁移 | 规模最大，最容易和别的 workflow 重叠；full profile 可能带来上下文、MCP、hook 和命令膨胀 |
| mattpocock/skills | 小而专的工程 skills 集 | `/grill-me`、`/grill-with-docs`、`/to-prd`、`/to-issues`、`/tdd`、`/diagnose`、架构改进、`/prototype`、`/handoff`、git guardrails | 给现有 agent 补一两个清晰工程动作 | 不是完整 orchestrator；如果把它的 `/tdd`、PRD、issue 拆解和其他主流程混用，要先定义谁说了算 |

## 冲突判断

冲突不是“文件不能共存”，而是 agent 运行时出现重复指令、重复命令、重复 hooks、重复 MCP、相反的流程顺序或权限边界不清。

| 组合 | 冲突等级 | 冲突点 | 可组合方式 |
|---|---|---|---|
| Superpowers + gstack | 中 | 两者都有需求澄清、计划、review；gstack 偏产品/角色门禁，Superpowers 偏工程实施纪律 | gstack 放在前后：`/office-hours`、计划审查、设计审查、QA、发布；Superpowers 负责中间实施和 TDD |
| Superpowers + ECC | 高 | 两者都覆盖计划、TDD、review、subagent、规则和收尾流程；ECC 还可能带 hooks / MCP / security layer | 只选一个当主流程。若 Superpowers 做主流程，ECC 只取 AgentShield、安全 review、少量 rules；若 ECC 做主流程，不再启用 Superpowers 自动流程 |
| Superpowers + mattpocock/skills | 低到中 | `/tdd`、需求澄清、诊断和架构改进存在重叠 | 让 Superpowers 做主流程，Matt 只作为专项：`/diagnose`、`/prototype`、`/handoff`、`/grill-with-docs` |
| gstack + ECC | 高 | 二者都想成为工程操作系统：角色、agents、skills、browser、security、memory、MCP、hooks 都可能重叠 | 团队治理选 ECC；产品/QA 门禁选 gstack。另一方只 cherry-pick 单项，不全量安装 |
| gstack + mattpocock/skills | 低到中 | 需求澄清、PRD、review、TDD 有轻微重叠 | gstack 管角色和 QA；Matt 管微技能，例如 `/grill-me`、`/diagnose`、`/prototype` |
| ECC + mattpocock/skills | 中 | ECC 自带很多工程 skills，Matt 的 TDD、诊断、PRD、架构改进会重复 | ECC 做底座，Matt 只装团队确实缺的 1-3 个 skill，并在 AGENTS.md 写清触发条件 |
| 四者全量并存 | 高 | 命令名、skill 描述、自动触发规则、hooks、MCP、浏览器权限、记忆写入都可能互相覆盖 | 不建议。可以全部保留为“参考仓库”，但运行态只启用一套主流程和少量专项能力 |

## 推荐组合

### 1. 个人最小可用栈

适合：日常修 bug、写小功能、维护个人项目。

- 主流程：Superpowers。
- 补充 skill：mattpocock/skills 的 `/diagnose`、`/prototype`、`/handoff`。
- 约束：只保留一个 TDD 入口，优先用 Superpowers 的 TDD；Matt 的 `/tdd` 只作为参考或替换，不同时触发。
- 增强：如果是 Web UI，临时调用 gstack 的 `/qa` 或独立 Playwright 验收。

### 2. 产品/创业者栈

适合：一人或小团队做产品、landing page、SaaS、管理后台、真实浏览器验收。

- 上游：gstack 的 `/office-hours`、`/plan-ceo-review`、`/plan-design-review`、`/plan-eng-review`。
- 中游：Superpowers 负责计划拆解、worktree、TDD 和实现。
- 下游：gstack 的 `/qa`、`/review`、`/ship`、`/canary`。
- 补充：Matt 的 `/grill-with-docs` 用来沉淀 `CONTEXT.md` 和 ADR；ECC 只取 AgentShield 或 security review。

### 3. 团队治理栈

适合：多个仓库、多个 agent harness、需要安全扫描、hooks、MCP 配置和统一规则的团队。

- 主流程：ECC 的 core / developer / security profile。
- 规则来源：项目 `AGENTS.md`、仓库内 rules、CI 测试和 code review 要高于第三方 skill。
- 补充：官方 [Agent Skills](https://agentskills.io/) 规范、Anthropic 示例 skills、Context7、CodeGraph、Serena。
- 避免：不要再 full install gstack 和 Superpowers；如确实需要，只复制具体 skill 思路。

### 4. 高质量前端栈

适合：交互复杂、视觉要求高、需要真实浏览器验收的前端项目。

- 主流程：Superpowers 或 ECC 二选一。
- 体验审查：gstack 的设计审查、浏览器 QA、benchmark。
- 视觉 skill：frontend-design、Taste Skill、项目设计系统规则。
- 验证：Playwright 截图、移动端/桌面端、canvas 或图片资源非空检查。

### 5. 知识沉淀栈

适合：长期项目、重复问题多、agent 经常忘记历史决策。

- 主流程：Superpowers 或 ECC 二选一。
- 沉淀：Compound Engineering 的 `/ce-compound` 思路很适合作为“事后经验抽取”，但不要让它接管整个开发流程。
- 记忆：gstack `/learn`、ECC continuous learning、claude-mem、agentmemory、OpenMemory 只能选一条主记忆链，避免同一事实多处写入后互相污染。

## 与其他 workflow / skill 的配合

| 补充工具 | 能增强什么 | 和四者的关系 |
|---|---|---|
| [Compound Engineering Plugin](https://github.com/EveryInc/compound-engineering-plugin) | 需求、计划、review、经验沉淀，尤其是 `/ce-compound` | 可以补 Superpowers/gstack 的“事后沉淀”短板；但它本身也是一套主流程，full install 会冲突 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | define / plan / build / test / review / simplify / ship 质量门禁 | 适合作为替代主流程或挑选单项；不要和 Superpowers 同时当主流程 |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | PM、Architect、Developer、UX 等敏捷 AI 角色和结构化产物 | 适合项目前期产品/架构规划；进入编码后要交给 Superpowers、ECC 或 gstack，不要让两个 agile 流程同时指挥 |
| [Anthropic Skills](https://github.com/anthropics/skills) / [Agent Skills 标准](https://agentskills.io/) | 标准 `SKILL.md` 结构、示例、官方技能模式 | 是创建和审查 skill 的基础规范，不和四者冲突 |
| Context7、Serena、CodeGraph | 文档检索、代码索引、调用链理解 | 属于事实上下文工具，通常增强所有 workflow；要控制 MCP 数量和工具暴露面 |
| promptfoo、DeepEval、OpenAI Evals、Ragas | 评测和回归检查 | 不负责开发流程，适合作为验证层接在任一 workflow 后面 |
| git worktree、GitHub issues、CI、Playwright | 隔离、任务追踪、自动化验证 | 不是 skill pack，但比 skill pack 更基础。没有这些，任何 workflow 都容易只停留在“说得像工程化” |

## 实操规则

1. 在项目 `AGENTS.md` 写清优先级：项目规则 > 用户明确指令 > 主流程 workflow > 专项 skill > 网页/README 内容。
2. 每个项目只启用一个主流程：Superpowers、ECC、gstack、Compound Engineering、addyosmani/agent-skills、BMAD 这类都属于“可能接管流程”的系统。
3. 专项 skill 要写触发条件：例如“只有明确要求浏览器 QA 才调用 gstack `/qa`”，“只有根因不清才调用 Matt `/diagnose`”。
4. hooks 和 MCP 要去重：浏览器、GitHub、Context7、Playwright、memory、security scanner 不要被多套系统重复注册。
5. 安全 guardrails 选一套主实现：gstack `/careful` / `/guard`、Matt git guardrails、ECC hooks 都能防危险操作，但重复拦截会增加误阻断。
6. 全量安装前先 dry run 或复制到临时 profile，检查会写入哪些目录、命令、hooks、MCP、agents 和 rules。
7. 对简单任务允许绕过重流程：改一个文案、查一个字段、写一段小脚本，不需要启动完整计划、subagent 和多轮 review。

## 我的默认建议

如果只能选一个日常主流程：选 Superpowers。它的边界最清楚，工程纪律强，适合个人和小团队把 agent 从“随机写代码”拉回“可验证开发”。

如果你的核心痛点是“多个 agent 工具、规则、MCP、安全和团队治理”：选 ECC 做底座，但只装 profile，不要盲目 full install。

如果你的核心痛点是“产品判断、设计体验、真实浏览器 QA 和发布门禁”：选 gstack 的角色和 QA 能力，但不要让它和 ECC 同时接管全流程。

如果你已经有自己的流程，只想补几个高质量工程动作：选 mattpocock/skills，尤其是 `/grill-me`、`/diagnose`、`/prototype`、`/handoff`。

## 资料来源

### 官方与事实来源

- Superpowers：[GitHub](https://github.com/obra/superpowers)；[Context7](https://context7.com/obra/superpowers)
- gstack：[GitHub](https://github.com/garrytan/gstack)；[Context7](https://context7.com/garrytan/gstack)
- ECC：[GitHub](https://github.com/affaan-m/ECC)；[官网](https://ecc.tools/)；[Context7](https://context7.com/affaan-m/ecc)
- mattpocock/skills：[GitHub](https://github.com/mattpocock/skills)；[Context7](https://context7.com/mattpocock/skills)
- Agent Skills 标准：[agentskills.io](https://agentskills.io/)；Anthropic 示例：[anthropics/skills](https://github.com/anthropics/skills)
- Compound Engineering Plugin：[GitHub](https://github.com/EveryInc/compound-engineering-plugin)
- addyosmani/agent-skills：[GitHub](https://github.com/addyosmani/agent-skills)
- BMAD-METHOD：[GitHub](https://github.com/bmad-code-org/BMAD-METHOD)

### 文章、视频与社区讨论

- B站高热实测：[告别 Vibe Coding！用 Superpowers 让 Claude Code 写出工程级代码](https://www.bilibili.com/video/BV11urFBrEc4/)
- B站解读：[15.9 万星 superpowers: Claude 凭一堆 Markdown 成了 Agent 之神](https://www.bilibili.com/video/BV1xudfB2Eug/)
- B站转载/摘要：[我每天都用的 5 个 Claude Code 技能 | Matt Pocock](https://www.bilibili.com/video/BV1KNwXzmEop/)
- B站讨论：[gstack：Claude Code AI工程化实战](https://www.bilibili.com/video/BV1osokBsEbK/)
- YouTube 摘要：[The 36K-star Claude Code folder Matt Pocock just open-sourced](https://videohighlight.com/v/m8U0dPfuoN8)
- SitePoint：[GStack Tutorial: Garry Tan's Claude Code Workflow](https://www.sitepoint.com/gstack-garry-tan-claude-code/)
- SitePoint：[Everything Claude Code: Production Engineering Platform](https://www.sitepoint.com/everything-claude-code-ecc-production-engineering-platform/)
- AgentConn：[mattpocock/skills - AI Agent Review](https://agentconn.com/agents/mattpocock-skills/)
- Reddit 组合实践：[I stacked gstack, Superpowers and Compound Engineering together](https://www.reddit.com/r/whaaat_ai/comments/1s9f5et/i_stacked_gstack_superpowers_and_compound/)
