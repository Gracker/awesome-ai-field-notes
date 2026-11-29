# 去重报告 · 2026-11-30 (weekly-maintain-dedup)

## 总览
- 条目数: 3605 -> 3605（不变；本轮 0 归档、0 合并、0 URL 修复、1 补链）
- 上轮基线: 3464（2026-11-23 dedup 报告），本周 intake 净增 +141；`added_date >= 2026-11-23` 的全部 141 条新条目纳入本轮扫描（其中 105 条晚于 11-25 community-review 全量扫描基线 3500）
- Active: 2907 / Archived: 698（当前分布；变动来自本周 intake，非本轮动作）
- 展示卡片 2829 / 内容页 2704 / 7 频道（generate-site 持平，本轮为链接级改动，渲染计数不变）

## 本轮动作
- 修复 1 条单向 related 链：`a37b564b`（Gary Marcus 评 Alpoge/Claude 黎曼猜想事件）补 `bb5e4139`（Scott Aaronson「HOLY SHIT」VP!=VNP 局势帖）回链。两条均 active、同属黎曼猜想×AI 话题簇，`bb5e4139` 侧自入库起已有指向 `a37b564b` 的正向链接（11-26 intake 引入）。经 `load_entries_data()` + 定向编辑 + `save_entries_data()` 完成，条目数 3605 不变，round-trip 复核双向齐全。

## 本轮扫描结果

### 1. 硬 normalized-URL 重复
- active-vs-active 0 组。

### 2. www/apex 折叠扫描
- 按「host 去 www 后整 URL 再 normalized_url_key」口径（保留 path+query），0 组碰撞，无回潮。

### 3. 本周新增条目（141 条，>= 2026-11-23 全口径）重复检查
- URL normalized key 对全库（含 archived）碰撞: 0 组；标题 key 对全库碰撞: 0 组。append_entries 拦截正常，本周 intake 无重复入库。

### 4. 精确同标题 active 组
- 12 组（与 11-23 / 11-25 计数一致），全部为早于本周窗口的双来源双视角组，双向 related 齐全（缺链 0），0 组涉及本周新增条目，按既定策略保留。

### 5. fuzzy 标题相似扫描（lenratio>=0.80 预过滤，SequenceMatcher >= 0.88，new-vs-active；另对历史研判 8 对逐对复核）
- 本周新增 141 条 vs 全库 active: 0 对命中。
- 历史已研判 8 对（`a837f575`/`469c12ee`、`abea8210`/`b37b2087`、`b03e02c0`/`a278a014`、`a40dec6e`/`3887fc82`、`4fb3bd4e`/`efaw158d`、`784b2c06`/`ad4e5293`、`21f855ac`/`65f18ea8`、`efa67a45`/`ed2cbcca`）: 全部 active、双向互链齐全、双侧均有 content 文件，维持现状。

### 6. 影子条目清查（active 无 URL 条目正文含其他 active 条目 normalized URL，distinct <= 6 口径）
- 命中候选 8，全部为已知 carryover，延续不归档，**新候选 0 条**:
  - 日报型 3 条（`8534a84c`、`41071ca3`、`c1484164`）：正文为多主题日报，命中多个 active URL 属引用非孪生；
  - 评论/综述型 2 条（`ea3fcf10`、`e742a94e`）：正文仅引用孪生链接，非翻译副本；
  - bare-domain 误报 3 条（`7b4f7b20`、`ad6f9ec4`、`fe920d24`）：仅含 `antautomd` 的 artifact 首页链接 `anthropic.com`。
- too-many-urls 口径排除 11 条（8-51 个 distinct URL 的日报/多主题文件），其中 4 条为既有 carry（`946806dc`、`cac1bcda`、`80df7c07`、`ai-code-gen-benchmark-2026-06-09`）。

