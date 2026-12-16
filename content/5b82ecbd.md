# 学到了！！把“第一性原理”写进Claude.md里，会发现惊喜！

> 作者: 沐阳 (@yyyole)
> 原文链接: https://x.com/yyyole/status/2034660483563946487
> 发布日期: 2026-03-19

---

## 中文导读

沐阳在 3 月 19 日分享了一段建议写进 CLAUDE.md 的提示词。目标没说清楚，就停下来跟人讨论。目标明确，但有更省事的办法，就把替代方案提出来。

这个闸门的用意是好的：让 Claude Code 给订单表加个索引之前，先问一句哪条查询慢了，避免在一个没诊断过的问题上动手。

读到后半段有点犯嘀咕。沐阳还要求每次回答都分两段，先按要求给结果，再回头质疑这个做法。可要是第一步就改了表，第二步才问为什么要改，顺序有点反了。比如你想解决的是订单页打开慢，拉一条请求的耗时明细，假如查数据库只用了 5 毫秒，等下游接口却花了 2 秒，加索引能省多少时间？

所以在这两条要求里加个优先级更实际：如果答案会改变下一步，就先问；要是只改个错别字，直接改就好，省得每次还得读一段对自己动机的分析。

## English Summary

yyyole (Mar 19) shares a prompt worth adding to CLAUDE.md: if the goal is unclear, stop and discuss; if the goal is clear but a cheaper path exists, propose the alternative. It installs a gate - clarify the goal before acting - so when you ask Claude Code to add an index to the orders table, it first asks which query is slow. Two reservations. First, the same post asks for every answer in two paragraphs (deliver, then challenge the approach); if the first step already altered the table and the second questions why, the order is backwards. Second, such rules need priorities: ask first only when the answer would change the next step - a typo fix should just happen, without a paragraph of motive analysis every time. The stronger companion move is converting rules into automated checks instead of piling more prohibitions into the instruction file.

---

## Source Evidence

> If the goal is unclear, stop and discuss before acting; if a cheaper path exists, propose the alternative. Ask Claude Code which query is slow before adding an index.


> 备注: 摘要与要点提取自 Obsidian 同日摘要笔记（AK-RSS Digest / X 书签消化 2026-12-16）及其 evidence/正文来源文件，未抓取原文全文，可待后续补抓。