# 去重报告 · 2026-12-07 (weekly-maintain-dedup)

## 总览
- 条目数: 3767 -> 3767（不变；本轮 0 归档、0 合并、0 URL 修复、1 补链）
- 上轮基线: 3605（2026-11-30 dedup 报告），本周 intake 净增 +162；`added_date > 2026-11-30` 的全部 149 条新条目纳入本轮扫描
- Active: 3069 / Archived: 698（当前分布；变动来自本周 intake，非本轮动作）
- 展示卡片 2990 / 内容页 2864 / 7 频道（generate-site 持平，本轮为链接级改动，渲染计数不变）

## 本轮动作
- 修复 1 条单向 related 链：`b0d10e8d`（Anthropic 关于美国政府指令暂停 Fable 5 / Mythos 5 访问的声明，2026-06-19 入库）补 `977b13d5`（IEEE Spectrum「Anthropic's Claude Still Falls for Old Jailbreak Exploits」，2026-12-05 intake）回链。正向链接随 12-05 intake 引入，同属 Anthropic 安全/政府指令话题簇。经 `load_entries_data()` + 定向编辑 + `save_entries_data()` 完成，条目数 3767 不变，round-trip 复核双向齐全。

## 本轮扫描结果

### 1. 硬 normalized-URL 重复
- active-vs-active 1 组：`antautomd` / `15e161b5`（claude.com/blog/auto-mode-default-in-claude-code）。为 2026-12-02 community-review 已裁决组：URL 修复为 canonical 后按 distinct-language 规则双侧保留 active、双向 related 齐全，render-time 折叠（卡片已 −1）。延续既定裁决，不动作。

### 2. www/apex 折叠扫描
- 按「host 去 www 后整 URL 再 normalized_url_key」口径（保留 path+query），命中同一已裁决组（见 §1），无新组、无回潮。

### 3. 本周新增条目（149 条，> 2026-11-30 全口径）重复检查
- URL normalized key 对全库（含 archived）碰撞: 0 组；标题 key 对全库碰撞: 0 组。append_entries 拦截正常，本周 intake 无重复入库。

### 4. 精确同标题 active 组
- 10 组（与 12-02 community-review 计数一致；11-30 dedup 曾计 12 组，两轮口径/集合略有出入，本周无新增成员），全部双向 related 齐全（缺链 0），0 组涉及本周新增条目，按既定策略保留。

### 5. fuzzy 标题相似扫描（lenratio>=0.80 预过滤，SequenceMatcher >= 0.88，new-vs-active；另对历史研判 8 对逐对复核）
- 本周新增 149 条 vs 全库 active: 0 对命中。
- 历史已研判 8 对（`a837f575`/`469c12ee`、`abea8210`/`b37b2087`、`b03e02c0`/`a278a014`、`a40dec6e`/`3887fc82`、`4fb3bd4e`/`efaw158d`、`784b2c06`/`ad4e5293`、`21f855ac`/`65f18ea8`、`efa67a45`/`ed2cbcca`）: 全部 active、双向互链齐全、双侧均有 content 文件，维持现状。

### 6. 影子条目清查（active 无 URL 条目正文含其他 active 条目 normalized URL，distinct <= 6 口径）
- 命中候选 9，全部为已知 carryover，延续不归档，**新候选 0 条**:
  - 日报型 3 条（`8534a84c`、`41071ca3`、`c1484164`）：正文为多主题日报，命中多个 active URL 属引用非孪生；
  - 评论/综述型 2 条（`ea3fcf10`、`e742a94e`）：正文仅引用孪生链接，非翻译副本；
  - 小型日报 1 条（`946806dc`，7 个 distinct URL 超 guard）；
  - 基准页 1 条（`ai-code-gen-benchmark-2026-06-09`，13 个 distinct URL）；
  - 大型聚合 2 条（`80df7c07` 25 个 URL、`7f5b0c2f` 51 个 URL，新进入候选集但远超 distinct<=6 guard，属 too-many-urls 排除口径，非可动作影子）。

