# 任务计划：tool-advisor 插件

## 目标
创建一个个人本地 Codex 插件 `tool-advisor`，用于根据当前任务推荐合适的插件、skill、MCP、自动化方案、GitHub 工具或热门 AI 工具；优先检索 Obsidian AI 工作区中的本地知识索引，本地未命中时再联网补充。

## 当前阶段
阶段 6

## 成功标准
- 能以 `tool-advisor` 作为插件名和主要 skill 名使用。
- 能从 Obsidian AI 工作区的工具笔记中检索候选能力。
- 能按任务输出首选方案、备选方案、适用边界、安装/授权成本和供应链风险。
- 能区分本地已记录、官方能力、第三方工具、需要联网验证的结果。
- 默认不自动安装任何插件、skill、MCP 或第三方工具。
- 触发模式采用混合策略：显式询问完整触发，疑似高收益场景先提醒，普通执行任务不打断。

## 各阶段

### 阶段 1：需求与边界确认
- [x] 确认插件名称为 `tool-advisor`
- [x] 确认第一阶段只做 Codex 插件，不同时实现 Claude Code 适配层
- [x] 确认知识源优先使用 Obsidian AI 工作区
- [x] 确认本地未命中时再联网搜索
- [x] 确认触发策略为混合触发
- [x] 确认 Obsidian 工具笔记的具体目录和格式
- **状态：** complete

### 阶段 2：插件方案设计
- [x] 设计插件目录结构
- [x] 设计 `tool-advisor` skill 的触发描述和执行流程
- [x] 设计本地索引读取规则
- [x] 设计联网兜底搜索规则
- [x] 设计候选工具评分规则
- [x] 设计推荐输出格式
- **状态：** complete

### 阶段 3：插件脚手架创建
- [x] 使用 `plugin-creator` 创建个人本地插件
- [x] 创建 `.codex-plugin/plugin.json`
- [x] 创建 `skills/tool-advisor/SKILL.md`
- [x] 创建必要的 `references/` 文件
- [x] 如需要，创建 `scripts/` 中的索引搜索脚本
- [x] 将插件加入个人 marketplace
- **状态：** complete

### 阶段 4：核心能力实现
- [x] 实现或定义 Obsidian 索引检索流程
- [x] 实现或定义候选工具评分规则
- [x] 实现或定义官方文档、GitHub、互联网搜索兜底流程
- [x] 写清楚安装建议和权限风险判断
- [x] 避免默认自动安装或自动授权
- **状态：** complete

### 阶段 5：验证
- [x] 用“做 PPT 自动化流程”测试推荐是否优先查 Obsidian
- [x] 用“找 Codex 官方插件”测试官方能力推荐
- [ ] 用“找 GitHub 上的 AI 工具”测试联网兜底
- [ ] 用普通代码修改任务测试不会误触发
- [x] 记录测试结果到 `progress.md`
- **状态：** in_progress

### 阶段 6：交付与后续扩展
- [x] 交付插件路径和 Codex app 查看入口
- [x] 将插件项目迁移到 D 盘资源目录
- [x] 初始化 Git 仓库
- [x] 添加 GitHub 项目必要文件
- [x] 注册 D 盘本地 marketplace
- [x] 创建首次本地提交
- [x] 添加预期 GitHub remote
- [x] 创建 GitHub 私有远程仓库
- [x] 推送 `main` 到 GitHub
- [x] 记录剩余风险
- [ ] 规划后续 Claude Code 适配层
- [ ] 评估是否抽象成 MCP server 供 Codex 和 Claude Code 共用
- **状态：** in_progress

## 触发策略

### 强触发
当用户明确询问工具、插件、skill、MCP 或 AI 工具选择时，完整执行推荐流程。

示例：
- “这个任务用什么工具最好？”
- “有没有合适的插件？”
- “有没有现成 skill 或 MCP？”
- “先别做，先帮我选工具。”
- “帮我查官方插件或热门 AI tools。”

### 软触发
当任务明显涉及高成本、高权限、外部服务或长期自动化时，先简短询问是否需要工具推荐。

示例：
- 自动化流程
- 长期监控
- 批量文档、PPT、PDF、Obsidian 笔记处理
- 接入 Notion、Slack、Gmail、GitHub 等外部服务
- 调研近期热门 AI 工具

### 不触发
用户已明确要求执行普通开发或文件任务时不打断。

示例：
- 修 bug
- 改 TypeScript 类型
- 写函数
- 运行测试
- 整理单个文件

## 推荐输出格式

```md
## 推荐结论
优先使用：...

## 候选能力
1. ...
   - 来源：本地索引 / 官方 / GitHub / Web
   - 适合：...
   - 不适合：...
   - 安装或授权成本：...
   - 风险：...

## 建议执行路径
...
```

## 关键问题
1. Obsidian AI 工作区中工具类笔记的主要目录是否固定为 `AI Tools`、`Claude Code`、`Codex`？
2. 工具笔记是否要采用固定 frontmatter 字段，还是第一版先做全文检索？
3. 插件第一版是否需要脚本检索，还是先用 skill 指令流程和人工搜索实现？

## 已做决策
| 决策 | 理由 |
|------|------|
| 插件名使用 `tool-advisor` | 名称短、直观、不绑定 Codex，可扩展到 Claude Code |
| 第一版先做 Codex 插件 | 当前主要使用 Codex，插件体系可打包 skill、脚本和 marketplace |
| Obsidian AI 工作区作为优先知识源 | 用户已有自动化任务会把官方插件和热门工具沉淀成本地笔记 |
| 本地未命中再联网 | 降低噪音、提高速度，并优先使用用户自己的知识库 |
| 触发模式采用混合策略 | 兼顾主动发现和不打断普通任务 |
| 默认不自动安装工具 | 避免权限、供应链和误安装风险 |
| Obsidian 第一版扫描 `AI Tools`、`Claude Code`、`Codex` | 这些目录已经存在，覆盖工具、Claude Code 和 Codex 官方能力记录 |
| 第一版先做全文检索 | 降低对笔记 frontmatter 格式的要求，便于立即使用 |
| 插件项目迁移到 `D:\Resource\AI-Plugins\tool-advisor` | 用户要求不要放在用户目录下，并为后续 GitHub 项目做准备 |
| 仓库根目录使用 `.agents\plugins\marketplace.json` | `codex plugin marketplace add` 不识别根目录 `marketplace.json`，支持 `.agents\plugins\marketplace.json` |
| 暂不添加 LICENSE | 用户尚未决定远程仓库公开或私有，也未指定开源协议 |
| 远程仓库计划使用 `zkp8023/tool-advisor` 私有仓库 | 用户确认按推荐值执行 |

## 遇到的错误
| 错误 | 尝试次数 | 解决方案 |
|------|---------|---------|
| 当前 Codex 工作区不是 git 仓库 | 1 | 不依赖 git 状态，改用 Obsidian `.planning` 保存计划 |
| `codex plugin marketplace add D:\Resource\AI-Plugins\tool-advisor` 不识别根目录 `marketplace.json` | 1 | 改用 `.agents\plugins\marketplace.json` 后注册成功 |
| GitHub 连接器没有创建仓库工具，且本机未安装 `gh` CLI | 1 | 用户安装并登录 `gh` 后，使用 `gh repo create` 创建私有仓库并推送成功 |

## 后续注意事项
- 写入 Obsidian 前需要遵守外部路径写入权限。
- 涉及 GitHub 或互联网工具推荐时必须标注来源可信度和供应链风险。
- 如果后续支持 Claude Code，不要复制 Codex 插件逻辑，应抽出共享知识库和平台适配层。
