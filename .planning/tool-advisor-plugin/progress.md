# 进度日志：tool-advisor 插件

## 会话：2026-06-11

### 阶段 1：需求与边界确认
- **状态：** complete
- **开始时间：** 2026-06-11
- 执行的操作：
  - 讨论并确认插件方向：基于 Obsidian AI 工作区优先索引工具能力。
  - 讨论并确认第一阶段先做 Codex 插件。
  - 讨论并确认未来可支持 Claude Code，但不在第一版同时实现。
  - 讨论并确认插件名为 `tool-advisor`。
  - 讨论并确认触发策略为混合触发。
  - 确认 Obsidian AI 工作区路径存在：`D:\Resource\Obsidian\AI`。
  - 创建规划文件草案。
  - 将第一版 Obsidian 目录范围确定为 `AI Tools`、`Claude Code`、`Codex`。
  - 将第一版笔记格式确定为全文检索，不要求固定 frontmatter。
- 创建/修改的文件：
  - `task_plan.md`
  - `findings.md`
  - `progress.md`

### 阶段 2：插件方案设计
- **状态：** complete
- 执行的操作：
  - 设计插件结构：`.codex-plugin`、`skills`、`references`、`scripts`。
  - 设计混合触发策略。
  - 设计本地优先、联网兜底的数据源策略。
  - 设计候选工具评分维度和输出格式。
- 创建/修改的文件：
  - `references/source-policy.md`
  - `references/scoring-rules.md`
  - `references/output-format.md`

### 阶段 3：插件脚手架创建
- **状态：** complete
- 执行的操作：
  - 使用 `plugin-creator` 创建 `C:\Users\zkp80\plugins\tool-advisor`。
  - 创建个人 marketplace：`C:\Users\zkp80\.agents\plugins\marketplace.json`。
  - 更新插件 cachebuster，版本变为 `0.1.0+codex.20260611053322`。
- 创建/修改的文件：
  - `C:\Users\zkp80\plugins\tool-advisor\.codex-plugin\plugin.json`
  - `C:\Users\zkp80\.agents\plugins\marketplace.json`

### 阶段 4：核心能力实现
- **状态：** complete
- 执行的操作：
  - 编写 `skills/tool-advisor/SKILL.md`，定义触发策略、数据源优先级、本地搜索流程和安全边界。
  - 编写 `scripts/search-index.js`，用于扫描 Obsidian AI 工作区中的 Markdown 笔记。
  - 编写来源政策、评分规则和输出格式参考文件。
- 创建/修改的文件：
  - `C:\Users\zkp80\plugins\tool-advisor\skills\tool-advisor\SKILL.md`
  - `C:\Users\zkp80\plugins\tool-advisor\scripts\search-index.js`
  - `C:\Users\zkp80\plugins\tool-advisor\references\source-policy.md`
  - `C:\Users\zkp80\plugins\tool-advisor\references\scoring-rules.md`
  - `C:\Users\zkp80\plugins\tool-advisor\references\output-format.md`

### 阶段 5：验证
- **状态：** in_progress
- 执行的操作：
  - 运行插件校验脚本，结果通过。
  - 使用 `PPT 自动化 插件` 测试本地检索，命中 Obsidian `AI Tools` 笔记。
  - 使用 `Codex plugin MCP` 测试本地检索，命中 MCP 工具笔记和 Codex 官方插件笔记。
  - 尚未在 Codex 重新加载插件后的新线程中验证隐式触发效果。
- 创建/修改的文件：
  - 无新增文件。

### 阶段 6：交付与后续扩展
- **状态：** in_progress
- 执行的操作：
  - 按用户确认的第一种结构，将插件项目移动到 `D:\Resource\AI-Plugins\tool-advisor`。
  - 创建 `README.md`、`.gitignore`、`.gitattributes`、`.env.example`。
  - 创建 `.agents\plugins\marketplace.json`，使仓库成为自包含 Codex marketplace。
  - 删除错误位置的单个文件 `D:\Resource\AI-Plugins\tool-advisor\marketplace.json`。
  - 注册本地 marketplace：`tool-advisor-local`。
  - 清空旧个人 marketplace 中的 `tool-advisor` 入口，避免指向旧用户目录。
  - 初始化 Git 仓库并暂存当前项目文件。
  - 创建首次提交：`4719024 Initial tool-advisor plugin`。
  - 添加远程地址：`https://github.com/zkp8023/tool-advisor.git`。
  - 检查 GitHub 连接器，当前没有创建仓库接口。
  - 检查本机 `gh` CLI，当前未安装。
  - 用户安装并登录 `gh` 后，使用完整路径 `C:\Program Files\GitHub CLI\gh.exe` 继续执行。
  - 创建 GitHub 私有仓库：`https://github.com/zkp8023/tool-advisor`。
  - 推送 `main` 到 `origin/main`。
