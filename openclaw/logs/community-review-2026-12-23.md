# AAIF Community Review — 2026-12-23

Mode: community-review (weekly maintenance). Pre-run gate: status=ready, worktree=HEAD=origin=4031 (efbf91e). GitHub Issues: 0 open (`new-entry` / `correction` queues empty).

## Scans (all active entries, 3332)

- Placeholder titles (hex / title==id ci / alnum-idlike / empty / <4 chars): 1 carryover only (`z8jjvpnw`, JS-chrome crawl noise) — kept flagged.
- Same-URL active groups (normalized key + www/apex fold): 0 / 0.
- Same-title active groups: 11 — 10 are distinct-URL source pairs, bidirectionally linked; **1 new shadow** `94e3138a` (2026-06-07, no URL, uncategorized, empty summaries) vs `c3434955` (2026-12-21, x.com/jolestar, agents, summaries) — resolved below. One-way related links: 0.
- WeChat canonical cross-title: `yzi1wbrv`/`z1jgz9it` carry (week 16). 23 bare-homepage URL carryovers, none new.
- local_path audit: 3180 exact `content/{id}.md`; 12 missing + 1 wrong pointer (`497a0691`) + 3 vault-era absolute paths — none has its own content file (no grounding), unchanged.
- Missing content: 137 active (136 score-3, 1 score-2); 0 at score>=4 → content-fetcher queue empty.
- Score<3 active: 4 legacy (unchanged). score-pending: 39 legacy.
- Window added >= 2026-12-16: 110 entries, all active, 60 five-star / 33 four / 17 three; 0 URL collisions vs full history, 0 score<3, 0 missing content, 0 placeholder summaries, all `one_liner_author: openclaw`, zh lengths in range, local_path all own.
- Stale-link sweep (110 window URLs, curl HEAD + browser UA): 110/110 2xx; one benign apex->www redirect (`ef952c73` seangoedecke.com -> www.seangoedecke.com, same article) left as is.
- **Spaceless `summary_en` cluster (new finding):** 14 active entries, all added 2026-12-19 (digest-grounded evening intake), had `summary_en` saved with every space stripped and cut at 900 chars ("CoolFill(HUST,Dec17)studiesafanlessM4MacBookAir..."), unreadable on cards/pages. Each entry's own content page carries the same text properly spaced under `## Summary (EN)`.
- **Mis-assigned summary (new finding):** `f548c566` "Why We're Building Muse" (x.com/alexandr_wang, 2026-09-25, added 2026-09-28) carried the summary_zh/summary_en/one_liner AND content page of `a278a014` (Zitron, AI Debt Part 2) — surfaced via a duplicate-one_liner group. No other entry in the 2026-09-28 batch mentions Muse, so it is a one-off mis-assignment, not an index shift.
- Frontmatter-dump summaries: 14 carryovers from 2026-12-16; this pass read the content bodies more fully and found usable prose in 12 (English-only bodies, `## 背景` / `## English` / `## 英文原文` leads, bilingual EN/ZH sections) that the previous heading list missed.
- Observation (corrected diagnosis): 328 active `summary_en` end in `....`, 265 of them at 750-901 chars — that is `clean_text(max_len=900)`'s sentence-boundary truncation artifact (sentence period + appended `...`), not intake drafting style as reported on 12-16. 99 active entries sit at >=895 chars. Cosmetic: 69 active zh summaries carry no CJK<->Latin spaces (14 in window) — legacy intake style, not a defect.

## Repairs applied (38 entries touched; count-neutral; all stamped `updated_date: 2026-12-23`)

