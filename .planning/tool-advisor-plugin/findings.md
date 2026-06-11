# 发现与决策：tool-advisor 插件

## 需求
- 用户希望创建一个名为 `tool-advisor` 的 Codex 插件。
- 插件用于根据任务推荐合适的插件、skill、MCP、自动化方案、GitHub 工具或热门 AI 工具。
- 推荐来源优先使用 Obsidian 本地 AI 工作区中的笔记索引。
- 如果本地索引没有合适结果，再联网搜索官方文档、GitHub、skills.sh、工具官网等来源。
- 第一阶段只做 Codex 插件，但结构要为未来支持 Claude Code 留出空间。

## 研究发现
- Codex 官方文档说明插件可以打包 `skills`、app 集成和 MCP servers。
- Codex skill 是可复用工作流的作者格式，插件是面向安装和分发的打包单位。
- 用户的 Obsidian AI 工作区路径已确认：`D:\Resource\Obsidian\AI`。
- 该工作区下已有 `.planning`、`AI Tools`、`Claude Code`、`Codex`、`Agent 协作记录` 等目录。
- 当前 Codex 工作区不是 git 仓库，因此本计划不依赖仓库提交。
- `tool-advisor` 插件已从 `C:\Users\zkp80\plugins\tool-advisor` 迁移到 `D:\Resource\AI-Plugins\tool-advisor`。
- 新的本地 marketplace 已注册：`tool-advisor-local`，root 为 `D:\Resource\AI-Plugins\tool-advisor`。
- 旧的个人 marketplace 入口已清空，避免指向不存在的用户目录插件路径。
- `D:\Resource\AI-Plugins\tool-advisor` 已初始化为 Git 仓库，当前文件已 `git add` 暂存。
- GitHub 私有仓库已创建：`https://github.com/zkp8023/tool-advisor`。
- 本地 `main` 已推送到 `origin/main`，默认分支为 `main`。
- 插件校验通过：`Plugin validation passed: C:\Users\zkp80\plugins\tool-advisor`。
- 本地检索脚本能命中 Obsidian 工具笔记，例如 `PPT 自动化 插件` 能找到 `AI Tools\知识工作\02-PPT文档与办公自动化.md`。
- `Codex plugin MCP` 能找到 `AI Tools\基础设施\07-MCP插件与工具调用.md` 和 `Codex\官方插件.md`。

## 技术决策
| 决策 | 理由 |
|------|------|
| 使用 `tool-advisor` 作为插件名 | 短、直观，不绑定 Codex，也便于未来扩展到 Claude Code |
| 做成 Codex 插件而非单独 skill | 该能力涉及知识源、脚本、索引、评分规则和后续 marketplace，更符合插件定位 |
| 第一版优先读 Obsidian AI 工作区 | 用户已有自动化会沉淀官方插件和热门 AI tools，本地知识应优先于临时联网搜索 |
| 本地未命中才联网 | 减少噪音和延迟，并避免每次任务都全网搜索 |
| 采用混合触发 | 显式询问工具时完整触发，疑似高收益场景先提醒，普通任务不打断 |
| 不默认自动安装 | 安装和授权是高风险动作，必须由用户明确确认 |
| 第一版扫描 `AI Tools`、`Claude Code`、`Codex` | 三个目录已存在，能覆盖通用 AI 工具、Claude Code 官方能力和 Codex 官方能力 |
| 第一版使用全文检索 | 不要求用户现有笔记改成固定 frontmatter，先保证能用 |
| 项目根目录采用自包含 marketplace | 便于后续把整个仓库作为 marketplace source 添加到 Codex |
| 不提交个人 Obsidian 笔记 | 插件只读取本地 vault，不把用户私有知识库打包进仓库 |

## 初步插件结构

```text
tool-advisor/
  .codex-plugin/
    plugin.json
  skills/
    tool-advisor/
      SKILL.md
  references/
    source-policy.md
    scoring-rules.md
    output-format.md
  scripts/
    search-index.js
```

## 已创建文件
- `D:\Resource\AI-Plugins\tool-advisor\.codex-plugin\plugin.json`
- `D:\Resource\AI-Plugins\tool-advisor\skills\tool-advisor\SKILL.md`
- `D:\Resource\AI-Plugins\tool-advisor\references\source-policy.md`
- `D:\Resource\AI-Plugins\tool-advisor\references\scoring-rules.md`
- `D:\Resource\AI-Plugins\tool-advisor\references\output-format.md`
- `D:\Resource\AI-Plugins\tool-advisor\scripts\search-index.js`
- `D:\Resource\AI-Plugins\tool-advisor\README.md`
- `D:\Resource\AI-Plugins\tool-advisor\.gitignore`
- `D:\Resource\AI-Plugins\tool-advisor\.gitattributes`
- `D:\Resource\AI-Plugins\tool-advisor\.env.example`
- `D:\Resource\AI-Plugins\tool-advisor\.agents\plugins\marketplace.json`

## 数据源优先级
1. Obsidian AI 工作区本地笔记。
2. Codex/OpenAI 官方文档和官方插件说明。
3. Claude Code 官方文档和官方能力说明。
4. skills.sh 或公开 skill 生态。
5. GitHub 项目。
6. 普通网页搜索。

## 候选工具评分维度
- 任务适配度。
- 来源可信度。
- 是否官方或高声誉来源。
- 是否本地已有记录。
- 是否需要安装、登录、授权或外部服务。
- 项目活跃度、最近更新时间、stars、issue 状态。
- 权限范围和供应链风险。
- 与 Codex 当前环境的可用性。

## 遇到的问题
| 问题 | 解决方案 |
|------|---------|
| 官方 Codex 插件目录不一定有公开稳定 API 可全量扫描 | 第一版优先使用 Obsidian 本地索引、官方文档、已配置 marketplace 和网页搜索 |
| Codex 插件不能直接变成 Claude Code 插件 | 未来采用共享知识库加平台适配层，必要时抽象 MCP server |
| 隐式触发效果无法在当前已运行线程中完整验证 | 需要 Codex 重新加载插件后，在新线程或插件目录中验证 |
| 根目录 `marketplace.json` 不被 `codex plugin marketplace add` 识别 | 删除错误位置的单个文件，改用 `.agents\plugins\marketplace.json` |
| 本机 `gh` 安装后当前 Codex 进程未刷新 PATH | 使用完整路径 `C:\Program Files\GitHub CLI\gh.exe` 执行 |

## 资源
- Obsidian AI 工作区：`D:\Resource\Obsidian\AI`
- Codex manual 本地缓存：`C:\Users\zkp80\Documents\Codex\2026-06-11\codex-skill-agent-wifi-skill\work\openai-docs-cache\codex-manual.md`
- 插件创建技能：`plugin-creator`
- 规划技能：`planning-with-files-zh`

## 视觉/浏览器发现
- 本阶段无视觉发现。

---
*每执行2次查看/浏览器/搜索操作后更新此文件*
