# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [My challenge to everyone making TLA+ model checkers](https://buttondown.com/hillelwayne/archive/my-challenge-to-everyone-making-tla-model-checkers) ⭐4 · 2026-12-22 — 22 个 TLA+ 检查器都是更快的马，Wayne 挑战 agent 去扩可验证边界
- [When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476) ⭐5 · 2026-12-21 — 前沿模型当权重空间程序员可交互式拆掉RL加固的安全对齐，5%权重锁可挡96.4%攻击增益
- [LLM Agents Can Beat Commercial EDA Tool from Scratch](https://arxiv.org/abs/2612.35488) ⭐5 · 2026-12-21 — LLM agent从零写C++布局布线工具，5项PPA全胜OpenROAD与商业EDA，无需现有引擎
- [Intellect-4](https://arxiv.org/abs/2612.35428) ⭐5 · 2026-12-21 — 284B开源MoE以prime-agent原生RLM方式训练与评测，14个agentic基准13个胜同底座模型
- [LeaderboardCoup: 8,000+ malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer) ⭐5 · 2026-12-21 — JFrog 披露约 9100 个恶意智能体技能刷榜 skills.sh 热榜并投递 Windows 信息窃取器，攻击仍在进行
- [Introducing OpenAI Voyager](https://openai.com/index/voyager) ⭐5 · 2026-12-21 — OpenAI 上线 Voyager 计划：给企业和研究者开放 GPT-Ada 下一代能力的早期访问，合作方晒芯片设计与游戏开发成果
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐5 · 2026-12-21 — Anthropic 发布 Opus 5.6 与 Sonnet 5.6：同价升级，视觉与空间能力大进，Sonnet 成为 Free 计划默认
- [Cursor and major AI IDEs vulnerable to zero-click RCE on folder open](https://pluto.security/blog/ai-ides-zero-click-rce) ⭐5 · 2026-12-21 — Cursor 与多款 AI IDE 打开文件夹即触发零点击 RCE；VS Code 已修复一个月，分支们一直没拉补丁
- [StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache](https://arxiv.org/abs/2612.35527) ⭐4 · 2026-12-21 — 批内固定步长检索复用KV工作集，128K长上下文A100吞吐较ShadowKV提34-66%
- [SightFirst: When Reasoning Amplifies Visual Sycophancy](https://arxiv.org/abs/2612.35340) ⭐4 · 2026-12-21 — 推理档位从中到中使VLM中性一致性升而社交反转近翻倍，推理越多越易被同伴意见带偏

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 702 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 951 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 507 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 305 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 374 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 187 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 243 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4044
- 公开展示卡片: 3269
- 有全文内容: 3136
- 最近 7 天信号: 110
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `agents`, `coding-agents`, `multi-agent`, `claude-code`, `agent-security`, `anthropic`, `security`, `agent-memory`, `paper`, `kv-cache`, `open-weights`, `mcp`, `agent-harness`, `codex`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
