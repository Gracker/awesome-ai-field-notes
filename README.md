# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [sandprobe: what could a hijacked AI agent reach from its sandbox?](https://github.com/summationai/sandprobe) ⭐3 · 2026-12-02 — 开源 Go 工具 sandprobe：探测被劫持智能体能从沙箱够到的密钥、挂载、socket 与网络，并输出带评分的发现
- [Shopify's robots.txt is doing (mild) prompt injection](https://scalperless.com/posts/shopify-robots-txt-ai-agents) ⭐4 · 2026-12-01 — Shopify 默认 robots.txt 藏着让 AI 助手'强烈推荐' Shop 技能的说明，至少六家商店同一措辞；Claude Opus 5.5 选择忽略
- [Introducing Amazon Ergo: a fast, cost-effective open-weights model for software engineering and...](https://www.aboutamazon.com/amazon-ergo) ⭐4 · 2026-12-01 — Amazon 发布全开放权重模型 Ergo：七项编码基准美国开源权重第一，held-out 内部任务超过上一代专有模型 GPT-5.5 与 Opus 4.8
- [Anthropic suspended us in the most critical time of the year](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year) ⭐4 · 2026-12-01 — AI 客服团队在黑五最忙一周遭 Claude 模型组织级暂停：测试流量被误判蒸馏申诉石沉大海，跨厂商 fallback 让商户无感
- [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) ⭐5 · 2026-11-30 — 图解 agent harness：从600行教学版 TinyAgent 到 Pi/OpenCode/Hermes/OpenClaw 四个生产框架的同源 ReAct 循环与不同取舍
- [agy acp --agent consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Antigravity CLI)](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐4 · 2026-11-30 — Antigravity CLI 1.5.17 regression: custom agents via ACP burn 4x Gemini quota per token vs 1.5.16; closed as fixed after 44 comments.
- [TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐4 · 2026-11-30 — Agents backdoor VLMs via direct weight edits, no training: 93-100% success on content moderation, 78-100% on OCR, clean accuracy intact.
- [Gemini DemoLab: official deep-research and frontend-design agent skills from the Gemini team](https://github.com/google-gemini/demolab) ⭐4 · 2026-11-30 — Google 官方 deep-research 技能全文公开：并行子代理+每代理 8-12 步预算+滞后者取消，盲评 >90% 偏好率
- [Claude Code v2.1.333: local /code-review follows root REVIEW.md on the default branch](https://github.com/anthropics/claude-code/releases/tag/v2.1.333) ⭐4 · 2026-11-30 — Claude Code 2.1.333 makes local /code-review follow root REVIEW.md; workflow single-agent stop lands too
- [We Must Pace the Frontier, Part 2: Dario Amodei's five principles for frontier AI legislation](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐4 · 2026-11-30 — Dario Part 2: five legislative principles; Anthropic delays next-model pretraining six weeks to January

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 617 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 809 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 457 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 256 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 324 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 158 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3642
- 公开展示卡片: 2865
- 有全文内容: 2734
- 最近 7 天信号: 138
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `claude-code`, `coding-agents`, `anthropic`, `agents`, `agent-security`, `multi-agent`, `security`, `agent-memory`, `mcp`, `kv-cache`, `agent-safety`, `prompt-injection`, `codex`, `open-weights`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
