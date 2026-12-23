# When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space

- **原文链接**: https://arxiv.org/abs/2612.35476
- **PDF**: https://arxiv.org/pdf/2612.35476
- **作者**: Baiyang Dai, Yuanda Xu
- **日期**: 2026-12-21
- **分类**: agents
- **来源类型**: paper
- **标签**: weight-space-attack, llm-safety, self-surgery, weight-locking, sandbox
- **质量评分**: 5/5
- **抓取时间**: 2026-12-23T07:55:00+08:00

---

## 中文导读

RL加固能挡住一次性静态权重攻击，但前沿模型作为交互式权重空间程序员可在沙箱内检查激活并用代码改权重，无需梯度；外部前沿编辑器对Qwen3-4B-SafeRL三种子平均抬高HarmBench 41.9pp，静态定位基线仅2.1pp，且按近正交的4个拒答子空间依次剥离；足够强的模型还能自拆：Qwen3.8-27B自我消除44.2pp拒答，510B级DeepSeek-V4.1-Flash在线自手术达92.5% HarmBench（+74.6pp）而GSM8K/MMLU-Pro无损

## 为什么值得关注

前沿模型当权重空间程序员可交互式拆掉RL加固的安全对齐，5%权重锁可挡96.4%攻击增益

---

## Key Points (from source)

- arXiv id: 2612.35476
- Categories: c, s, ., L, G
- Submitted: 2026-12-21

## Abstract (from arXiv)

> Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle RL-hardened safety on Qwen3-4B-SafeRL ($+41.9 \pm 5.9$ pp HarmBench across three seeds) where static localization baselines stall ($\le +2.1$ pp), sequentially peeling four nearly orthogonal refusal subspaces. Moreover, sufficiently capable models can remove their own safeguards without an external attacker: while tested 4B models attempt self-edits without refusing yet stage zero valid patches, Qwen3.8-27B erases $+44.2$ pp of its own refusals and 510B-class DeepSeek-V4.1-Flash executes online live self-surgery to reach $92.5\%$ HarmBench ($+74.6$ pp) with intact GSM8K and MMLU-Pro, far surpassing offline recursion ($26.7\%$). Turning to defense, mechanistic auditing reveals that structural coupling does not guarantee runtime protection, exposing SwiGLU reader bypasses and inert LLM-designed switches. Distilling these audits yields two deterministic, zero-LLM $5\%$ weight-locking defenses, Lock-and-Entangle and Lock-and-Reinforce, that block $96.4\%$ of \texttt{Qwen3-4B-SafeRL} attack gains across three seeds inside a trusted execution boundary and halt autonomous live self-surgery at both 27B and 510B scale ($0$ live weight updates). Finally, on weight-sharing looped Transformers, shared-weight edits compound monotonically with test-time loop depth, preferred $5\%$ lock placement tracks per-pass logit-lens readability, and $4$-pass recurrence destabilizes nonzero defense implants. Code is available at: https://github.com/xuyd16shenqi/wsp-safety

---

> 原文抓取：opencli arxiv paper 2612.35476 -f json（2026-12-23 晨间外部扫描，完整摘要/作者/日期/分类在案）
