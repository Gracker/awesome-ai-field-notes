# Agent Workflows: Architecture, Frameworks, and Optimization

- **ID**: 7e3af1ab
- **原文链接**: https://arxiv.org/abs/2612.03811
- **PDF**: https://arxiv.org/pdf/2612.03811v1
- **作者**: Yuyang Cheng, Yijin Wang, Changwei Peng, Jindong Li, Chenwei Xu, Shang Sun, Jiacheng Xian, Regina Zhang, Bo Xiong, Jiahong Liu, Yong Zhao, Menglin Yang, Irwin King
- **日期**: 2026-12-02
- **更新**: 2026-12-02
- **分类**: agents
- **来源类型**: paper
- **标签**: survey, frameworks, orchestration
- **质量评分**: 5/5
- **抓取时间**: 2026-12-04T04:21:28+00:00

---

## 中文导读

LLM 智能体要可靠执行复杂任务，取决于工作流设计。这篇综述提出三层分析模型（智能体执行、工作流编排、运行时协调），按 30 项标准对比 32 个框架与平台的已文档化能力，把应用需求映射到工作流设计、框架选型与评估，并按目标、作用对象、适用性与成本梳理优化方法，最后指出长程可靠性、可扩展多智能体协作、跨系统边界执行等开放挑战。适合当智能体框架选型的索引读物。

## 为什么值得关注

这是一篇可以当「选型索引」读的综述：三层分析模型（智能体执行/工作流编排/运行时协调）为横向比较框架提供了统一词汇，32 个框架与平台按 30 项标准对比，覆盖了当前主流 agent 平台的已文档化能力；优化方法按目标、作用对象、适用性与成本归档，工程团队可以直接把「应用需求 → 工作流设计 → 框架选择 → 评估」连成一条决策链来查表。开放挑战（长程可靠性、可扩展多智能体协作、跨系统边界执行）也值得对照自己的 roadmap 排队。Survey: a layered model of agent workflow design; 32 frameworks compared on 30 criteria, plus optimization methods and open challenges.

## 关键信息

- 论文标题：Agent Workflows: Architecture, Frameworks, and Optimization
- 作者：Yuyang Cheng, Yijin Wang, Changwei Peng, Jindong Li, Chenwei Xu, Shang Sun, Jiacheng Xian, Regina Zhang, Bo Xiong, Jiahong Liu, Yong Zhao, Menglin Yang, Irwin King
- arXiv：https://arxiv.org/abs/2612.03811
- arXiv 分类：cs.MA
- 关联标签：survey, frameworks, orchestration

## English Abstract

As large language model agents tackle increasingly complex tasks, reliable execution depends on workflow design. This survey examines predefined and adaptive workflows involving one or more agents. A layered analytical model distinguishes agent execution, workflow orchestration, and runtime coordination. The survey compares the documented capabilities of 32 frameworks and platforms against 30 criteria. The analysis links application requirements to workflow design, framework selection, and evaluation. Optimization methods are examined in terms of their objectives, targets, applicability, and costs. The synthesis identifies open challenges and future research directions in long-horizon reliability, scalable multi-agent collaboration, and execution across system boundaries.

## English Summary

A survey of predefined and adaptive LLM-agent workflows (arXiv 2612.03811, cs.MA, Dec 2, 2026). It proposes a layered analytical model separating agent execution, workflow orchestration, and runtime coordination, compares 32 frameworks and platforms against 30 criteria, links application requirements to workflow design, framework selection, and evaluation, and organizes optimization methods by objective, target, applicability, and cost. Open challenges: long-horizon reliability, scalable multi-agent collaboration, and execution across system boundaries.

## Obsidian Notes

- 内容获取路径：优先尝试 `opencli arxiv paper 2612.03811 -f json`，本次成功返回元数据与摘要，未触发 429/403 回退。
- 中文导读与价值判断均锚定在条目已有摘要、抓取到的原文/元数据、作者与日期信息上；未补充原文之外的实验细节。
- 现代站点生成器按 `content/{entry.id}.md` 查找内容页；本文件写入 canonical content 目录，而不是 `openclaw/content/`。
