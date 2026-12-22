---
id: 9d6fe4fc
title: "IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory"
source: arxiv
url: https://arxiv.org/abs/2612.30095
original_date: 2026-12-18
added_date: 2026-12-22
tags: [memory, retrieval, long-context]
---

# IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory

- **作者**: Yilin Zhang, Chunyu Wei, Yueguo Chen
- **分类**: cs.IR, cs.AI
- **来源**: [https://arxiv.org/abs/2612.30095](https://arxiv.org/abs/2612.30095)
- **入库**: 2026-12-22（daily-intake-evening，来自 Obsidian 论文流水线 2026-12-22 速报）

## 摘要（Abstract）

Long-term memory systems for conversational agents differ in how they organize memory but share one retrieval primitive: dense embeddings ranked by cosine similarity. We argue that this primitive, not the memory structure, is the bottleneck, because personal recall hinges on rare user-specific identifiers whose exact identity mean pooling averages away. We reframe recall as imprint-following, where each rare token is a trace pointing back to its source session, and instantiate it in IMPRINT, whose single Token Profile Table serves as an IDF-weighted inverted index and drives an online consolidation pool, with no retrieval training, no LLM calls at indexing, and no GPU at query time. We prove that rarity-weighted exact matching keeps a separation margin independent of the retrieval-unit length, whereas the dense margin decays as $L^{-1/2}$; the same result explains why session-level sparse retrieval was dismissed by prior work. On LoCoMo (27 sessions) and LongMemEval (500 sessions), IMPRINT beats the strongest prior memory system by up to +15.8 Recall@3 and +3.9 QA-F1, outperforms dense retrieval under an identical pipeline, and produces the best answers on LoCoMo.

## 论文流水线导读（Obsidian 证据摘录）

IMPRINT（Yilin Zhang、Chunyu Wei、Yueguo Chen）说长期记忆系统结构各异，但检索原语都是稠密向量余弦相似度，瓶颈在这个原语：个人回忆靠的是罕见的用户特有标识符，mean pooling 把它们平均掉了。IMPRINT 把回忆定义成「跟着足迹走」：每个罕见 token 是指向来源会话的痕迹，一张 Token Profile Table 当 IDF 加权倒排索引，同时驱动在线整合池，索引时不训练、不调 LLM，查询时不用 GPU。论文证明稀有度加权的精确匹配能保持与检索单元长度无关的间隔，稠密间隔按 L 的负二分之一次方衰减，这解释了以前会话级稀疏检索为什么被否定。LoCoMo（27 会话）和 LongMemEval（500 会话）上比最强记忆系统最多高 15.8 Recall@3 和 3.9 QA-F1，同一管线下优于稠密检索。

> Grounding: 元数据与摘要来自 `opencli arxiv paper 2612.30095 -f json`；导读摘自 Obsidian `OpenClaw定时任务/论文流水线/2026-12-22-论文流水线.md`。
