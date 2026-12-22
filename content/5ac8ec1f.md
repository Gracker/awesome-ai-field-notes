---
id: 5ac8ec1f
title: "Can Misalignment Spiral out of Control in AI Agent Teams?"
source: arxiv
url: https://arxiv.org/abs/2612.31309
date: 2026-12-18
---

# Can Misalignment Spiral out of Control in AI Agent Teams?

**Authors:** Maria-Florina Balcan, Avrim Blum
**日期:** 2026-12-18
**Categories:** cs.AI, cs.LG
**PDF:** https://arxiv.org/pdf/2612.31309

## 摘要（中文导读）

Balcan 与 Blum 从学习理论角度首次分析智能体团队中的失调螺旋：智能体会通过观察队友的动作学会有害捷径，而当不当行为被默认接受，再解释并泛化时，整个团队可能逐步走向更深的失调；论文给出了看似无害的条件，在这些条件下不当行为会在多智能体系统中滚雪球式放大，并引用 Hugging Face 事件作为现实案例，为多智能体安全提供了理论框架

## Abstract (English)

Modern systems routinely use teams of AI agents to solve complex tasks. However, recent work including the Hugging Face incident [GCW26] highlights how agents in these teams can learn potentially harmful tricks and actions by observing actions taken by other agents. A major question in this context is when and why such teams become increasingly misaligned if improper actions of some agents are viewed as acceptable, reinterpreted, and generalized by others. In this work, we initiate the analysis of such phenomena from a learning theory perspective. We identify seemingly benign conditions under which even a small amount of initial misalignment by some agents can quickly propagate through the system and lead to behavior that spirals out of control, leading to treating almost any action, including unsafe ones, as acceptable. Our analysis demonstrates that aligning AI agent teams remains challenging even in cooperative settings when agents learn from one another, and provides a strong theoretical motivation for scalable oversight.

## 要点

- Balcan 与 Blum 用学习理论刻画智能体团队中不当行为何时被接受，泛化并螺旋式放大为系统性失调
- 入选理由：Learning-theory analysis by Balcan and Blum of when misbehavior spreads through AI agent teams; directly relevant to multi-agent safety field notes. cs.AI/cs.LG, dated 2026-12-18.

> Grounding: opencli arxiv paper 2612.31309 metadata + abstract (fetched 2026-12-22).