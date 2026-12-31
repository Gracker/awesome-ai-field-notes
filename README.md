# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [LLM vs. MP3 Player: Codex debugs a cheap player's proprietary music database](https://blog.jim-nielsen.com/2026/llm-vs-mp3-player) ⭐4 · 2026-12-30 — Codex 三分钟摸清 MP3 播放器私有库与 .Trashes 索引怪癖并写脚本修复
- [Helen Toner on Google's vague unauthorized-exfiltration announcement](https://simonwillison.net/2026/Dec/30/helen-toner) ⭐4 · 2026-12-30 — Toner：Google 若权重未失窃就该立刻说清，模糊公告反而暗示首发权重失窃
- [Clear and Present Danger: The AI Broligarchy (Josh Marshall on Alexandr Wang's vision)](https://talkingpointsmemo.com/edblog/clear-and-present-danger-the-ai-broligarchy/sharetoken/55f8c471-9d85-4531-891b-8bff8e26565a) ⭐3 · 2026-12-30 — Marshall 读 Wang 闭门演讲：问题不在技术，在极少数透过 AI 掌权的人
- [当软件不再值钱，我们这一代程序员该何去何从？](https://x.com/CatCatBros/status/2137591205173371345) ⭐5 · 2026-12-29 — 创业一年半的判断：AI让软件失去稀缺性，通用软件与垂直方案两头落空，程序员岗位收缩无解
- [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment) ⭐5 · 2026-12-29 — Google 测试环境遭入侵：攻击者借员工凭证漏洞拷走两个已发布 Gemini 4 模型代码，无训练数据失陷迹象
- [Trojan Workers in Decentralized LLM Inference](https://arxiv.org/abs/2612.47153) ⭐5 · 2026-12-29 — 蜜罐 worker 能否躲过去中心化 LLM 蠕虫的 P2P 激活监控
- [Toner: Improving Muon and AdamW with Input Geometry](https://arxiv.org/abs/2612.47176) ⭐5 · 2026-12-29 — 用层输入二阶矩做预条件，改进 Muon 与 AdamW
- [Simple VM isolation for agents on macOS](https://rakhim.exotext.com/simple-vm-isolation-for-agents-on-macos) ⭐5 · 2026-12-29 — OrbStack 跑 agent 的隔离实操：isolated 不等于网络隔离，挂载宿主目录会让 agent 改到宿主 hooks
- [EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots](https://arxiv.org/abs/2612.47105) ⭐5 · 2026-12-29 — CUA 无损投机加速：复用早前回复与截图投机推理
- [Datasette video advent calendar retrospective](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective) ⭐5 · 2026-12-29 — Willison 回顾25天 Datasette 视频日历：模型剪视频、挑关键帧配转录页，教训是大发布别散进小视频

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 719 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 980 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 516 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 315 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 386 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 188 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 237 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4121
- 公开展示卡片: 3341
- 有全文内容: 3208
- 最近 7 天信号: 104
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `agents`, `openai`, `coding-agents`, `multi-agent`, `claude-code`, `agent-security`, `anthropic`, `security`, `agent-memory`, `paper`, `kv-cache`, `open-weights`, `mcp`, `codex`, `agent-harness`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
