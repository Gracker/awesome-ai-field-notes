# Living-off-the-Agent: Enforcing MCP-to-Kernel Capability Boundaries

- **ID**: ecf75cbf
- **原文链接**: https://arxiv.org/abs/2612.03557
- **作者**: Jeremy Canale, Fabien Soulis
- **日期**: 2026-12-02
- **分类**: agents
- **来源类型**: paper
- **标签**: mcp, agent-security, edr, kernel
- **质量评分**: 4/5
- **抓取时间**: 2026-12-04T23:45:29+08:00

---

## 中文导读

走 MCP 的编码 agent 日常 spawn shell、改配置、开套接字，在 EDR 眼里与后渗透行为无异。攻击分跨边界的 Class-I（读密钥、持久化、子进程逃逸、休眠触发）与授权内的 Class-II 语义攻击；LotAGuard 用 eBPF/Sysmon 做跨层监控，把 MCP 工具调用因果归因到 OS 进程树，两个 agent 安全基准 16/16 检出 Class-I、零误报，SWE-bench 100 任务零阻断误报，14 天驻留状态 15 KB 内。判断：MCP 安全从协议层下沉到 OS 层，Class-II 仍靠代码 diff 审查兜底。

## 为什么值得关注

MCP 安全从协议层下沉到 OS 层：Class-I 跨边界攻击第一次有了可执行的检测边界，Class-II 仍要靠代码 diff 审查兜底。

## 关键信息

- Class-I 跨边界攻击：未授权读密钥、持久化写入、子进程/IPC 逃逸、休眠规则触发
- AgentDojo 与 InjecAgent 上 16/16 检出全部 Class-I、零误报
- 100 个 SWE-bench Verified 任务零阻断误报、1% step-up 提示
- Linux eBPF + Windows Sysmon/ETW 亚毫秒跨层监控；14 天驻留状态 15 KB 以内
- 备注（证据链）：opencli arxiv paper 2612.03557 元数据核对（2026-12-04），abstract 原文附后

## Abstract（arXiv 原文）

Autonomous coding agents connected via the Model Context Protocol (MCP) routinely spawn shells, run test suites, edit configuration files, and open network sockets, making normal software engineering look like post-exploitation activity to Endpoint Detection and Response (EDR) tools. We formalize Living-off-the-Agent (LotA) compromises and establish a clear boundary between Class-I cross-boundary attacks (ungrounded secret reads, persistence writes, asynchronous child or IPC escapes, and dormant rule triggers observable at the OS and protocol layers) and Class-II in-envelope semantic attacks (logic bugs in authorized files and data piggybacking over approved endpoints). We present LotAGuard, a sub-millisecond cross-layer runtime monitor for Linux eBPF and Windows Sysmon/ETW built around three mechanisms: (1) incarnation-safe, memory-bounded causal attribution linking MCP tool calls to OS process trees across post-response escapes, rapid PID recycling, deferred server tasks, and multi-week uptime, paired with rarity-weighted contracts and three-tier dispositions; (2) hunk-blame differential lineage tracking persistent rule files (CLAUDE.md, .cursorrules) without taint explosion; and (3) task-level evaluation avoiding paired-OS pseudo-replication. Across verbatim AgentDojo and InjecAgent benchmarks, LotAGuard detects all Class-I attacks (16/16) with zero false positives while leaving Class-II semantic edits (0/4) outside its OS envelope by design. Across 100 SWE-bench Verified engineering tasks, LotAGuard incurs zero blocking false positives and 1% step-up prompts, keeps resident state under 15 KB over a 14-day soak, and substantially outperforms signature EDR, whole-graph provenance, and argument-only guards on real open-source repositories, while delineating where cross-session flow gates and code-diff review are required for adaptive semantic evasions.
