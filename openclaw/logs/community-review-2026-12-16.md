# AAIF Community Review — 2026-12-16

Mode: community-review (weekly maintenance). Pre-run gate: status=ready, worktree=HEAD=origin=3921 (c1bdb15).

## Scans (all active entries, 3222)

- Placeholder titles (`^[0-9a-fA-F]{6,12}$`, title==id ci, empty, <4 chars): 1 carryover only (`z8jjvpnw`, JS-chrome crawl noise) — kept flagged. `448a56e6` title `ty 1.0` verified legitimate (Astral's type checker; Simon Willison's actual post title).
- Same-URL active groups (normalized key) + www/apex fold (host sans www + full path+query): 0 / 0.
- Same-title active groups: 12 — all distinct-URL source pairs, all bidirectionally linked, no new members since 2026-12-14 dedup. One-way related links: 0.
- WeChat canonical cross-title: `yzi1wbrv`/`z1jgz9it` carry (week 15). The 16 short-form `/s/<token>` URLs are distinct articles, not a collision (empty 4-key is a scan artifact of that URL form).
- local_path audit (3222): 131 missing targets = entries without content files whose pointer already targets their own future `content/{id}.md` (correct fetcher target, not repairable); 1 wrong pointer (`497a0691` -> `openclaw/README.md`), 5 vault-era absolute paths, 9 non-own discovery/manual paths — none has its own content file, so no grounding; unchanged.
- Missing content: 137 active (136 score-3, 1 score-2); 0 at score>=4, so content-fetcher queue is empty.
- Suspicious URLs: 0 static-asset, 0 multi-http, 0 CJK/invalid; 23 bare-homepage carryovers (only recent one `66d8794a` openface.co, adjudicated intentional 12-14).
- Score<3 active (invisible cards): 4 legacy (`hermex_001`, `fcc95ff2`, `ef03c3bd`, `50fdf1ad`) — editorial call, unchanged. score-pending: 39 legacy (June), unchanged.
- Recent window added >= 2026-12-02: 285 entries, all active, 0 score<3, 0 duplicate summaries/one-liners, 8 score-3 without content (below fetch threshold).
- Stale-link sweep (285 recent URLs, curl HEAD + browser UA): 6 non-2xx/3xx -> GET re-verified: 3 alive (HN 405 HEAD artifact, GitHub PDF 429 transient, Salesforce HEAD 500 -> GET 200), 2 bot-walls (zhihu 403, LessWrong Vercel checkpoint 429). 1 real redirect defect: `e2ce864f` (binary.ninja HDCP) -> 301 to blog index — repaired below.
- **Frontmatter-dump summary cluster (new finding):** 28 active entries from the 2026-06-23 import carry raw YAML frontmatter of the source note as `summary_zh` AND `one_liner` (e.g. `--- id: f7612873 title: ... source: ...`), `summary_en` empty. Cards rendered this verbatim. 14 repaired from each entry's own content file (author-written `summary_zh`/`description` in the file frontmatter, or the note's own Chinese lead paragraph under 摘要/中文导读/中文正文/研究背景/核心要点); 14 have no summary anywhere (fetch-failed bodies, crawl noise, English-only) and stay flagged: 3a7c3b27 88522d6077 kgj14wcx mckwifwe 9dc05bac tr-xhkl- 5870a0c3 4abfo505 6e1u2aox 2nr4s3iv 230879f0 zo5tepps 4jv028mx f8f64796ed.
- Observation (no change): 333 active `summary_en` end in `....` (intake drafting style, not the 900-char truncation — 0 entries at 903 chars); 30 legacy paper entries (2026-07..11) have `summary_en` cut mid-word at exactly 900 chars (pre-ellipsis truncation path) — candidates for a dedicated abstract re-fetch pass.

## Repairs applied (31 entries, count-neutral; all stamped `updated_date: 2026-12-16`)

1. `e2ce864f` URL `https://blog.binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html` -> `https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html`. Old host 301s to the blog index; new URL 200 with matching title (37 HDCP mentions); the entry's own content file already recorded the canonical host. Content 原文链接 line aligned.
2. arXiv `source.author` + `source.original_date` backfill for 5 entries whose intake wrote `(see source)`: a4e36b23 (2612.02442, 15 authors), ebc711ec (2612.02428, 42), 4387ab13 (2611.41901, 13), 03df1e7f (2612.02431, 16), cca8d6eb (2612.02332, 17). Metadata from arXiv abs pages (opencli/export API returned HTTP 429 — curl fallback per skill rule); author lists capped at 6 + et al.; content 作者/日期 lines filled.
3. `9bb58167` `source.author` -> `Andrew Sutherland` (grounded in own content file).
4. `source.original_date` filled for 11 recent entries whose own content file carries a `**日期**`/`**Date**` line but intake left null: 68bf163b 225bb71a ff364cd0 c6f5cb26 e0a9ecab eeb27ea3 10e893e2 1047b275 5dd52930 babec620. (`66d8794a` excluded: its date line is the fetch timestamp.) Generator uses original_date before added_date, so cards now show publication instead of intake dates.
5. Frontmatter-dump repair x14: f7612873 klbtvlqs 9cbi80c7 efaw158d efe9888a abea8210 32228d71 2b7120ec nha3a46y aefa6b15 2e8c5f3a 4f22ba83 7i0onjqt ad4e5293 — `summary_zh` 67-291 chars (6 are 67-99 chars, below the 100 guideline but clean and complete), `one_liner` regenerated from the file's own one_liner or the summary's first sentence (<=140); 32228d71 also gained `summary_en` + `language: both` from its file frontmatter.

## Pre-run untracked content preserved

5 untracked `content/*.md` (714dc2c9 76a35466 90205e03 b244e1b4 b61d9476) are the arXiv pages for the 5 entries published by site-rebuild c1bdb15 (3916->3921); all referenced, active, score 4, non-empty, `local_path` correct — committed with this run.

## Validation

- `scripts/validate-schema.py`: exit 0, 0 errors, 70 warnings (legacy summary_zh 过短, unchanged).
- Entry count: 3921 -> 3921 (worktree == `total_entries`; no ids removed).
- Site: `generate-site.py` OK — cards 3144 -> 3144, pages 3011 -> 3011 (metadata-only fixes are render-flat).
- Round-trip verified after reload: all 31 entries carry the new values; 0 of the 14 repaired summaries still start with `---`/flag as placeholder; `dist/entry/<id>/index.html` renders the new text for sampled ids with 0 frontmatter-dump hits.

## Carryovers for next runs

- 14 frontmatter-dump summaries without any grounded text (list above) — need a content-fetcher/summary pass or archival decision.
- `z8jjvpnw` placeholder title; `yzi1wbrv`/`z1jgz9it` WeChat cross-title carry; bare crawl URLs `m56axpoa` (api.openai.com), `p8k8rfur` (claude.com) still lack content grounding.
- 16 non-own local_path flag-only entries (no own content file); 153 active no-URL June-import entries (127 with both summaries empty) remain dedup-sweep scope.
- 30 legacy `summary_en` truncated mid-word at 900 chars; 333 `....` tails (style).
