# 去重报告 · 2026-12-14 (weekly-maintain-dedup)

## 总览
- 条目数: 3904 -> 3904（不变；本轮 0 归档、0 合并、0 URL 修复、0 补链，clean-sweep 周）
- 上轮基线: 3767（2026-12-07 dedup 报告），本周 intake 净增 +137；其中 `added_date > 2026-12-07` 的 119 条纳入本轮扫描，12-07 当天入库的 18 条已在上轮窗口内
- Active: 3205 / Archived: 699（当前分布；变动来自本周 intake，非本轮动作）
- 展示卡片 3127 / 内容页 2994 / 7 频道（preflight generate-site，本轮零字段改动，渲染持平）

## 本轮动作
- 无。全口径扫描未发现可动作重复、坏链或缺补链接，entries.json 零字段改动。

## 本轮扫描结果

### 1. 硬 normalized-URL 重复
- active-vs-active 0 组。2026-12-02 裁决组 `antautomd`/`15e161b5` 已于 12-09 community-review 归档 zh 孪生（保留 en `15e161b5`），硬重复口径自本起归零。

### 2. www/apex 折叠扫描
- 按「host 去 www 后整 URL 再 normalized_url_key」口径（保留 path+query）：0 组，无回潮。

### 3. 本周新增条目（119 条，> 2026-12-07）重复检查
- URL normalized key 对全库（含 archived）碰撞: 0 组；标题 key 对全库碰撞: 0 组。append_entries 拦截正常，本周 intake 无重复入库。

### 4. 精确同标题 active 组
- 12 组（12-07 计 10 组，两轮标题归一口径差异为已知现象），全部双向 related 齐全（缺链 0），0 组涉及本周新增条目。均为 distinct-URL 双视角组（如 OpenAI rogue-agent Wikimedia、incident report cybertesting 等既有簇），按既定策略保留，不动作。

### 5. fuzzy 标题相似扫描（lenratio>=0.80 预过滤，SequenceMatcher >= 0.88，new-vs-active；另对历史研判 8 对逐对复核）
- 本周新增 119 条 vs 全库 active: 0 对命中。
- 历史已研判 8 对（`a837f575`/`469c12ee`、`abea8210`/`b37b2087`、`b03e02c0`/`a278a014`、`a40dec6e`/`3887fc82`、`4fb3bd4e`/`efaw158d`、`784b2c06`/`ad4e5293`、`21f855ac`/`65f18ea8`、`efa67a45`/`ed2cbcca`）: 全部 active、双向互链齐全、双侧均有 content 文件，维持现状。

### 6. 影子条目清查（active 无 URL 条目正文含其他 active 条目 normalized URL）
- 命中候选 9，全部为已知 carryover，延续不归档，**新候选 0 条**: 日报型 3 条（`8534a84c`、`41071ca3`、`c1484164`）、评论/综述型 2 条（`ea3fcf10`、`e742a94e`）、小型日报 1 条（`946806dc`）、基准页 1 条（`ai-code-gen-benchmark-2026-06-09`）、大型聚合 2 条（`80df7c07`、`7f5b0c2f`）。均属引用/多主题/too-many-urls 排除口径，非可动作影子。

### 7. 微信 4-key 同 tuple 组
- 本轮 7 组: 6 组为 active+archived 已解决对（单侧已归档，无需动作）；active+active 跨标题碰撞仍仅 `yzi1wbrv` vs `z1jgz9it`（corrupt crawl URL 案例，延续第十四周），按 guard 继续挂起待人工，不 canonicalize、不合并。

### 8. 新增条目可疑 URL 扫描（static-asset / bare-domain / multi-http / URL 内 CJK）
- 仅 1 条 bare-domain：`66d8794a` `https://openface.co/`。经条目自身 content 文件核验：原文链接、正文中全部 openface 链接均锚定该主页，属有意的产品站主来源（同 11-30 三个 bare-domain 裁决先例），**不修复**。
- static-asset / multi-http / URL 内 CJK: 0 条。

### 9. 占位标题 active
- 1 条（`z8jjvpnw`，title `Z8Jjvpnw`，延续；内容仍为 JS chrome/噪音，保持挂起）。

### 10. 全局单向 related 扫描（active -> active 所有 related 边）
- 0 条。上轮 `977b13d5`->`b0d10e8d` 补链保持完好。

### 11. 新增条目 content/local_path 抽查
- 119 条中 112 条已有 canonical `content/{id}.md`；7 条暂无（`1df66038`、`35c58d1d`、`161e81be`、`e7643182`、`14fd495f`、`e2a76334`、`6994bcf8`），全部 quality_score=3、低于 content-fetcher `>=4` 阈值，属 fetcher 队列外存量，local_path 均正确指向自身未来目标，按既定口径不修复。
- 另: 本轮对 active 存量做了一次 summary 空值观察——本周新增 119 条空 summary 为 0；全库 active 存量中 682 条为单语/空 summary 的 vault 时代遗留形态，非本轮回归，不属于 dedup 扩权范围，留作 community-review 观察项。

### 12. 时效归档扫描（record-only）
- 滚动 6 个月线（added_date < 2026-06-14 且 score<=3，article/x_post/blog/news）: 9 条（`openai_goblin_problem_2026_001`、`b2b80952`、`3a7c3b27`、`cb390d1e`、`3fd20a6f`、`de6541bc`、`ac_agview01`、`ldb_v2201`、`html_md01`）。与上轮 14 条集合的差异来自 source 字段 dict/str 形态导致的判定口径漂移；延续既定口径，仅记录不动作。

## 标记待人工（延续，非本轮新增）
- `yzi1wbrv` / `z1jgz9it`（微信同 4-key 跨标题碰撞，corrupt crawl URL，第十四周）；
- `z8jjvpnw`（占位标题，JS chrome 噪音内容）；
- 存量观察: 682 条 vault 时代 active 条目 summary 单语/空置（新增条目 0 命中，建议后续 community-review 专项处理，非 dedup 范围）。

## 验证
- entries.json dict 形态、`len(entries) == total_entries == 3904`，round-trip 一致；本轮零写入。
- schema 校验: exit 0（legacy warnings，无本轮条目错误）。
- 站点: preflight `generate-site.py` 成功，3127 cards / 2994 pages，与 12-13 晚间 intake 后持平；stats.json 仅 last_updated 时间戳变化，随报告一并提交。
- 条目数校验: worktree = HEAD = origin/main = 3904，ids removed 0。
