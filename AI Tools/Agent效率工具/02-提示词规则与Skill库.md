# 提示词规则与 Skill 库

更新时间：2026-06-09

> 这类工具解决的是“如何把 Agent 的经验、提示词、规则、技能和领域流程复用起来”的问题。它们适合把一次性 prompt 变成可安装、可迁移、可审计的 skill、rulebook 或 agent workflow，减少每次重复解释上下文。

## 一句话选型

| 如果你想要 | 优先看 | 原因 |
|---|---|---|
| 大规模通用 Agent skill 库 | antigravity-awesome-skills | GitHub 约 39.5k stars，覆盖 Claude Code、Cursor、Codex CLI、Gemini CLI 等 |
| 生产级工程 workflow skills | addyosmani/agent-skills | GitHub 约 47.9k stars，MIT，2026-06 持续更新，覆盖 define / plan / build / verify / review / ship |
| 跨 Agent 的工程插件包 | Compound Engineering Plugin | GitHub 约 19.6k stars，MIT，37 个 skills + 51 个 agents，覆盖 Claude Code、Codex、Cursor、OpenCode、Gemini、Kiro 等 |
| 前端设计和图像到代码 skill | Taste Skill | GitHub 约 32.5k stars，MIT，提供 `design-taste-frontend`、`image-to-code`、`gpt-taste` 等可安装 skill |
| Google 产品和云平台 skill | google/skills | Google 官方 Agent Skills 仓库，Apache-2.0，覆盖 Gemini Agent Platform、BigQuery、Cloud Run、GKE 等 |
| 工程实践型 skill 集 | mattpocock/skills | GitHub 约 115k stars，MIT，强调 TDD、诊断、需求澄清、架构改进等工程动作 |
| 跨 harness 的 skill / rules / operator 系统 | ECC | GitHub 约 203k stars，MIT，2026-04 release；覆盖 Codex、Claude Code、OpenCode、Cursor、Gemini 等 |
| 科研领域 Agent skill | scientific-agent-skills、academic-research-skills | 前者偏科研数据库和实验流程；后者偏文献研究、论文写作、同行评审和修订闭环 |
| 网络安全 Agent skill | Anthropic-Cybersecurity-Skills | GitHub 约 13.5k stars，映射 MITRE ATT&CK、NIST、D3FEND 等框架 |
| 团队规则和自定义 instructions | 官方/项目内 AGENTS.md、CLAUDE.md、.cursor/rules、Codex skills | 用项目内规则文件和本地 skill 固化团队约束，优先选择持续维护且可审计的方案 |
| 学习 AI coding 技法 | awesome-ai-coding-techniques | 收集 AI 编程技巧，不是安装型工具，但适合方法论参考 |

## 分类地图

| 子类 | 解决的问题 | 代表工具 |
|---|---|---|
| 通用 skill 库 | 给多个 Agent 安装复用技能和 workflow | antigravity-awesome-skills、addyosmani/agent-skills、mattpocock/skills |
| 跨工具 plugin / operator / rules 系统 | 把多 agent harness 的 skills、agents、rules、hooks、memory、security workflow 统一成可安装体系 | Compound Engineering Plugin、ECC |
| 领域 skill 库 | 把专业流程封装成 Agent 可用技能 | scientific-agent-skills、academic-research-skills、Anthropic-Cybersecurity-Skills、Taste Skill、google/skills |
| 规则模板 | 跨 IDE / CLI 统一 custom instructions、memory bank、best practices | AGENTS.md、CLAUDE.md、.cursor/rules、Codex skills |
| 技法集合 | 学习 prompt、工作流、上下文组织方法 | awesome-ai-coding-techniques、directional-prompting |

## 代表工具对比

