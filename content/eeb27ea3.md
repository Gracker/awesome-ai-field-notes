# Autonomous Event-Driven Multi-Agent Orchestration for Enterprise AI at Scale

- **ID**: eeb27ea3
- **原文链接**: https://arxiv.org/abs/2606.20058
- **作者**: Harsh Rao Dhanyamraju, Leonidas Raghav, Aaron Lee
- **日期**: 2026-06-18
- **更新**: 2026-09-28
- **分类**: agents
- **来源类型**: paper
- **标签**: multi-agent, enterprise-ai, event-driven, evaluation
- **质量评分**: 4/5
- **抓取时间**: 2026-12-07 23:50 +08:00

---

## 中文导读

企业规模多智能体编排的受控仿真：基于脱敏企业快照构造 208 场景、393 事件、1,051 预期 agent 调用，按 10 / 20-80 / 200 三档 registry 对比 DAG Plan & Execute 与 ReAct。小规模两者都好，到最大档明显退化，简单场景退化更狠——工具与子 agent 一多，发现空间更大更易混淆，规模是主导变量而非任务复杂度。DAG 保持更高调用精度，ReAct 在多个企业条件下召回与答案完整度更强；最小 Task Manager 把高优队列延迟降 14-75%，相关事件答案完整度提升 20 个百分点以上。

## 为什么值得关注

罕见的企业规模受控仿真，把「规模是主导变量」量化到具体档位；给 ReAct 默认起步 vs 换架构的选型提供了双方各有胜场的证据。

## 关键信息

- arXiv 2606.20058, cs.AI/cs.MA, 2026-06-18 提交, 2026-09-28 更新
- 208 场景 / 393 事件 / 1,051 预期 agent 调用, 三档 registry (10 / 20-80 / 200)
- Enterprise 档双架构退化且 Simple 场景退化最狠: 更大更混淆的发现空间是主因
- Task Manager: 高优队列延迟 -14~75%, 相关事件答案完整度 +20pp 以上

## Abstract (arXiv)

Enterprise agent language models must coordinate specialist agents over continuous business event streams, yet most multi-agent evaluations assume discrete request-response workflows. We present a controlled simulation based on a sanitized enterprise research snapshot: 208 scenarios, 393 events, and 1,051 expected agent calls across Persona (<10 agents), Department (20-80), and Enterprise (200) registries. We compare DAG Plan & Execute with ReAct and evaluate a minimal Task Manager for priority inference, related-event merging, and preemption. Both systems perform well on the Persona cohort but score lower on the Enterprise cohort, especially for Simple scenarios; a larger, more confusable discovery space may contribute. The tested DAG Plan & Execute implementation generally maintains higher agent-call precision, whereas ReAct shows stronger recall and Expected Answer Completeness in several Enterprise conditions. The Task Manager reduces high-priority queue latency by 14-75% and improves related-event Expected Answer Completeness by over 20 percentage points at Enterprise scale. These controlled-simulation results characterize the tested systems but do not establish production readiness.

## English Summary

A controlled simulation of enterprise-scale multi-agent orchestration: 208 scenarios, 393 events, and 1,051 expected agent calls built from a sanitized enterprise research snapshot, comparing DAG Plan & Execute against ReAct across Persona (<10), Department (20-80), and Enterprise (200) registries. Both architectures do well at small scale but degrade at Enterprise scale - Simple scenarios degrade most, implicating a larger, more confusable discovery space; scale dominates task complexity. The tested DAG implementation holds higher agent-call precision while ReAct shows stronger recall and Expected Answer Completeness in several Enterprise conditions. A minimal Task Manager (priority inference, related-event merging, preemption) cuts high-priority queue latency by 14-75% and lifts related-event answer completeness by over 20 points.

## Obsidian Notes

- opencli arxiv paper 2606.20058 元数据与完整摘要（cs.AI/cs.MA, 2026-06-18/2026-09-28）；数字 208/393/1051 与 Agent实践探索 12-07 笔记转述一致。
- 发现渠道: OpenClaw定时任务/Agent实践探索/2026-12-07-Agent实践探索.md
