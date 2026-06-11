# 2026-06-02 AI Tools 刷新发现

## 本地结构

- `AI Tools/` 当前有导航页、刷新记录和 16 篇专题笔记，分为 `基础设施/`、`内容生成/`、`知识工作/`。
- `AI Tools/刷新记录.md` 记录了 2026-06-02 已新增 Gemini CLI、Qwen Code、Google ADK、MCP Registry、Context7、Serena、Chrome DevTools MCP、Stagehand、CosyVoice、FramePack、LTX-Video、LivePortrait。
- `AI Tools/基础设施/Agent工作流与RAG平台.md` 已覆盖 Dify、RAGFlow、Flowise、LlamaIndex、LangGraph、Google ADK、AutoGen、CrewAI、Haystack、n8n。
- `AI Tools/基础设施/本地模型与自托管界面.md` 仍停留在 2026-06-01，覆盖 Ollama、Open WebUI、llama.cpp、vLLM、AnythingLLM、LocalAI、text-generation-webui、Jan、LM Studio。
- `AI Tools/知识工作/搜索研究与知识库.md` 仍停留在 2026-06-01，覆盖 Firecrawl、Crawl4AI、Tavily、Exa、Perplexity、NotebookLM、AnythingLLM/Dify/RAGFlow。
- `AI Tools/基础设施/模型与供应商.md` 仍停留在 2026-06-01，覆盖 Transformers、Qwen、DeepSeek-R1、Llama、Mistral、Gemma、ModelScope、商业 API 模型。

## 外部核对

- `LibreChat`：GitHub `danny-avila/LibreChat`，MIT，约 37.9k stars；README 明确为 self-hosted AI chat platform，支持多 provider、MCP、Artifacts、Code Interpreter、web search、多用户认证等。
- `LobeHub / LobeChat`：`lobehub/lobe-chat` 当前跳转到 `lobehub/lobehub`，约 78.1k stars，latest release v2.2.1 为 2026-05-29；定位从现代 ChatGPT UI 演进为 Agent workspace / Chief Agent Operator，支持知识库、MCP、agent 协作和自托管。
- `SGLang`：GitHub `sgl-project/sglang`，Apache-2.0，约 28.9k stars，latest release v0.5.12.post1 为 2026-05-26；官方说明其面向 LLM/VLM 的低延迟高吞吐 serving，支持 OpenAI-compatible API、结构化输出、多硬件和大规模部署。
- `GPT4All`：GitHub `nomic-ai/gpt4all`，约 77.4k stars；README 说明可在普通桌面/笔记本私有运行 LLM，不要求 API 或 GPU，并支持 LocalDocs。
- `DeepEval`：GitHub `confident-ai/deepeval`，Apache-2.0，约 15.9k stars，latest release 为 2026-05-28；定位为类似 pytest 的 LLM evaluation framework，覆盖 RAG、agent、chatbot 指标。
- `garak`：GitHub `NVIDIA/garak`，Apache-2.0，约 8k stars，latest release v0.15.0 为 2026-05-01；定位为 LLM vulnerability scanner，可测 hallucination、data leakage、prompt injection、toxicity、jailbreak 等。
- `Pydantic AI`：GitHub `pydantic/pydantic-ai`，MIT，约 17.5k stars，latest release v1.105.0 为 2026-06-02；Pydantic 团队维护的 Python Agent 框架，强调类型安全、模型无关、OpenTelemetry 观测和 evals。
- `OpenAI Evals`：GitHub `openai/evals`，约 18.6k stars；OpenAI 官方 LLM/LLM system 评测框架和 benchmark registry，支持自定义 eval、私有 eval 和 Dashboard 侧运行。

## 候选池

- 优先查漏方向：本地知识库/自托管界面、搜索抓取、模型供应商/开源模型平台、评测观测。
- 本轮拟收录到正式对比：`SGLang`、`GPT4All`、`LibreChat`、`LobeHub / LobeChat`、`DeepEval`、`garak`、`Pydantic AI`、`OpenAI Evals`。

## 未收录候选

- `LobeHub / LobeChat` 已进入本地模型专题代表工具表，但导航页详细表仅展开到 `SGLang` 和 `LibreChat`；原因是导航页不需要重复专题页全部表格，正式详述放在专题页。
- `GPT4All` 已进入本地模型专题代表工具表，但导航页只放入索引、分类总览、怎么选和来源；原因是它偏桌面个人本地聊天，详细信息放专题页即可。

## 思源同步

- 思源 API 可达，版本 `3.6.5`。
- 当前 API 连接的 workspace 是 `D:\Software\SiYuan\workSpace\zkp_data`，可见笔记本不包含名为 `AI` 的笔记本，按 `notebook: "AI"` 查询失败。
- 本机存在 `D:\Software\SiYuan\workSpace\AI`，但当前运行中的 API 没打开该 workspace；只读检查该 workspace 未发现 `AI Tools`、`AI生态工具导航`、`SGLang`、`DeepEval`、`Pydantic AI` 等内容。
- 未执行同步写入：思源 API 只能可靠写当前打开 workspace；直接修改未打开 workspace 的 `.sy` 底层数据不安全，且技能规则要求无法确认目标时不猜测写入位置。
