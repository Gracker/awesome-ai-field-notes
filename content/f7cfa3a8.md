# Testing for coding agents (Addy Osmani)

- Source: [https://x.com/addyosmani/status/2133821323004760171](https://x.com/addyosmani/status/2133821323004760171)
- Platform: x
- Author: Addy Osmani
- Date: 2026-12-18
- Intake: 2026-12-19 (daily-intake-evening, digest-grounded)

## 中文导读

AddyOsmani12月18日用一个具体失败讲AI写代码的测试坑：订单超过100美元打九折，刚好100美元的订单收了90美元，测试还全过AI把超过理解成达到（total=100），接着又很认真地写了条单元测试断言100美元订单享受折扣代码和测试对上了，跟需求差了10美元他的建议是直接给两个例子：100美元收100，101美元收90.90；修bug时先别动代码，让它把测试写出来跑给你看，先看到那笔订单测不过，再看改完能不能通过换成重写整个购物车，验收再往前一步：让测试像用户一样找商品加购物车付款，付完既看确认页金额对不对，也去历史订单里找订单在不在；

## One-liner

AI写的测试和代码能一起错：超过100打九折被实现成=100还配了条通过的测试，验收要给具体例子加端到端跑单

## Summary (EN)

Addy Osmani (Dec 18) uses a concrete failure: 'orders over $100 get 10% off' — a $100 order was charged $90 and all tests passed, because the AI read 'over' as 'at or above' (total >= 100) and then dutifully wrote a unit test asserting the $100 order gets the discount. Code and tests agree; the requirement is off by $10. His advice: hand the model two concrete examples instead — $100 charged $100, $101 charged $90.90; when fixing, don't touch code first, have it write the test and show it failing. For a full cart rewrite, push acceptance further: tests should act like a user (find product, add to cart, pay), check the confirmation page amount AND find the order in history; internal cart state representation can be left to the agent. He likes the triage question: where would you want a colleague to wake you at 3am? A failed avatar upload can wait; charged money with a missing order cannot. If a project has no end-to-end test, first run one order end to end and leave behind a single command the agent can run on every cart change.

> 备注：本页由 2026-12-19 Obsidian 论文流水线/RSS/X 书签消化摘要提取，原文抓取待后续补抓。
> Grounded by: digest note `OpenClaw定时任务/论文流水线/2026-12-19-论文流水线.md` / `OpenClaw定时任务/Gracker的Rss订阅/2026-12-19-Gracker的Rss订阅.md` / `OpenClaw定时任务/X书签消化/2026-12-19-X书签消化.md`