1. `f548c566` Muse — summaries rewritten from the vault source snapshot `技术文章/source/rss-snapshot/2026-09-28-Alexandr-Wang-Why-I-m-Building-Muse.md` (same URL/date): summary_zh 241 chars, summary_en 799, one_liner 53; `content/f548c566.md` rewritten (摘要 / English Summary / 为什么值得关注 / 原文摘录 / 信息源) with the mis-assignment noted. No Zitron text remains except that note.
2. Shadow archive `94e3138a` -> `archived`, `related` linked both ways with `c3434955`; scores equal (3/3), nothing to absorb. Verified same article: shadow body is the first-person holon/gh/review-comments text that `c3434955`'s digest summarises. The shadow's 1,890-char complete article body was appended to `content/c3434955.md` under 原文全文 so the text stays rendered. Expected render effect: -1 page for the archived shadow (its twin has its own page).
3. `source.original_date` filled for 9 window entries from each content page's own Published/Date line: 2e0337bf bc6eb8d3 8981651b -> 2026-12-14; b3a27f20 -> 2026-10-23; 84bd21d0 ea78c981 f04c8495 9e0f7494 363e2c2b -> 2026-12-17. (9 X-bookmark entries from 12-20 have no original date in content; left null.)
4. Spaceless `summary_en` x14 — c95f4427 20b5bffd 1f88cf63 309c95dc 6f16eb4e e102c1bc 7435a95f 06520200 9a3a7634 c57a31df e7101678 031f99cf eaeb83f3 f7cfa3a8 — rebuilt from the own content page's `## Summary (EN)` section (quotes normalised to ASCII, em-dash -> space/hyphen, then `clean_text(max_len=900)`); 284-900 chars, all spaced; longest-common-prefix check vs the old text >= 100 chars for every entry (same text, now readable).
5. Frontmatter-dump repair x12 — 3a7c3b27 88522d6077 kgj14wcx mckwifwe 9dc05bac 5870a0c3 4abfo505 6e1u2aox 230879f0 zo5tepps 4jv028mx f8f64796ed — summary_zh 172-289 chars grounded in each entry's own content body (probe check: >=2 distinctive tokens from the summary present in the content), one_liner regenerated (<=140); 6 English-only bodies also gained `summary_en` + `language: both`; `source.author` filled from content frontmatter/byline (karpathy, Teddy Riker, Android Developers Blog, Juli Clover, JetBrains, VincentLogic, Vitalik Buterin, 陈小天, nebula gg, 恋猫de小郭, Sam Henri Gold); `source.original_date` filled where the content carries a publication date (3a7c3b27 2026-02-12, kgj14wcx/mckwifwe/9dc05bac 2026-04-16, 5870a0c3 2026-04-06, 4abfo505 2026-04-02 from the permalink path, 230879f0 2026-04-28, 4jv028mx 2026-02-26).

## Validation

- `scripts/validate-schema.py`: exit 0, 0 errors, 70 warnings (legacy summary_zh 过短, unchanged).
- Entry count: 4031 -> 4031 (worktree == `total_entries` == HEAD == origin/main; no ids removed). Active 3332 -> 3331 (1 archived), archived 660 -> 661.
- Site: `generate-site.py` OK — cards 3254 -> 3256, pages 3121 -> 3123 (+3 formerly hidden frontmatter-dump cards became displayable, -1 archived shadow). `is_displayable_entry()` suppresses cards with placeholder summaries, which is why repairs raised the card count.
- Round-trip verified after reload: all 38 entries carry the new values; 0 active summaries start with `---`; 0 spaceless `summary_en` remain; `dist/entry/<id>/index.html` renders the new text for every repaired id (12 fm + 14 sl + Muse), `dist/entry/94e3138a/` is gone as expected, `dist/entry/c3434955/` carries the appended article body.
- Push: committed and pushed to origin/main (see commit below); remote `data/entries.json` count verified 4031 after push.

## Carryovers for next runs

- 2 frontmatter-dump summaries without grounded text: `tr-xhkl-` (CAPTCHA/环境异常 crawl noise), `2nr4s3iv` (content file is an unrelated eSIM digest table — crawl mismatch; needs a re-fetch or archival decision).
- `z8jjvpnw` placeholder title; `yzi1wbrv`/`z1jgz9it` WeChat cross-title carry; bare crawl URLs `m56axpoa`, `p8k8rfur` still lack content grounding.
- 99 active `summary_en` at >=895 chars (clean_text 900-cap truncation; `....` tails) — candidates for a dedicated abstract re-condensation pass. 69 active zh summaries without CJK<->Latin spacing (cosmetic).
- 16 non-own local_path flag-only entries; 153 active no-URL June-import entries remain dedup-sweep scope.
