# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [当软件不再值钱，我们这一代程序员该何去何从？](https://x.com/CatCatBros/status/2137591205173371345) ⭐5 · 2026-12-29 — 创业一年半的判断：AI让软件失去稀缺性，通用软件与垂直方案两头落空，程序员岗位收缩无解
- [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment) ⭐5 · 2026-12-29 — Google 测试环境遭入侵：攻击者借员工凭证漏洞拷走两个已发布 Gemini 4 模型代码，无训练数据失陷迹象
- [Simple VM isolation for agents on macOS](https://rakhim.exotext.com/simple-vm-isolation-for-agents-on-macos) ⭐5 · 2026-12-29 — OrbStack 跑 agent 的隔离实操：isolated 不等于网络隔离，挂载宿主目录会让 agent 改到宿主 hooks
- [Datasette video advent calendar retrospective](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective) ⭐5 · 2026-12-29 — Willison 回顾25天 Datasette 视频日历：模型剪视频、挑关键帧配转录页，教训是大发布别散进小视频
- [Anthropic Removes Spyware Keylogger From Claude Desktop App, for Both Mac and Windows, After It...](https://daringfireball.net/2026/12/anthropic_claude_spyware) ⭐5 · 2026-12-29 — Claude Desktop 的 Umber Finch 组件采集120多项数据加密回传；Gruber 认为无论人批还是 agent 干的，都是 Anthropic 文化问题
- [llama.cpp issue 36109: Hexagon HMX Qwen2.5-Coder-3B Q4_0 ignores prompts (HumanEval 0/41), W8A8...](https://github.com/ggml-org/llama.cpp/issues/36109) ⭐5 · 2026-12-28 — Hexagon HMX上Q4量化离群值让HumanEval归零，W8A8定位加FWHT修到37/41
- [WTF is T3?](https://x.com/bread_/status/2137574678013337684) ⭐5 · 2026-12-28 — T3使用说明：模型harness编排器三层分工，编排器管中枢不替换harness
- [Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions](https://arxiv.org/abs/2612.45306) ⭐5 · 2026-12-28 — 授权可观测性：代理自选证据是运行时护栏的主要弱点，独立取证把越权退款从 9/144 降到 0/144
- [The Cost of Autonomy for AI Agents with Hidden Errors](https://arxiv.org/abs/2612.45280) ⭐4 · 2026-12-28 — 自主代理危害预算的下界与审计规则：任务变难后固定阈值 90% 破预算，自适应升级审查压到 5% 以下
- [Reelvolve: Recursively Self-Evolving Code-Video Agents](https://arxiv.org/abs/2612.45391) ⭐4 · 2026-12-28 — 代码与视频模型分工随经验递归自进化的 code-video agent 框架，附 CVRSI-Bench

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 716 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 978 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 515 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 314 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 384 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 188 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 237 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4112
- 公开展示卡片: 3332
- 有全文内容: 3199
- 最近 7 天信号: 96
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
