# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651) ⭐5 · 2026-12-22 — PurpAgent把仓库证据转为显式安全义务嵌入编码代理，SecPass最高提升14.52个百分点
- [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) ⭐5 · 2026-12-22 — Kimi K3.2 Flash发布：首个Flash档小模型，1M上下文原生图文视频输入，主打速度与成本
- [Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726) ⭐5 · 2026-12-22 — 10万篇ICLR投稿分析显示Holm校正2027年使用飙升，三成工具疑似LLM推荐
- [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731) ⭐5 · 2026-12-22 — FARM用解耦编排解决LLM代理编译器测试的成本-有效性悖论，每有效bug成本13.16降至2.84美元
- [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](https://arxiv.org/abs/2612.37607) ⭐5 · 2026-12-22 — AttuneKV接收方感知KV缓存交接，多代理推理TTFT加速2.92倍且内存减半
- [My challenge to everyone making TLA+ model checkers](https://buttondown.com/hillelwayne/archive/my-challenge-to-everyone-making-tla-model-checkers) ⭐4 · 2026-12-22 — 22 个 TLA+ 检查器都是更快的马，Wayne 挑战 agent 去扩可验证边界
- [When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476) ⭐5 · 2026-12-21 — 前沿模型当权重空间程序员可交互式拆掉RL加固的安全对齐，5%权重锁可挡96.4%攻击增益
- [LLM Agents Can Beat Commercial EDA Tool from Scratch](https://arxiv.org/abs/2612.35488) ⭐5 · 2026-12-21 — LLM agent从零写C++布局布线工具，5项PPA全胜OpenROAD与商业EDA，无需现有引擎
- [Intellect-4](https://arxiv.org/abs/2612.35428) ⭐5 · 2026-12-21 — 284B开源MoE以prime-agent原生RLM方式训练与评测，14个agentic基准13个胜同底座模型
- [LeaderboardCoup: 8,000+ malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer) ⭐5 · 2026-12-21 — JFrog 披露约 9100 个恶意智能体技能刷榜 skills.sh 热榜并投递 Windows 信息窃取器，攻击仍在进行

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 703 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 953 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 507 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 307 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 374 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 187 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 243 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4049
- 公开展示卡片: 3274
- 有全文内容: 3136
- 最近 7 天信号: 115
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
