# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search](https://arxiv.org/abs/2612.40698) ⭐5 · 2026-12-29 — 腾讯元宝用0.158%权重的定向编辑替代全量微调做垂直域排序，GPU省87.5%
- [Let Agents Fix It: Autonomous Safety Repair for Fine-Tuned LLMs](https://arxiv.org/abs/2612.40244) ⭐5 · 2026-12-29 — 让agent自主提出机制假设并做权重编辑，修复微调安全回退同时保留98%任务增益
- [当软件不再值钱，我们这一代程序员该何去何从？](https://x.com/CatCatBros/status/2137591205173371345) ⭐5 · 2026-12-29 — 创业一年半的判断：AI让软件失去稀缺性，通用软件与垂直方案两头落空，程序员岗位收缩无解
- [llama.cpp issue 36109: Hexagon HMX Qwen2.5-Coder-3B Q4_0 ignores prompts (HumanEval 0/41), W8A8...](https://github.com/ggml-org/llama.cpp/issues/36109) ⭐5 · 2026-12-28 — Hexagon HMX上Q4量化离群值让HumanEval归零，W8A8定位加FWHT修到37/41
- [WTF is T3?](https://x.com/bread_/status/2137574678013337684) ⭐5 · 2026-12-28 — T3使用说明：模型harness编排器三层分工，编排器管中枢不替换harness
- [okhttp-httpengine alpha01: Catch Silent OkHttp Fallbacks](https://proandroiddev.com/okhttp-httpengine-alpha01-catch-silent-okhttp-fallbacks-23522ec813fc) ⭐5 · 2026-12-27 — okhttp-httpengine alpha01有14种静默回退条件，灰度前先审计UnsupportedReason
- [Comment: You Can't Force People to Fix Things: An Interview with Colin Percival](https://simonwillison.net/2026/Dec/27/hn-51072289) ⭐5 · 2026-12-27 — Willison: coding agents crush the cost of paying down technical debt, so his debt tolerance dropped
- [Managers, here's why you should still hire human engineers](https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers) ⭐4 · 2026-12-27 — 管理者别急着用 LLM 换掉工程师：模型还不够好，大实验室自己仍在激进招人，现在是半人马时代
- [Endings and Beginnings](https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings) ⭐4 · 2026-12-27 — Ronacher 年终复盘：年初误判模型到顶，人正在退出循环，瓶颈变成系统效率与代码可读性
- [我们从未如此高效地浪费彼此的时间](https://mp.weixin.qq.com/s?__biz=MTY0MzI5NDcwMQ%3D%3D&mid=2651377270&idx=2&sn=0efb9397b498a18af91144ad00f0dd52&mpshare=1&scene=1&srcid=1227m7OkfKSpuImKvTnHdUdV) ⭐3 · 2026-12-27 — Token 廉价之后，克制表达成了职业素养：AI 时代的认知成本转嫁与四条职场礼仪

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 714 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 974 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 514 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 313 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 382 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 188 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 241 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4103
- 公开展示卡片: 3326
- 有全文内容: 3193
- 最近 7 天信号: 87
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `agents`, `openai`, `coding-agents`, `multi-agent`, `claude-code`, `agent-security`, `anthropic`, `security`, `agent-memory`, `paper`, `kv-cache`, `open-weights`, `mcp`, `agent-harness`, `codex`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
