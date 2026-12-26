# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454) ⭐4 · 2026-12-26 — 受控对比：视频监督让 WAM 在多数机器人任务上胜过 VLA
- [Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435) ⭐4 · 2026-12-26 — 多 agent claim 树让 LLM 研究线跨会话延续并关掉四十年悬题
- [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437) ⭐4 · 2026-12-26 — 纯在线 RL 跨 7 个模拟器训练通用机器人 agent，真机零样本迁移
- [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](https://arxiv.org/abs/2612.41406) ⭐4 · 2026-12-26 — last-place 记忆规则：只在全部失败后做一次预算内的末次尝试
- [面向人类注意力的 Harness 工程：MiniMax Bunny 拆解与多会话排队论](https://x.com/Shijie_MiniMax/status/2135958034560291222) ⭐4 · 2026-12-26 — Agent 瓶颈移到人这一端：提交量涨240%合入仅涨30%，排队论积压因子在审阅占用95%时非线性飙到19倍
- [去 AI 味 Skills Top 10：10 个 Claude Skills 横评与选型（shao__meng 转引 juampitech 整理）](https://x.com/shao__meng/status/2091003945737236959) ⭐4 · 2026-12-26 — 10 个去AI味 Skills 按工作模式分类：后处理重写、检测评分与前置硬约束各有侧重，学术写作首选 deslop
- [Hy4.1 Flash: Tencent Hunyuan Open-Weights MoE with 1M Context](https://github.com/Tencent-Hunyuan/Hy4.1-flash) ⭐4 · 2026-12-26 — 混元开源 220B/12B 激活的 1M 上下文 MoE 模型 Hy4.1 flash
- [DeepSWE 榜单第一遭复现质疑：89 个通过补丁 60 个没解决问题](https://x.com/liuren/status/2136282153621377339) ⭐4 · 2026-12-26 — DeepSWE 榜首被复现打回第九：评分器判 79% 真实验证仅 30%，榜单测到的可能是评分器盲区而非模型
- [AI Agent 的下一道门槛：从真实工作中持续积累经验（Alloomi 全栈闭环与 OpenContext）](https://x.com/iBigQiang/status/2091774281927860683) ⭐4 · 2026-12-26 — Agent 第100次做同类任务不该和第1次一样：Alloomi 用四层闭环把专家判断与反馈沉淀为模型能力，并开源 OpenContext 运行时
- [MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution](https://arxiv.org/abs/2612.41428) ⭐3 · 2026-12-26 — Pareto 感知的反思式提示进化：准确率不打折，推理成本降最多 9.2 倍

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 711 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 965 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 512 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 308 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 377 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 188 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 243 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 4079
- 公开展示卡片: 3304
- 有全文内容: 3171
- 最近 7 天信号: 118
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
