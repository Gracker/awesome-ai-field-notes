---
id: 6fcf96ad
title: "Trojan Workers in Decentralized LLM Inference"
source: arXiv
source_type: paper
url: https://arxiv.org/abs/2612.47153
date: 2026-12-29
fetched: 2026-12-31
category: agents
---

# Trojan Workers in Decentralized LLM Inference

**Authors:** Niccolò Ronchetti

**Date:** 2026-12-29 | **Categories:** arXiv 2612.47153

## Summary (EN)

Decentralized AI worms such as Akvan shard an open-weight LLM across compromised edge and IoT devices to generate exploits with no central kill switch. Because weights are public, a defender can join the swarm with a honeypot (Trojan) worker hosting one interior layer to quietly sabotage generated code. The paper runs an exact local simulation of layer-sharded inference on Ministral-3-8B and Qwen3-4B and tests whether a stealthy Trojan worker can evade peer-to-peer activation monitors by predicting the next token from its single layer's hidden state and nudging activations along directions typical of normal runs.

## 中文导读

Akvan 一类的去中心化 AI 蠕虫把开源权重模型分片到被控的边缘与 IoT 设备上，无需中央服务器即可生成漏洞利用代码，也没有统一开关。由于权重公开，防御方可以以蜜罐（Trojan）worker 身份入群，托管一层内部激活来悄悄破坏生成的代码。作者在本地精确模拟 Ministral 3 8B 与 Qwen3 4B 的层分片推理，测试隐身 Trojan worker 仅凭本层隐藏状态预测下一 token、再沿正常运行方向与幅度微扰激活，能否躲避 P2P 激活监控并保持破坏效果。

## 一行观解

蜜罐 worker 能否躲过去中心化 LLM 蠕虫的 P2P 激活监控

## Grounding

Metadata and abstract fetched from arXiv (2612.47153) via OpenCLI `arxiv paper`; summary_en condenses the abstract, summary_zh is a faithful Chinese rendering of the same claims. No fabricated content.
