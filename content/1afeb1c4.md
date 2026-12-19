# FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation

- **ID**: 1afeb1c4
- **原文链接**: https://arxiv.org/abs/2612.29424
- **PDF**: https://arxiv.org/pdf/2612.29424
- **作者**: Qingle Liu, Chunyu Liu, Wenyi Li, Deyao Hong, Yong Yan, Kaicheng Yang, Kaituo Feng, Mingju Gao, Zheng Jiang, Yizhe Chi, Youjie Zheng, Zhikai Wang, Jinxi Li, Cheng Qian, Shulin Tian, Bingxiang He, Xiangyang Wang, Lang Feng, Siqi Zhong, Qiran Liu, Calvin Xiao, Kaisen Yang, Huan-ang Gao
- **日期**: 2026-12-17
- **更新**: 2026-12-17
- **分类**: agents
- **来源类型**: paper
- **标签**: benchmark, video, agents, arxiv
- **质量评分**: 4/5
- **抓取时间**: 2026-12-19 (opencli arxiv metadata)

---

## 中文导读

真实视频制作要求 agent 完成理解原始多模态素材，规划剪辑，调用代码或剪辑工具，渲染成片的完整闭环；现有基准只测孤立视觉子任务，短片段扩散编辑或文本代理；论文发布 FrontierCutBench，包含跨 9 个类别的 225 个真实任务，端到端评测专业视频剪辑与创作 agent

## 为什么值得关注

FrontierCutBench 用 225 个真实任务端到端评测视频剪辑 agent 的完整制作闭环

## 关键信息

- 论文标题：FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation
- arXiv：https://arxiv.org/abs/2612.29424
- 发布时间：2026-12-17
- arXiv 分类：cs.AI
- 关联标签：benchmark, video, agents, arxiv

## English Summary

Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks isolate visual subtasks, short-clip diffusion edits, or text-only proxies. FrontierCutBench is an end-to-end benchmark of 225 real-world tasks across 9 categories, spanning everyday post-production on short-to-long audiovisual footage plus frontier Code2Video and programmatic creation. Tasks span three tiers of ground-truth determinacy: L1 deterministic, L2 reference-guided, and L3 open-ended rubrics. Across 13 evaluated agents no system reaches 60/100; Manus 2.0 ranks first, followed by GPT-6.3-astra and Gemini 4 Neon, and programmatic creation consistently outpaces real-footage post-production, exposing spatiotemporal precision and narrative control as decisive bottlenecks.

## English Abstract

Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday post-production on short-to-long audiovisual footage alongside frontier Code2Video and programmatic creation, with editable project delivery and an analyzable evaluation protocol. Tasks are organized into three tiers of ground-truth determinacy: Deterministic tasks graded programmatically against exact targets (L1), Reference-Guided tasks combining reference checks with independent defect deduction (L2), and Open-Ended tasks evaluated through evidence-grounded rubrics calibrated to human judgment (L3). Across 13 evaluated agents, no system reaches 60/100 overall. Manus 2.0 ranks first overall, followed closely by GPT-6.3-astra and Gemini 4 Neon in the leading tier, with clear specialization across creative narrative editing (Manus 2.0), exact restoration and Code2Video synthesis (GPT-6.3-astra), and balanced cross-tier execution (Gemini 4 Neon). Across the vast majority of evaluated agents, programmatic video creation consistently outpaces real-footage post-production and long-horizon cutting, revealing fine-grained spatiotemporal precision and sustained narrative control as the decisive bottlenecks ahead.
