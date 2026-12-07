# Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents

- **ID**: fb5adf67
- **原文链接**: https://arxiv.org/abs/2612.01681
- **PDF**: https://arxiv.org/pdf/2612.01681v1
- **作者**: Ziheng Wang, Chengyi Yang, Renxu Bao, Zhishang Xiang, Chengsong Huang, Wenhao Li, Junnan Zhu, Delai Qiu, Yining Wang, Shengping Liu, Jinsong Su
- **日期**: 2026-12-01
- **更新**: 2026-12-01
- **分类**: agents
- **来源类型**: paper
- **标签**: agent-memory, context-management, long-horizon-agents, agent-frameworks
- **质量评分**: 4/5
- **抓取时间**: 2026-12-07 00:00 UTC

---

## 中文导读

Self-Context（arXiv 2612.01681）：把上下文管理交给 LLM 自己的图结构框架，插在模型与原生 harness 之间。图管理把探索尝试与结论记进可编辑工作图，历史管理用 fold/unfold 把交互历史换成摘要笔记、需要时再还原。三个 agent 任务上同时提升任务表现与交互效率，直接对着上下文污染与不可逆压缩这两个老问题下手。

## 为什么值得关注

长任务 agent 的上下文污染是每个 harness 都绕不开的问题；这份工作给出一个可以直接插进现有 harness 的自管理方案，和 12 月多篇 context 管理工作同一脉络。

## 关键信息

- 论文标题: Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents
- 作者: Ziheng Wang, Chengyi Yang, Renxu Bao, Zhishang Xiang, Chengsong Huang, Wenhao Li, Junnan Zhu, Delai Qiu, Yining Wang, Shengping Liu, Jinsong Su
- arXiv: https://arxiv.org/abs/2612.01681
- 发布时间: 2026-12-01
- arXiv 分类: cs.AI
- 关联标签: agent-memory, context-management, long-horizon-agents, agent-frameworks

## English Abstract

Effective context management is essential for long-horizon agents because context is a finite resource, and context windows of any size remain subject to context pollution and information relevance concerns. However, existing approaches assume that keeping critical findings in the interaction history is sufficient for later decisions and struggle with accumulating context noise and irreversible context compaction. To address these challenges, we propose Self-Context, a graph-based plug-and-play framework between the LLM and its native harness. It allows the LLM to take over context management through two components: graph management for structured exploration and history management for preserving critical interaction details. Graph management records exploration attempts and their findings in an editable working graph. History management uses fold and unfold to replace interaction history with summary notes and restore the original history when needed. Extensive experiments on three agent tasks show that Self-Context improves both task performance and interaction efficiency by keeping critical findings available for later decisions and maintaining exploration coherence.

## English Summary

Effective context management is essential for long-horizon agents: context is a finite resource, and context windows of any size remain subject to context pollution and information-relevance concerns. Existing approaches struggle with accumulating context noise and irreversible context compaction. Self-Context is a graph-based plug-and-play framework between the LLM and its native harness. It lets the LLM take over context management through two components: graph management records exploration attempts and findings in an editable working graph, and history management uses fold and unfold to replace interaction history with summary notes and restore the original history when needed. Experiments on three agent tasks show Self-Context improves both task performance and interaction efficiency by keeping critical findings available and maintaining exploration coherence.

## Obsidian Notes

- 内容由 opencli arxiv paper 拉取的 arXiv 元数据与摘要生成，经 curl 获取元数据复核；中文导读与价值判断锚定在论文摘要、作者、日期与分类信息上，未补充摘要之外的实验细节。
