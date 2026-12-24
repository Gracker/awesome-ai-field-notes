---
id: "fd5f2c7a"
title: "PurpAgent: Integrating Security Reasoning into Coding Agents"
source: "https://arxiv.org/abs/2612.37651"
date: 2026-12-22
author: "Yifeng Ding, Zhe Wang, Haoyu Zhai, Xinzhuo Li, Xiaona Zhou, Ismini Lourentzou, Lingming Zhang, Gang Wang"
tags: ["arxiv", "coding-agents", "security", "sft"]
---

# PurpAgent: Integrating Security Reasoning into Coding Agents

> 来源：https://arxiv.org/abs/2612.37651
> 元数据：arXiv 2612.37651 · cs.CR, cs.CL, cs.LG, cs.SE · 2026-12-22
> 抓取方式：opencli arxiv paper -f json（2026-12-24）

## Summary (EN)

PurpAgent Harness is the first scaffold integrating security reasoning into coding agents by translating repository evidence into explicit security obligations guiding verification and repair within the original coding trajectory. PurpAgent 27B is trained via mutual SFT on synthesized coding and security-review trajectories. On SusVibes it lifts SecPass 2.15-14.52 points over mini-SWE-agent across seven backends; PurpAgent 27B reaches 36.56% FuncPass / 17.74% SecPass, and red-teaming raises Secure Apps from 35.0% to 55.0%.

# 中文导读

LLM 代理正在自动化软件开发，但功能上正确的实现仍可能引入安全漏洞。给这类代理集成安全审查，难点在于反馈必须在有限的执行预算内支持成功修复。UIUC 团队（含 Lingming Zhang、Gang Wang）提出 PurpAgent Harness——首个把安全推理无缝融入编程代理的脚手架。

核心思路是把仓库证据翻译成明确的安全义务（security obligations），在原有编码轨迹内引导验证与修复，而不是另起一条审查流程。配套的 PurpAgent 27B 则在合成的编码轨迹与安全审查轨迹上做交互监督微调，让单个模型原生胜任写码与安全审查两种角色。

在 SusVibes 基准上，该脚手架在七个 LLM 后端上的联合功能+安全通过率（SecPass）比 mini-SWE-agent 提升 2.15-14.52 个百分点，同时功能通过率大体持平或更好。同一脚手架内，PurpAgent 27B 达到 36.56% FuncPass 与 17.74% SecPass，比基座模型分别提高 11.29 和 6.99 个百分点，在两个指标上都领先同规模开源模型；第三方红队测试下 Secure Apps 比例从 35.0% 升至 55.0%。

## 原文摘要 (Abstract / 官方摘要)

Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security obligations that guide verification and repair in the original coding trajectory. We further develop PurpAgent 27B by applying mutual supervised fine-tuning on synthesized coding and security-review trajectories, equipping a single model to perform both agent roles natively. On SusVibes, PurpAgent Harness improves the joint functional and security pass rate (SecPass) by 2.15-14.52 percentage points over mini-SWE-agent across seven LLM backends, while maintaining or improving the functional pass rate (FuncPass) in general. Within the same harness, PurpAgent 27B achieves 36.56% FuncPass and 17.74% SecPass, improving over its base model by 11.29 and 6.99 percentage points, respectively, and leading open-source models of comparable size on both metrics. Third-party red-teaming further shows that PurpAgent Harness increases the proportion of Secure Apps from 35.0% to 55.0% with PurpAgent 27B, demonstrating improved robustness against adaptive exploitation attempts.

分类：cs.CR, cs.CL, cs.LG, cs.SE · 发布：2026-12-22 · PDF: https://arxiv.org/pdf/2612.37651v1
