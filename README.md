# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models](https://arxiv.org/abs/2612.29415) ⭐5 · 2026-12-20 — 全双工语音模型KV缓存驱逐的实证分析与L0门控驱逐策略，小预算下判分最高
- [Curse of Corpus: Do Models Reason Beyond Counting and Composition?](https://arxiv.org/abs/2612.29403) ⭐5 · 2026-12-20 — 步骤级AUROC评测Process Reward Model存在仅凭语料来源就能刷分的捷径，需警惕
- [Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt](https://arxiv.org/abs/2612.29398) ⭐4 · 2026-12-20 — 人类-AI协作的数学框架：互相适应本身可能让团队无法超越最强成员
- [In-Context Learning as a Rehearsal of Recovery for Depth Pruning](https://arxiv.org/abs/2612.29360) ⭐4 · 2026-12-20 — 用in-context learning是隐式权重更新的视角，为层剪枝挑出可修复的删除组合
- [CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness](https://arxiv.org/abs/2612.29399) ⭐4 · 2026-12-20 — CRISP：给干预式CoT忠实性度量提出可复现的效度前提与风格匹配扰动协议
- [多agent协作的验收隔离：连派活的助手都不能干预验收](https://x.com/Yoko_yosuka/status/2133867394745745694) ⭐5 · 2026-12-18 — 多agent协作的验收隔离：独立验收助手加一条纪律，验收条件必须同时写负面条件和必须保留的行为
- [Testing for coding agents (Addy Osmani)](https://x.com/addyosmani/status/2133821323004760171) ⭐5 · 2026-12-18 — AI写的测试和代码能一起错：超过100打九折被实现成=100还配了条通过的测试，验收要给具体例子加端到端跑单
- [autonuma_ext: Memory Protection Keys as an Immediate Signal for Extensible NUMA Balancing](https://arxiv.org/abs/2612.28865) ⭐5 · 2026-12-17 — 用内存保护键让远程访问才缺页，NUMA平衡不再周期扫描：四节点上比内核默认快1.2到1.5倍，策略全在eBPF里
- [What Tokens per Second Hides: Energy and SLO Blind Spots in LLM Serving Benchmarks](https://arxiv.org/abs/2612.28002) ⭐5 · 2026-12-17 — 每token能耗最低点恰好是SLO全违约的过载区：吞吐数字会同时隐藏能耗和SLO两件事
- [Skydemo (John Gruber on OpenAI's Skydive voice-controlled Mac mode)](https://daringfireball.net/2026/12/skydemo) ⭐5 · 2026-12-17 — Gruber评OpenAISkydive：语音操作Mac演示惊艳，但每周5小时要100美元且屏幕麦克风全程上传，演示和日常可用隔着一笔账

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 693 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 928 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 498 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 293 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 369 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 183 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3985
- 公开展示卡片: 3208
- 有全文内容: 3075
- 最近 7 天信号: 103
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
