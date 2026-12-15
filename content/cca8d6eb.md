# Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games

- **原文链接**: https://arxiv.org/abs/2612.02332
- **PDF**: https://arxiv.org/pdf/2612.02332
- **作者**: Weihao Tan, Zhiyuan Hu, Bairen Yi, Longtao Zheng, Yuze Ma, Wentao Zhang et al.
- **日期**: 2026-12-01
- **分类**: agents
- **来源类型**: paper
- **标签**: game-agent, generalist-agent, real-time-inference, episodic-memory, open-weights
- **质量评分**: 4/5
- **抓取时间**: 2026-12-02T23:43:41+08:00

---

## 中文导读

开源通才agent Lumine 2从原始像素直接输出键鼠操作，用24秒近期历史加多分钟情景历史的双时间尺度记忆（SASH推理加自研serving引擎），在与游戏共享的单张RTX 5090上实时通关完整3A游戏。训练数据为134款游戏超1万小时：通关赛博朋克2077主线23.7小时，漫威蜘蛛侠2约23小时，新账号14.3小时通关原神蒙德主线，还完成训练未见的Phantom Liberty资料片，另有魔兽世界，黑神话悟空等30多款游戏取得数小时实质进展。作者判断低层操作已不是主要瓶颈，多模态记忆与上下文学习是下一前沿；权重，玩法数据，训练配方与推理引擎全部开源

## 为什么值得关注

开源agent Lumine 2像素到键鼠实时通关3A游戏：赛博朋克2077主线23.7小时，单张RTX 5090，134款游戏超1万小时训练，权重与数据全开源

---

## Key Points (from source)

- Authors: Weihao Tan, Zhiyuan Hu, Bairen Yi, Longtao Zheng, Yuze Ma, Wentao Zhang, Liyuan Tan, Rundong Wang, Huihui Li, Qi Xiong, Rui Huang, Hongnan Ma, Siyuan Li, Xinrun Wang, Bo An, Mengyue Yang, Yingtian Zou
- Categories: cs.AI, cs.CL
- Submitted: 2026-12-01, updated 2026-12-01

## Abstract (from arXiv)

> We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute episodic history. Together with a custom serving engine, our Sliding-And-Sawtooth Hybrid (SASH) inference maintains this two-timescale memory over arbitrarily long sessions while running in real time on a single consumer-grade RTX 5090 GPU shared with the game. Trained on over 10,000 hours of gameplay across 134 games, Lumine 2 is, to our knowledge, the first agent to complete the entire main storylines of modern AAA games, finishing Cyberpunk 2077 in 23.7 hours and Marvel's Spider-Man 2 in about 23 hours. Starting from a fresh account, it completes the Mondstadt storyline of Genshin Impact in 14.3 hours. Notably, it also completes the main storyline of the Cyberpunk 2077: Phantom Liberty expansion, which was never seen during training. Beyond these titles, Lumine 2 delivers strong performance and makes hours of meaningful progress across more than 30 additional games spanning diverse genres, including World of Warcraft, Black Myth: Wukong, The Witcher 3, Diablo IV, and Death Stranding 2, as well as unseen titles such as Honkai: Star Rail and Phantom Blade Zero. Our analysis shows that low-level control is no longer the primary bottleneck; instead, recurring failures point to multimodal memory and in-context learning as the next frontier. We openly release the model weights, gameplay data, training recipe, and inference engine as a shared foundation toward multimodal intelligence living in continuous worlds.

---

> 原文抓取：opencli arxiv paper 2612.02332 -f json（2026-12-02 晚间，完整摘要/作者/日期/分类在案）
> Obsidian 证据：Hermes 定时任务/AI-前沿一手源/2026-12-02-AI前沿一手源_AmazonErgo-Freehand-SafetyIndex.md：alphaXiv 热点（约21h）与 arXiv cs.AI 2026-12-02 新挂列表交叉（2612.02332）；开源通才游戏agent声明，适合跟踪可复现评测
