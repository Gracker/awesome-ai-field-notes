# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [Managers, here's why you should still hire human engineers](https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers) ⭐4 · 2026-12-27 — 管理者别急着用 LLM 换掉工程师：模型还不够好，大实验室自己仍在激进招人，现在是半人马时代
- [Endings and Beginnings](https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings) ⭐4 · 2026-12-27 — Ronacher 年终复盘：年初误判模型到顶，人正在退出循环，瓶颈变成系统效率与代码可读性
- [我们从未如此高效地浪费彼此的时间](https://mp.weixin.qq.com/s?__biz=MTY0MzI5NDcwMQ%3D%3D&mid=2651377270&idx=2&sn=0efb9397b498a18af91144ad00f0dd52&mpshare=1&scene=1&srcid=1227m7OkfKSpuImKvTnHdUdV) ⭐3 · 2026-12-27 — Token 廉价之后，克制表达成了职业素养：AI 时代的认知成本转嫁与四条职场礼仪
- [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454) ⭐4 · 2026-12-26 — 受控对比：视频监督让 WAM 在多数机器人任务上胜过 VLA
- [Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435) ⭐4 · 2026-12-26 — 多 agent claim 树让 LLM 研究线跨会话延续并关掉四十年悬题
- [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437) ⭐4 · 2026-12-26 — 纯在线 RL 跨 7 个模拟器训练通用机器人 agent，真机零样本迁移
- [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](https://arxiv.org/abs/2612.41406) ⭐4 · 2026-12-26 — last-place 记忆规则：只在全部失败后做一次预算内的末次尝试
- [面向人类注意力的 Harness 工程：MiniMax Bunny 拆解与多会话排队论](https://x.com/Shijie_MiniMax/status/2135958034560291222) ⭐4 · 2026-12-26 — Agent 瓶颈移到人这一端：提交量涨240%合入仅涨30%，排队论积压因子在审阅占用95%时非线性飙到19倍
- [去 AI 味 Skills Top 10：10 个 Claude Skills 横评与选型（shao__meng 转引 juampitech 整理）](https://x.com/shao__meng/status/2091003945737236959) ⭐4 · 2026-12-26 — 10 个去AI味 Skills 按工作模式分类：后处理重写、检测评分与前置硬约束各有侧重，学术写作首选 deslop
- [Hy4.1 Flash: Tencent Hunyuan Open-Weights MoE with 1M Context](https://github.com/Tencent-Hunyuan/Hy4.1-flash) ⭐4 · 2026-12-26 — 混元开源 220B/12B 激活的 1M 上下文 MoE 模型 Hy4.1 flash

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 711 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 969 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 512 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 309 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 379 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 188 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 243 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4086
- 公开展示卡片: 3311
- 有全文内容: 3178
- 最近 7 天信号: 116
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
