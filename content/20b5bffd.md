# ARGUS: Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression

- Source: [https://arxiv.org/abs/2612.27983](https://arxiv.org/abs/2612.27983)
- Platform: arxiv
- Author: Minyoung Go, Taehyeong Park, MinJae Suh, Soeun Uhm, Jinkyu Lee, Yongjun Park (Yonsei)
- Date: 2026-12-17
- Intake: 2026-12-19 (daily-intake-evening, digest-grounded)

## 中文导读

手机上LLM和游戏同时跑总有一方要让延世大学12月17日的ARGUS先给了数字：GalaxyS25（骁龙8Elite，12GB，关swap）跑Qwen2.5-1.5B同时开PUBGMobile，游戏帧率从90掉到28FPS，LLM解码从107涨到373ms/token；llama.cpp这类引擎用固定策略，不知道旁边还有谁背景是上下文变长后decode成本从读权重转到读KVcache，压KV能同时省统一内存和注意力计算，但没有一个策略在所有任务上最好：BFCL在25%预算下最好的策略也比不压低42到61个点，这类请求根本不该压ARGUS分两层：

## One-liner

手机上LLM挤掉游戏帧率的账算清了：QCF花一次decode前向0.77倍的FLOPs预测压缩质量，8K上下文PUBG从37.5回到89.1FPS

## Summary (EN)

ARGUS (Yonsei, Dec 17) quantifies LLM-vs-game contention on a Galaxy S25 (Snapdragon 8 Elite, 12GB, swap off): running Qwen2.5-1.5B alongside PUBG Mobile drops the game from 90 to 28 FPS and LLM decode rises 107->373 ms/token; fixed-strategy engines like llama.cpp don't know anyone else is running. Context: as contexts grow, decode cost shifts from reading weights to reading KV cache, so compressing KV saves both unified memory and attention compute — but no single strategy wins everywhere (H2O loses key-retrieval bits on RULER, SnapKV/AdaKV hurt BFCL tool calling, PyramidKV is 34 points below best on MBPP; at 25% budget the best strategy is still 42-61 points below no-compression on BFCL — such requests shouldn't be compressed at all). ARGUS has two layers. Engine layer: QCF (Quality Cost Function) keeps the last N=16 positions' queries and attention outputs per layer, applies candidate strategies to the KV cache and recomputes only those attention rows (no FFN/LM head, W_o replaced by rank-d/256 SVD), picking the smallest relative l2 perturbation with RMS aggregation — 0.77x one decode forward's FLOPs (~75 ms on S25 at 1K context) vs 51x more compute for dNLL/KLD probes which are also less accurate. QCF doubles as a gate: if even the best strategy is predicted to lose more than tau=0.20, compression is refused. System layer: a Manager polls memory/temp/TBT/framerate at 1 Hz and writes policies as Lua scripts; Manager and Engine exchange only Heartbeat/Directive/Response JSON messages, with actions kv.compress, gpu.offload, gpu.yield, decode.delay. Across six 1B-8B models, QCF-chosen strategies average 5.1 points below oracle vs 7.7 for the best fixed one, never more than 10% off per model/benchmark; BFCL picks H2O 86% of the time. End-to-end on S25 (Chrome scroll, PUBG, Genshin) and Jetson AGX Xavier (YOLOv8): framerate stays above 95.6% of solo runs; 8K-context PUBG recovers from llama.cpp's 37.5 to 89.1 FPS with faster decode; Genshin 16K OOM-kills under llama.cpp but survives on ARGUS. Overhead: 0.15-3.98 decisions per 1K tokens, QCF 0.06-0.47% of decode time. Limits: GPU/CPU only, device accuracy computed by server-side replay.

> 备注：本页由 2026-12-19 Obsidian 论文流水线/RSS/X 书签消化摘要提取，原文抓取待后续补抓。
> Grounded by: digest note `OpenClaw定时任务/论文流水线/2026-12-19-论文流水线.md` / `OpenClaw定时任务/Gracker的Rss订阅/2026-12-19-Gracker的Rss订阅.md` / `OpenClaw定时任务/X书签消化/2026-12-19-X书签消化.md`
