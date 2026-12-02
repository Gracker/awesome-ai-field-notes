# llama-modchip v3.2.3: Non-AVX-512 x86 Acceleration (Inkling-2 AVX2/AVX-VNNI Runtime Fusion, 8x4 Panel GEMM)

- **原文链接**: https://github.com/synchopate/llama-modchip/releases/tag/v3.2.3
- **作者**: synchopate (PRs: aldonation-gif)
- **日期**: 2026-12-01
- **分类**: infra
- **来源类型**: github
- **标签**: llama-cpp, cpu-inference, avx2, moe, gguf, release
- **质量评分**: 4/5
- **抓取时间**: 2026-12-02T23:43:41+08:00

---

## 中文导读

CPU常驻推理项目llama-modchip发布v3.2.3，把优化面从AVX-512扩展到存量x86：三支外部贡献者PR为Inkling-2全部15个融合算子加入运行时CPUID分发的AVX2+FMA+F16C与AVX-VNNI回退（ZMM优先级不动），新增8x4 YMM面板GEMM（IQ4_NL/MXFP4/Q8_0）与vec_dot快路径（Q4_0/Q4_1），无AVX-512的Alder/Raptor Lake受益；便携-avx2二进制0条ZMM指令。GGUF权重SHA-256与v3.1.1/v3.2.2完全一致，本版无跑分表，第三方复跑至今为零

## 为什么值得关注

llama-modchip v3.2.3：三支外部PR把Inkling-2融合算子与面板GEMM扩到非AVX-512 x86，GGUF零变动，Alder/Raptor Lake受益，无跑分表

---

## Key Points (from source)


---

> 原文抓取：GitHub API repos/synchopate/llama-modchip/releases/tags/v3.2.3（2026-12-02，release body 2731字符直核，published 2026-12-01T18:03:53Z，15 assets）
> Obsidian 证据：OpenClaw定时任务/研究写作流水线/2026-12-02-研究写作流水线.md：modchip v3.2.3 事件触发巡检（release 全文直核 + PR #66/#67/#68 作者归属与时间线 + 星标1447到1455 + GGUF SHA-256全一致 + 三ISA自测矩阵12/12）
