# DC-Bench: Does Agent Memory Keep What Decisions Depend On?

- **ID**: 7ecd81cc
- **原文链接**: https://arxiv.org/abs/2612.01503
- **作者**: Leon Oks, Kelvin Li, Wei Lin, Dhruv Pendharkar, Leonid Karlinsky, Trevor Darrell, Roei Herzig
- **日期**: 2026-12-01
- **分类**: agents
- **来源类型**: paper
- **标签**: agent-memory, benchmark, evaluation
- **质量评分**: 4/5
- **抓取时间**: 2026-12-04T23:45:29+08:00

---

## 中文导读

决策关键记忆基准：800 组轨迹对跨八个域，考 agent 记忆系统能否保住决策依赖的信息。现有 12 种方法最好的配对准确率 L1 57.5%、L2 27.9%；作者自家的 DC-Ledger 到 64.6%/37.5%。判断：agent 记忆评测大多在测「记住多少」，这篇测「丢掉的会不会坏事」；现有方法在跨会话的 L2 层普遍不及格，说明记忆系统保住决策依据仍是开放问题，指标设计值得单独跟踪。

## 为什么值得关注

agent 记忆评测从「记住多少」转向「丢掉的会不会坏事」；现有方法在跨会话决策依据上普遍不及格。

## 关键信息

- 800 组轨迹对跨八个域
- 现有 12 种方法最好配对准确率 L1 57.5% / L2 27.9%
- 作者自家 DC-Ledger：L1 64.6% / L2 37.5%
- 备注（证据链）：opencli arxiv paper 2612.01503 元数据核对（2026-12-04），abstract 原文附后

## Abstract（arXiv 原文）

LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.
