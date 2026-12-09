# Copilot Fusion: #1 among coding agents, at one-third the cost

- **ID**: 2f9ccdae
- **原文链接**: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost
- **作者**: GitHub Staff
- **日期**: 2026-12-07
- **分类**: coding
- **来源类型**: article
- **标签**: coding, copilot, model-routing, coding-agents, cost, github
- **质量评分**: 5/5
- **抓取时间**: 2026-12-09T12:22:57Z

---

## 中文导读

GitHub 宣布 Copilot Fusion 正式可用（由 Project HydraFusion 研究预览转正，覆盖全部 Copilot 计划）。它解决的问题是：一个小时的编码任务可能包含数百次模型调用，多数是例行操作（读文件、跑测试、修 import），少数决定任务成败——每次都调最强模型会为例行调用多付费，每次都用高效模型则关键调用可能失败。Copilot Fusion 为每一轮选择模型、工作流与推理努力程度，用户只需在 Standard / High / Max 三档 effort 中选一档。

成绩：在独立的 Artificial Analysis Coding Agent Index 上，Copilot Fusion Max 排名第一，单任务成本约为 Claude Code + Claude Opus 5.5 (max) 的三分之一；Terminal-Bench 4.1 解决率 71.2%，领先 Opus 5.5 与 Fable 5.2 共 5.4 个百分点，成本分别低 57% 与 88%。

工程上有三点值得注意：

- 三种工作流模式——Single（单模型处理，多数轮次到此为止）、Cascade（高效模型先做，只读 judge 打 1-5 分，3 分以上收货，否则交给更强模型修复）、Critique（一个模型起草，最多三个异模型族 critic 审查后由原模型修订）。每档 effort 是"成本权重 + 允许的计划集合"，整个空间有数万种可能计划，Max 打开其中 150 种以上。
- 缓存稳定性被当作一等设计约束：厂商按模型缓存对话前缀、缓存读取约为新价的十分之一，换模型会整段重计费。早期遥测显示多模型系统中同一模型轮次只有约 1/10 全缓存命中（该模型单独跑时近 9/10）。对策：一个根模型独占对话，judge/critic 只读并返回反馈、不接管主上下文；跟进轮默认选择能保持当前根模型与工作流形状的最接近计划（在线实验把根模型变更从 52% 降到 37% 的轮次）；只有任务真正变化才切换。Fusion Max 在 AA 指数上的缓存命中率达 95%，与 top-5 agent 中最好者持平。
- 生产化：每档 effort 的决策表是带版本的文件（策略即数据），启动时按能力维度/阈值/模式/模型校验，可无代码回滚；每次路由决策都打标签；发计划前检查用户权限、端点可用性与实时健康信号，模型不健康时回退到由微调 ranker 选出的单个健康模型而非失败；管理员可控模型白名单；所有跳过与回退都有日志和计数。

## 为什么值得关注

多模型编排的难点不在"选最好的模型"，而在逐轮路由的决策成本与缓存经济。Copilot Fusion 把缓存命中率当设计约束（根模型独占对话、默认保持、只在划算时切换），与 OpenRouter 年报里"未缓存输入贵近 8 倍"的成本结构互相印证；对自建 agent 管线的人，cascade/critique 模式、健康感知回退和"策略即数据"的做法都可直接借鉴。

## 关键信息

- 发布：Copilot Fusion 全计划 GA（前身 Project HydraFusion 研究预览）
- 基准：AA Coding Agent Index 第一，缓存命中率 95%；Terminal-Bench 4.1 解决率 71.2%（领先 5.4 点）
- 成本：约为 Claude Code + Opus 5.5 (max) 的 1/3；比 Fable 5.2 低 88%、比 Opus 5.5 低 57%
- 工作流：Single / Cascade / Critique 三模式，effort 三档，Max 含 150+ 种计划
- 缓存：默认保持根模型使模型变更从 52% 降至 37% 轮次；会话内结合近期消息重评路由使用户流失降 10.5%（成本 +7%）

## English Summary

GitHub announces Copilot Fusion, generally available on all Copilot plans after the Project HydraFusion research preview: a routing layer that chooses the model, workflow, and reasoning effort for every turn of an agentic coding task, motivated by hour-long tasks taking hundreds of model calls where most are routine and a few decide success. On the independent Artificial Analysis Coding Agent Index, Copilot Fusion Max ranks first at about one-third the cost per task of Claude Code with Claude Opus 5.5 (max); on Terminal-Bench 4.1 it reached a 71.2% resolution rate, 5.4 points ahead of frontier models Opus 5.5 and Fable 5.2, costing 88% less than Fable 5.2 and 57% less than Opus 5.5. Users pick an effort level (Standard, High, Max); Fusion makes the per-turn decisions.

## Obsidian Notes

- 内容由 `opencli web read` 抓取 GitHub Blog 原文全文生成。
- 中文导读与关键信息锚定原文正文（基准数字、工作流定义、缓存遥测与在线实验数据均出自原文）；未引入原文之外的数字。
