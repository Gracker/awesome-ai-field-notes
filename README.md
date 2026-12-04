# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [ArtexPot: Honeypots that hack the hacking agent back](https://github.com/NebuSec/ArtexPot) ⭐4 · 2026-12-04 — ArtexPot: seven honeypots that hack an AI pentest agent back, no prompt injection; 33/36 hooked, code exec in the agent's container
- [Prelude 9B: the first open model from OpenEuroLLM](https://openeurollm.eu/blog/prelude-announcement) ⭐4 · 2026-12-04 — Prelude 9B: first OpenEuroLLM model, fully open (weights+data+code+logs, Apache 2.0), Qwen3-style dense 9B on 10T tokens, 256k context
- [AI mathematics does not rely on brute force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force) ⭐4 · 2026-12-04 — Goedecke用可核对时间线拆掉「AI数学靠Lean暴力搜索」的说法：主流路径是自然语言发现先行，形式化在后
- [MiniMax-M4: open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐4 · 2026-12-04 — MiniMax-M4: 2.74T MoE, 66B active, 1M ctx; MSA2 + SSD-offloaded KV cache, scale-out RL merged via multi-teacher on-policy distillation
- [Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐4 · 2026-12-04 — 748B DeepSeek-V4.1-Flash on one RTX 4090: FP8+MXFP4 at release precision, 468 GiB host RAM, 78.8 tok/s decode, SHA-256-verified receipt
- [How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐4 · 2026-12-04 — Raschka quantifies open-weight lag: Kimi K3.1 Pro 93 days behind, Amazon Ergo 177; Chinese and US open leaders ~3 months apart
- [MiniCPM5-15B-A2.5B: sparse MoE foundation model for on-device agents](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) ⭐4 · 2026-12-03 — MiniCPM5-15B-A2.5B把端侧agent底座做成完整配套：2.5B激活、iPhone 52 tok/s、AA-Index 11为20B以下第一
- [The rehabilitation of a curve](https://www.johndcook.com/blog/2026/12/03/the-rehabilitation-of-a-curve) ⭐4 · 2026-12-03 — 「政府推荐曲线埋后门」的怀疑靠Anthropic研究者逆向种子收场：P-384平反，紧迫性叙事从量子计算机转向数学突破
- [Joint Statement on Transition to Post-Quantum Cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐4 · 2026-12-03 — 九家平台与模型公司联名站队PQC迁移，Cloudflare CEO把「后量子」改口成「后AI」，比声明本身更值得琢磨
- [Introducing MedGemma 2: our most advanced open model for healthcare](https://blog.google/innovation-and-ai/technology/health/medgemma-2) ⭐4 · 2026-12-03 — MedGemma 2把医疗开放模型推到端侧离线：E4B跑在诊疗点，授权与工具协议比榜单更值得核对

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 635 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 842 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 465 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 262 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 333 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 163 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3721
- 公开展示卡片: 2944
- 有全文内容: 2810
- 最近 7 天信号: 190
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `claude-code`, `coding-agents`, `agents`, `anthropic`, `agent-security`, `multi-agent`, `security`, `agent-memory`, `mcp`, `kv-cache`, `open-weights`, `prompt-injection`, `codex`, `agent-safety`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
