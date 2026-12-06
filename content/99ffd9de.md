# Gemini 4 实现了 Agentic 软件工程

- **ID**: 99ffd9de
- **URL**: https://x.com/tison1096/status/2128793535063511337
- **Author**: tison
- **Date**: 2026-12-04
- **Category**: coding
- **Type**: x_post
- **Tags**: gemini-4, antigravity, swarm, rust, multi-model
- **Score**: 4/5
- **Fetched**: 2026-12-06T23:45:00+08:00

---

## 中文导读

tison 12月4日的《Gemini 4 实现了 Agentic 软件工程》（627 赞、1,032 收藏）是他《Gemini 4 Carbon 到底强在哪》的续篇，把整个过程摊开：用 Carbon 在 Antigravity 的 Swarm 模式重构 Rust 日志库 Logforth，烧掉 18 亿词元、3 个主会话加 25 个旁路会话、前后四百多次交互，crates.io 上 0.31.0 于 12月3日发布。

开头记了一次翻车：意气风发丢了一句模糊提示，Carbon 列出 5 大中心、12 个基本点，他赶紧刹车改成"我们一个一个来"。第一刀砍错误处理时照单全收了 Carbon 的步骤，结果一次直出的 PR 改掉 20 个文件、塞了没必要的类型别名、把 ErrorSink 做成带闭包分支的大枚举，还撞上更顶层的 Logger / Dispatch / Filter 分工问题。他停下来回到第一性原理，讨论宏观设计包含哪些概念、职责边界在哪，二十五回合出了第一版 DESIGN 文档。

Phase 0 很激进：一上来把所有存量 examples 和测试都删掉。理由是在他已经完全清楚这个库该怎么设计的前提下，现有测试反而是误导 Coding Agent 去兼容过往折衷逻辑的错误上下文；他自己声明没法做对照实验，但基本确信逐个 crate 重建清晰上下文、再挨个加回必要的行为测试与回归测试是对的。多模型结构是三司会审：Carbon 统领全局，Hydrogen 做初步调研，Opus 和 Codex 做对抗复核，astra-fill 实现，Codex 和 Carbon 终审验收——起因是"禁止哈基米写代码，全部外包给 Astra，Carbon 写架构、定名字，Astra 只能在函数 body 里填空"。Deslopify 技能已推广到 fast/logforth、apache/asyncband、apache/datasketches-rust 三个仓库：先只读 survey、发现简化机会、人工确认后再执行清理。

## 为什么值得关注

删掉全部存量测试这条最锋利也最吃前提：只有在你已经完全知道这个库该怎么设计的时候才成立，换个场景照抄会直接失去回归保护。Deslopify 的两阶段设计更值得抄：把"发现"和"执行"分开，让维护者握着合并权，同时把原本只有核心维护者知道的设计权衡摊到所有潜在贡献者面前。

## 原文/证据

来源：https://x.com/tison1096/status/2128793535063511337
抓取：X 文章全文 5,366 字节（opencli twitter article，X书签消化 2026-12-06 条目五）
第三方核对：crates.io API 核对 logforth max_version 0.31.0（created_at 2026-12-03T01:53:02Z，上一版 0.30.1 为 2026-06-03）；三个仓库的 deslopify SKILL.md 经 raw.githubusercontent.com 直取均为 200，fast/logforth 确认两阶段结构
发布日期：2026-12-04