### 7. 微信 4-key 同 tuple 组
- 按 (__biz/mid/idx/sn) 口径共 8 组，其中 1 组为短链 `/s/` 形态聚成的 19 条假组（query 无 mid/idx/sn，全部为不同标题的短链 URL，属提取口径假组，不 canonicalize、不合并）。
- 已解决形态 6 组（active 有 content + archived 孪生），与 11-23 一致，本轮逐对复核双向 related 齐全、active 侧均有 content。
- active+active 跨标题碰撞仍仅 `yzi1wbrv` vs `z1jgz9it`（corrupt crawl URL 案例，延续第十二周），按 guard 继续挂起待人工，不 canonicalize、不合并。

### 8. 新增条目可疑 URL 扫描（static-asset / bare-domain / multi-http / URL 内 CJK）
- bare-domain 3 条，逐一复核均为**有意为之的项目/声明首页**且被自身 content 锚定，不修复、不入待人工:
  - `7d5096f9` `qwenaudio.github.io/`（Qwen-Audio-3.1 项目页，content 原文链接同名锚定）；
  - `14121610` `neuralnetworksanddeeplearning.com/`（Nielsen 下架声明，新闻本体即该首页状态，content Source 行锚定）；
  - `67597aa6` `session-vault.dev/`（session-vault 项目首页，content 原文链接锚定，HN 讨论为次级来源）。
- static-asset / multi-http / URL 内 CJK: 0 条。

### 9. 占位标题 active
- 1 条（`z8jjvpnw`，title==id 口径复核，延续第十二周；内容仍为 JS chrome/噪音，保持挂起）。

### 10. 全局单向 related 扫描（active -> active 所有 related 边）
- 本轮发现 1 条（`bb5e4139` -> `a37b564b`），已修复（见本轮动作）；修复后复扫 0 条。

### 11. 新增条目 local_path 抽查
- 141 条中 0 条非标准 —— 全部为 canonical `content/{id}.md` 或省略。3 条 entry-only 暂无 content 文件（`8ee50572`、`19dd4641`、`9abe206f`），属 content-fetcher 任务队列，非指针缺陷。

### 12. 时效归档扫描（active 且 added_date < 2026-05-30 且 score <= 3 的 article/x_post）
- 14 条，与 11-23 完全同集（无新增越线）。延续既定口径，仅记录不动作。

## 标记待人工（延续，非本轮新增）
- [ ] `z8jjvpnw`：标题仍为占位 `Z8Jjvpnw`（延续第十二周）
- [ ] 微信 `yzi1wbrv` vs `z1jgz9it` 跨标题 4-key 碰撞（延续第十二周）
- [ ] `21f855ac`：Petri 捐赠公告无 URL 副本，已与 `65f18ea8` 互链，待人工确认后归档
- [ ] `946806dc`：正文含 7 个不同 URL（小型日报型），guard 拒绝归档
- [ ] `e742a94e` / `80df7c07` / `ea3fcf10` / `ai-code-gen-benchmark-2026-06-09`：评论/综述/基准页型候选，证据不足不归档
- [ ] `antautomd`：URL 为 bare `https://www.anthropic.com`（自身 content 亦无真实文章 URL 可锚定）
- [ ] `cac1bcda`：无 URL，正文为 X 页面 crawl 残渣
- [ ] `2755621b`：URL 为 bare `https://pleasedonotescape.com/`（项目首页；无 content 文件，不修复仅标记，延续观察）

## 验证
- `scripts/validate-schema.py`: 3605 条，0 错误，69 警告（遗留，与 11-29 intake 持平，非本轮引入）
- `python3 scripts/generate-site.py`: 2829 展示卡片 / 2704 内容页 / 7 频道（持平，本轮仅 related 链接级改动）
- 条目数基线: worktree = HEAD = origin/main = 3605（提交前后均校验）
- `data/entries.json`: dict 形态，3605 不变，`len(entries) == total_entries`，ids removed 0

## 变更文件
- `data/entries.json`（`a37b564b.related` 补 1 条回链，count 不变）
- `metadata/stats.json`（generate-site 构建时间戳刷新）
- `openclaw/logs/dedup-report-2026-11-30.md`（本报告）
