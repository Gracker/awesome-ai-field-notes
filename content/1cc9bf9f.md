# No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents

- **ID**: 1cc9bf9f
- **原文链接**: https://arxiv.org/abs/2612.07885
- **PDF**: https://arxiv.org/pdf/2612.07885v1
- **作者**: Yi-Chia Chen, Simon Frieder
- **日期**: 2026-12-04
- **更新**: 2026-12-04
- **分类**: agents
- **来源类型**: paper
- **标签**: arxiv, paper, agents, benchmark, arc-agi, inference-systems
- **质量评分**: 4/5
- **抓取时间**: 2026-12-08 00:00 UTC

---

## 中文导读

ARC Prize 2026 Kaggle 赛道（ARC-AGI-2 与 ARC-AGI-3）的 coding-agent 系统全记录，基于开源 Qwen3.8-Flash-Next，离线跑在受限硬件与时间预算上。两条赛道两条打法：ARC-AGI-2 用多个独立 agent 在隔离工作区构造并测试变换程序，再由 refiner 检查修订候选答案；ARC-AGI-3 的测试时学习只发生在上下文和 agent 自己的文件里——用短动作批次试探游戏规则，把已证实规则、被排除假设和可复用脚本写进跨上下文窗口持久的文件，不训练权重、没有学习型探索策略。部署侧同样密集：专家剪枝、3-bit 专家量化、量化感知蒸馏装下 176B 模型；改造 SGLang 把稀疏注意力历史放主存、跨工具调用保留会话状态；用 agent 轨迹训练的投机起草器提速解码；服务端轨迹记录器保留精确 token 序列与行为概率，支持蒸馏与离线 RL。最好成绩：ARC-AGI-2 87.22（4 张 L4、12 小时）、ARC-AGI-3 75.56（1 张 RTX PRO 6000、9 小时）。结论：没有银弹，top 名次来自大量互补的设计、推理与训练选择。

## 为什么值得关注

这是「评测 top 选手是怎么造出来的」类型的稀缺材料：文件即持久记忆的测试时学习、为并发 agent 会话定制的推理栈、部署态轨迹回收做 RL，每一层都是可迁移的工程决策，而非单一技巧。

## 关键信息

- 论文标题: No Silver Bullets for Top-Ranked ARC-AGI-2 & 3 Agents
- 作者: Yi-Chia Chen, Simon Frieder
- arXiv: https://arxiv.org/abs/2612.07885
- 发布时间: 2026-12-04
- arXiv 分类: cs.AI
- 关联标签: arxiv, paper, agents, benchmark, arc-agi, inference-systems
- 备注: 72 pages, 13 figures

## English Abstract

We present a coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on the open-source LLM Qwen3.8-Flash-Next and run without internet access on limited hardware and time. For ARC-AGI-2, independent agents construct and test transformation programs in separate workspaces, and a refiner inspects their solutions and revises candidate outputs. For ARC-AGI-3, test-time learning happens only through the context and the agent's own files: each agent tests hypotheses about a game's rules with short action batches and records confirmed rules, ruled-out hypotheses and reusable scripts in files that persist across context windows. No weights are trained on the test games, and there is no learned exploration policy. Both pipelines run on the Codex agent runtime. To deploy the 176B-parameter LLM alongside concurrent agent sessions, we combine expert pruning, three-bit expert quantization and quantization-aware distillation. We adapt SGLang to keep sparse-attention history in host memory and preserve session state across tool calls, reducing memory pressure and repeated prefill, and a speculative drafter trained on agent trajectories improves decoding throughput. A server-side trajectory recorder preserves exact token sequences and behavior probabilities, supporting distillation and offline reinforcement learning (RL) on trajectories from the deployed runtime. One selected submission per track uses RL-trained weights, loaded at start-up on ARC-AGI-2 and swapped in after six hours on ARC-AGI-3. Our highest-scoring submissions scored 87.22 on ARC-AGI-2 (four L4 GPUs, twelve hours) and 75.56 on ARC-AGI-3 (one RTX PRO 6000, nine hours) on the public leaderboards. Taken together, our results show that there is no silver bullet: top-ranked performance comes from many complementary design, inference and training choices, not from any single component.

## English Summary

A coding-agent system for the ARC-AGI-2 and ARC-AGI-3 Kaggle tracks of ARC Prize 2026, built on open-source Qwen3.8-Flash-Next and run offline on limited hardware and time. ARC-AGI-2 uses independent agents that construct and test transformation programs in separate workspaces plus a refiner that inspects and revises candidate outputs; ARC-AGI-3 does test-time learning only through context and the agent's own files: agents probe game rules with short action batches and persist confirmed rules, ruled-out hypotheses, and reusable scripts across context windows. The 176B model ships via expert pruning, 3-bit expert quantization, and quantization-aware distillation, with a modified SGLang keeping sparse-attention history in host memory and a trajectory-trained speculative drafter improving decoding throughput. Best submissions scored 87.22 on ARC-AGI-2 (four L4 GPUs, twelve hours) and 75.56 on ARC-AGI-3 (one RTX PRO 6000, nine hours). The takeaway: no silver bullet; top rank comes from many complementary design, inference, and training choices.

## Obsidian Notes

- 内容由 opencli arxiv paper 拉取的 arXiv 元数据与完整摘要生成；中文导读与价值判断锚定在论文摘要所述的两条赛道设计、部署栈与榜单成绩上，未补充摘要之外的实验细节。
