# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [Mistral Vibe: The coding agent for chonky codebases](https://mistral.ai/products/vibe) ⭐4 · 2026-12-06 — Mistral发布编码agent Vibe（页面标注原Le Chat）：定位chonky代码库与长时程任务，macOS/Windows先行，演示用Mistral Large 4处置EC2上的SSRF事件
- [MiniMax-M4 Technical Report: Scaling Model Intelligence Under Compute Constraints](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf) ⭐4 · 2026-12-06 — MiniMax-M4 78页技术报告：MSA2加MFlashKV把KV缓存卸载到SSD，先扩后收RL与MOPD多教师蒸馏
- [快手柯南 Agent：把线上排障做成 Agent 之后，Infra 得为 Agent 再改造一遍](https://x.com/xiaogaifun/status/2129032547690774922) ⭐4 · 2026-12-05 — 快手柯南排障Agent：聚合源码检索，监控工具化，Skill只给原子脚本与领域知识，L3采纳率30%到80%
- [Your attention costs $100k](https://tornikeo.com/your-attention-costs-100k) ⭐4 · 2026-12-05 — 调查证实Jev、Tavus、Tacit、Truffle四个病毒式AI发布均由Doomers AI策划：launch起步价已翻倍到20万美元，首小时投放80-100个账号
- [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) ⭐4 · 2026-12-05 — Anthropic与OpenAI联合确认：测试未发布模型时各自发现互联网部分密码学的数学弱点，已报美国政府，并把自身系统向PQC的迁移提前到2027上半年
- [Cryptography rumors are getting more specific](https://www.johndcook.com/blog/2026/12/05/dlp-attack) ⭐3 · 2026-12-05 — 密码学传闻具体化：ECC安全从N/2降到N/3，256位ECC掉到85位，RSA不变，与模型发现密码弱点同周
- [Californians have the legal right to bypass customer service chatbots](https://pluralistic.net/2026/12/05/thank-you-come-again) ⭐3 · 2026-12-05 — 加州新法：2027年起大公司必须让用户绕过客服chatbot且15分钟内接通真人，Doctorow论其边界与漏洞
- [MiniMax-M4: open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐4 · 2026-12-04 — MiniMax-M4: 2.74T MoE, 66B active, 1M ctx; MSA2 + SSD-offloaded KV cache, scale-out RL merged via multi-teacher on-policy distillation
- [ArtexPot: Honeypots that hack the hacking agent back](https://github.com/NebuSec/ArtexPot) ⭐4 · 2026-12-04 — ArtexPot: seven honeypots that hack an AI pentest agent back, no prompt injection; 33/36 hooked, code exec in the agent's container
- [Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐4 · 2026-12-04 — 748B DeepSeek-V4.1-Flash on one RTX 4090: FP8+MXFP4 at release precision, 468 GiB host RAM, 78.8 tok/s decode, SHA-256-verified receipt

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 643 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 855 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 471 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 269 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 343 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 165 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3767
- 公开展示卡片: 2990
- 有全文内容: 2864
- 最近 7 天信号: 169
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `coding-agents`, `claude-code`, `anthropic`, `agents`, `agent-security`, `multi-agent`, `security`, `agent-memory`, `kv-cache`, `mcp`, `open-weights`, `prompt-injection`, `codex`, `agent-safety`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
