# Evaluating Open-Ended Decision-Making with LLM-as-Environment

- **ID**: af23aee8
- **原文链接**: https://arxiv.org/abs/2612.02437
- **PDF**: https://arxiv.org/pdf/2612.02437
- **作者**: Caroline Choi, Neil Band, Nick Rui, Sandra Yang, Zeyneb Kaya, Ludwig Schmidt, Tengyu Ma
- **日期**: 2026-12-01
- **更新**: 2026-12-01
- **分类**: agents
- **来源类型**: paper
- **标签**: evaluation, simulation, decision-making, llm-judge
- **质量评分**: 4/5
- **抓取时间**: 2026-12-03T12:21:59Z

---

## 中文导读

职业选择与创业策略这类模糊长期决策难以用硬编码规则模拟：斯坦福团队（作者列含Ludwig Schmidt与Tengyu Ma）借鉴兵棋推演的裁判机制提出LLM-as-Environment框架，领域专家把知识一次性写进裁判提示，由LLM预测状态变化，状态空间大而细致，动作空间开放，概念验证FuzzyDecisionBench含职业规划/创业/NFL主教练三个环境，在held-out人类与LLM评分及历史数据上完成校准与验证：最强模型只关闭了与近似oracle上限之间37.1%-69.1%的效用差距，且倾向收敛到相似的传统策略，即使环境中存在更高分选择

## 为什么值得关注

LLM-as-Environment用LLM裁判模拟模糊长期决策：三环境校准后最强模型仅关闭37.1%-69.1%与oracle的效用差距。为开放式长期决策评估提供新范式：专家知识一次性编码进裁判提示，随模型进步而改进，可扩展性强。

## 关键信息

- 论文标题: Evaluating Open-Ended Decision-Making with LLM-as-Environment
- 作者: Caroline Choi, Neil Band, Nick Rui, Sandra Yang, Zeyneb Kaya, Ludwig Schmidt, Tengyu Ma
- arXiv: https://arxiv.org/abs/2612.02437
- 发布时间: 2026-12-01
- arXiv 分类: cs.AI, cs.CL, cs.LG
- 关联标签: evaluation, simulation, decision-making, llm-judge

## English Abstract

We study how well large language models (LLMs) make long-term, open-ended decisions, from career choices to business strategy. We call these \textit{fuzzy decision problems}: sequential decisions whose outcomes depend on many aspects of the situation in complex ways that cannot be specified with hard-coded rules. Evaluating such decisions requires either having an LLM actually make real-world decisions and observing their outcomes over time, or simulating how its decisions would play out. Simulation is desirable for its low cost and latency, but existing environments for long-term decisions simulate outcomes with hard-coded rules, which limits their realism. Inspired by wargames, where human umpires judge how each decision plays out, we propose LLM umpires prompted by domain experts. This approach scales, because experts encode their knowledge once in a prompt instead of judging every decision, and it improves as LLMs do. We introduce LLM-as-Environment, a framework for building simulation environments that use LLM-predicted state changes, large and detailed state spaces, and open-ended action spaces. As a proof of concept, we use this framework to build FuzzyDecisionBench, which contains three environments: Career Planning, Startup Founding, and NFL Head Coach. We calibrate each environment on development data and validate it on held-out human and LLM ratings and historical data, providing initial evidence that LLM umpires can simulate fuzzy decisions. The strongest models close only $37.1$-$69.1\%$ of the utility gap to an approximate oracle upper bound, and models tend to converge on similar conventional strategies even when higher-scoring ones exist in the environment. More broadly, environments like these could help predict the longer-term effects of decisions and train models where real outcomes are delayed and counterfactuals are not observed.

## English Summary

Fuzzy decision problems - career choices, business strategy - have outcomes no hard-coded rule set can capture. A Stanford team (Ludwig Schmidt and Tengyu Ma co-author; arXiv 2612.02437, cs.AI, Dec 1, 2026) borrows the umpire mechanism from wargames: domain experts encode knowledge once into a prompt, and LLM umpires predict how each decision plays out, improving as LLMs do. LLM-as-Environment builds simulation environments with LLM-predicted state changes, large detailed state spaces, and open-ended action spaces. FuzzyDecisionBench instantiates Career Planning, Startup Founding, and NFL Head Coach, calibrated on dev data and validated against held-out human and LLM ratings plus historical data. The strongest models close only 37.1-69.1% of the utility gap to an approximate oracle and converge on similar conventional strategies even when higher-scoring ones exist.

## Obsidian Notes

- 内容由 `opencli arxiv paper` 拉取 arXiv 元数据与摘要生成。
- 中文导读与价值判断均锚定条目既有摘要、论文摘要、作者、日期与分类信息；未补充摘要之外的实验细节。
