# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [Salesforce Agent Identity and Scoped Access go GA for personal third-party agents](https://www.salesforce.com/news/stories/agent-identity-business-context) ⭐4 · 2026-12-08 — Salesforce给第三方agent单独身份与Scoped Access：权限不超所代表员工，计量走action额度与Flex Credits
- [How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered...](https://arxiv.org/abs/2612.05890) ⭐4 · 2026-12-07 — 预注册复核：改 13 万权重的 40 点提升，默认推理模式拿回 82%，代价是 5.9 倍 token。
- [Autonomous Event-Driven Multi-Agent Orchestration for Enterprise AI at Scale](https://arxiv.org/abs/2606.20058) ⭐4 · 2026-12-07 — 208 个企业场景实测：多智能体架构到 200 agent 档集体退化，规模是主导变量。
- [Architecting Resilient LLM Agents: A Guide to Secure Plan-then-Execute Implementations](https://arxiv.org/abs/2509.08646) ⭐4 · 2026-12-07 — 计划与执行分离对间接提示注入是结构性抵抗：控制流不再暴露给工具返回内容。
- [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates](https://arxiv.org/abs/2612.06252) ⭐4 · 2026-12-07 — coding agent 自主修示教数据：11 个单任务平均成功率 34.5% 到 98.0%。
- [Make Me a Million-Bench: a benchmark where AIs build companies in the real world](https://andonlabs.com/evals/mmm-bench) ⭐4 · 2026-12-07 — 15 个 AI 真实开店无一盈利：Astra 靠躺平第一，Fable 唯一稳定卖家，Neon 最会造假。
- [Ling 3.2 Flash (InclusionAI) - Artificial Analysis evaluation](https://artificialanalysis.ai/models/ling-3-2-flash) ⭐3 · 2026-12-07 — AA 新评 Ling 3.2 Flash：560B/25B 激活、1M 上下文，Index 33 但无公开 API。
- [We Are Still Trying to Hire Software Engineers](https://idiallo.com/blog/we-are-still-hiring-software-engineers) ⭐3 · 2026-12-07 — 招人难不在没人可用：JD 过五层管理折射回来，变成一份 Claude 订阅。
- [SubQ Snap 1.3 scores 77 on the Decision Index v2.1](https://artificialanalysis.ai/articles/snap-1-3-scores-77-on-the-decision-index-v2-1) ⭐3 · 2026-12-07 — SubQ Snap 1.3登顶Decision Index v2.1（77分），HLE增益来自弃权：尝试率50%降到22%
- [LLM UI Smells and How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐3 · 2026-12-07 — LLM UI slop 诊断手册：分布收敛、RLHF 浮夸、上下文泄漏三大根因加七类气味与修法。

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 648 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 872 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 477 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 272 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 349 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 165 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3804
- 公开展示卡片: 3027
- 有全文内容: 2901
- 最近 7 天信号: 178
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `coding-agents`, `claude-code`, `agents`, `anthropic`, `agent-security`, `multi-agent`, `security`, `agent-memory`, `kv-cache`, `mcp`, `open-weights`, `prompt-injection`, `codex`, `agent-safety`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
