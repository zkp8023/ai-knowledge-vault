# 模型路由与 API 网关

更新时间：2026-06-01

> 这类工具解决的是“多个模型、多个供应商、多个 API Key 如何统一管理和调用”的问题。优先选择开源、可自托管、OpenAI-compatible 的方案；闭源聚合服务只作为省事备选。GitHub 星标为 2026-06-01 查询快照。

## 一句话选型

| 如果你想要 | 优先看 | 原因 |
|---|---|---|
| 团队自建统一 LLM Gateway | LiteLLM、New API、One API | 开源、支持多供应商、统一 OpenAI 格式 |
| 个人多 AI 编程工具共用一个入口 | 9Router、Claude Code Router | 更贴近 Codex / Claude Code / Cursor / Cline 等工具 |
| 企业级治理、fallback、guardrails | LiteLLM、Portkey Gateway | 有预算、日志、限流、重试、路由能力 |
| 本地模型伪装成 OpenAI API | LocalAI、llama.cpp server、Ollama OpenAI-compatible API | 方便让现有应用直接接本地模型 |
| 不想自建，快速试很多模型 | OpenRouter | 省接入成本，但不是开源自托管 |

## 分类地图

| 子类 | 解决的问题 | 代表工具 |
|---|---|---|
| 开源 LLM Gateway | 统一模型供应商、账号、路由、成本 | LiteLLM、New API、One API、Portkey Gateway |
| AI 编程工具路由 | 给 Claude Code、Codex、Cursor、Cline 等切模型 | 9Router、Claude Code Router |
| 本地 OpenAI 兼容层 | 把本地模型暴露成标准 API | LocalAI、Ollama、llama.cpp server |
| 云端模型聚合 | 免自建，统一访问多模型 | OpenRouter |

## 代表工具对比

| 工具 | 类型 | 能做什么 | 优势 | 不足 | 适合场景 | 开源/免费情况 |
|---|---|---|---|---|---|---|
| LiteLLM | Python SDK + Proxy Server | 把 100+ LLM provider 转成统一 OpenAI 输入/输出，支持 fallback、预算、虚拟 key、日志、限流 | GitHub 约 49k stars，功能完整，适合团队网关 | 配置项多，生产部署要管鉴权、日志、密钥和版本 | 企业或团队 LLM Gateway、多模型成本治理 | 开源，license 需按仓库当前声明确认 |
| New API | 模型聚合与分发系统 | 把多种模型转成 OpenAI/Claude/Gemini 兼容接口，支持个人和企业模型管理 | GitHub 约 36k stars，中文生态活跃，适合国内 provider | AGPL-3.0，二次分发和商业化要注意开源义务 | 国内模型聚合、团队统一入口、面板化管理 | AGPL-3.0，开源免费 |
| One API | LLM API 管理与分发 | 多供应商 key 管理、统一 API、Docker 一键部署 | GitHub 约 34k stars，简单直接，中文用户多 | 项目演进和分支生态需关注，功能治理不如企业网关 | 个人/小团队 API 分发和额度管理 | MIT，开源免费 |
| Portkey Gateway | AI Gateway | 路由到大量模型，集成 guardrails、fallback、缓存、负载均衡 | GitHub 约 12k stars，偏生产治理 | 完整企业能力可能依赖托管服务或商业功能 | 生产系统、模型灰度、稳定性和安全治理 | Gateway 仓库 MIT，平台能力另看官方说明 |
| 9Router | 本地 AI 路由 | 给 Claude Code、Codex、Cursor、Cline、Copilot 等提供统一本地路由、fallback、token 压缩 | GitHub 约 15k stars，面向个人多工具场景 | 涉及账号、代理、流量转发，使用前要确认各服务条款 | 多个 AI 编程工具共用模型入口 | MIT，开源免费 |
| Claude Code Router | Claude Code 专用路由 | Claude Code 下按任务切 provider/model，支持 transformer 和动态切换 | GitHub 约 34k stars，Claude Code 用户价值高 | 和 Claude Code 强绑定，不是通用网关 | 想保留 Claude Code 体验但换底层模型 | MIT，开源免费 |
| LocalAI | 本地 AI 引擎/API | 本地跑 LLM、视觉、语音、图像、视频模型，并提供兼容 API | GitHub 约 46k stars，支持范围广，无 GPU 也能跑部分模型 | 配置和模型兼容复杂，性能看硬件 | 本地/内网模型服务、替代云 API | MIT，开源免费 |
| OpenRouter | 云端模型聚合服务 | 一个 API 调用多个供应商和模型 | 接入快，适合模型比较和原型 | 不是开源自托管；价格、限流、数据策略依赖平台 | 快速试模型、产品早期验证 | 托管服务，按量/平台规则付费 |

## 具体怎么用

- 个人：多个工具统一入口看 9Router；只服务 Claude Code 看 Claude Code Router；本地模型接工具用 Ollama / LocalAI / llama.cpp。
- 开发：Python 应用内统一供应商用 LiteLLM SDK；多项目、多用户、多 Key 用 LiteLLM Proxy、New API、One API。
- 团队：Gateway 必须放在权限边界内，日志脱敏，按 provider 设置预算、限流和 fallback。

## 同类产品怎么选

| 场景 | 推荐 |
|---|---|
| 最简单自建统一入口 | One API / New API |
| 生产级 LLM Gateway | LiteLLM / Portkey Gateway |
| Claude Code 专用 | Claude Code Router |
| 本地模型兼容 API | LocalAI / Ollama / llama.cpp |
| 快速试多模型 | OpenRouter |

## 注意事项

- OpenAI-compatible 只是接口形状相似，不代表工具调用、图像、音频、reasoning 字段都完全兼容。
- API 网关会接触所有 prompt 和密钥，是高敏感基础设施。
- AGPL 项目用于商业服务时要额外评估开源义务。
- 第三方聚合平台省事，但价格、模型下架、供应商转发和数据策略不可控。

## 资料来源

- [LiteLLM 文档](https://docs.litellm.ai/)
- [LiteLLM GitHub](https://github.com/BerriAI/litellm)
- [New API](https://github.com/QuantumNous/new-api)
- [One API](https://github.com/songquanpeng/one-api)
- [Portkey Gateway](https://github.com/Portkey-AI/gateway)
- [9Router](https://github.com/decolua/9router)
- [Claude Code Router](https://github.com/musistudio/claude-code-router)
- [LocalAI](https://github.com/mudler/LocalAI)
- [OpenRouter](https://openrouter.ai/)
