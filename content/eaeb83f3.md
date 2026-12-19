# 多agent协作的验收隔离：连派活的助手都不能干预验收

- Source: [https://x.com/Yoko_yosuka/status/2133867394745745694](https://x.com/Yoko_yosuka/status/2133867394745745694)
- Platform: x
- Author: 横たん (@Yoko_yosuka)
- Date: 2026-12-18
- Intake: 2026-12-19 (daily-intake-evening, digest-grounded)

## 中文导读

横12月18日写了自己审一个大项目时碰到的问题：几个AI助手都说改好了，负责协调的那个看完汇报也觉得可以交，打开项目一看这边没改到位那边两处改动还打起架来后来他自己给助手们分工，定了条规矩：连派活的助手都不能干预验收比如验收动画，用户可以把要求写细到哪一帧该出现什么，负责动画的助手按要求找错，另一个助手修，再由独立的助手验收，没过就退回重修，过了之后最初派活的助手还得翻出用户原来的要求再查一遍为什么要查这一遍：假设提的bug是返回时最后一帧闪白，修复的助手把返回动画整个关了，那一帧白屏确实没了，可用户要的转场也没了所以验收条件要写成两条：

## One-liner

多agent协作的验收隔离：独立验收助手加一条纪律，验收条件必须同时写负面条件和必须保留的行为

## Summary (EN)

Yoko_yosuka (Dec 18) describes reviewing a large multi-agent project where every assistant claimed done but changes conflicted. The fix was division of labor plus a notable rule: even the orchestrating assistant cannot interfere with acceptance. Example: for animation acceptance the user can specify per-frame requirements; the animation assistant finds faults, another fixes, an independent assistant accepts and rejects failures, and after passing, the orchestrator re-checks against the user's original requirements. The key insight: if the bug is a white flash on the last frame of the return transition and the fixer just disables the return animation, the flash is gone but so is the transition the user wanted — so acceptance criteria need two clauses: no white flash AND the original transition plays intact. Missing the second clause, any number of reviewing assistants will happily tick the box.

> 备注：本页由 2026-12-19 Obsidian 论文流水线/RSS/X 书签消化摘要提取，原文抓取待后续补抓。
> Grounded by: digest note `OpenClaw定时任务/论文流水线/2026-12-19-论文流水线.md` / `OpenClaw定时任务/Gracker的Rss订阅/2026-12-19-Gracker的Rss订阅.md` / `OpenClaw定时任务/X书签消化/2026-12-19-X书签消化.md`
