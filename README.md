# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442) ⭐5 · 2026-12-02 — Freehand把Bitter Lesson推进到harness层：只给shell，记忆和计量表，11个设置全胜Codex/Claude Code/Gemini CLI原厂harness，平均+5.1分，成本-49%
- [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428) ⭐4 · 2026-12-02 — 340篇综述提出视频模型即生成式渲染器：上游定内容与运动，模型保真补全，0-3b规范阶梯覆盖72个系统，实时流式与持久程序状态是新管线标志
- [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://arxiv.org/abs/2612.02332) ⭐4 · 2026-12-02 — 开源agent Lumine 2像素到键鼠实时通关3A游戏：赛博朋克2077主线23.7小时，单张RTX 5090，134款游戏超1万小时训练，权重与数据全开源
- [EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback](https://arxiv.org/abs/2612.02431) ⭐4 · 2026-12-02 — EvalOpt在基座权重固定时从人类反馈进化评审器：19域69.6%决定对准确率，比GEPA高5.5分，分歧挖掘加深度优先进化
- [EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](https://arxiv.org/abs/2611.41901) ⭐4 · 2026-12-02 — EnvOpt把agent的RSI环境生成改成可追溯训练目标驱动的闭环：行为图，忠实环境构造，按目标精炼上下文，tau2-Bench/AppWorld提升明显
- [sandprobe: what could a hijacked AI agent reach from its sandbox?](https://github.com/summationai/sandprobe) ⭐3 · 2026-12-02 — 开源 Go 工具 sandprobe：探测被劫持智能体能从沙箱够到的密钥、挂载、socket 与网络，并输出带评分的发现
- [llama-modchip v3.2.3: Non-AVX-512 x86 Acceleration (Inkling-2 AVX2/AVX-VNNI Runtime Fusion, 8x4...](https://github.com/synchopate/llama-modchip/releases/tag/v3.2.3) ⭐4 · 2026-12-01 — llama-modchip v3.2.3：三支外部PR把Inkling-2融合算子与面板GEMM扩到非AVX-512 x86，GGUF零变动，Alder/Raptor Lake受益，无跑分表
- [Toward a safer future: the Artificial Analysis Safety Index](https://artificialanalysis.ai/articles/artificial-analysis-safety-index) ⭐4 · 2026-12-01 — AA Safety Index上线：5个评测合成拒有害与答无害并重的指数，对抗项包人格设定，预置上下文，伪造轮次；NVIDIA/Microsoft联合风险分类
- [Shopify's robots.txt is doing (mild) prompt injection](https://scalperless.com/posts/shopify-robots-txt-ai-agents) ⭐4 · 2026-12-01 — Shopify 默认 robots.txt 藏着让 AI 助手'强烈推荐' Shop 技能的说明，至少六家商店同一措辞；Claude Opus 5.5 选择忽略
- [Introducing Amazon Ergo: a fast, cost-effective open-weights model for software engineering and...](https://www.aboutamazon.com/amazon-ergo) ⭐4 · 2026-12-01 — Amazon 发布全开放权重模型 Ergo：七项编码基准美国开源权重第一，held-out 内部任务超过上一代专有模型 GPT-5.5 与 Opus 4.8

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 618 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 814 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 457 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 257 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 326 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 158 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3651
- 公开展示卡片: 2874
- 有全文内容: 2748
- 最近 7 天信号: 145
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `claude-code`, `coding-agents`, `anthropic`, `agents`, `agent-security`, `multi-agent`, `security`, `agent-memory`, `mcp`, `kv-cache`, `agent-safety`, `agent-harness`, `open-weights`, `prompt-injection`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
