# MiniMesh: Breaking Interconnect, DVFS, and Routing Walls for Distributed LLM Inference on Commodity Apple Silicon Clusters

- **ID**: cf5e2c1c
- **原文链接**: https://arxiv.org/abs/2612.03838
- **作者**: YinChing Zhao, YangKuang Ou, Kenny Gao, Yuanjie Wu
- **日期**: 2026-12-02
- **分类**: infra
- **来源类型**: paper
- **标签**: distributed-inference, apple-silicon, moe, serving
- **质量评分**: 4/5
- **抓取时间**: 2026-12-04T23:45:29+08:00

---

## 中文导读

7台16GB M4 Mac mini 组网跑 27B/35B-A3B 模型，先量三面墙：macOS L3 转发把 11.01 Gbps 单跳 TB4 链路打到 424-186 Mbps；M4 GPU 空闲数毫秒即降频，朴素张量并行掉到 2.03 tok/s；MoE 专家路由在 prefill 和 decode 间漂移，专家并行让 decode 流量膨胀 91.8 倍。方案用双 fabric 环加快照回滚投机验证和 GPU keep-warm 准入。结果：27B q8 稳定 9.35 tok/s，2.64倍于官方基线、每 token 能量低 41.6%；35B-A3B 23.63 tok/s。

## 为什么值得关注

先测量后设计：三面墙任何一面没量到方案都会白做；消费级硬件组小集群推理目前最完整的一篇。

## 关键信息

- TB4 单跳 11.01 Gbps 被 macOS L3 转发打到 424-186 Mbps
- M4 GPU 空闲 6-7 ms 降频 1577 到 799 MHz，朴素张量并行 2.03 tok/s
- prefill Top-16 专家只覆盖 decode 派发 28.6%，专家并行 decode 流量膨胀 91.8 倍
- 27B q8 稳定 9.35±0.11 tok/s（2.64 倍于官方 mlx.distributed）；35B-A3B 23.63±0.24 tok/s
- 备注（证据链）：opencli arxiv paper 2612.03838 元数据核对（2026-12-04），abstract 原文附后；正文摘要另行对照当日论文流水线笔记

## Abstract（arXiv 原文）

Serving dense (27.48 GiB 8-bit 27B) and sparse Mixture-of-Experts (19.03 GiB 4-bit 35B-A3B) models interactively across 7x16 GiB Apple M4 Mac minis exposes three hardware and software walls that break datacenter parallelism: (1) a dual-speed Thunderbolt 4 (TB4) cliff, where macOS L3 forwarding collapses 11.01 Gbps 1-hop links 25.9x-59.1x to 424-186 Mbps -- slower than Gigabit Ethernet (915 Mbps); (2) an M4 two-stage GPU DVFS collapse after 6-7 ms of pipeline idleness (1,577 to 799 MHz at 7 ms in 100 ms telemetry; 2.26x-2.67x Stage-1, 5.39x at 850 ms), causing naive tensor parallelism to regress below pipeline parallelism (2.03 tok/s); and (3) an MoE prefill-to-decode routing shift, where prefill Top-16 experts capture only 28.6% $\pm$ 4.5% of decode dispatches per prompt (12.5% pooled across 40 public prompts) while Expert Parallelism inflates decode wire traffic 91.8x. We present MiniMesh, a distributed MLX runtime co-designed around these walls via a 100% 1-hop 1 Draft + (TP=2 x PP=3) dual-fabric ring, Single-Pass Snapshot Rollback (SSR) for $(K+1)$ speculative verification (0.15-0.64 ms/round zero-weight-read commit), and decode-only GPU keep-warm with conservative UMA admission control. Across 10 trials on 7 M4 nodes (orig-64), MiniMesh reaches 9.35 $\pm$ 0.11 tok/s on 27B q8 (2.64x over 5-trial stock mlx.distributed TB4; 41.6% lower GPU energy/tok than non-speculative TP under keep-warm) and 23.63 $\pm$ 0.24 tok/s on 35B-A3B (1.55x over unprofiled PP=7; 13.96x over EP=7) where stock mlx_lm fails disk admission. Across 40 public prompts (Pub40-128), MiniMesh averages 11.61 $\pm$ 3.41 tok/s on q8 (3.38x vs. PP=7) and 22.31 $\pm$ 5.66 tok/s on 35B-A3B (1.39x vs. unprofiled PP=7; 27.30 tok/s / 1.71x on HumanEval), preserving 100% within-topology bitwise parity and matched 7/10 HumanEval pass rates across PP=7 and TPxPP.
