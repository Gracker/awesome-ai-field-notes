---
id: caaeaed5
title: "Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring"
source: arxiv
url: https://arxiv.org/abs/2612.29444
date: 2026-12-17
---

# Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring

**Authors:** Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan, Fahad Shahbaz Khan
**日期:** 2026-12-17
**Categories:** cs.CV, cs.AI
**Comments:** Accepted at ICLR 2027
**PDF:** https://arxiv.org/pdf/2612.29444v1

## 摘要（中文导读）

视频世界模型沿采样轨迹需要大量昂贵的神经网络评估；缓存可以跳过其中一部分，但每次近似输出都会改变后续轨迹，而且恰恰在被跳过时误差不可观测。论文提出免训练的缺陷自适应再锚定控制器 DARC：把每次新鲜评估用两次，既作为锚点预测完整模型输出，又作为对被替换预测的反馈校准。DARC 利用潜状态与时间步几何从近期锚点预测输出，用调用前的预测误差校准预测器，并在累积暴露量表明预测不可靠时再锚定。它在被跳过的步骤上不增加任何评估，也不改变原生调度和求解器。路由信号对复用误差的跟踪显著优于已有缓存（对各自误差 Spearman ρ=0.95，此前至多 0.50；对共同误差 0.61，此前至多 0.36）。在四个世界模型家族与七个基准上，DARC 均比已有缓存更快更省能：在边缘级 Jetson AGX Thor 上端到端加速 2.4-3.0 倍、能耗降低 59-70%，GPU 上最高 3.8 倍，质量接近未加速模型。当所有缓存调到相同速度时，DARC 在全部七个基准上最接近未加速模型。

## Abstract (English)

Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. DARC predicts outputs from recent anchors using latent-state and timestep geometry, calibrates this predictor from pre-call forecast errors, and reanchors once accumulated exposure indicates that further prediction is unreliable. It adds no neural evaluation on skipped steps and leaves the native schedule and solver unchanged. Its routing signal tracks the reuse error more closely than those of prior caches (Spearman $ρ{=}0.95$ against each method's own error, versus at most $0.50$, and $0.61$ against a common error, versus at most $0.36$). Across four world-model families and seven benchmarks, DARC is faster and more energy-efficient than prior caches on every family, reaching 2.4-3.0$\times$ end-to-end speedup with 59-70\% lower energy on the edge-class Jetson AGX Thor and up to 3.8$\times$ across five GPU platforms, with near-reference quality. When all caches are tuned to the same speed, DARC stays closest to the unaccelerated model on all seven benchmarks.

## 要点

- DARC 是免训练的缓存加速方法：每个新鲜评估同时充当预测锚点与预测校准的反馈信号。
- 路由信号与复用误差的 Spearman 相关达 0.95，远超已有缓存方法（≤0.50）。
- 在 Jetson AGX Thor 边缘平台 2.4-3.0 倍端到端加速、能耗降低 59-70%；GPU 最高 3.8 倍。
- 四个世界模型家族、七个基准一致优于已有缓存，同速对比时质量最接近未加速模型。

## Grounding

Content grounded from arXiv metadata/abstract via `opencli arxiv paper 2612.29444 -f json` (content-fetcher run, 2026-12-22).
