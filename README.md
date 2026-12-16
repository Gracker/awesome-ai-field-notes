# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [The Metacognitive Anatomy of Multi-Turn Failures in LLMs](https://arxiv.org/abs/2612.22939) ⭐5 · 2026-12-16 — 首个系统研究：LLM 元认知判断从第一轮就弱且领域受限，其内部信号与多轮失败发生点共同演化
- [From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](https://arxiv.org/abs/2612.22933) ⭐5 · 2026-12-16 — Zevo 自我改进多智能体系统：14 次运行完成 139 轮训练，提出训练自主性四层级与 ZevoBench
- [BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching](https://arxiv.org/abs/2612.22935) ⭐5 · 2026-12-16 — 本地 MoE 服务吞吐峰值藏在中间批量：BigRabbit 用在线学习器追踪最优批量并零拷贝管理显存
- [Agentic Memory Management Is the Next Frontier of Information Retrieval](https://arxiv.org/abs/2610.32464) ⭐5 · 2026-12-16 — 立场论文：代理记忆管理是 IR 的下一个前沿，提出记忆对象三分类 taxonomy 与研究议程
- [Orca 极简入门指南](https://x.com/bourneliu66/status/2132331694195920914) ⭐4 · 2026-12-14 — Orca 入门指南：先自己看懂权限怎么切，再把全文交给带 Computer Use 的 Codex 照做；命令是资料不是授权
- [OpenAI said GPT-6.3 Astra comes with 3x the usage of earlier Astra models.](https://x.com/SemiAnalysis_/status/2132309660434571639) ⭐4 · 2026-12-14 — 实测证实 GPT-6.3 Astra 用量 3 倍：Pro 200 月度额度按牌价折算 10,474 美元，与 Gemini 4 Neon，Opus 5.5 三家拉平
- [Harness, Loop and Graph: How to Build AI Agents That Actually Finish the Job](https://x.com/0xjmori/status/2131733742292963674) ⭐4 · 2026-12-13 — 智能体三层排障框架：harness管空间，loop管证明，graph管路线；先按症状定层面，别把一周烧在没坏的层上
- [OpenFace: The permanent archive for open-source AI weights and datasets](https://openface.co/) ⭐4 · 2026-12-12 — OpenFace把开源权重做成BT v2永久归档：36.8TB已验证，404个归档354个濒危，HF缓存可零成本转做种
- [The Extended Riemann Hypothesis: Verification Status (openai/math family 384)](https://math.mit.edu/~drew/erh) ⭐4 · 2026-12-12 — MIT 独立复核 OpenAI ERH 证明：199784 行 Lean 1081 模块沙箱核查 all pass，含 abc 证明 927 模块
- [OpenAI openai/math Repository: Manuscripts and Proof Artifacts from an Unnamed Internal Model](https://github.com/openai/math) ⭐5 · 2026-12-11 — OpenAI 公开 math 仓库：内部模型产出 748 篇数学手稿 379 个 family，含 Lean 形式化与 abc 猜想预印本

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 680 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 911 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 488 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 284 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 360 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 181 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3925
- 公开展示卡片: 3148
- 有全文内容: 3015
- 最近 7 天信号: 117
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `agents`, `coding-agents`, `multi-agent`, `claude-code`, `agent-security`, `anthropic`, `security`, `agent-memory`, `paper`, `kv-cache`, `open-weights`, `mcp`, `prompt-injection`, `codex`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
