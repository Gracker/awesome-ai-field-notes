# 转译：把下面这段加到你的 Codex 自定义指令里，体验会好太多：

> 作者: 宝玉 (@dotey)
> 原文链接: https://x.com/dotey/status/2035590649081196710
> 发布日期: 2026-03-22

---

## 中文导读

宝玉在 3 月转译了 Matt Shumer 给 Codex 写的一段自定义指令。里面最实用的要求是：动手之前先想好，怎么才算做完。做网页，能打开就自己点一遍；写脚本，拿真实数据或有代表性的样本跑一遍，看看输出。发现不对，修完再测。

写代码和调试该多严谨就多严谨。汇报时，假设对方是个聪明人，只是手头没有代码。

「已经加了导出按钮」和「点了导出，下载的表格里有刚筛出来的那 3 行」差在哪儿？前一句说的是改了什么，后一句才说清楚用户点完会拿到什么。汇报的颗粒度应该落在后者。

还可以加一条：没测到的也说清楚。比如导出 3 行没问题，用户那份大文件却还没拿到。把这句话留下，才知道原来那个导出失败的问题还得接着查。

## English Summary

dotey (Mar 22) translates Matt Shumer's custom instructions for Codex into Chinese. The core asks: before acting, define what "done" means - for a web page, open it and click through it yourself; for a script, run it on real or representative data and inspect the output, fix, then re-test; be as rigorous as needed while writing code and debugging; and report assuming the reader is smart but has no code in front of them. A good acceptance contrast: "added the export button" describes what you changed, while "clicking export downloads a spreadsheet containing the exact 3 filtered rows" describes what the user gets. Worth adding one more rule: state what you did not test - the 3-row export works, but the user's large file is still unverified - so open issues stay visible instead of silently disappearing.

---

## Source Evidence

> Matt Shumer's Codex custom instructions: define done before acting; verify with real data and manual clicking; report assuming a smart reader with no code in hand.


> 备注: 摘要与要点提取自 Obsidian 同日摘要笔记（AK-RSS Digest / X 书签消化 2026-12-16）及其 evidence/正文来源文件，未抓取原文全文，可待后续补抓。