### 7. 微信 4-key 同 tuple 组
- active+active 跨标题碰撞仍仅 `yzi1wbrv` vs `z1jgz9it`（corrupt crawl URL 案例，延续第十三周），按 guard 继续挂起待人工，不 canonicalize、不合并。其余形态本周无新增组。

### 8. 新增条目可疑 URL 扫描（static-asset / bare-domain / multi-http / URL 内 CJK）
- static-asset 命中 2 条，均为 **PDF 一手报告**、有意为之的主来源，非 crawl artifact，不修复:
  - `42214b93` `storage.googleapis.com/.../cellgemma-report.pdf`（DeepMind CellGemma 报告，12-03 intake，entry-only）；
  - `56c2f45c` `github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf`（MiniMax-M4 技术报告 PDF，12-06 intake，entry-only）。
- 两条均暂无 content 文件，属 content-fetcher 任务队列（见 §11），非指针缺陷。
- bare-domain / multi-http / URL 内 CJK: 0 条。

### 9. 占位标题 active
- 1 条（`z8jjvpnw`，title `Z8Jjvpnw`，延续第十三周；内容仍为 JS chrome/噪音，保持挂起）。

### 10. 全局单向 related 扫描（active -> active 所有 related 边）
- 本轮发现 1 条（`977b13d5` -> `b0d10e8d`），已修复（见本轮动作）；修复后复扫 0 条。

### 11. 新增条目 content/local_path 抽查
- 149 条中仅 1 条暂无 content 文件：`3b5e1e0a`（local_path 指向自身 canonical `content/3b5e1e0a.md`，文件未生成，属 content-fetcher 任务队列；按既定口径不修复指向未来目标的指针）。其余 148 条均有 canonical `content/{id}.md`。

### 12. 时效归档扫描（active 且 added_date < 2026-05-30 且 score <= 3 的 article/x_post）
- 14 条，与 11-30 完全同集（无新增越线）。延续既定口径，仅记录不动作。

## 标记待人工（延续，非本轮新增）
- [ ] `z8jjvpnw`：标题仍为占位 `Z8Jjvpnw`（延续第十三周）
- [ ] 微信 `yzi1wbrv` vs `z1jgz9it` 跨标题 4-key 碰撞（延续第十三周）
- [ ] `21f855ac`：Petri 捐赠公告无 URL 副本，已与 `65f18ea8` 互链，待人工确认后归档
- [ ] `946806dc`：正文含 7 个不同 URL（小型日报型），guard 拒绝归档
- [ ] `e742a94e` / `80df7c07` / `ea3fcf10` / `ai-code-gen-benchmark-2026-06-09` / `7f5b0c2f`：评论/综述/基准页/大型聚合型候选，证据不足不归档
- [ ] `antautomd` / `15e161b5`：同 URL 双语保留组（12-02 裁决，延续观察）
- [ ] `cac1bcda`：无 URL，正文为 X 页面 crawl 残渣
- [ ] `2755621b`：URL 为 bare `https://pleasedonotescape.com/`（项目首页；无 content 文件，不修复仅标记，延续观察）
- [ ] `42214b93` / `56c2f45c` / `3b5e1e0a`：entry-only，content-fetcher 队列待补 content

## 验证
- `scripts/validate-schema.py`: 3767 条，0 错误，71 警告（遗留，与近期 intake 持平，非本轮引入）
- `python3 scripts/generate-site.py`: 2990 展示卡片 / 2864 内容页 / 7 频道（持平，本轮仅 related 链接级改动）
- 条目数基线: worktree = HEAD = origin/main = 3767（提交前后均校验）
- `data/entries.json`: dict 形态，3767 不变，`len(entries) == total_entries`，ids removed 0

## 变更文件
- `data/entries.json`（`b0d10e8d.related` 补 1 条回链，count 不变）
- `metadata/stats.json`（generate-site 构建时间戳刷新）
- `openclaw/logs/dedup-report-2026-12-07.md`（本报告）
