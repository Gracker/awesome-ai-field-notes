# Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue

- **原文链接**: https://arxiv.org/abs/2612.13673
- **PDF**: https://arxiv.org/pdf/2612.13673v1
- **作者**: Laurentiu-Georgian Vasilescu, Ritvik Gupta, Pavlos Andreadis
- **日期**: 2026-12-08
- **更新**: 2026-12-08
- **分类**: agents
- **来源类型**: paper
- **标签**: agents, evaluation, llm-judge, negotiation, persuasion
- **质量评分**: 4/5
- **抓取时间**: 2026-12-10T04:20:16Z

---

## 中文导读

AI系统越来越多地充当社会行为者：说服用户，参与谈判，代用户行动；LLM裁判能给行为打分，但与人类评分者的一致性只说明裁判像评分者，不说明所打分数对应真实结果；论文检验仅凭记录结果能验证什么：给一个有理论依据的rubric，看逐回复与整轨迹分数能否在各阶段预测最终决策；谈判任务中强推理裁判的分数把最后四分之一区间的held out预测误差降低39.3%（48页，NeurIPS 2026 Workshop收录）

## 为什么值得关注

LLM裁判评分首次用真实谈判结果校验：末段预测误差降39.3%，通用rubric做不到

把裁判效度从「与人类评分者一致」推进到「预测真实决策结果」：谈判末四分之一区间held-out预测误差降39.3%，同一judge换rubric即可迁移到慈善捐赠说服（降27.0%），通用NLG rubric只降4.3%。做agent行为评估时，这是一条从过程分对齐到结果锚定的可复用路线。

## 关键信息

- 论文标题：Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue
- 作者：Laurentiu-Georgian Vasilescu, Ritvik Gupta, Pavlos Andreadis
- arXiv：https://arxiv.org/abs/2612.13673
- 发布时间：2026-12-08
- arXiv 分类：cs.LG, cs.AI, cs.CL
- 备注：48 pages, 3 figures. Accepted at the NeurIPS 2026 Workshop on AI and the Self
- 关联标签：agents, evaluation, llm-judge, negotiation, persuasion

## English Abstract

AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition for studying whether it supports a person's agency or exploits them. Large language model (LLM) judges can score the behavior, but agreement with human raters, their standard validation, shows that the judge scores as a rater would, not that what it scores corresponds to the actual outcome. We ask what recorded outcomes alone can establish about such a judge, using one simple test: given a theory-grounded rubric, do an LLM judge's reply-level and trajectory-level scores predict the final decision, at each stage of the interaction? In negotiation, under a strong reasoning judge, our rubric's scores cut held-out prediction error by 39.3% in the final quartile of the interaction. A generic natural-language-generation quality rubric, scored by the same judge, cuts it by 4.3%, and adds nothing beyond explicitly stated agreements and refusals, where ours still does. The behaviors our rubric scores predict success early in the interaction and failure late, an effect that whole-conversation scoring averages away. Human raters applying the same rubric agree with a lower-cost judge as closely as they agree with each other, and their scores predict the decisions comparably. With only the rubric swapped, the instrument transfers to persuasion for charitable donation, where the outcome is a human's decision to donate, cutting prediction error by 27.0% in the final quartile while the generic rubric under that same judge does no better than the base rate. The instrument gives developers behavior-level feedback and researchers a measure of how an agent's behavior relates to the decisions people make.

## English Summary

AI systems increasingly act as social actors: they persuade, negotiate, and act on a person's behalf, so measuring how a system bears on a decision is a precondition for studying whether it supports agency or exploits it. LLM judges can score the behavior, but agreement with human raters only shows the judge scores as a rater would, not that what it scores matches the actual outcome. The authors test what recorded outcomes alone can establish: given a theory-grounded rubric, do reply-level and trajectory-level scores predict the final decision at each stage? In negotiation, a strong reasoning judge's rubric scores cut held-out prediction error by 39.3% in the final quartile of the interaction, and a generic natural-language rubric does not. (48 pages; accepted at the NeurIPS 2026 Workshop on AI and the Self)

## Obsidian Notes

- 内容由 `opencli arxiv paper` 拉取 arXiv 元数据与摘要生成。
- 中文导读与价值判断均锚定在条目已有摘要、论文摘要、作者、日期与分类信息上；未补充论文摘要之外的实验细节。
