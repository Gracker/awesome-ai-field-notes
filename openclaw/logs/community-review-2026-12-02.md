# AAIF Community Review — 2026-12-02

Mode: community-review (weekly maintenance). Pre-run gate: status=ready, worktree=HEAD=origin=3636.

## Scans (all active entries, 2938)

- Placeholder titles: 1 carryover (`z8jjvpnw`, JS-chrome crawl noise) — kept flagged, no grounded repair.
- Same-URL active groups (normalized key + www fold, path+query preserved): 0.
- Same-title active groups: 10 — all distinct-URL source pairs (original vs commentary/translation), all bidirectionally linked, no new members since 2026-11-30 dedup.
- local_path audit: 16 flag-only carryovers (12 missing targets, 1 wrong pointer `497a0691`→`openclaw/README.md`, 3 vault-era absolute paths) — none has the entry's own content file, so no grounding for repair; left unchanged.
- URL issues: 28 — bare-homepage carryovers mostly adjudicated in prior runs as intentional product/homepage entries; 3 static-asset URLs are intentional (conference slides PDF, paper PDF, GitHub preprint blob).
- One-way related links: 0.
- Window since 2026-11-30: 18 new entries, 0 URL/title collisions vs full history.
- Stale-link sweep (632 recent active URLs, added >= 2026-11-01): 9 flagged by curl HEAD → re-verified with browser GET: 7 alive (HEAD/bot-wall artifacts: dealroom, HN, cloudflare blog, exotext, blog.google, uber 406, googleblog 204), 1 intentional 404 (`1f0a7883` — the entry documents microsoft/onnxruntime vanishing from GitHub; dead link IS the story), 1 repaired below.

## Repairs applied (4 URL fixes + 1 bidirectional related pair, count-neutral)

1. `cvqqsf6n` `https://huhuhang.com` -> `https://sspai.com/post/91860` — content file is a 少数派 crawl (title matches exactly); author homepage was the truncated artifact.
2. `jyt3fx2b` `https://53ai.com` -> `https://hub.baai.ac.cn/view/39915` — exact-title match for the 云栖大会 roundtable piece.
3. `antautomd` `https://www.anthropic.com` -> `https://claude.com/blog/auto-mode-default-in-claude-code` — content file is the Chinese translation of the Anthropic auto-mode announcement; canonical twin `15e161b5` already held the URL. Both entries kept active (distinct-language perspective rule) with bidirectional `related`.
4. `394d8279` Tencent Hy4 URL + trailing slash — canonical form confirmed by exact-URL fetch of the full page (www.tencent.com serves 567 to curl/bot traffic on both forms; page itself is alive).

Repaired entries stamped `updated_date: 2026-12-02`.

## Validation

- `scripts/validate-schema.py`: exit 0 (legacy warnings only, pre-existing).
- Entry count: 3636 -> 3636 (worktree == `total_entries` field; no ids removed).
- Site: `generate-site.py` OK — cards 2860 -> 2859, pages 2735 -> 2734. Delta = render-time same-URL collapse of the new `antautomd`/`15e161b5` canonical pair (documented generator behavior; entry count is the only hard invariant).
- Round-trip verified: all 4 new URLs present after reload; `related` bidirectional.

## Carryovers for next runs

- `z8jjvpnw` placeholder title; `m56axp0a`-style bare crawl URLs `m56axpoa` (`api.openai.com`), `p8k8rfur` (`claude.com`) lack content grounding for the real article URL — flagged, not guessed.
- 16 local_path flag-only entries (no grounding).
- 129 active entries without content files (content-fetcher scope).
