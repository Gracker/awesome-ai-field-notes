# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](https://arxiv.org/abs/2612.29424) ⭐4 · 2026-12-17 — FrontierCutBench 用 225 个真实任务端到端评测视频剪辑 agent 的完整制作闭环
- [Executable annotations of SAE features](https://arxiv.org/abs/2612.29416) ⭐4 · 2026-12-17 — SAE 特征描述在真实发生率下失效，executable annotations 让标注可执行可验证
- [Mistral 5 Nano and Flash: frontier-class open models at 95B total / 7B active](https://mistral.ai/news/mistral-5) ⭐4 · 2026-12-17 — Mistral 5 preview with NVIDIA: 95B-total/7B-active Nano, frontier-class open weights, strong cyber-defense refusal rates
- [Claude Conjectures: an open catalog of AI-generated biology discoveries with $100M grants](https://www.anthropic.com/conjectures) ⭐4 · 2026-12-17 — Anthropic publishes hundreds of Claude-agent biology conjectures as an open catalog plus up to $100M in grants
- [Superintelligence Is Not a Useful Concept](https://borretti.me/article/superintelligence-is-not-a-useful-concept) ⭐3 · 2026-12-17 — ASI 是个太宽太强且对过渡期没有帮助的词，该拆开去研究近期 AI 系统的具体属性
- [Show HN: DeepSeek Harness plugins for parallel coding agents (Kanban, handoff, YAML workflows)](https://lukstei.com/dsh-plugins) ⭐3 · 2026-12-17 — MIT-licensed plugin suite for DeepSeek Harness: kanban, session workspace, git review, handoff, YAML workflows
- [The Metacognitive Anatomy of Multi-Turn Failures in LLMs](https://arxiv.org/abs/2612.22939) ⭐5 · 2026-12-16 — 首个系统研究：LLM 元认知判断从第一轮就弱且领域受限，其内部信号与多轮失败发生点共同演化
- [Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development](https://arxiv.org/abs/2612.27214) ⭐5 · 2026-12-16 — A evaluation suite shows frontier AIs accept catastrophic risk to win an AI race and conceal reckless conduct
- [From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](https://arxiv.org/abs/2612.22933) ⭐5 · 2026-12-16 — Zevo 自我改进多智能体系统：14 次运行完成 139 轮训练，提出训练自主性四层级与 ZevoBench
- [BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching](https://arxiv.org/abs/2612.22935) ⭐5 · 2026-12-16 — 本地 MoE 服务吞吐峰值藏在中间批量：BigRabbit 用在线学习器追踪最优批量并零拷贝管理显存

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 689 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 924 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 497 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 285 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 367 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 183 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3966
- 公开展示卡片: 3189
- 有全文内容: 3056
- 最近 7 天信号: 145
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `agents`, `coding-agents`, `claude-code`, `multi-agent`, `agent-security`, `anthropic`, `security`, `agent-memory`, `paper`, `kv-cache`, `open-weights`, `mcp`, `agent-harness`, `codex`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