| 工具 | 类型 | 能做什么 | 优势 | 不足 | 适合场景 | 开源/免费情况 |
|---|---|---|---|---|---|---|
| antigravity-awesome-skills | Agent skill 库 | 提供 1400+ 可安装 agentic skills、bundles、workflows 和社区/官方技能集合 | MIT，GitHub 约 39.5k stars；兼容 Claude Code、Cursor、Codex CLI、Gemini CLI、Antigravity 等 | skill 质量可能参差不齐，需要按任务挑选和审查 | 想快速扩展 Codex / Claude Code / Cursor 的可复用技能库 | MIT，开源免费 |
| Compound Engineering Plugin | 跨 Agent 工程插件 / skill + agent 包 | 提供规划、执行、复审、研究和沉淀经验的工程 workflow；README 标注 37 个 skills 和 51 个 agents，并提供 Claude Code、Codex、Cursor、OpenCode、Gemini、Kiro、Qwen 等安装方式 | MIT，GitHub 约 19.6k stars；Context7 有文档索引；Codex 安装路径明确，适合观察官方插件格式和多 Agent 转换方式 | Codex 端当前还需要额外 `bunx @every-env/compound-plugin install ... --to codex` 安装 agents；插件会写入多工具配置，安装前要审权限和清理逻辑 | 想把计划、开发、代码审查、研究和复盘沉淀为跨 Agent workflow | MIT，开源免费 |
| Taste Skill | 前端设计 / 图像到代码 skill 库 | 提供 `design-taste-frontend`、`gpt-taste`、`image-to-code`、`redesign-existing-projects`、`imagegen-frontend-web` 等可安装 skill，改善 AI 生成界面的布局、字体、动效和视觉密度 | MIT，GitHub 约 32.5k stars；支持复制 `SKILL.md` 或 `npx skills add`；适合 Codex / Cursor / Claude Code 前端任务 | 设计口味主观，v2 仍标注 experimental；不能替代真实产品需求、设计系统和响应式验收 | 前端 greenfield、现有 UI 重设计、图像参考到代码实现、品牌板生成 | MIT，开源免费 |
| google/skills | Google 官方 Agent Skills 库 | 提供 Gemini API / Interactions API / Managed Agents / Skill Registry，以及 AlloyDB、BigQuery、Cloud Run、Cloud SQL、Firebase、GKE、Google Cloud Well-Architected 等 skills | Apache-2.0，GitHub 约 12.5k stars；2026-06-05 仍有 push；README 标注处于 active development，可用 `npx skills add google/skills` 安装 | 当前更偏 Google Cloud / Gemini / Agent Platform，不是通用工程 workflow；GitHub release 暂无正式版本 | 做 Google Cloud、Gemini API、Agent Platform、BigQuery、Cloud Run 等任务时给 Agent 注入官方操作知识 | Apache-2.0，开源免费 |
| addyosmani/agent-skills | 生产级工程 workflow skills | 把软件工程流程拆成 define、plan、build、verify、review、ship 等可复用 skill，并带质量门禁和反偷懒检查 | MIT，GitHub 约 47.9k stars；2026-02 创建，2026-06 仍在 push；Pondero 2026-05 趋势源把它列为当周高热项目 | 更偏工程流程模板，不是插件市场；使用前要按本地 AGENTS.md 和项目验证标准改写 | 想让 Codex / Claude Code / Cursor 固化开发流程、测试门禁和交付检查 | MIT，开源免费 |
| mattpocock/skills | 工程实践 skill 集 | 提供 `/grill-me`、`/tdd`、`/diagnose`、架构改进、issue/PR 工作流等小型可组合 skill | MIT，GitHub 约 115k stars；README 明确面向 Claude Code、Codex 等 coding agents；适合把工程习惯沉淀成可复用流程 | 个人风格强，不是通用 marketplace；安装后仍要按本地项目规则筛选和改写 | 想给 Agent 补 TDD、调试、需求澄清、架构审查等工程流程 | MIT，开源免费 |
| ECC | 跨 harness agent operator / skill 系统 | 提供 agents、skills、rules、hooks、MCP 配置、记忆优化和安全扫描等跨工具工作流 | GitHub 约 203k stars；MIT；覆盖 Codex、Claude Code、OpenCode、Cursor、Gemini 等 | 规模大，安装前要分模块审查；部分 GitHub App / Pro 能力是商业服务 | 同时维护多个 coding agent 的规则、skills、memory 和安全流程 | MIT，开源免费；最近 release：2026-04，维护期合格 |
| scientific-agent-skills | 科研 skill 库 | 让 Agent 执行科研相关技能，覆盖科学数据库、生物、化学、医学、药物发现等 | MIT，GitHub 约 26.9k stars；领域化强，适合科研 Agent | 不适合普通开发任务；专业输出必须人工复核 | 科研检索、实验规划、论文/数据库辅助 | MIT，开源免费 |
| academic-research-skills | 学术研究 / 论文写作 skill 库 | 为 Claude Code 提供 deep research、academic paper、reviewer、pipeline 等 skills，覆盖研究、写作、评审、修订和最终交付 | GitHub 约 26.8k stars；最新 release v3.10.0 为 2026-06-01；近期 activity 显示 2026-06-04 仍在 push | 仓库 license 显示为 `View license`，需打开 license 文件确认商用边界；学术写作和引用必须人工复核，不应让 Agent 代替事实核验 | 文献综述、论文草稿、同行评审模拟、研究计划和修订闭环 | 开源可读，license 需单独核对 |
| Anthropic-Cybersecurity-Skills | 网络安全 skill 库 | 754 个结构化网络安全 skills，映射 MITRE ATT&CK、NIST CSF、MITRE ATLAS、D3FEND 等 | Apache-2.0，GitHub 约 13.5k stars；安全领域分类清楚 | 安全操作有高风险，不能让 Agent 未经确认执行攻击性动作 | 安全分析、合规框架、蓝队/红队知识组织 | Apache-2.0，开源免费 |
| directional-prompting | 输出导向提示技法 | 提供 outcome-first 和 directional language 两层提示方法 | 简单、适合写 agent directive 和 skill description | stars 较低，偏方法论，不是工具平台 | 需要把 Agent 输出约束得更明确 | MIT，开源免费 |

