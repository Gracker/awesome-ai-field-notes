# 去重报告 · 2026-12-21 (weekly-maintain-dedup)

## 总览
- 条目数: 3995 -> 3995（不变；本轮 0 归档、0 合并、0 URL 修复、1 处 related 边清理）
- 上轮基线: 3904（2026-12-14 dedup 报告），本周 intake 净增 +91；其中 `added_date > 2026-12-14` 的 79 条纳入本轮扫描
- Active: 3296 / Archived: 699（当前分布；变动来自本周 intake，非本轮动作）
- 展示卡片 3218 / 内容页 3085 / 7 频道（preflight 与本轮 rebuild 持平）

## 本轮动作
- 清理 1 条无锚定的 related 边：`85e47d5f` -> `98485e87`。两条目主题无关（Claude Code 最佳实践 vs Anthropic Conjectures 生物学开放目录），双侧 content 文件互不引用，属 12-18 intake 附带的伪边；按保守口径删除 forward 链而非补 back-link，count 不变。

## 本轮扫描结果

### 1. 硬 normalized-URL 重复
- active-vs-active 0 组。

### 2. www/apex 折叠扫描
- host 去 www 后整 URL 再 normalized_url_key（保留 path+query）：0 组，无回潮。

### 3. 本周新增条目（79 条，> 2026-12-14）重复检查
- URL normalized key 对全库（含 archived）碰撞: 0 组；标题 key 对全库碰撞: 0 组。本周 intake 无重复入库。

### 4. 精确同标题 active 组
- 10 组（上轮 12 组，减量来自归档），全部双向 related 齐全（缺链 0），0 组涉及本周新增条目。

### 5. fuzzy 标题相似扫描（lenratio>=0.80 预过滤，SequenceMatcher >= 0.88，new-vs-active）+ 历史 8 对复核
- 本周新增 79 条 vs 全库 active: 0 对命中。
- 历史已研判 8 对全部 active、双向互链齐全、维持现状。

### 6. 影子条目清查（active 无 URL 条目正文含其他 active 条目 normalized URL）
- 命中候选 5（`8534a84c`、`41071ca3`、`c1484164`、`ea3fcf10`、`e742a94e`），全部为已知 carryover，**新候选 0 条**。
- many-urls 排除口径 4 条（`7f5b0c2f` 51-url、`80df7c07` 25-url、`ai-code-gen-benchmark-2026-06-09` 13-url、`946806dc` 7-url）。

### 7. 微信 4-key 同 tuple 组
- 本轮 7 组: 6 组为 active+archived 已解决对（单侧已归档，无需动作）；active+active 跨标题碰撞仍仅 `yzi1wbrv` vs `z1jgz9it`（corrupt crawl URL 案例），按 guard 继续挂起待人工（第 15 周），不 canonicalize、不合并。

### 8. 新增条目可疑 URL 扫描（static-asset / bare-domain / multi-http / URL 内 CJK）
- 0 条。

### 9. 占位标题 active
- 扫描脚本口径 0 条；人工复核 `z8jjvpnw`（title `Z8Jjvpnw`，非纯 hex 形态故脚本漏检）仍为 active、内容仍为 JS chrome/噪音，延续挂起（第 16 周）。脚本口径下轮补上 title==id-大小写不敏感分支。

### 10. 全局单向 related 扫描（active -> active）
- 1 条命中 `85e47d5f` -> `98485e87`，经核验为伪边（主题无关、双侧内容零交集），本轮已删除；修复后全库单向 related 0 条。

### 11. 新增条目 content/local_path 抽查
- 79 条全部已有 canonical `content/{id}.md`；local_path 全部有效，0 修复。

### 12. 时效归档扫描（record-only）
- 滚动 6 个月线（added_date < 2026-06-21 且 score<=3，article/x_post/blog/news）: 0 条，与上轮集合差异来自 source 字段形态口径；仅记录不动作。

## 标记待人工（延续，非本轮新增）
- `yzi1wbrv` / `z1jgz9it`（微信同 4-key 跨标题碰撞，corrupt crawl URL，第 15 周）；
- `z8jjvpnw`（占位标题，JS chrome 噪音内容，第 16 周）。

## 验证
- entries.json dict 形态、`len(entries) == total_entries == 3995`，round-trip 一致。
- schema 校验: exit 0（legacy warnings，无本轮条目错误）。
- site rebuild: 3218 卡片 / 3085 内容页，与 preflight 持平（元数据级改动，渲染 flat）。
- count 验证: worktree = HEAD = origin = 3995，ids removed 0。
