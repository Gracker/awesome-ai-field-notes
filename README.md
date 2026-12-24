# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [Hermes Agent v1.1.0 The Marquee Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0) ⭐3 · 2026-12-23 — Hermes Agent v1.1.0：视频生成扩到 49 个 FAL 模型，插件 SDK beta，多步 computer use 与断线续跑
- [Codex CLI 0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) ⭐3 · 2026-12-23 — Codex CLI 0.180：exec/review 支持 --effort，长时 MCP 任务实时进度，回合中可开会话或 resume
- [PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651) ⭐5 · 2026-12-22 — PurpAgent把仓库证据转为显式安全义务嵌入编码代理，SecPass最高提升14.52个百分点
- [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) ⭐5 · 2026-12-22 — Kimi K3.2 Flash发布：首个Flash档小模型，1M上下文原生图文视频输入，主打速度与成本
- [Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726) ⭐5 · 2026-12-22 — 10万篇ICLR投稿分析显示Holm校正2027年使用飙升，三成工具疑似LLM推荐
- [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731) ⭐5 · 2026-12-22 — FARM用解耦编排解决LLM代理编译器测试的成本-有效性悖论，每有效bug成本13.16降至2.84美元
- [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](https://arxiv.org/abs/2612.37607) ⭐5 · 2026-12-22 — AttuneKV接收方感知KV缓存交接，多代理推理TTFT加速2.92倍且内存减半
- [WorkX: A Privacy-first and Cost-efficient AI Assistant](https://arxiv.org/abs/2612.36899) ⭐4 · 2026-12-22 — 端云混合桌面 agent：每轮按推理复杂度选模型，云端 token 省 42.6%，配量化与投机解码保端侧速度
- [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](https://arxiv.org/abs/2612.37744) ⭐4 · 2026-12-22 — 一个预训练 MoE 派生跨内存档嵌套子模型族，半容量保 97.1% 精度省 45.9% 权重内存
- [My challenge to everyone making TLA+ model checkers](https://buttondown.com/hillelwayne/archive/my-challenge-to-everyone-making-tla-model-checkers) ⭐4 · 2026-12-22 — 22 个 TLA+ 检查器都是更快的马，Wayne 挑战 agent 去扩可验证边界

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 704 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 955 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 509 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 307 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 374 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 187 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 243 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4054
- 公开展示卡片: 3279
- 有全文内容: 3146
- 最近 7 天信号: 116
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `agents`, `openai`, `coding-agents`, `multi-agent`, `claude-code`, `agent-security`, `anthropic`, `security`, `agent-memory`, `paper`, `kv-cache`, `open-weights`, `mcp`, `codex`, `agent-harness`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
