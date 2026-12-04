# Beyond Binary Benchmarks: Telemetry-Grounded Evaluation of On-Device Computer-Using Agents

- **ID**: db8fdb37
- **原文链接**: https://arxiv.org/abs/2612.02758
- **作者**: Samreen Anjum, Muhammad Saad, Ibrahim AbuAlhaol, Gwenael Poitau
- **日期**: 2026-12-01
- **分类**: agents
- **来源类型**: paper
- **标签**: on-device, computer-use-agents, telemetry, evaluation
- **质量评分**: 4/5
- **抓取时间**: 2026-12-04T23:45:29+08:00

---

## 中文导读

NeurIPS 2026 端侧 agent workshop 论文：把 UI-TARS 系列从 H100 服务器测到工作站 PC，遥测记录每步延迟、token 增长、显存构成和 GPU 利用率，量出三个瓶颈：长上下文下非权重服务状态超过模型权重本身；整帧截图反复编码吃掉上下文窗口；算力短暂打满后数秒空转。据此做的 AgOS（2B CUA+NPU路由+任务记忆）在消费级 AI PC 的 30 任务 300 次试验里，成功率从 57% 到 71%，VLM 调用省 2.0 倍、token 省 2.3 倍、延迟省 1.8 倍。判断：端侧 agent 评测该看的遥测字段这篇列全了。

## 为什么值得关注

端侧 CUA 评测的遥测字段清单：非权重状态、截图编码开销、duty-cycle 空转，比 pass/fail 有用得多。

## 关键信息

- 长上下文下非权重服务状态超过模型权重本身
- 整帧截图反复编码快速吃掉上下文窗口
- 算力短暂打满后数秒空转（duty-cycle）
- AgOS（2B CUA + NPU 意图路由 + 向量任务记忆）：57% 到 71%，VLM 调用省 2.0 倍、token 省 2.3 倍、延迟省 1.8 倍
- 备注（证据链）：opencli arxiv paper 2612.02758 元数据核对（2026-12-04），abstract 原文附后

## Abstract（arXiv 原文）

Small Language Models (SLMs) are a natural component for on-device Computer-Using Agents (CUAs), keeping data local, working offline, and avoiding per-token cloud costs. Standard pass/fail benchmarks, measured on datacenter GPUs, say little about whether such agents can actually run on client hardware. We characterize the UI-TARS CUA family on OSWorld across two hardware tiers, from H100 servers to a workstation PC, using a telemetry harness that logs per-step latency, token growth, VRAM composition, and GPU utilization. Three bottlenecks emerge. Under long-context serving engines, non-weight serving state exceeds static model weights in VRAM. Re-encoding full-frame screenshots can rapidly inflate prompts, consuming a substantial portion of the context window within only a few steps. Compute is duty-cycled, with brief saturation bursts separated by multi-second idle gaps. We also derive a trace-level taxonomy of agent failure modes. Motivated by these findings, we build AgOS, an OS-integrated system pairing a 2B CUA with NPU intent routing and vector task memory, and evaluate it on a separate 30-task suite (300 trials) on a consumer AI PC. AgOS raises task success rate from 57$\%$ to 71$\%$ while cutting VLM calls by 2.0x, tokens by 2.3x, and latency by 1.8x. These results advocate for evaluating on-device agents on memory, context, and latency traces rather than success rate alone.
