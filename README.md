---
title: AI 生态资料库
tags:
  - obsidian
  - ai-tools
  - knowledge-base
---

# AI 生态资料库

这是一个用于长期维护 AI 生态资料的 Obsidian vault。内容重点包括 AI 工具、Agent 工作流、Codex、Claude Code、官方更新、插件资料、协作复盘和相关附件。

## 主要目录

- [AI Tools](AI%20Tools/)：AI 工具知识库，按基础设施、内容生成、知识工作、Agent 效率工具等主题整理。
- [Codex](Codex/)：Codex 相关更新、资料和本地整理内容。
- [Claude Code](Claude%20Code/)：Claude Code 相关更新、资料和本地整理内容。
- [Agent 协作记录](Agent%20%E5%8D%8F%E4%BD%9C%E8%AE%B0%E5%BD%95/)：Agent 使用过程中的错误案例、沟通分歧、偏好和可复用规则。
- [assets](assets/)：正式笔记引用的 PPT、图片、SVG 和其他附件。
- [dashboard.md](dashboard.md)：vault 首页或仪表盘入口。

## 本地目录

以下目录主要是本地工具、临时材料或运行状态，不作为知识库正式内容维护：

- `temporary/`：当前任务的临时文件、中间产物和构建输出。
- `.agents/`、`.claude/`、`.claudian/`、`.codex/`：本地 Agent 或客户端相关材料。
- `.planning/.active_plan`：当前活动任务状态。
- `.obsidian/workspace*.json` 和插件 `data.json`：Obsidian 本机工作区状态和插件运行配置。

这些路径已在 [.gitignore](.gitignore) 中忽略。

## 维护原则

- 新资料优先放进已有主题目录，不随意新增顶层分类。
- 工具类笔记写清链接、用途、适合场景和限制。
- 官方更新类笔记写清来源、发布日期、影响范围和本地已有笔记关系。
- 基于网页或搜索整理的内容必须保留资料来源。
- 正式附件放入 [assets](assets/)，临时产物放入 `temporary/`。

## Git 使用

当前仓库用于追踪正式笔记、附件和必要的 vault 配置。初始化后可以先检查候选文件：

```powershell
git status --short
```

确认内容后再执行暂存和提交：

```powershell
git add .
git commit -m "Initialize AI knowledge vault"
```
