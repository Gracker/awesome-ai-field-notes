# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [State of AI, 2026](https://openrouter.ai/state-of-ai/2026) ⭐5 · 2026-12-09 — OpenRouter 2026：周token从5.4万亿涨到250万亿，agent占79%
- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3) ⭐4 · 2026-12-09 — Nano Banana 3：图层化图像编辑，hex级调色，SVG可编辑文字，8K放大
- [Introducing Vega](https://www.nianticspatial.com/blog/vega) ⭐3 · 2026-12-09 — Vega：真实世界重建+无GPS定位+逐点理解的物理AI基础模型
- [Salesforce Agent Identity and Scoped Access go GA for personal third-party agents](https://www.salesforce.com/news/stories/agent-identity-business-context) ⭐4 · 2026-12-08 — Salesforce给第三方agent单独身份与Scoped Access：权限不超所代表员工，计量走action额度与Flex Credits
- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis) ⭐4 · 2026-12-08 — Anthropic禁用Claude破解主流密码学：影响不到0.006%会话，含Cyber验证计划客户
- [Un cri de coeur chiffre: why restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐4 · 2026-12-08 — 密码学教授评LLM研究限制：长期或让NSA一步扼杀公开密码学研究
- [When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Prot...](https://arxiv.org/abs/2612.11523) ⭐5 · 2026-12-07 — 多数投票评审团输给冻结单评审0.084-0.110：无标签票不可辨识，面板需带标签审计
- [When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under E...](https://arxiv.org/abs/2612.11614) ⭐5 · 2026-12-07 — WebArena-Drift：环境漂移让约25%记忆过期，MemoryRepair定点重探源任务修复
- [When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems](https://arxiv.org/abs/2612.10794) ⭐5 · 2026-12-07 — 轨迹级失败分类法+TUE/PDD/RAC指标：看穿成功率背后的agent执行病理
- [How to Train Your Swarm: Counterfactual Credit for Scalable Communication](https://arxiv.org/abs/2612.10834) ⭐5 · 2026-12-07 — CoMO：反事实消息奖励训练agent通信，4人群训练泛化到512群与4M token

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 651 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 878 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 479 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 275 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 352 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 165 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3821
- 公开展示卡片: 3044
- 有全文内容: 2901
- 最近 7 天信号: 188
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `coding-agents`, `claude-code`, `agents`, `anthropic`, `multi-agent`, `agent-security`, `security`, `agent-memory`, `kv-cache`, `mcp`, `open-weights`, `prompt-injection`, `codex`, `inference`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
