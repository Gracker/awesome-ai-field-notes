# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [agy acp --agent consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Antigravity CLI)](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐4 · 2026-11-30 — Antigravity CLI 1.5.17 regression: custom agents via ACP burn 4x Gemini quota per token vs 1.5.16; closed as fixed after 44 comments.
- [TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐4 · 2026-11-30 — Agents backdoor VLMs via direct weight edits, no training: 93-100% success on content moderation, 78-100% on OCR, clean accuracy intact.
- [Gemini DemoLab: official deep-research and frontend-design agent skills from the Gemini team](https://github.com/google-gemini/demolab) ⭐4 · 2026-11-30 — Google 官方 deep-research 技能全文公开：并行子代理+每代理 8-12 步预算+滞后者取消，盲评 >90% 偏好率
- [Claude Code v2.1.333: local /code-review follows root REVIEW.md on the default branch](https://github.com/anthropics/claude-code/releases/tag/v2.1.333) ⭐4 · 2026-11-30 — Claude Code 2.1.333 makes local /code-review follow root REVIEW.md; workflow single-agent stop lands too
- [We Must Pace the Frontier, Part 2: Dario Amodei's five principles for frontier AI legislation](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐4 · 2026-11-30 — Dario Part 2: five legislative principles; Anthropic delays next-model pretraining six weeks to January
- [OpenAI 的性能工厂如何让 ChatGPT 保持快速响应](https://openai.com/zh-Hans-CN/index/how-openai-performance-factory-keeps-chatgpt-fast) ⭐4 · 2026-11-30 — 性能退化排查到修复验证全流程交给 Codex：3 个多月 1700+ 次自动排查600+ 例定位根因，约每天 17 次
- [Introducing Olmicro: Ai2's five fully open base models (275M-2.7B) built in the open](https://allenai.org/blog/olmicro) ⭐4 · 2026-11-30 — Olmicro: Ai2's five fully open 275M-2.7B base models, a Pythia-style suite rebuilt for the modern era
- [Cursor is now Grok Build: SpaceXSI unifies coding products under the Grok brand](https://grok.com/news/cursor-is-now-grok-build) ⭐4 · 2026-11-30 — Cursor becomes Grok Build: SpaceXSI folds coding products into the Grok brand after the August acquisition
- [Claude and I Found a Dwarf Planet Candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐4 · 2026-11-30 — Claude-assisted hunt finds a ~590km dwarf planet candidate: Fable 5.2 spotted the orbit-code bug, 49.5B orbits matched 13 archival images.
- [CIRG Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1) ⭐4 · 2026-11-30 — CIRG assesses Anthropic's quasi-polynomial quantum attack claim on module lattices; classical side unchanged

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 616 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 806 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 457 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 256 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 323 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 157 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3636
- 公开展示卡片: 2859
- 有全文内容: 2734
- 最近 7 天信号: 158
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `claude-code`, `coding-agents`, `anthropic`, `agents`, `multi-agent`, `agent-security`, `security`, `agent-memory`, `mcp`, `kv-cache`, `codex`, `agent-safety`, `agent-harness`, `prompt-injection`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
