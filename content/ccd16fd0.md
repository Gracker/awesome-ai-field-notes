# Intellect-4

- **原文链接**: https://arxiv.org/abs/2612.35428
- **PDF**: https://arxiv.org/pdf/2612.35428
- **作者**: Prime Intellect Team, Konstantin Ntounas, Mika Senghaas, Daniel Auras, Phi Nguyen, Fares Obeid, Garrett Goon, Florian Brand, Seth Karten, Sebastian Müller, Elie Bakouch, Mario Sieg, Alex Zhang, Radhika Gaonkar, Eli Gottlieb, Kyle Wong, Parker Pettit, Anirudh Ravichandran, Brendan Rappazzo, Ilija Lichkovski, Hubert Pyskło, Christian Reetz, Will Brown, Damian Barabonkov, Stu Cao, Andrew Kirillov, Simon Kirsten, Aiman Ismail, Sai Krishna, Scott Cabrinha, Minh Hoang, Kevin Thomas, Chi McIsaac, Jannik Straube, Johannes Hagemann, Vincent Weisser, Sami Jaghouar
- **日期**: 2026-12-21
- **分类**: agents
- **来源类型**: paper
- **标签**: open-weights, rl-posttraining, recursive-language-model, agent-harness, moe
- **质量评分**: 5/5
- **抓取时间**: 2026-12-23T07:55:00+08:00

---

## 中文导读

Prime Intellect发布284B参数MoE模型Intellect-4，从DeepSeek-V4-Flash-Base后训练，统一栈覆盖数据生成，SFT，异步RL（1130步，456块B200跑9.5天）与评测，权重与prime-rl，verifiers，prime-agent全部开源；模型在prime-agent内原生作为RLM运行：持久kernel里写Python，代码内调工具，超窗压缩上下文，子任务委托子agent；14个agentic基准13个胜同底座的DeepSeek-V4-Flash-0731，六个开源模型总分第一且7项单项第一，处score-成本Pareto前沿

## 为什么值得关注

284B开源MoE以prime-agent原生RLM方式训练与评测，14个agentic基准13个胜同底座模型

---

## Key Points (from source)

- arXiv id: 2612.35428
- Categories: c, s, ., L, G, ,,  , c, s, ., C, L
- Submitted: 2026-12-21

## Abstract (from arXiv)

> How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-Flash-Base on a single unified stack spanning data generation, supervised fine-tuning, asynchronous RL (1,130 steps, 9.5 days on 456 B200 GPUs), and evaluation. We open-source the model weights on Hugging Face alongside the core stack: prime-rl, verifiers, and prime-agent. We train INTELLECT-4 in prime-agent, so it operates natively as a recursive language model (RLM): writing Python in a persistent kernel, calling tools from code, compacting context beyond the context window, and delegating subtasks to sub-agents. Across 14 agentic benchmarks covering coding, knowledge work, and frontier environments, INTELLECT-4 outperforms DeepSeek-V4-Flash-0731 (post-trained from the same base model) on 13 of 14 suites, ranks first overall and on seven individual suites among six evaluated open-weight models, and defines the overall score-versus-inference-cost Pareto frontier. In cross-harness evaluations holding INTELLECT-4 weights fixed, model-harness co-training pays off directly: running natively as an RLM inside prime-agent places INTELLECT-4 at the top of the pass-rate versus cost frontier over external harnesses.

---

> 原文抓取：opencli arxiv paper 2612.35428 -f json（2026-12-23 晨间外部扫描，完整摘要/作者/日期/分类在案）
