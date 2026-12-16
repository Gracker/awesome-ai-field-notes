# How Can I Prove This Wasn't Written by an LLM?

> 作者: Mat Duggan
> 原文链接: https://matduggan.com/how-can-i-prove-this-wasnt-written-by-an-llm/
> 发布日期: 2026-12-14

---

## 中文导读

Mat Duggan 12 月 14 日这篇的起点是一次误伤：有人把他写的东西提交到 Hacker News，评论区立刻有人说是「LLM 垃圾」。他的态度是写得烂可以骂，但署名得归他。他自己的站点上没有邮件列表也没有广告，还推掉过大约 8000 美元的赞助帖，所以「替商业利益引流」这个猜测站不住。

他试了两个方案。第一个是把所有文章放进公开仓库，但他知道自己总忘记提交，而且不想把每一个废稿都摊到网上。第二个是「滥用」Ghost CMS 的 webhook：每次编辑器自动保存草稿就触发一次，把文章是怎么一段段改出来的过程公开记录下来。他是那种反复重写的人，所以这份记录天然有内容。代码开源在 GitLab，每篇文章底下会附一个可以自己核对的验证页。

这套东西的价值不在技术，在于它把「你是不是 AI 写的」从口水仗变成了可以自己查的证据。他也承认这让人恼火：钱有水印，狗有芯片，模型厂商却没有被强制要求做可靠的水印。他还想再接上 OpenTimestamps，让时间戳没法被事后改动。

## English Summary

Mat Duggan (Dec 14) starts from a false accusation: after a reader submitted his piece to Hacker News, comments immediately dismissed it as "LLM slop." His stance is that criticizing the writing is fair but the byline is his - his site runs no ads and he turned down roughly $8,000 in sponsored posts. He tried two verifiable approaches: putting articles in a public repo (he forgets to commit, and doesn't want every rejected draft public), and "abusing" Ghost CMS webhooks so every editor autosave triggers a public record of how the piece was rewritten paragraph by paragraph. The code is open-sourced on GitLab and each article carries a verification page readers can check themselves. His point: the value is not technical but that it turns "did an AI write this" from a shouting match into inspectable evidence.

---

## Source Evidence

> Recently I was notified that something I wrote was submitted to Hacker News. Since I don't submit my stuff there, I was as surprised as anyone. ... The thought "what have I done to deserve this" passed through my head.


> 备注: 摘要与要点提取自 Obsidian 同日摘要笔记（AK-RSS Digest / X 书签消化 2026-12-16）及其 evidence/正文来源文件，未抓取原文全文，可待后续补抓。