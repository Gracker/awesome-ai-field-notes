# SnapClaw: Enforcing Stepwise Least Privilege via Permission-Flow Control for Tool-Using LLM Agents

> Source: https://arxiv.org/abs/2612.16134
> Author: Yifei Wang, Kaiyao Hou, Junqin Huang, Yanchu Li, Shengyun Liu, Shaoqing Ma, Xiaofei Wan, Linghe Kong
> Date: 2026-12-10
> 分类: agents / 评分: 4 / 抓取: 2026-12-12 (evening intake)

## arXiv metadata

- arXiv ID: 2612.16134 (published 2026-12-10, categories: cs.CR)
- PDF: https://arxiv.org/pdf/2612.16134v1

## Abstract

Tool-using large language model (LLM) agents can manipulate local files, system processes, and external web services to automate complex real-world workflows. However, existing agent platforms adopt persistent full-task permission models. Such overbroad, long-lived privileges substantially expand the attack surface, enabling indirect prompt injection adversaries to chain cross-step privileges and cause sensitive data leakage or unauthorized system manipulation. To mitigate this critical security vulnerability, we present SnapClaw, a security framework that enforces stepwise least privilege via a novel permission-flow control paradigm. SnapClaw decouples untrusted agent reasoning from privilege governance through sandbox isolation and an external trusted controller. It transforms agent-generated multi-step workflows into fine-grained, step-bounded resource permission flows with a dedicated reviewer LLM. All permission specifications are statically validated and compiled into an immutable runtime plan to prevent runtime policy tampering. During execution, the controller activates only step-specific privileges and fully revokes all permissions before workflow transitions, preventing cross-step privilege accumulation and blocking out-of-step compound exploits. We implement SnapClaw and evaluate it on 140 adversarial and 120 benign tasks. Experimental results demonstrate that SnapClaw boosts the defense success rate from OpenClaw's 43.6% to 96.4%, while achieving 97.5% benign-task success with $1.41\times$ P95 latency and $0.88\times$ token use relative to OpenClaw.

## 摘要要点 (zh)

现有 agent 平台一次授权全程有效，间接注入只要拿到一步权限就能串起数据外泄或越权操作。SnapClaw 把全程权限切成逐步生效的细粒度权限流：沙箱隔离加外部可信控制器，reviewer LLM 把多步工作流改写成逐步权限规格，静态校验后编译成不可篡改的运行时计划，执行时只激活当前步权限，步进前全部收回。140 个对抗任务加 120 个良性任务上，防御成功率从 OpenClaw 基线 43.6% 提到 96.4%，良性成功率 97.5%，代价是 P95 延迟 1.41 倍，token 用量反而降到 0.88 倍。

---
Grounding: opencli arxiv paper JSON (metadata + abstract only, full text not read); zh summary grounded in the abstract's stated claims, numbers, dates, authors and categories.
