# Let Agents Fix It: Autonomous Safety Repair for Fine-Tuned LLMs

- URL: https://arxiv.org/abs/2612.40244
- platform: arxiv
- author: Xiangtao Meng, Kangzheng Lou, Yujie Zhang, Wenyu Chen, Li Wang, Zheng Li, Shanqing Guo
- original_date: None
- category: models
- language: both
- grounded from: Content/Drafts/2026-12-29-X长文-权重空间-LetAgentsFixIt-agent提假设做实验修微调安全回归9.85降到1.63任务增益保98.37.md
- abstract_source: arxiv abs page citation meta + og:description

## 中文导读

Meng Xiangtao等研究一个反直觉现象：在完全良性数据上微调也会破坏LLM的安全对齐，论文提出Hypothesis-Guided Autonomous Safety Repair框架，让agent持续提出并修正机制假设，用受控干预寻找选择性权重编辑，在3个LLM与3个下游任务共8组存在安全退化的模型任务对上，无论用GPT还是DeepSeek做编辑器，每组不安全响应率都下降，平均保留超过98%的任务增益；用GPT时HEx-PHI平均不安全率从9.85%降到1.63%，安全性与任务保留均优于全部基线

## Summary (EN)

The paper shows that fine-tuning LLMs on entirely benign data can compromise safety alignment, and asks whether an LLM agent can autonomously repair the regression while preserving task gains. It proposes Hypothesis-Guided Autonomous Safety Repair: the agent continually tests and revises mechanistic hypotheses and uses controlled interventions to find selective weight edits, refining them based on predicted-vs-observed discrepancies. Across eight model-task pairs (three LLMs, three tasks), both GPT and DeepSeek editors reduced unsafe response rates on every pair while retaining over 98% of task gains on average; with GPT, the mean unsafe rate on HEx-PHI dropped from 9.85% to 1.63%, beating all baselines on both safety and task-gain retention.

## 备注

本页由 daily-intake-evening 从 Obsidian 同日阅读包/草稿笔记提取生成，原文全文见上述 evidence 路径。
