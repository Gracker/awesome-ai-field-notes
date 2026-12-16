# 最近发现 vibe coding 用 cloudflare 真的很香，一把梭：

> 作者: 0xAA (@0xAA_Science)
> 原文链接: https://x.com/0xAA_Science/status/2024437294988742958
> 发布日期: 2026-02-19

---

## 中文导读

0xAA 在 2 月 19 日分享了一套用 Cloudflare 做小项目的搭配。拿相册举例：Pages 放网页，Workers 跑接口，D1 记每张照片属于谁，R2 存照片原图。

按 Cloudflare 目前的免费额度，Workers 每天能处理 10 万次请求，D1 每天能读 500 万行。这里容易算错的地方是，D1 算的是查询扫过多少行，哪怕最后只返回 20 行。

假设相册里有 1 万条记录，每次打开列表都要把整张表扫一遍。一天打开 500 次，刚好读完 500 万行。就算每次只调一次接口，Workers 的请求额度也才用了 0.5%。这就是「接口免费请求额度才用了 0.5%，数据库当天的免费读取额度却用完了」的来源。

所以验证办法是先往测试库里放 1 万条记录，打开一次相册，看查询结果里的 rows_read。要是翻一页就读了 1 万行，先检查筛选和排序有没有用上索引，再考虑要不要升级套餐。

## English Summary

0xAA (Feb 19) shares a Cloudflare stack for small vibe-coded projects: Pages for the frontend, Workers for APIs, D1 for structured data, R2 for files - all runnable within free tiers. The trap is D1's quota semantics: the free tier's 5M daily row-reads count rows SCANNED, not rows returned. A photo album with 10k records that full-table-scans on every list view burns exactly 5M rows at 500 opens/day - while consuming only 0.5% of Workers' 100k daily requests - which explains the puzzle of API quota at 0.5% while the database quota is exhausted. The verification is concrete: load 10k test rows, open the album once, and read rows_read from the query result; if one page turn scans 10k rows, check whether filtering and sorting actually use an index before paying for an upgrade.

---

## Source Evidence

> Pages for the site, Workers for APIs, D1 for which photo belongs to whom, R2 for originals. Workers free tier: 100k requests/day; D1: 5M rows read/day - but rows_read counts scanned rows, not returned rows.


> 备注: 摘要与要点提取自 Obsidian 同日摘要笔记（AK-RSS Digest / X 书签消化 2026-12-16）及其 evidence/正文来源文件，未抓取原文全文，可待后续补抓。