---
dashboard: true
banner:
  quote: "把 AI 工具、插件、更新和工作流沉淀成可复用的知识。"
  author: "AI Workspace"
  image: ""
quickActions:
  - name: "AI 生态导航"
    icon: "compass"
    type: file
    target: "AI Tools/AI生态工具导航.md"
  - name: "刷新记录"
    icon: "refresh-cw"
    type: file
    target: "AI Tools/刷新记录.md"
  - name: "Codex 官方插件"
    icon: "plug"
    type: file
    target: "Codex/官方插件.md"
  - name: "Claude Code 官方插件"
    icon: "plug"
    type: file
    target: "Claude Code/官方插件.md"
columns:
  - name: 入口
    color: "#0ea5e9"
    type: projects
  - name: 官方更新
    color: "#6366f1"
    type: projects
  - name: 工具专题
    color: "#10b981"
    type: projects
  - name: 待处理
    color: "#f59e0b"
    type: todo
  - name: 备忘
    color: "#64748b"
    type: memo
---

## 入口

### AI 生态导航
id: ai-dashboard-tools-nav
type: project
link: [[AI Tools/AI生态工具导航.md]]
progress: 90
[[AI Tools/刷新记录.md]]

### 官方插件索引
id: ai-dashboard-official-plugin-index
type: project
link: [[Codex/官方插件.md]]
progress: 85
[[Claude Code/官方插件.md]]

### 三大工具分类
id: ai-dashboard-tool-categories
type: project
link: [[AI Tools/AI生态工具导航.md]]
progress: 80
[[AI Tools/基础设施/模型与供应商.md]]
[[AI Tools/内容生成/视频生成.md]]
[[AI Tools/知识工作/搜索研究与知识库.md]]

## 官方更新

### Codex 更新归档
id: ai-dashboard-codex-updates
type: project
link: [[Codex/更新/2026-06-01.md]]
progress: 80
[[Codex/官方插件.md]]
[[assets/Codex/2026-06-01.pptx]]

### Claude Code 更新归档
id: ai-dashboard-claude-code-updates
type: project
link: [[Claude Code/更新/2026-06-02.md]]
progress: 80
[[Claude Code/官方插件.md]]
[[assets/Claude Code/2026-06-02.pptx]]

### 最近 PPT 资源
id: ai-dashboard-recent-ppt
type: project
link: [[assets/Codex/2026-06-01.pptx]]
progress: 70
[[assets/Claude Code/2026-06-02.pptx]]
[[assets/Codex/2026-05-29.pptx]]
[[assets/Claude Code/2026-05-30.pptx]]

## 工具专题

### 基础设施
id: ai-dashboard-infra
type: project
link: [[AI Tools/基础设施/模型路由与API网关.md]]
progress: 75
[[AI Tools/基础设施/本地模型与自托管界面.md]]
[[AI Tools/基础设施/AI编程与软件工程Agent.md]]
[[AI Tools/基础设施/MCP插件与工具调用.md]]

### 内容生成
id: ai-dashboard-content
type: project
link: [[AI Tools/内容生成/视频生成.md]]
progress: 70
[[AI Tools/内容生成/图像生成与视觉工作流.md]]
[[AI Tools/内容生成/语音合成与语音克隆.md]]
[[AI Tools/内容生成/数字人与虚拟主播.md]]

### 知识工作
id: ai-dashboard-knowledge
type: project
link: [[AI Tools/知识工作/搜索研究与知识库.md]]
progress: 70
[[AI Tools/知识工作/PPT文档与办公自动化.md]]
[[AI Tools/知识工作/数据分析表格与BI.md]]
[[AI Tools/知识工作/评测观测安全与成本管理.md]]

## 待处理

### 工具生态刷新
id: ai-dashboard-task-tools-refresh
type: task
- [ ] 复查 [[AI Tools/刷新记录.md]] 的未收录候选：IndexTTS、MuseTalk、LTX-2。
- [ ] 补充需要收录的新工具，并保证外部链接和本地链接都能直接点击。
- [ ] 更新 [[AI Tools/AI生态工具导航.md]] 的专题索引。

### 官方更新监控
id: ai-dashboard-task-official-updates
type: task
- [ ] 检查 Codex 和 Claude Code 是否有新的官方更新。
- [ ] 有新更新时分别写入 `Codex/更新/` 和 `Claude Code/更新/`。
- [ ] 生成 PPT 后把中间产物放入并清理 `temporary/`。

### 看板维护
id: ai-dashboard-task-dashboard
type: task
- [ ] 新增重要专题后补到本看板。
- [ ] 移除过期入口或改成更准确的专题链接。

## 备忘

### 使用提醒
id: ai-dashboard-memo-usage
这个看板服务于 AI 生态资料整理，优先展示正式笔记、官方更新和可继续扩展的专题入口。

### 链接提醒
id: ai-dashboard-memo-links
本地入口优先使用真实存在的 Wiki 链接，例如 [[AI Tools/AI生态工具导航.md]]；外部资料进入正式笔记时使用可点击的 Markdown 链接。
