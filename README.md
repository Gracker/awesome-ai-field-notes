# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [Super Input：下一代 AI 超级应用的机会](https://x.com/i/article/2134857165903147008) ⭐3 · 2026-12-21 — AI 助手的机会在分清收到什么和在等什么：CEO 两个月没来找你这类负向信号，日历提醒不了
- [Lex Fridman 对谈 Boris 与 Katelyn：Claude CodeAI Agent 与 Coding 的未来](https://x.com/i/article/2134807510964129793) ⭐3 · 2026-12-21 — Anthropic 一个团队迁 Rust 省 CPU 七成，另一个把搜索改回 TypeScript 经优化反快八九成
- [送给大家的七夕礼物：开源书 深入理解 AI Agent开源书发布 2.0 版了！](https://x.com/bojie_li/status/2090095996625928534) ⭐5 · 2026-12-20 — 开源书 2.0：异步与多模态合章，用线上失败案例串起评估到持续改进
- [谁在倒黄：老黄离场背后的权力与利益，以及中美科技关系的下一步](https://x.com/qinbafrank/status/2121523434400461090) ⭐5 · 2026-12-20 — 芯片出口管制的利益分歧：知道芯片在哪，还要问谁在用
- [斯坦福已经开课专门讲自进化 / 自我优化（Self-Improving AI Agents）的智能代理了，CS329A](https://x.com/yuanhao/status/2091780424376684691) ⭐5 · 2026-12-20 — 斯坦福 CS329A 讲自进化 Agent，核心问题是改完怎么验证改对了
- [推荐一个比较有意思的 Codex 插件：Sol Advisor](https://x.com/Xudong07452910/status/2084439171939422464) ⭐5 · 2026-12-20 — Sol Advisor 不信子任务汇报：看 diff 重跑测试，不过就退回
- [我这边现在能稳定无人值守跑 4 到 8 个小时](https://x.com/baoweiheihei/status/2037840982180557273) ⭐5 · 2026-12-20 — 每轮小改动加独立评估验收，编程助手无人值守跑 4 到 8 小时
- [我已经挺久不怎么看代码开发了，主要得益于前期花大量精力，反复迭代的相当完善的架构设计，还有基础设施建设，再加上完备的测试](https://x.com/Philo2022/status/2021501807185326131) ⭐5 · 2026-12-20 — 架构和测试建好之后，代码可以少看，AI 产出交给测试兜底
- [DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models](https://arxiv.org/abs/2612.29415) ⭐5 · 2026-12-20 — 全双工语音模型KV缓存驱逐的实证分析与L0门控驱逐策略，小预算下判分最高
- [Curse of Corpus: Do Models Reason Beyond Counting and Composition?](https://arxiv.org/abs/2612.29403) ⭐5 · 2026-12-20 — 步骤级AUROC评测Process Reward Model存在仅凭语料来源就能刷分的捷径，需警惕

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 695 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 937 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 504 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 295 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 372 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 187 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4011
- 公开展示卡片: 3234
- 有全文内容: 3100
- 最近 7 天信号: 95
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `agents`, `coding-agents`, `claude-code`, `multi-agent`, `agent-security`, `anthropic`, `security`, `agent-memory`, `paper`, `kv-cache`, `open-weights`, `mcp`, `codex`, `agent-harness`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