## 具体怎么用

- 想快速找 skill：先看 `antigravity-awesome-skills`；想补工程动作和开发流程，再看 `Compound Engineering Plugin`、`addyosmani/agent-skills` 或 `mattpocock/skills`，但安装前都要读对应 skill 内容。
- 做领域 Agent：科研数据库和实验流程看 `scientific-agent-skills`，论文写作/评审流程看 `academic-research-skills`，安全看 `Anthropic-Cybersecurity-Skills`，前端视觉看 `Taste Skill`，Google Cloud / Gemini / Agent Platform 看 `google/skills`。
- 团队项目规则：优先用项目内 `AGENTS.md`、`CLAUDE.md`、`.cursor/rules` 或 Codex skills，把输出格式、验证方式、禁止操作写进可审计文件。
- 与 [[AI Tools/Agent效率工具/05-输出约束与工作流模板.md]] 配合：skill 负责能力复用，输出约束负责交付质量。

## 注意事项

- skill / prompt / rule 都可能包含间接提示注入，安装前要读源码或正文。
- 领域 skill 不能替代专家判断，尤其是安全、医学、法律、金融。
- 规则越多不一定越好，应优先沉淀高频、可验证、低歧义流程。

## 资料来源

- [antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills)
- [Compound Engineering Plugin](https://github.com/EveryInc/compound-engineering-plugin)
- [Compound Engineering Plugin Context7](https://context7.com/everyinc/compound-engineering-plugin)
- [Taste Skill](https://github.com/Leonxlnx/taste-skill)
- [Taste Skill 官网](https://tasteskill.dev/)
- [google/skills](https://github.com/google/skills)
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)
- [mattpocock/skills](https://github.com/mattpocock/skills)
- [ECC](https://github.com/affaan-m/ECC)
- [scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)
- [academic-research-skills](https://github.com/Imbad0202/academic-research-skills)
- [Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills)
- [awesome-ai-coding-techniques](https://github.com/inmve/awesome-ai-coding-techniques)
- [directional-prompting](https://github.com/kingbootoshi/directional-prompting)


