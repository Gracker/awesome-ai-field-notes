# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [OpenFace: The permanent archive for open-source AI weights and datasets](https://openface.co/) ⭐4 · 2026-12-12 — OpenFace把开源权重做成BT v2永久归档：36.8TB已验证，404个归档354个濒危，HF缓存可零成本转做种
- [Software factories should have a low output volume](https://seangoedecke.com/software-factories-should-have-a-low-output-volume) ⭐4 · 2026-12-11 — 软件工厂该追求低产量：好产品靠少而精的 diff，理想是每天一个真正好的 PR，瞄准产量是灾难性错误
- [OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) ⭐4 · 2026-12-11 — GPT-6.3 Astra智力指数64排第二：比Fable 5.2低1分，成本约1/4，幻觉率64%是新短板，persistent reasoning最长24小时
- [OpenAI API Dec 11 shutdown: gpt-5 and o3 families retire onto a sol/terra/luna replacement map...](https://developers.openai.com/api/docs/deprecations) ⭐4 · 2026-12-11 — OpenAI API 12-11 关停 gpt-5/o3 全档：sol/terra/luna 三档替换表，pro 不是新模型名而是 gpt-6.2-sol 加 reasoning.mode: pro
- [Amazon's Ergo Open Weights Model - The Batch #383](https://www.deeplearning.ai/the-batch/issue-383) ⭐4 · 2026-12-11 — Amazon 开源 Ergo：1.1T 总参 MoE 专攻 coding agent，AA 指数 38 居开源第二，时间约为 Kimi 五分之一
- [Codex 0.177.3 ships GPT-6.3 Astra as the bundled default model](https://github.com/openai/codex/releases/tag/rust-v0.177.3) ⭐3 · 2026-12-11 — Codex 0.177.3：默认模型换 GPT-6.3 Astra，上 Bedrock 与 Vertex，Persistent reasoning 在两家云被藏
- [Claude Code v2.1.346: sandbox git repo creation, plugin secret warnings, OTel error typing](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) ⭐3 · 2026-12-11 — Claude Code 2.1.346：沙箱可开 allowNewRepositories 建 git 仓，卸插件警告密钥残留，OTel 补 error.type
- [从0到1带你速通Google Antigravity，最新版完全攻略来了](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA%3D%3D&mid=2647689353&idx=1&sn=aac6bbb7bfd70b17432a306ad06b6b9e&chksm=f1a2ffa9d8bb2692f6f8724a155b06500a68bdbd81f0ab703b99654d4960b0e0335c1b47973b&mpshare=1&scene=1&srcid=1211p7qTuqe1nA1DEINIPC5O&sharer_shareinfo=5075091a40273cb939465c929c23cefb&sharer_shareinfo_first=5075091a40273cb939465c929c23cefb) ⭐3 · 2026-12-11 — Antigravity 三周高频迭代后真能打了：/swarm 让 AI 管理 AI，/run-workflow 让代码管理 AI
- [Whoops We All Relied on Microsoft and Got Burned Again](https://matduggan.com/whoops-we-all-relied-on-microsoft-and-got-burned-again) ⭐3 · 2026-12-11 — LLM 冲垮 forge 人审模型：PR 无上限，自动修复半夜自己合并，中心化 git 操作层成了单点
- [Claude status page now reports uptime as request success rate](https://claude.com/changelog/status-page-uptime-from-requests) ⭐3 · 2026-12-11 — Claude 状态页改用 5 分钟桶请求成功率：API，claude.ai，Code 分列，429 剔除，Code 30 天 99.96%

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 673 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 899 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 485 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 281 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 359 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 170 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3888
- 公开展示卡片: 3111
- 有全文内容: 2980
- 最近 7 天信号: 188
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `agents`, `coding-agents`, `claude-code`, `multi-agent`, `agent-security`, `anthropic`, `security`, `agent-memory`, `paper`, `kv-cache`, `open-weights`, `mcp`, `codex`, `prompt-injection`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
