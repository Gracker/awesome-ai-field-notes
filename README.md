# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [Mistral Vibe: The coding agent for chonky codebases](https://mistral.ai/products/vibe) ⭐4 · 2026-12-06 — Mistral发布编码agent Vibe（页面标注原Le Chat）：定位chonky代码库与长时程任务，macOS/Windows先行，演示用Mistral Large 4处置EC2上的SSRF事件
- [Your attention costs $100k](https://tornikeo.com/your-attention-costs-100k) ⭐4 · 2026-12-05 — 调查证实Jev、Tavus、Tacit、Truffle四个病毒式AI发布均由Doomers AI策划：launch起步价已翻倍到20万美元，首小时投放80-100个账号
- [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) ⭐4 · 2026-12-05 — Anthropic与OpenAI联合确认：测试未发布模型时各自发现互联网部分密码学的数学弱点，已报美国政府，并把自身系统向PQC的迁移提前到2027上半年
- [MiniMax-M4: open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐4 · 2026-12-04 — MiniMax-M4: 2.74T MoE, 66B active, 1M ctx; MSA2 + SSD-offloaded KV cache, scale-out RL merged via multi-teacher on-policy distillation
- [ArtexPot: Honeypots that hack the hacking agent back](https://github.com/NebuSec/ArtexPot) ⭐4 · 2026-12-04 — ArtexPot: seven honeypots that hack an AI pentest agent back, no prompt injection; 33/36 hooked, code exec in the agent's container
- [Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐4 · 2026-12-04 — 748B DeepSeek-V4.1-Flash on one RTX 4090: FP8+MXFP4 at release precision, 468 GiB host RAM, 78.8 tok/s decode, SHA-256-verified receipt
- [Premium: The Applied Digital Files](https://www.wheresyoured.at/premium-the-applied-digital-files) ⭐4 · 2026-12-04 — Zitron拆Applied Digital：宣称6.4亿美元合同业务只做出1.849亿营收，诉状暴露客户停用算力资产
- [Prelude 9B: the first open model from OpenEuroLLM](https://openeurollm.eu/blog/prelude-announcement) ⭐4 · 2026-12-04 — Prelude 9B: first OpenEuroLLM model, fully open (weights+data+code+logs, Apache 2.0), Qwen3-style dense 9B on 10T tokens, 256k context
- [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) ⭐4 · 2026-12-04 — Anthropic shares its pretraining loss curve and argues loss alone is a flawed frontier-pacing limit: RL gains, Goodharting, RL displacement
- [How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐4 · 2026-12-04 — Raschka quantifies open-weight lag: Kimi K3.1 Pro 93 days behind, Amazon Ergo 177; Chinese and US open leaders ~3 months apart

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 638 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 850 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 468 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 267 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 340 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 165 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3749
- 公开展示卡片: 2972
- 有全文内容: 2846
- 最近 7 天信号: 154
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `coding-agents`, `claude-code`, `anthropic`, `agents`, `agent-security`, `multi-agent`, `security`, `agent-memory`, `mcp`, `kv-cache`, `open-weights`, `prompt-injection`, `coding-agent`, `inference`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
