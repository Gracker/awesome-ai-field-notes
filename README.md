# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [agy acp --agent consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Antigravity CLI)](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐4 · 2026-11-30 — Antigravity CLI 1.5.17 regression: custom agents via ACP burn 4x Gemini quota per token vs 1.5.16; closed as fixed after 44 comments.
- [TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐4 · 2026-11-30 — Agents backdoor VLMs via direct weight edits, no training: 93-100% success on content moderation, 78-100% on OCR, clean accuracy intact.
- [Gemini DemoLab: official deep-research and frontend-design agent skills from the Gemini team](https://github.com/google-gemini/demolab) ⭐4 · 2026-11-30 — Google 官方 deep-research 技能全文公开：并行子代理+每代理 8-12 步预算+滞后者取消，盲评 >90% 偏好率
- [OpenAI 的性能工厂如何让 ChatGPT 保持快速响应](https://openai.com/zh-Hans-CN/index/how-openai-performance-factory-keeps-chatgpt-fast) ⭐4 · 2026-11-30 — 性能退化排查到修复验证全流程交给 Codex：3 个多月 1700+ 次自动排查600+ 例定位根因，约每天 17 次
- [Claude and I Found a Dwarf Planet Candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐4 · 2026-11-30 — Claude-assisted hunt finds a ~590km dwarf planet candidate: Fable 5.2 spotted the orbit-code bug, 49.5B orbits matched 13 archival images.
- [理解深度学习中文版链接核对：exacity 仓库是 GoodfellowDeep Learning译本，非 Prince UDL](https://x.com/yiyirats/status/2126932923915899347) ⭐3 · 2026-11-30 — 流传的UDL 中文版链接张冠李戴：exacity 仓库是 Goodfellow 译本，Prince 书的中文正版在清华社 2025 版
- [Google Colab 保姆级教程：从免费 CPU 到云端 GPU 跑 AI 视频生成](https://x.com/0xlangeai/status/2126239508475867194) ⭐3 · 2026-11-30 — 零显卡跑 AI 视频的入门路径：Colab 算力分规则一次讲清，免费 CPU 与 GPU 两档实操，产物记得及时下载
- [Antigravity 两个第三方插件：agy-powertools 与 agy-fast](https://x.com/0xAllen/status/2126528789337518587) ⭐3 · 2026-11-30 — Antigravity 插件生态起势：效率插件自称省 31% token，但调试端口挂载的信任边界和封号风险要先想清
- [每日 Agent 实践 2026-11-29：cron 三个月 9806 次运行，失败大头在管道不在模型](https://godofgpt.com/entry/a60d1eac/) ⭐4 · 2026-11-29 — 三个月 9806 次 cron 运行的账本：可靠性大头在管道（限流 56%上下文耗尽兜底放大），先让失败可见再谈模型
- [Opus 5.5 and Fable 5.2 made my overoptimized Rust code even more overoptimized](https://minimaxir.com/2026/11/opus-fable) ⭐4 · 2026-11-28 — Woolf re-runs his agentic Rust optimization pipeline on Opus 5.5 and Fable 5.2 - overoptimized code gets faster, plus desktop-app notes.

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 614 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 803 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 455 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 255 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 320 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 157 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3624
- 公开展示卡片: 2848
- 有全文内容: 2723
- 最近 7 天信号: 148
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `claude-code`, `coding-agents`, `agents`, `anthropic`, `multi-agent`, `agent-security`, `security`, `agent-memory`, `mcp`, `kv-cache`, `codex`, `agent-safety`, `agent-harness`, `prompt-injection`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
