# 发现与决策

## 需求
- 在当前 Obsidian AI 工作空间创建一份新的 AI 生态工具笔记。
- 必须做好分类。
- 必须覆盖用户举例：`9router`、`cc-switch`、`MoneyPrinterTurbo`。
- 每个工具要给出详细链接，并用中文说明能做什么。

## 研究发现
- `9router`：官网为 `https://9router.com/`，GitHub 为 `https://github.com/decolua/9router`。定位是 AI 路由网关/本地代理，把 Claude Code、Codex、Cursor、Cline、Copilot 等工具接到多个 AI provider，并提供格式转换、额度跟踪、自动 fallback、token 压缩、dashboard 等能力。
- `cc-switch` 名称存在多个项目，需要拆开记录：
  - `CC Switch` 桌面版：官网 `https://cc-switch.cc/en`，GitHub `https://github.com/farion1231/cc-switch`。定位是 Claude Code、Codex、Gemini CLI、OpenCode、OpenClaw 等 AI 编程 CLI 的配置管理桌面应用，包含 provider 切换、MCP 管理、Skills/Prompt 管理、本地代理、failover、备份和云同步。
  - `cc-switch` 轻量 CLI：GitHub `https://github.com/Adithya-13/cc-switch`，npm 包 `@adithya-13/cc-switch`。定位是给 Claude Code 快速切换 provider 的命令行工具，支持 `pro`、`zai`、`kimi`、`openrouter`、`deepseek`、`qwen`、`ollama` 和自定义 provider。
- `MoneyPrinterTurbo`：GitHub 为 `https://github.com/harry0703/MoneyPrinterTurbo`，项目描述是“利用 AI 大模型，一键生成高清短视频”。第三方介绍页说明它会自动化脚本、素材、字幕、背景音乐和合成流程；生成效果受 LLM、素材库和字幕方案影响。
- 可纳入第一版的分类：
  - 模型路由与 API 网关：9router、OpenRouter、LiteLLM、Portkey、Claude Code Router。
  - AI 编程工具配置与切换：CC Switch、cc-switch CLI。
  - AI Agent / 工作流平台：Dify、n8n、OpenHands、LangGraph、CrewAI、LlamaIndex。
  - 本地模型与自托管界面：Ollama、Open WebUI。
  - 内容生成与视觉生产：MoneyPrinterTurbo、ComfyUI、Stable Diffusion WebUI。

## 技术决策
| 决策 | 理由 |
|------|------|
| 优先使用官方仓库、官网、文档页 | 工具生态变化快，减少二手信息误差 |
| 正式笔记使用 Markdown 表格 + 分类说明 | 适合 Obsidian 快速浏览和后续扩展 |

## 遇到的问题
| 问题 | 解决方案 |
|------|---------|

## 资源
- 9Router 官网：https://9router.com/
- 9Router GitHub：https://github.com/decolua/9router
- CC Switch 官网：https://cc-switch.cc/en
- CC Switch GitHub：https://github.com/farion1231/cc-switch
- cc-switch CLI GitHub：https://github.com/Adithya-13/cc-switch
- MoneyPrinterTurbo GitHub：https://github.com/harry0703/MoneyPrinterTurbo
- MoneyPrinterTurbo 介绍页：https://evermx.com/open-source/moneyprinterturbo-ai-short-video-generation-automated-content-creation
- OpenRouter 文档：https://openrouter.ai/docs/guides/overview/models
- LiteLLM 文档：https://docs.litellm.ai/
- Portkey AI Gateway 文档：https://portkey.ai/docs/product/ai-gateway
- Claude Code Router GitHub：https://github.com/musistudio/claude-code-router
- Dify GitHub：https://github.com/langgenius/dify
- n8n GitHub：https://github.com/n8n-io/n8n
- OpenHands GitHub：https://github.com/OpenHands/OpenHands
- Open WebUI GitHub：https://github.com/open-webui/open-webui
- Ollama GitHub：https://github.com/ollama/ollama
- LangGraph GitHub：https://github.com/langchain-ai/langgraph
- CrewAI GitHub：https://github.com/crewAIInc/crewAI
- LlamaIndex GitHub：https://github.com/run-llama/llama_index
- ComfyUI GitHub：https://github.com/Comfy-Org/ComfyUI
- Stable Diffusion WebUI GitHub：https://github.com/AUTOMATIC1111/stable-diffusion-webui

## 视觉/浏览器发现
- 暂无。

---
*每执行2次查看/浏览器/搜索操作后更新此文件*
