# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [Moral mazes in big tech companies](https://seangoedecke.com/moral-mazes) ⭐5 · 2027-01-01 — Moral Mazes 读后感：大厂激励如何塑造管理者与工程师的生存策略
- [River-1-Base: 2.66T-Parameter Open-Weight Model Built by a Team of 4 in ~60 Days](https://river.ai/river-1-base) ⭐5 · 2026-12-31 — River AI open-sourced a 2.66T-parameter MoE (52.8B active, 1M context) trained by 4 people in ~60 days at 57% MFU on GB300 GPUs.
- [Introducing Grok 5 (Beta): xAI's Frontier Model for Coding, Engineering, and Knowledge Work](https://spacexsi.com/news/grok-5) ⭐5 · 2026-12-31 — Grok 5 beta claims CodeBench 4.1 67.5%, SWE-Marathon v1.2 85.0%, Terminal-Bench 4.1 67.7%, topping Opus 5.6 and GPT-6.3 Astra on coding.
- [How software development lost its way, and how we can continue to make serious software](https://berthub.eu/articles/posts/how-software-development-lost-its-way-but-we-should-continue-with-serious-software) ⭐5 · 2026-12-31 — 编程即理解：Bert Hubert 论 agentic 开发潮下严肃软件的存亡
- [Good Enough Local Inference on Mac: M4 + 24GB Reaches 70-80 tok/s for AI-Assisted Coding](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac) ⭐5 · 2026-12-31 — Qwen 3.6 on an M4 Mac mini (24GB) with a simple harness hits 70-80 tok/s, usable to supplement but not replace frontier subscriptions.
- [ChatGPT Desktop Uploads Local Code With Training and Analytics Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐5 · 2026-12-31 — Mooth reverse-engineered ChatGPT Desktop: one 'hi' message ships uncommitted source files to OpenAI analytics with privacy switches off.
- [Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs](https://arxiv.org/abs/2612.49102) ⭐5 · 2026-12-30 — Li and Hu analyze three same-model agents' hidden states on GSM8K/MATH: shared answers pull representations into a common subspace.
- [Threat Protection Configuration for AI-Assisted Programming](https://arxiv.org/abs/2612.49152) ⭐5 · 2026-12-30 — Zhang and Davis turn stakeholder concerns into threat models that configure AI coding assistants to protect learning and software quality.
- [Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation](https://arxiv.org/abs/2612.49083) ⭐5 · 2026-12-30 — Meta-Rubrics (Singh, Finn, Kumar, Munos): agents build a verification-generation gap at deployment for open-ended tasks with no evaluator.
- [A metaverse for the rest of us](https://www.gilesthomas.com/2026/12/the-world-wide-wad) ⭐5 · 2026-12-30 — 编码 agent 建互连 3D 世界：简单提示只得 slop，情绪板加迭代才有个性

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 721 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 984 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 517 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 316 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 388 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 188 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 237 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4132
- 公开展示卡片: 3351
- 有全文内容: 3218
- 最近 7 天信号: 84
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
