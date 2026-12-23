# StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

- **原文链接**: https://arxiv.org/abs/2612.35527
- **PDF**: https://arxiv.org/pdf/2612.35527
- **作者**: Bin Xiao, Yuanhao Guo, Li Yuan, Yonghong Tian, Weihao Yu
- **日期**: 2026-12-21
- **分类**: infra
- **来源类型**: paper
- **标签**: kv-cache, long-context, inference-throughput, batched-decoding
- **质量评分**: 4/5
- **抓取时间**: 2026-12-23T07:55:00+08:00

---

## 中文导读

query感知KV缓存检索把完整KV放CPU内存，GPU只留每query小工作集，但重复选择与加载可占解码时间77.1%（60K上下文）；大批异构请求下自适应复用有两处瓶颈：B从1到32时修正率从13.98%升到83.50%（ShadowKV自适应移植，15K），FreeKV投机召回与计算重叠从71.50%跌到3.60%；相邻query所选token高度重叠，隔步检索即可匹配99.4%解码步的逐步top-1预测；StrideKV按批共享固定步长s检索，检索步用当前query选条目，中间步全部请求复用GPU工作集，消除选择，CPU到GPU传输与同步停顿

## 为什么值得关注

批内固定步长检索复用KV工作集，128K长上下文A100吞吐较ShadowKV提34-66%

---

## Key Points (from source)

- arXiv id: 2612.35527
- Categories: c, s, ., C, L, ,,  , c, s, ., A, I, ,,  , c, s, ., L, G
- Submitted: 2026-12-21

## Abstract (from arXiv)

> Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of distinct requests: (1) unaligned per-request corrections amplify batch-level correction rates sharply with batch size (13.98% to 83.50% from B=1 to B=32 at 15K in a ShadowKV-based adaptive port, and 15.87% to 88.97% at 60K in FreeKV); and (2) in FreeKV, speculative recall overlap with computation collapses from 71.50% (B=1) to 3.60% (B=32), exposing 96.40% of recall on the critical path. Meanwhile, adjacent queries select largely overlapping tokens, and retrieving every other step matches per-step top-1 predictions on 99.4% of decoding steps. We introduce StrideKV, which retrieves KV entries once every s steps on a fixed schedule shared across the batch. Retrieval steps select entries using the current query, while intervening steps reuse the GPU-resident working set across all requests simultaneously, eliminating selection, CPU-to-GPU transfer, and synchronization stalls. Across four models on 128K RULER and LongBench v2, StrideKV (s=2) matches ShadowKV accuracy closely (within 0.60 points on average on RULER and 0.34 points on LongBench v2), while improving A100 decoding throughput by 34.4-66.0% over ShadowKV across 60K-244K contexts and outperforming same-backend adaptations of LServe, TokenSelect, RefreshKV, and FreeKV by 4.5-26.2x at 60K (B=48).

---

> 原文抓取：opencli arxiv paper 2612.35527 -f json（2026-12-23 晨间外部扫描，完整摘要/作者/日期/分类在案）
