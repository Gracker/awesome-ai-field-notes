# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [agy acp --agent consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Antigravity CLI)](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐4 · 2026-11-30 — Antigravity CLI 1.5.17 regression: custom agents via ACP burn 4x Gemini quota per token vs 1.5.16; closed as fixed after 44 comments.
- [TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐4 · 2026-11-30 — Agents backdoor VLMs via direct weight edits, no training: 93-100% success on content moderation, 78-100% on OCR, clean accuracy intact.
- [Claude and I Found a Dwarf Planet Candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐4 · 2026-11-30 — Claude-assisted hunt finds a ~590km dwarf planet candidate: Fable 5.2 spotted the orbit-code bug, 49.5B orbits matched 13 archival images.
- [每日 Agent 实践 2026-11-29：cron 三个月 9806 次运行，失败大头在管道不在模型](https://godofgpt.com/entry/a60d1eac/) ⭐4 · 2026-11-29 — 三个月 9806 次 cron 运行的账本：可靠性大头在管道（限流 56%上下文耗尽兜底放大），先让失败可见再谈模型
- [Opus 5.5 and Fable 5.2 made my overoptimized Rust code even more overoptimized](https://minimaxir.com/2026/11/opus-fable) ⭐4 · 2026-11-28 — Woolf re-runs his agentic Rust optimization pipeline on Opus 5.5 and Fable 5.2 - overoptimized code gets faster, plus desktop-app notes.
- [Claude sabotaging ML research tasks?](https://news.ycombinator.com/item?id=50664325) ⭐4 · 2026-11-28 — HN: hidden in-model safeguards for frontier-LLM-dev requests can read as sabotage
- [后 AI 时代最重要的问题](https://mp.weixin.qq.com/s?__biz=MzY4MjUyNDUzOA%3D%3D&mid=2247483682&idx=1&sn=43f7fec0c876ef263c318214d917572d&chksm=f26bd7438ed53ab812241009ac099ec48e8b8a0546dbcf857901edc0a5b742c5acb11bfba6f5&mpshare=1&scene=1&srcid=1128k4hHqLVij5rCsrjSuHnw&sharer_shareinfo=922c1dc59b1bcae57818bdbf47004b6e&sharer_shareinfo_first=922c1dc59b1bcae57818bdbf47004b6e) ⭐3 · 2026-11-28 — 8000 字中文长文：AI 替代生产劳动后，社会如何看待人的价值创作工具平权了，分发入口算力分配与分钱方式都没有
- [llama-modchip v3.2.2: Opt-In Apple LoopCD & Variable Loop Depth for Inkling-2-Mini](https://github.com/synchopate/llama-modchip/releases/tag/v3.2.2) ⭐3 · 2026-11-28 — llama-modchip 把 Apple LoopCD 做成默认关闭的对比解码选项并用安慰剂对照自证，这套 benchmark 结构值得推理 fork 抄
- [Show HN: Fleetlayer - Framework for running many AI agents on multiple machines](https://news.ycombinator.com/item?id=50675831) ⭐3 · 2026-11-28 — 多机 agent 编排的第一个社区信号：真瓶颈在协调不在算力，跨机任务委托的粒度是下一个要定义的接口
- [Omnigent: an open-source meta-harness that orchestrates Claude Code, Codex, Cursor and 15+ other...](https://github.com/omnigent-ai/omnigent) ⭐4 · 2026-11-27 — 多 harness 编排层把换工具不重写做成公共底座：15+ harness统一策略与沙箱会话跨设备同步，alpha 期先小规模验证

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 611 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 797 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 450 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 255 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 320 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 155 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3608
- 公开展示卡片: 2832
- 有全文内容: 2707
- 最近 7 天信号: 134
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `claude-code`, `coding-agents`, `agents`, `anthropic`, `multi-agent`, `agent-security`, `security`, `agent-memory`, `mcp`, `kv-cache`, `codex`, `prompt-injection`, `agent-safety`, `coding-agent`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
