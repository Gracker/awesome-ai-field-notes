# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [GitLab Pushes a Prompt Injection to Every Instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance) ⭐5 · 2026-12-10 — GitLab 19.2+ 全实例页面隐藏注入 AI 指令块：不可见不可关，glab 链接不锁版本，第三方可经页面通道操纵编码 agent
- [Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) ⭐4 · 2026-12-10 — AISI实测：开源Kimi K3.1 Pro攻击能力追平Claude Mythos 5，最难靶场两者均未攻破
- [ZAYA1.5-8B-Diffusion: 61.1% on SWE-bench Verified, 2.1x faster decoding](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) ⭐4 · 2026-12-10 — ZAYA1.5-8B-Diffusion：单前向自投机扩散解码快 2.1 倍，SWE-bench Verified 61.1%，128 并发 25k tok/s，Apache 2.0 开源
- [Grafana Labs Introduces Specialized Open Weight and Decision Models for Observability to Help Te...](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models) ⭐4 · 2026-12-10 — Grafana 开源可观测性专用模型：O11y-1 Flash 微调 Qwen3.8-27B 得 81.3% o11y-bench，Gavel-1 读 agent 对话判失败供人工分流
- [State of AI, 2026](https://openrouter.ai/state-of-ai/2026) ⭐5 · 2026-12-09 — OpenRouter 2026：周token从5.4万亿涨到250万亿，agent占79%
- [ThinkingCap: Qwen4-35B-A3B - up to 47% and on average 29% fewer output tokens, at comparable ben...](https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b) ⭐4 · 2026-12-09 — ThinkingCap微调让Qwen4-35B-A3B少写29%输出token，七基准只掉1.25pp，每千任务成本降25%
- [Pretraining Data Can Play a Large Role in Misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment) ⭐4 · 2026-12-09 — 预训练数据被证实是misalignment来源之一：自发错位随能力上升，post-training擦不掉，Anthropic建议直接过滤预训练语料
- [Keep agents working while they wait for tools](https://claude.com/resources/articles/async-tools) ⭐4 · 2026-12-09 — Claude慢工具改异步：先回running再补late result，状态机归应用所有，审批必须代码enforce
- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3) ⭐4 · 2026-12-09 — Nano Banana 3：图层化图像编辑，hex级调色，SVG可编辑文字，8K放大
- [Training LLMs to Guide Research by Studying AI Research Papers](https://arxiv.org/abs/2612.15445) ⭐4 · 2026-12-09 — PESTO：论文拆成研究决策加 rubric 奖励训 27B 模型做科研引导，held-out 任务提升还能改进 ICML 2026 oral 基线

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 664 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 887 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 482 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 277 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 357 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 167 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3855
- 公开展示卡片: 3078
- 有全文内容: 2938
- 最近 7 天信号: 215
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `agents`, `coding-agents`, `claude-code`, `multi-agent`, `anthropic`, `agent-security`, `security`, `agent-memory`, `kv-cache`, `mcp`, `open-weights`, `prompt-injection`, `codex`, `safety`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
