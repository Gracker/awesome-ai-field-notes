# KVCC: Compiling KV Cache Optimizations into Production Inference Engines

- **ID**: bf85cec9
- **原文链接**: https://arxiv.org/abs/2612.16243
- **作者**: Yuyang Huang, Yuhan Liu, Rui Zhang, Junchen Jiang
- **日期**: 2026-12-10
- **分类**: infra
- **来源类型**: arxiv_paper
- **标签**: kv-cache, inference-engines, compiler, vllm, sglang, plugin
- **质量评分**: 4/5
- **抓取时间**: 2026-12-14T23:34:14+08:00

---

## 中文导读

KV cache 优化在论文原型里吞吐收益明显，却很少进 vLLM，SGLang 这类生产引擎：研究者要啃引擎内部实现，每种优化塞进引擎的私有逻辑又带来长期维护负担；Yuyang Huang，Junchen Jiang 等人的 KVCC 基于一个关键洞察：尽管形态多样，KV cache 优化可以由一小组基本操作组合而成，每个引擎对基本操作各实现一次，做成插件，不改引擎源码；KVCC 是第一套完整系统（DSL，编译器，运行时），把 PyTorch 风格的优化代码编译成跑在未改动引擎里的程序，让引擎专注单模型单硬件的极致性能，优化算法侧保持探索节奏

## Abstract (arXiv)

KV cache optimizations, i.e., methods that modify the shape, data type, or content of the KV cache of LLMs, show large throughput gains and latency reductions in their research prototypes, yet they rarely make their way into production serving engines (e.g., vLLM, SGLang). The reason is twofold. First, researchers face a steep learning curve to rewrite the methods with the engine internals. Second, each optimization injects additional logic into the serving engines; accepting careless designs for it causes maintenance overhead and slowdown. To close this gap, our key insight is that, despite their diversity, KV cache optimizations can be composed from one small set of fundamental operations, each of which can be implemented once for each serving engine as a plugin, without changes to its source code. We build KVCC, the first complete system (DSL, compiler, and runtime) that compiles PyTorch-like code written for KV cache optimizations into programs that run in unmodified serving engines. KVCC separates the development complexity of KV cache optimizations from that of the serving engines: engines focus on extreme system performance on each model and hardware, while KV cache optimizations keep exploring optimization algorithms. We implement KVCC on vLLM and SGLang, and evaluate it with 14 methods on a wide range of workloads and model architectures. Compared with the methods' hand-written integrations in these engines, KVCC matches or exceeds their throughput with 22-631x fewer lines of code. KVCC also helps KV cache optimizations with no prior hand-written integration achieve up to 3.3x higher output throughput.

- arXiv ID: 2612.16243 (cs.LG; cs.LG, cs.DC, cs.PL)
- Authors: Yuyang Huang, Yuhan Liu, Rui Zhang, Junchen Jiang
- Published: 2026-12-10
- PDF: https://arxiv.org/pdf/2612.16243v1

## English Summary

KV cache optimizations show large throughput gains in research prototypes but rarely land in production engines like vLLM or SGLang: rewriting against engine internals is painful, and each optimization's private logic burdens the engine with maintenance and slowdown. KVCC (Huang, Liu, Zhang, Jiang; UIUC/Chicago line incl. Junchen Jiang) rests on one insight: despite their diversity, KV cache optimizations compose from a small set of fundamental operations, each implementable once per engine as a plugin with no source changes. KVCC is the first complete system (DSL, compiler, runtime) compiling PyTorch-like optimization code into programs running inside unmodified engines, decoupling engine performance work from optimization exploration.

## Obsidian Notes

- 内容由 opencli arxiv paper 抓取元数据与摘要生成，中文导读与价值判断锚定在摘要与同日论文流水线笔记上。
