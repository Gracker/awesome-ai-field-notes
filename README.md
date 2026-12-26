# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454) ⭐4 · 2026-12-26 — 受控对比：视频监督让 WAM 在多数机器人任务上胜过 VLA
- [Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435) ⭐4 · 2026-12-26 — 多 agent claim 树让 LLM 研究线跨会话延续并关掉四十年悬题
- [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437) ⭐4 · 2026-12-26 — 纯在线 RL 跨 7 个模拟器训练通用机器人 agent，真机零样本迁移
- [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](https://arxiv.org/abs/2612.41406) ⭐4 · 2026-12-26 — last-place 记忆规则：只在全部失败后做一次预算内的末次尝试
- [Hy4.1 Flash: Tencent Hunyuan Open-Weights MoE with 1M Context](https://github.com/Tencent-Hunyuan/Hy4.1-flash) ⭐4 · 2026-12-26 — 混元开源 220B/12B 激活的 1M 上下文 MoE 模型 Hy4.1 flash
- [MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution](https://arxiv.org/abs/2612.41428) ⭐3 · 2026-12-26 — Pareto 感知的反思式提示进化：准确率不打折，推理成本降最多 9.2 倍
- [My vibe-coded Go WiFi supplicant gets me online!](https://michael.stapelberg.ch/posts/2026-12-25-gokrazy-wifi-vibe-supplicant) ⭐5 · 2026-12-25 — gokrazy 作者用 coding agent 写出纯 Go WiFi supplicant，替代被内核关停的固件方案
- [The 2026 Hater's Guide To The AI Bubble](https://www.wheresyoured.at/the-2026-haters-guide-to-the-ai-bubble) ⭐5 · 2026-12-23 — Zitron 2026 泡沫年度总结：万亿 capex，SPV 债务与不存在的客户基础
- [An overview of inference economics](https://martinalderson.com/posts/inference-economics-overview) ⭐5 · 2026-12-23 — 推理经济学总览：内存带宽，激活参数与 43 个开源模型的价格相关性数据
- [The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739) ⭐4 · 2026-12-23 — 一个 Harness 统一机器人与桌面操作智能体：代码优先，模型殿后，RoboDojo 64.6% SR，Minecraft 46 分钟零死亡屠龙

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 708 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 962 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 511 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 308 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 376 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 187 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 243 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4070
- 公开展示卡片: 3295
- 有全文内容: 3162
- 最近 7 天信号: 109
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
