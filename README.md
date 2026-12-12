# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [OpenFace: The permanent archive for open-source AI weights and datasets](https://openface.co/) ⭐4 · 2026-12-12 — OpenFace把开源权重做成BT v2永久归档：36.8TB已验证，404个归档354个濒危，HF缓存可零成本转做种
- [Software factories should have a low output volume](https://seangoedecke.com/software-factories-should-have-a-low-output-volume) ⭐4 · 2026-12-11 — 软件工厂该追求低产量：好产品靠少而精的 diff，理想是每天一个真正好的 PR，瞄准产量是灾难性错误
- [OpenAI API Dec 11 shutdown: gpt-5 and o3 families retire onto a sol/terra/luna replacement map...](https://developers.openai.com/api/docs/deprecations) ⭐4 · 2026-12-11 — OpenAI API 12-11 关停 gpt-5/o3 全档：sol/terra/luna 三档替换表，pro 不是新模型名而是 gpt-6.2-sol 加 reasoning.mode: pro
- [OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) ⭐4 · 2026-12-11 — GPT-6.3 Astra智力指数64排第二：比Fable 5.2低1分，成本约1/4，幻觉率64%是新短板，persistent reasoning最长24小时
- [从0到1带你速通Google Antigravity，最新版完全攻略来了](https://mp.weixin.qq.com/s?__biz=MzIyMzA5NjEyMA%3D%3D&mid=2647689353&idx=1&sn=aac6bbb7bfd70b17432a306ad06b6b9e&chksm=f1a2ffa9d8bb2692f6f8724a155b06500a68bdbd81f0ab703b99654d4960b0e0335c1b47973b&mpshare=1&scene=1&srcid=1211p7qTuqe1nA1DEINIPC5O&sharer_shareinfo=5075091a40273cb939465c929c23cefb&sharer_shareinfo_first=5075091a40273cb939465c929c23cefb) ⭐3 · 2026-12-11 — Antigravity 三周高频迭代后真能打了：/swarm 让 AI 管理 AI，/run-workflow 让代码管理 AI
- [Whoops We All Relied on Microsoft and Got Burned Again](https://matduggan.com/whoops-we-all-relied-on-microsoft-and-got-burned-again) ⭐3 · 2026-12-11 — LLM 冲垮 forge 人审模型：PR 无上限，自动修复半夜自己合并，中心化 git 操作层成了单点
- [GitLab Pushes a Prompt Injection to Every Instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance) ⭐5 · 2026-12-10 — GitLab 19.2+ 全实例页面隐藏注入 AI 指令块：不可见不可关，glab 链接不锁版本，第三方可经页面通道操纵编码 agent
- [ZAYA1.5-8B-Diffusion: 61.1% on SWE-bench Verified, 2.1x faster decoding](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) ⭐4 · 2026-12-10 — ZAYA1.5-8B-Diffusion：单前向自投机扩散解码快 2.1 倍，SWE-bench Verified 61.1%，128 并发 25k tok/s，Apache 2.0 开源
- [Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) ⭐4 · 2026-12-10 — AISI实测：开源Kimi K3.1 Pro攻击能力追平Claude Mythos 5，最难靶场两者均未攻破
- [Grafana Labs Introduces Specialized Open Weight and Decision Models for Observability to Help Te...](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models) ⭐4 · 2026-12-10 — Grafana 开源可观测性专用模型：O11y-1 Flash 微调 Qwen3.8-27B 得 81.3% o11y-bench，Gavel-1 读 agent 对话判失败供人工分流

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 670 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 891 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 483 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 279 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 358 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 168 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3870
- 公开展示卡片: 3093
- 有全文内容: 2956
- 最近 7 天信号: 172
- 输出目录: `dist/`

## 热门标签

`arxiv`, `benchmark`, `evaluation`, `openai`, `agents`, `coding-agents`, `claude-code`, `multi-agent`, `anthropic`, `agent-security`, `security`, `agent-memory`, `kv-cache`, `mcp`, `open-weights`, `paper`, `prompt-injection`, `codex`

## 自动化约定

- 结构化数据源: `data/entries.json`
- 正文内容源: `content/*.md`
- 共享清洗入口: `openclaw/scripts/pipeline_utils.py`
- 站点生成入口: `npm run build` 或 `python3 scripts/generate-site.py`
- Cloudflare Pages 输出目录: `dist`

由 OpenClaw 每日自动维护；前台展示会过滤低信号、重复、非 AI、摘要不可读的条目。
