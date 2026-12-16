---
id: bc6eb8d3
title: From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo
source: https://arxiv.org/abs/2612.22933
---

# From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo

- **URL**: https://arxiv.org/abs/2612.22933
- **Authors**: Haoyan Yang, Sai Akhil Kogilathota, Xiang Li, Solha Park, Tianming Sha, Jiawei Zhou
- **Published**: 2026-12-14
- **arXiv categories**: c, s, ., A, I, ,,  , c, s, ., C, L
- **Added**: 2026-12-16 (external-scan)

## Abstract (from arXiv)

Despite growing progress in automating different aspects of language model development, the broader process of model improvement remains largely driven by human researchers. We introduce Zevo, a self-improving multi-agent system that transforms language model development into a continuous, feedback-driven process. Given a user-defined objective, Zevo coordinates the full lifecycle of model improvement, adapting experimental strategies across successive iterations based on validation feedback and accumulated execution experience. To systematically study autonomous model improvement, we introduce four levels of training autonomy and ZevoBench, a benchmark framework with reference training configurations and separate validation and held-out test suites. We evaluate Zevo on general-purpose instruction tuning of a 32B language model and domain-specific model improvement in math, medicine, and law, without imposing preset per-run time or compute budgets to emulate realistic model development. Across 14 runs involving 7 starting models and 50 evaluation sets, Zevo completes 139 training iterations using 3,224 GPU-hours. On independent held-out test sets, models evolved by Zevo and selected based on validation performance outperform their corresponding starting models and human-trained references by an average of 11.79 and 4.57 percentage points, respectively. Importantly, successive experimentation yields further improvements over the first trained checkpoint in all 14 runs, with an average gain of 5.12 percentage points on held-out tests. These results demonstrate the potential of autonomous multi-agent systems to sustain long-horizon experimentation and continuously improve language models beyond initial training. We open-source Zevo and provide an interactive research platform with complete experimental traces to facilitate accessible and reproducible autonomous language model development.

## Chinese Summary

Zevo 把模型改进变成一个持续的自我改进闭环：给定用户目标后，多智能体系统协调训练全生命周期，依据验证反馈和历史执行经验在迭代间调整实验策略；论文还提出训练自主性的四个层级和 ZevoBench（含参考训练配置与独立的验证/测试集）；在 32B 模型指令微调及数学、医学、法律领域改进上，14 次运行、7 个起始模型、50 个评测集共完成 139 轮训练、消耗 3224 GPU 小时，进化出的模型在独立测试集上有提升

## Summary

Introduces Zevo, a self-improving multi-agent system that turns language model development into a continuous, feedback-driven process: given a user-defined objective it coordinates the full lifecycle of model improvement, adapting experimental strategies across iterations based on validation feedback and accumulated execution experience. The paper defines four levels of training autonomy and ZevoBench, a benchmark with reference training configurations plus separate validation and held-out test suites. Evaluated on instruction tuning of a 32B model and domain-specific improvement in math, medicine, and law across 14 runs, 7 starting models, and 50 evaluation sets, Zevo completes 139 training iterations using 3,224 GPU-hours, with evolved models improving on independent held-out tests.

> Grounded by opencli arxiv paper metadata (abstract, authors, dates, categories).
