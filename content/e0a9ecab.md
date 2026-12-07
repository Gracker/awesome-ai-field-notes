# Architecting Resilient LLM Agents: A Guide to Secure Plan-then-Execute Implementations

- **ID**: e0a9ecab
- **原文链接**: https://arxiv.org/abs/2509.08646
- **作者**: Ron F. Del Rosario, Klaudia Krawiecka, Christian Schroeder de Witt
- **日期**: 2025-09-10
- **更新**: 2025-09-10
- **分类**: agents
- **来源类型**: paper
- **标签**: plan-then-execute, prompt-injection, agent-security, architecture
- **质量评分**: 4/5
- **抓取时间**: 2026-12-07 23:50 +08:00

---

## 中文导读

牛津团队的安全架构指南：Plan-then-Execute 把战略规划与战术执行拆开，相对 ReAct 这类反应式模式，在可预测性、成本与推理质量上有结构性优势。核心安全论点是控制流完整性——计划文本不暴露给工具返回内容，因此对间接提示注入的抵抗是结构性的。作者同时强调这只是地基：需要最小权限、任务域工具访问、沙箱代码执行等纵深防御补齐，并给出 LangChain 等三个主流框架的实现蓝图与可运行代码参考。

## 为什么值得关注

把「控制流完整性」讲清楚的安全架构指南，与本月已收录的 agent guardrails SoK 互补；12-07 Agent实践探索选型笔记引用的核心安全材料。

## 关键信息

- arXiv 2509.08646, cs.CR/cs.AI/eess.SY, 2025-09-10, 作者单位牛津（Schroeder de Witt）
- Planner/Executor 分离: 可预测性、成本效率、推理质量优于 ReAct 反应式
- 控制流完整性: 计划不暴露给工具返回内容, 对间接提示注入结构性抵抗
- 纵深防御: 最小权限 + 任务域工具访问 + 沙箱代码执行, 附三框架实现蓝图

## Abstract (arXiv)

As Large Language Model (LLM) agents become increasingly capable of automating complex, multi-step tasks, the need for robust, secure, and predictable architectural patterns is paramount. This paper provides a comprehensive guide to the ``Plan-then-Execute'' (P-t-E) pattern, an agentic design that separates strategic planning from tactical execution. We explore the foundational principles of P-t-E, detailing its core components - the Planner and the Executor - and its architectural advantages in predictability, cost-efficiency, and reasoning quality over reactive patterns like ReAct (Reason + Act). A central focus is placed on the security implications of this design, particularly its inherent resilience to indirect prompt injection attacks by establishing control-flow integrity. We argue that while P-t-E provides a strong foundation, a defense-in-depth strategy is necessary, and we detail essential complementary controls such as the Principle of Least Privilege, task-scoped tool access, and sandboxed code execution. To make these principles actionable, this guide provides detailed implementation blueprints and working code references for three leading agentic frameworks: LangChain (via LangGraph), CrewAI, and AutoGen. Each framework's approach to implementing the P-t-E pattern is analyzed, highlighting unique features like LangGraph's stateful graphs for re-planning, CrewAI's declarative tool scoping for security, and AutoGen's built-in Docker sandboxing. Finally, we discuss advanced patterns, including dynamic re-planning loops, parallel execution with Directed Acyclic Graphs (DAGs), and the critical role of Human-in-the-Loop (HITL) verification, to offer a complete strategic blueprint for architects, developers, and security engineers aiming to build production-grade, resilient, and trustworthy LLM agents.

## English Summary

A security-focused architecture guide to the Plan-then-Execute (P-t-E) pattern from an Oxford team: separating strategic planning from tactical execution gives structural advantages over reactive patterns like ReAct in predictability, cost-efficiency, and reasoning quality. The central security claim is control-flow integrity - because the plan is not exposed to tool-returned content, P-t-E is inherently resilient to indirect prompt injection. The authors still call it only a foundation: defense-in-depth requires least privilege, task-scoped tool access, and sandboxed code execution, detailed with implementation blueprints and working code for three leading frameworks including LangChain.

## Obsidian Notes

- opencli arxiv paper 2509.08646 元数据与完整摘要（cs.CR, 2025-09-10）；中文导读另锚定 Agent实践探索 12-07 笔记的选型证据（92% vs 85% 完成率、成本 0.06-0.09 到 0.09-0.14 美元）。
- 发现渠道: OpenClaw定时任务/Agent实践探索/2026-12-07-Agent实践探索.md
