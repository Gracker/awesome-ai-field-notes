# Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing

- **ID**: dd3f2be6
- **URL**: https://arxiv.org/abs/2612.06310
- **Author**: Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor
- **Date**: 2026-12-03
- **Category**: infra
- **Type**: paper
- **Tags**: video-editing, inference-acceleration, feature-caching, training-free
- **Score**: 3/5
- **Fetched**: 2026-12-06T23:45:00+08:00

---

## 中文导读

DnA（cs.CV）指出视频编辑模型的一个悖论式算力结构：编辑要在预训练视频生成模型之外额外处理源视频，但源 token 编码的是给定内容、不需要从头合成。作者发现一个一致的计算不对称——跨去噪步与相邻帧，源特征都比目标特征更冗余。

方案 DnA：免训练、角色感知的加速框架，对源与目标 token 分别独立优化特征缓存与时间维 token 降载，在给定算力预算下分配；跨多个视频编辑器验证。项目页 cornell-vailab.github.io/DnA。

## 为什么值得关注

「源/目标角色分开加速」与视频生成蒸馏（AnyFlow 2.0）、世界模型实时化（SpecWAM）同属本周 HF 热榜视频效率线；免训练 + 角色感知预算分配的思路可迁移到任何「条件分支冗余、生成分支关键」的双流模型。

## 原文/证据

来源：https://arxiv.org/abs/2612.06310
抓取：opencli arxiv paper 2612.06310 -f json（abstract/metadata，2026-12-06）
发布：2026-12-03；HF daily_papers upvotes 34（12-06 读数，AI-前沿一手源 12-06）

---

ABSTRACT（opencli 返回，截取）：

Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesized from scratch. In this work, we uncover a consistent computational asymmetry between the source and target tokens, finding that source features are more redundant than target features across both denoising steps and neighboring frames. Motivated by this observation, we introduce DnA, a training-free, role-aware acceleration framework that independently optimizes feature caching and temporal token reduction for source and target tokens under a given compute budget. Across diverse video editors, editing tasks, and acceleration methods, our approach consistently improves the quality-compute trade-off, preserving visual fidelity even at aggressive acceleration rates of up to 10x in FLOPs.