- 创建/修改的文件：
  - `D:\Resource\AI-Plugins\tool-advisor\README.md`
  - `D:\Resource\AI-Plugins\tool-advisor\.gitignore`
  - `D:\Resource\AI-Plugins\tool-advisor\.gitattributes`
  - `D:\Resource\AI-Plugins\tool-advisor\.env.example`
  - `D:\Resource\AI-Plugins\tool-advisor\.agents\plugins\marketplace.json`
  - `C:\Users\zkp80\.agents\plugins\marketplace.json`

## 测试结果
| 测试 | 输入 | 预期结果 | 实际结果 | 状态 |
|------|------|---------|---------|------|
| 规划文件创建 | 当前对话需求 | 生成三份规划文件 | 已在当前工作区生成草案 | 通过 |
| 插件 manifest 校验 | `C:\Users\zkp80\plugins\tool-advisor` | 校验通过 | `Plugin validation passed` | 通过 |
| Obsidian 本地检索：PPT | `PPT 自动化 插件` | 命中相关工具笔记 | 命中 `02-PPT文档与办公自动化.md` 等 5 条 | 通过 |
| Obsidian 本地检索：Codex/MCP | `Codex plugin MCP` | 命中 Codex 或 MCP 相关笔记 | 命中 `07-MCP插件与工具调用.md`、`Codex\官方插件.md` 等 5 条 | 通过 |
| 移动后插件校验 | `D:\Resource\AI-Plugins\tool-advisor` | 校验通过 | `Plugin validation passed` | 通过 |
| 移动后本地检索 | `Codex plugin MCP` | 继续命中 Obsidian 索引 | 命中 3 条结果 | 通过 |
| marketplace 注册 | `D:\Resource\AI-Plugins\tool-advisor` | Codex 识别本地 marketplace | `tool-advisor-local` 已出现在列表中 | 通过 |
| Git 初始化 | `D:\Resource\AI-Plugins\tool-advisor` | 创建 `.git` 并暂存文件 | 11 个文件处于新增暂存状态 | 通过 |
| 首次提交 | 当前暂存内容 | 创建初始提交 | `4719024 Initial tool-advisor plugin` | 通过 |
| remote 配置 | `zkp8023/tool-advisor` | 添加 origin | `https://github.com/zkp8023/tool-advisor.git` | 通过 |
| GitHub 仓库创建 | `zkp8023/tool-advisor` | 创建 private 仓库 | `https://github.com/zkp8023/tool-advisor` | 通过 |
| GitHub 推送 | `main` | 推送到 `origin/main` | `main -> main`，已设置 upstream | 通过 |
| 远程核验 | GitHub 仓库元数据 | private，默认分支 main | `visibility: PRIVATE`，`defaultBranchRef: main` | 通过 |

## 错误日志
| 时间戳 | 错误 | 尝试次数 | 解决方案 |
|--------|------|---------|---------|
| 2026-06-11 | 当前工作区不是 git 仓库 | 1 | 不使用 git 流程，直接写入 Obsidian 规划目录 |
| 2026-06-11 | 根目录 `marketplace.json` 不被 Codex CLI 识别 | 1 | 改成 `.agents\plugins\marketplace.json` 后注册成功 |
| 2026-06-11 | GitHub 连接器无创建仓库工具，`gh` CLI 未安装 | 1 | 本地已提交并添加 remote，等待创建远程仓库后推送 |
| 2026-06-11 | `gh` 安装后当前 Codex 进程未刷新 PATH | 1 | 使用 `C:\Program Files\GitHub CLI\gh.exe` 完成仓库创建和验证 |

## 五问重启检查
| 问题 | 答案 |
|------|------|
| 我在哪里？ | 阶段 6：交付与后续扩展 |
| 我要去哪里？ | 后续可继续完善插件、验证隐式触发或添加 Claude Code 适配 |
| 目标是什么？ | 创建 `tool-advisor` Codex 插件，用于基于 Obsidian 本地索引和联网兜底推荐合适工具 |
| 我学到了什么？ | 见 `findings.md` |
| 我做了什么？ | 见上方记录 |

---
*每个阶段完成后或遇到错误时更新此文件*
