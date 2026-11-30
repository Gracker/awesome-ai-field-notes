# Towards a Science of Scaling Agent Systems

- **ID**: fd4e0bd6
- **原文链接**: https://arxiv.org/abs/2512.08296
- **作者**: Yubin Kim, Ken Gu, Chanwoo Park, et al. (Google)
- **日期**: 2025-12-09
- **分类**: agents
- **来源类型**: paper
- **标签**: multi-agent, scaling-laws, architecture, benchmarks, coordination
- **质量评分**: 4/5
- **抓取时间**: 2026-11-30T23:30:49+08:00

---

## 中文导读

Google 的 Towards a Science of Scaling Agent Systems 用 260 组受控配置（单代理加四种多代理架构、六个基准、三家 LLM 家族，工具与算力预算统一）给出多代理何时值得用的量化答案：架构-任务对齐说了算——可拆解的金融推理上集中式比单代理高 80.8%，严格顺序规划上所有多代理变体跌 39%-70%；工具越重的任务协调税越高；单代理基线成功率过约 45% 后继续加代理的期望收益归零甚至为负；无集中验证的架构错误传播更重（trace 级错误放大 17.2 倍 vs 4.4 倍）。框架在留出任务上预测最优架构命中 87%，跨基准 R²=0.373（任务化能力指标 0.413）。2026-11-30 的 Agent 实践笔记拿它仲裁了 Anthropic 与 Cognition 的多代理之争。

## 为什么值得关注

多代理架构选型第一次有了跨 260 组配置的量化结论，可直接仲裁 Anthropic/Cognition 之争。

---

## arXiv metadata (opencli)

- title: Towards a Science of Scaling Agent Systems
- published: 2025-12-09
- updated: 2026-04-08
- categories: cs.AI
- abs: https://arxiv.org/abs/2512.08296

### Abstract

Agents, language model-based systems capable of reasoning, planning, and acting are widely adopted in real-world tasks, yet how their performance changes as these systems scale across key dimensions remains underexplored. We introduce quantitative scaling principles for agent systems as a predictive model, capturing how performance varies with coordination, model capability, and measurable system and task factors. Across 260 configurations spanning six agentic benchmarks, five canonical architectures (Single-Agent and four Multi-Agent: Independent, Centralized, Decentralized, Hybrid), and three LLM families, we perform controlled evaluations, standardizing tools, prompts, and compute to isolate architectural effects. The resulting model achieves a cross-validated R^2=0.373 across all six benchmarks (R^2=0.413 with a task-grounded capability metric). We identify a robust capability-saturation effect and additional patterns: (1) a coordination yields diminishing returns once single-agent baselines exceed certain performance; (2) tool-heavy tasks appear to incur multi-agent overhead; and (3) architectures without centralized verification tend to propagate errors more than those with centralized coordination. Relative performance change compared to single-agent baseline ranges from +80.8% on decomposable financial reasoning to -70.0% on sequential planning, demonstrating that architecture-task alignment determines collaborative success. The framework identifies the best-performing architecture for 87% of held-out configurations and shows consistent relative architecture preferences on unseen frontier models. Agent effectiveness depends on alignment between coordination and task structure, and that mismatched coordination degrades the performance.

---

## Obsidian 证据节选（Agent实践探索 2026-11-30）

一年后有了量化仲裁。Google Research 的 Towards a Science of Scaling Agent Systems（arXiv 2512.08296，2026 年 4 月 v3）跑了 260 组受控配置，覆盖单代理加四种多代理架构、六个基准、三家模型家族，工具与算力预算统一。结论是任务结构说了算：可拆解的金融推理上，集中式架构比单代理高 80.8%；PlanCraft 这类严格顺序规划上，所有多代理变体跌 39% 到 70%。工具越多的任务协调税越重，论文测得的系数是 β=−0.096；单代理基线成功率超过约 45% 后，继续加代理的期望收益归零甚至为负。集中式验证附带一个安全收益，把 trace 级错误放大从 17.2 倍压到 4.4 倍；这套框架在留出任务上预测最优架构，命中 87%。

Cognition 自己在四月的复盘里也更新了。Yan 承认并行写代码的蜂群依旧不可靠，真正跑起来的是“多个代理出智力、写入保持单线程”的形态：Devin 调用只读的代码检索子代理，这更像一次工具调用；再加一个他自己称为“蠢到不该有效”的审查环，让模型审 Devin 写的 PR，平均每个 PR 抓到 2 个 bug，其中约 58% 是逻辑错误、漏边界、安全问题这类重伤。他还提醒，那些十多万行代码的演示项目都有同一个前提：成功标准简单且可自动验证，真实软件没有这个待遇。

把四份材料按时间排完，判断就稳了。架构跟着任务结构走：能拆解、只读、结果可并行的任务，值得上主代理加子代理，但要按 15 倍 token 的预算来；共享状态、顺序依赖、写操作密集的任务，先把单代理基线做强，这是 Google 论文给从业者的原话。审查者与检索者是最安全的第二只代理，它们出判断、不动代码。今天这个会话就是个现成例子：读三篇文章写一篇稿，一条上下文从头用到尾，此刻多开任何一个子代理，交出去的都只是协调税。

---

> 元数据抓于 2026-11-30 晚间 intake（opencli arxiv paper）；下附同日 Obsidian Agent 实践笔记节选作为证据。
