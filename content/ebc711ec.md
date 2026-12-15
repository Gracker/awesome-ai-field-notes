# Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond

- **原文链接**: https://arxiv.org/abs/2612.02428
- **PDF**: https://arxiv.org/pdf/2612.02428
- **作者**: Xinye Li, Liuzhou Zhang, Te Sun, Shipeng Luo, Lingshuai Lin, Yijie Jin et al.
- **日期**: 2026-12-01
- **分类**: models
- **来源类型**: paper
- **标签**: video-generation, generative-rendering, graphics, specification-ladder, survey
- **质量评分**: 4/5
- **抓取时间**: 2026-12-02T23:43:41+08:00

---

## 中文导读

综述覆盖340多篇工作，对比72个代表性系统，提出把视频模型当生成式渲染器用：图形学本就分离建场景与渲染，早期文生视频把两步捏进一个生成器，如今又拆开。内容由上游的详细提示，参考图与片段，美术或引擎与模拟器给出的空间代理指定，视频模型负责保持已指定内容并补全其余视觉细节。论文按规范阶梯整理外部输入：纯文本0档，主体参考1档，图文音与定时文本组合2档，外部构造结构3档（固定片段3a或流式演化状态3b），并分析转向动因（物理，记忆，迭代成本）与2026系统区别于2023管线之处（持久程序状态，商用模型的clay参考，实时流式）

## 为什么值得关注

340篇综述提出视频模型即生成式渲染器：上游定内容与运动，模型保真补全，0-3b规范阶梯覆盖72个系统，实时流式与持久程序状态是新管线标志

---

## Key Points (from source)

- Authors: Xinye Li, Liuzhou Zhang, Te Sun, Shipeng Luo, Lingshuai Lin, Yijie Jin, Zirui Lang, Guian Fang, Haoqin Hong, Xuyang Liu, Yuxuan Tian, Chaoran Feng, Yue Su, Enjun Du, Shihong Huang, Yuzhe Chen, Jiarui Chen, Jiaxin Fang, Kexu Cheng, Hanqing Wang, Xiangnan Wu, Jingwen Wu, Haojing Chen, Ye Huang, Zhenhao Zhang, Siyuan Li, Dengpeng Wu, Haodong Chen, Disen Lan, Yuanlei Wang, Tinghe Zhang, Wulin Xie, Shu Wu, Yan Huang, Yanbiao Ma, Shaofeng Zhang, Yuchao Gu, Kevin Qinghong Lin, Zhijie Deng, Fangqiang Ding, Linfeng Zhang, Wai Lam
- Categories: cs.CV, cs.AI
- Submitted: 2026-12-01, updated 2026-12-01

## Abstract (from arXiv)

> Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one generator. Recent systems are separating them again: what a video contains and how it unfolds are increasingly specified upstream -- through detailed prompts, reference images and clips, or spatial proxies from artists, programs, game engines, and simulators -- leaving the video model to preserve what is specified and fill in the remaining visual detail. We call video models used this way generative renderers, and argue that video generation is shifting from open-ended content invention toward faithful conditional rendering. We organize external inputs along a specification ladder: text prompts (tier 0), subject references (tier 1), combinations of images, clips, audio, and timed text (tier 2), and externally constructed structure (tier 3), supplied as a fixed clip before generation (3a) or streamed from an evolving state (3b). Synthesizing over 340 works and comparing 72 representative systems across tiers 1-3, we examine why this shift is happening now (physics, memory, iteration cost), why completing coarse proxies generatively remains attractive where rasterization requires finished 3D assets, and what separates 2026 systems from 2023 pipelines: persistent programmatic state, native clay references in commercial models, and real-time streaming. We then review interfaces, proxy interpretation, training, streaming, adherence evaluation, and the conditions under which this separation would fold back toward end-to-end generation.

---

> 原文抓取：opencli arxiv paper 2612.02428 -f json（2026-12-02 晚间，完整摘要/作者/日期/分类在案）
> Obsidian 证据：Hermes 定时任务/AI-前沿一手源/2026-12-02-AI前沿一手源_AmazonErgo-Freehand-SafetyIndex.md：HF daily papers 第2名（114 upvotes），alphaXiv 热点交叉；图形学建场景/渲染再分离，上游用prompt、参考、空间代理指定内容与运动
