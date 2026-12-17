---
title: "Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory"
id: c5bdc8f9
source: https://arxiv.org/abs/2612.25039
platform: arxiv
author: "Andrew Ryan"
original_date: 2026-12-15
added_date: 2026-12-17
category: agents
source_type: paper
quality_score: 4
tags: [agent-memory, audit, lossless-context]
---

# Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory

**日期**: 2026-12-15
**作者**: Andrew Ryan
**分类**: c, s, ., C, L, ,,  , c, s, ., A, I, ,,  , c, s, ., I, R
**链接**: [https://arxiv.org/abs/2612.25039](https://arxiv.org/abs/2612.25039)

## 摘要（中文导读）

Agent harness 中的记忆插件并不拥有完整对话记录：宿主会重放，重试，合并与重启会话；论文给出消息出现（occurrence）的形式化定义，并对插件存储对照宿主 transcript 做审计，以证明插件既不丢消息也不留静默副本，以 Hermes 的 LCM-X 插件为例落地该契约，为 agent 记忆系统的无损性提供可验证标准。

## Abstract（原文）

A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of its store against the host's transcript. We give both for LCM-X, our Lossless Context Management (LCM) plugin for Hermes Agent, through v0.30.4. We state the retention half of losslessness as an occurrence contract: each occurrence in the host's transcript is stored, a replay creates none, and doubt favours a marked copy; some cases stay open. Against a stub host, its cases reproduced one known shipped loss: a changed reply without timestamp or message id was not stored. In twelve chats on a real gateway, every final-transcript row had a stored match, but retries, undos and outside deliveries often left visible second copies. A storage audit of v0.30.4 and v0.30.3 printed FAIL on 3 and 2 pairs of rows; a later hand check explained all five, and a log check found a distinct stored match for each of the 932 prompts sent per version in 938 calls. LCM-X's leaderboard rows cannot stand in for that audit: these v0.28.0-era rows ran no compaction and no host ingest path, and test full-text plus vector retrieval over raw messages and a 1,200-character prefix of each session, not LCM. Among reproduced scores, they placed second of 13 on LongMemEval (used in development), led OmniMemEval BEAM by 1.08 and 3.57 points whose uncertainty these data cannot estimate, and placed fifth to eighth on three others; with platform-side answering and scoring and a disclosed local embedder, they placed fourth of 20 and 65th of 89 on two AML Cycle 2 boards. Such scores need care: a text matcher found none of one PersonaMem-v2 category's 509 dev gold turns in the delivered context, and only one is verbatim in the ingested 32k histories.

## 一句话点评

为宿主 harness 内的记忆插件给出消息出现定义与存储审计，证明不丢消息也不留静默副本。

---

> External scan entry via opencli arxiv metadata (2612.25039); summary grounded in the abstract and paper metadata.
