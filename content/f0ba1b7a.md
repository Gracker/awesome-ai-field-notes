# Intervened partial replay for multi-turn agent trajectory repair

- **ID**: f0ba1b7a
- **原文链接**: https://arxiv.org/abs/2612.17271
- **PDF**: https://arxiv.org/pdf/2612.17271
- **作者**: Hanav Modasiya, R. Patrick Xian, Ahmed Alaa, Reza Abbasi-Asl
- **日期**: 2026-12-10
- **更新**: 2026-12-10
- **分类**: agents
- **来源类型**: paper
- **标签**: arxiv, paper, agent-reliability, trajectory-repair, multi-agent
- **质量评分**: 4/5
- **抓取时间**: 2026-12-13T04:20:51Z

---

## 中文导读

多轮 agent 失败常发生在任务开始时难以预见的长程点，逐例修复费力且强依赖上下文；论文把多轮可靠性度量类比为寿命测试，用 agent 对 agent 的交互构造局部插入式修复：离线重放轨迹，在失败起点附近用 best-of-N 采样产出质量化的指令干预，把干预交给另一个 agent 执行，省去自我修复的认知开销；只在失败起点附近做单点局部反馈即可降低推理成本，在不增强模型能力的前提下显著提升长程任务成功率与按轮次索引的存活指标；被 NeurIPS 2026 LCFM workshop 接收

## 为什么值得关注

轨迹修复交给另一个 agent：失败起点单点指令干预，无模型升级显著提升长程成功率与存活指标

多轮 agent 失败常发生在任务开始时难以预见的长程点，逐例修复费力且强依赖上下文。论文把可靠性度量类比为寿命测试，在离线重放的失败起点附近用 best-of-N 采样产出量化指令干预，交给另一个 agent 执行，省去自我修复的认知开销；条目摘要记录其在不增强模型能力的前提下显著提升长程任务成功率与按轮次索引的存活指标，该工作被 NeurIPS 2026 LCFM workshop 接收。

## 关键信息

- 论文标题: Intervened partial replay for multi-turn agent trajectory repair
- 作者: Hanav Modasiya, R. Patrick Xian, Ahmed Alaa, Reza Abbasi-Asl
- arXiv: https://arxiv.org/abs/2612.17271
- 发布时间: 2026-12-10
- arXiv 分类: cs.AI, cs.CL, cs.MA
- 关联标签: arxiv, paper, agent-reliability, trajectory-repair, multi-agent

## English Abstract

The growing presence of AI agents in real-world applications is contrasted by their very limited reliability in task execution, resulting in agent failures that are intrinsically context-dependent and laborious to fix on a case-by-case basis. Failures in multi-turn interactions often occur at long horizons that are hard to foresee at task initiation. To understand and mitigate these failures, we consider measuring agent reliability in multi-turn interactions as life testing and construct local insertion fixes through agent-agent interactions. Inspired by repair mechanisms in conversations and programs, we propose an offline replay method to produce quality instruction interventions using best-of-N sampling, which induce behavioral changes in the agent trajectory leading to repair. Our replay-based approach delegates trajectory intervention to a separate agent, thereby eliminating the cognitive capacity needed for self-initiated repair. Using a single, localized feedback around the failure onset within the agent trajectory, we reduce the inference cost and demonstrate significant performance improvement on existing long-horizon agent tasks without any model capability enhancement, as quantified by the success rate and turn-indexed survival metrics. The results offer insights to designing verbalized controls to shape multiagent interactions that underlie many existing AI agent operations.

## English Summary

AI agents fail in multi-turn interactions at long horizons that are hard to foresee at task start, and fixes are context-dependent and laborious. The paper frames multi-turn reliability measurement as life testing and builds local insertion fixes through agent-agent interactions: an offline replay method uses best-of-N sampling around the failure onset to produce quality instruction interventions, delegating the intervention to a separate agent so no self-repair capacity is needed. A single localized feedback near failure onset cuts inference cost and significantly improves success rate and turn-indexed survival metrics on long-horizon agent tasks without any model capability enhancement. Accepted at the LCFM Workshop at NeurIPS 2026.

## Obsidian Notes

- 内容由 `opencli arxiv paper` 拉取 arXiv 元数据与摘要生成。
- 中文导读与价值判断均锚定在条目已有摘要、论文摘要、作者、日期与分类信息上；未补充论文摘要之外的实验细节。
