# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739) ⭐4 · 2026-12-23 — 一个 Harness 统一机器人与桌面操作智能体：代码优先，模型殿后，RoboDojo 64.6% SR，Minecraft 46 分钟零死亡屠龙
- [ResearchTree: Measuring the Research Horizon of Language Models](https://arxiv.org/abs/2612.39702) ⭐4 · 2026-12-23 — ResearchTree 用问题树测模型研究地平线：强模型解得出每一步却拼不出整篇论文，前沿模型地平线约 4 个月翻倍
- [Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web A...](https://arxiv.org/abs/2612.39754) ⭐4 · 2026-12-23 — H2WA 在 15 个真实网站测 Web 智能体可控性：最强模型仍有 1/4 请求不守运营方策略，会做任务不等于会守规矩
- [EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback](https://arxiv.org/abs/2612.39703) ⭐4 · 2026-12-23 — EditRL 用类型检查+合成测试双奖励把编码智能体适配到专有代码库，monorepo 双检查通过率 71.7%-85.4%
- [Auditing language models trained to deny their behaviors: What statement likelihoods reveal](https://arxiv.org/abs/2612.39708) ⭐4 · 2026-12-23 — 纯黑盒模型审计：比较行为陈述的 token log 概率即可识别被训练成否认的隐匿行为，AuditBench 上 48/56 命中
- [Hermes Agent v1.1.0 The Marquee Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0) ⭐3 · 2026-12-23 — Hermes Agent v1.1.0：视频生成扩到 49 个 FAL 模型，插件 SDK beta，多步 computer use 与断线续跑
- [Codex CLI 0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) ⭐3 · 2026-12-23 — Codex CLI 0.180：exec/review 支持 --effort，长时 MCP 任务实时进度，回合中可开会话或 resume
- [PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651) ⭐5 · 2026-12-22 — PurpAgent把仓库证据转为显式安全义务嵌入编码代理，SecPass最高提升14.52个百分点
- [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) ⭐5 · 2026-12-22 — Kimi K3.2 Flash发布：首个Flash档小模型，1M上下文原生图文视频输入，主打速度与成本
- [Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726) ⭐5 · 2026-12-22 — 10万篇ICLR投稿分析显示Holm校正2027年使用飙升，三成工具疑似LLM推荐

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 706 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 958 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 509 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 307 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 374 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 187 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 243 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4059
- 公开展示卡片: 3284
- 有全文内容: 3146
- 最近 7 天信号: 121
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
