# Measuring model capabilities for pacing the frontier

- **ID**: ed911eca
- **原文链接**: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
- **作者**: Jared Kaplan (Anthropic)
- **日期**: 2026-12-04
- **分类**: industry
- **来源类型**: article
- **标签**: scaling-laws, pacing, transparency, benchmark
- **质量评分**: 4/5
- **抓取时间**: 2026-12-05T07:59:48+08:00

---

## 中文导读

回应 OpenAI 首席科学家 Pachocki 用预训练 loss 趋势为前沿限速的倡议，Anthropic 首席科学官 Jared Kaplan 公开自家预训练 loss 曲线，并指出 loss 限速的三个缺陷：大规模 RL 带来的能力增益（ECI 所测）几乎不体现在 loss 上；loss 易被操纵或 Goodhart；只限预训练会把算力推向更难监督的 RL；数据点：今年多数前沿 Claude 模型训练算力低于 1e26 FLOPs。判断：两家实验室开始对齐限速指标口径，loss 与能力指数如何组合成可核查承诺是下一步看点

## 为什么值得关注

两家前沿实验室在共享限速指标上开始互相响应，口径之争决定承诺能否核查

## 关键信息

- 回应 OpenAI Pachocki 的 loss 限速倡议，Anthropic 公开自家预训练 loss 曲线（各家口径不同，只可比模式不可比数值）
- loss 三个缺陷：RL 带来的能力增益（ECI 所测）几乎不动 loss；易被操纵或 Goodhart；只限预训练会把算力推向更难监督的 RL
- loss 仍优于总训练算力作为能力指标：今年多数前沿 Claude 模型训练算力低于 1e26 FLOPs，算法进步主导能力增长
- 备注（证据链）：opencli web read 导航被拒，curl 抓取原文核对（2026-12-05）；页面 Published Dec 4, 2026；HN front page 112 分
