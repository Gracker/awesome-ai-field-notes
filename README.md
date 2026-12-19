# God of GPT

> AI 信息导航站 — 每天从 OpenClaw 自动采集的数据中，筛出真正值得看的模型、Agent、AI 编程、基础设施、产品商业和研究信号。

## 最新精选 Top 10

- [多agent协作的验收隔离：连派活的助手都不能干预验收](https://x.com/Yoko_yosuka/status/2133867394745745694) ⭐5 · 2026-12-18 — 多agent协作的验收隔离：独立验收助手加一条纪律，验收条件必须同时写负面条件和必须保留的行为
- [Testing for coding agents (Addy Osmani)](https://x.com/addyosmani/status/2133821323004760171) ⭐5 · 2026-12-18 — AI写的测试和代码能一起错：超过100打九折被实现成=100还配了条通过的测试，验收要给具体例子加端到端跑单
- [autonuma_ext: Memory Protection Keys as an Immediate Signal for Extensible NUMA Balancing](https://arxiv.org/abs/2612.28865) ⭐5 · 2026-12-17 — 用内存保护键让远程访问才缺页，NUMA平衡不再周期扫描：四节点上比内核默认快1.2到1.5倍，策略全在eBPF里
- [What Tokens per Second Hides: Energy and SLO Blind Spots in LLM Serving Benchmarks](https://arxiv.org/abs/2612.28002) ⭐5 · 2026-12-17 — 每token能耗最低点恰好是SLO全违约的过载区：吞吐数字会同时隐藏能耗和SLO两件事
- [Skydemo (John Gruber on OpenAI's Skydive voice-controlled Mac mode)](https://daringfireball.net/2026/12/skydemo) ⭐5 · 2026-12-17 — Gruber评OpenAISkydive：语音操作Mac演示惊艳，但每周5小时要100美元且屏幕麦克风全程上传，演示和日常可用隔着一笔账
- [Self-Induced Livelock in LLM Agent Harnesses](https://arxiv.org/abs/2612.29384) ⭐5 · 2026-12-17 — harness压缩摘要会诱发自我活锁：六个开源harness全中招，Hermes一轮烧1.32亿输入token零产出，一个只看工具调用新颖性的governor能停掉全部循环
- [Prefix-Cache Thrashing in LLM Serving: Why FCFS Scheduling Collapses Under Multi-Turn Agent Load](https://arxiv.org/abs/2612.29390) ⭐5 · 2026-12-17 — agent多轮负载能把vLLM和SGLang的前缀缓存打崩且永不恢复：稳定阈值就是全不命中容量，限并发会话30次全部防住
- [Let It Go (ELSA): Human-Free Evolution of LLM System Policies with Lean-Verified Checkers](https://arxiv.org/abs/2612.28558) ⭐5 · 2026-12-17 — 让LLM进化系统策略还不用人审：机制配Lean4证明的检查器，策略关进WASM沙箱，出错就退默认
- [ESPA: Layered Expert Caching for Extreme-Parameter MoE on Personal Devices](https://arxiv.org/abs/2612.29160) ⭐5 · 2026-12-17 — 24GB笔记本跑1.6T参数MoE的宣称等复现，分层专家缓存加日志结构上下文的机制值得先读
- [CoolFill: Harvest Early, Cool Late Thermal-Aware LLM Co-Serving for Tool-Calling Agents on Fanle...](https://arxiv.org/abs/2612.28004) ⭐5 · 2026-12-17 — 工具等待窗口填后台任务不是白捡的：热节流让prefill慢42%以上，返回前留5秒冷却能把TTFT中位数降19.2%

## 频道导航

| 频道 | 展示条目 | 说明 |
|---|---:|---|
| 模型与实验室 | 689 | GPT、Claude、Gemini、开源模型、模型能力边界。 |
| Agent 与自动化 | 927 | Agent 框架、MCP、A2A、工具调用、长期任务。 |
| AI 编程 | 498 | IDE、CLI、代码审查、工程工作流、开发者效率。 |
| 基础设施 | 293 | 推理、RAG、微调、评测、多模态、芯片和端侧部署。 |
| 产品与商业 | 369 | AI 产品、大厂战略、融资、监管、市场结构。 |
| 研究与学习 | 183 | 论文、课程、提示工程、长文、方法论。 |
| 工具与项目 | 244 | 可直接尝试的工具、开源项目、产品更新和资源库。 |

## 当前数据

- 原始条目: 3980
- 公开展示卡片: 3203
- 有全文内容: 3070
- 最近 7 天信号: 142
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
