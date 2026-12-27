# Dedup Report · 2026-12-28 (weekly-maintain-dedup)

## Overview
- Entry count: 4086 -> 4086 (unchanged; count invariant held)
- Window: 607 entries added after 2026-11-23 (last dedup report)
- Display cards 3311 -> 3309 (-2), content pages 3178 -> 3176 (-2): both archived shadows had their own content pages, twins have theirs — expected delta
- Schema: 0 errors; 50+ legacy short-summary_zh warnings pre-existing, none from this run

## Actions
1. Archived 2 true cross-language shadows (status=archived, updated_date=2026-12-28, bidirectional related, no score absorb since twin scores >= shadow):
   - 8534a84c "Gemini 3 Flash" (zh, score 3) -> twin gemini_3_flash_cli_2026_001 (score 4): shadow body is a zh rendition of the twin's developers.googleblog article, 原文链接 = twin URL.
   - e742a94e "LLM长期记忆问题：Agent Memory 架构设计地图" (zh, score 3) -> twin 46f8b60a (score 3): zh analysis of the twin's @chrysb tweet, 原文链接 = twin URL.
2. Removed 2 spurious one-way related edges (zero cross-refs verified in all four content files; forward links came with 12-27 intake):
   - 7eda8d79 -> f5126417 (removed)
   - 3d9febab -> f5126417 (removed)

## Scan results (no action)
- Same-URL active groups (normalized key, full history): 0
- Same-title groups with a no-URL side: 0
- Shadow sweep candidates: 5 -> 2 archived (above); 41071ca3 / c1484164 are multi-topic AI 影响力日报 digest files citing 5 twins each -> excluded per digest rule; ea3fcf10 ambiguous (body anchors a different amitiitbhu URL than its 原文链接 augmentcode field) -> left for review, no guess
- New-since-window same-title/URL collisions: 0

## Carryovers
- yzi1wbrv/z1jgz9it WeChat canonical-collision pair: untouched (guard)
- ea3fcf10 URL ambiguity: review candidate

Count validated locally at apply time (round-trip 4086/4086).
