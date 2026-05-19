# 00 — Overview (read this first)

Synthesis of the Mazi / whatnot-sniper audit at commit `f7174b7 Initial snapshot before Postgres migration`. Worktree: `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`.

> **⚠️ READ [19-m4-prod-drift-update.md](19-m4-prod-drift-update.md) ALONGSIDE THIS FILE.**
>
> A 2026-05-19 handoff from Codex revealed M4 prod has drifted **353 file changes** past the snapshot:
> - `mazidex/backend/` is **deleted** on M4. The FastAPI sections (02, 04, 07, 08) document code that no longer ships.
> - `mazi_db/` exists and the Postgres migration is **partially live on Neon** — 19+ tables already applied.
> - **kkconsignment is per-show qualified, not banned** — the snapshot files banning it are stale.
> - `whatnot_auctions_from_m3.json` on M4 = **2.7 GB** (an archive). The live `whatnot_auctions.json` is 144 MB / 31,368 rows.
> - **None of the 4 leaked credentials have been rotated** as of 2026-05-19 per repo evidence.
>
> The findings below mostly hold. The architecture diagrams do not — see file 19.

## What this is

A solo-founder data product: bots watch Whatnot live card auctions, capture images + metadata, AI-identify each card, cross-verify against an 864K-row eBay comps DB, and render a sold-comps HTML feed (plus a FastAPI cache backing two M4-hosted web apps). End goal: a mobile sold-comps app powered by data nobody else captures.

## The stack

- **Bots**: Playwright Chromium + DOM scraping ([run_bot.py](../run_bot.py) 2,830 LOC, [whatnot_browser.py](../whatnot_browser.py) 1,184 LOC, [smart_capture.py](../smart_capture.py) 1,701 LOC)
- **Orchestration**: [bot_manager.py](../bot_manager.py) 1,084 LOC, launchd, cron, ~46 shell scripts
- **Scrapers**: 22+ Playwright scrapers (eBay, Goldin, Fanatics, Heritage, PWCC, etc.) + 1 selenium fossil
- **Scrub / ID**: Gemini Vision (`gemini-2.5-flash` + `flash-lite`), [scrub_data.py](../scrub_data.py), [cross_verify.py](../cross_verify.py) 1,504 LOC, [batch_identify.py](../batch_identify.py), [card_id_prompts.py](../card_id_prompts.py) v7
- **Feed**: [generate_feed.py](../generate_feed.py) 3,970 LOC f-string mega-template → `sold_comps_feed.html`
- **Backend**: FastAPI at [mazidex/backend/](../mazidex/backend) ~360 LOC, 2 GET endpoints + image mount on `:8090`
- **Storage**: 2.7 GB `whatnot_auctions.json`, 804 MB `ebay_comps.json`, 96 GB images — all JSON files, no DB
- **Deploy**: `rsync -avz` over SSH across 3 Macs (M3 dev, M4 Mini bots, older Mini scrubs). No Docker, no CI, no cloud.

## How it actually works

- Bots on M4 (max ~6-10) open Whatnot streams via Playwright, read DOM, capture video frames into a buffer ([smart_capture.py:143](../smart_capture.py)).
- On auction settle: bot writes `card_*.jpg` + `proof_*.jpg` to `whatnot_cards/`, appends entry to `captures/bot_<pid>.jsonl` ([run_bot.py:613](../run_bot.py)).
- Cron `*/2m` runs `merge_captures.py` — the single-writer pattern atomically rewrites the 2.7 GB master JSON ([merge_captures.py:186](../merge_captures.py)).
- Gemini identification: opt-in inline ([run_bot.py:963](../run_bot.py)) or batch via [batch_identify.py](../batch_identify.py) / [reidentify_all.py](../reidentify_all.py) → fills `card_ocr` + `api_scan` v7 blobs.
- Nightly `scrub_data.py` runs a 6-layer cross-verify (proof OCR vs logged price/auction#/buyer/seller + Gemini ID); `cross_verify.py` joins to eBay/Goldin/Fanatics comps and writes a `price_history[]` array per entry.
- Cron `*/5m` runs `refresh_feed.sh`: rsync ↔ Mini, then `generate_feed.py` rewrites the static HTML feed. All filtering/sorting is client-side JS over an inlined `CARDS` blob.
- FastAPI ([mazidex/backend/app/cache.py:65](../mazidex/backend/app/cache.py)) reads the same JSONs into memory every 300 s; serves `GET /api/stats`, `GET /api/health`, and `/images/*` with a `cdn_`/`product_` 404 guard.
- Consumers on M4 (`~/mazidex-dashboard/` port 8765, `~/mazi-ui-prototype/` port 9009) read the same files (or the API) — **these repos are NOT in this worktree**.

## Top 5 risks (severity-ordered)

1. **[CRIT] 4 secrets committed to git.** Heritage password `[REDACTED-PASSWORD]` at [heritage_scraper.py:56](../heritage_scraper.py); Gemini API key in [session_recap_20260330.md:25](../session_recap_20260330.md) and [session_recap_20260402.md:155](../session_recap_20260402.md); eBay PRD- production creds at [ebay_pricer.py:78-79](../ebay_pricer.py). See [09-auth-and-security.md §3.1](09-auth-and-security.md).
2. **[HIGH] XSS in the generated feed.** Seller names, titles, URLs are attacker-controlled at source (a malicious Whatnot seller could pick a username payload), interpolated into `innerHTML` template literals with zero escaping; `json.dumps` not script-safe. The feed is opened locally + served on LAN/Tailscale, and JS would have access to localhost `feed_server.py:8787`'s `/delete`. See [09-auth-and-security.md §5.4](09-auth-and-security.md).
3. **[HIGH] No-tests + no-structured-logging blackbox.** Zero pytest tests, zero `import logging`, 1,500+ raw `print()` calls, 49 bare `except:`, ~390 `except Exception: pass` pairs (27 in run_bot.py alone). Real failures hide. See [13-tests-and-quality.md](13-tests-and-quality.md) and [14-tech-debt.md §6](14-tech-debt.md).
4. **[HIGH] JSON-corruption / no-atomic-write pattern.** Exactly one atomic helper exists ([merge_captures.py:59](../merge_captures.py)). 68 other `json.dump` sites rewrite shared files non-atomically; `feed_server.py` rewrites the 2.7 GB master per button click; rsync bidirectional mirror propagates deletes within 5 min. Daily backup is on the same disk. See [12-infrastructure.md §8](12-infrastructure.md), [14-tech-debt.md §3](14-tech-debt.md).
5. **[HIGH] `review_server.py` accepts unauthenticated 5000-comp bulk delete from `0.0.0.0:8080`.** Allowlist + size cap mitigate but the LAN/Tailscale surface is wide open. CORS `*` on both write servers. See [09-auth-and-security.md §5.5](09-auth-and-security.md).

## Top 5 things worth changing

1. **Rotate the 4 leaked creds today.** Replace inline literals with `os.environ.get(...)` + fail-fast. Decide separately on `git filter-repo` history rewrite (rotation is the actual mitigation).
2. **Pin top-level deps + add `.env.example`.** Convert [m4_mini_bootstrap.sh:24-43](../m4_mini_bootstrap.sh) into a real top-level `requirements.txt`, drop 5 declared-never-imported deps (`apscheduler`, `httpx`, `lxml`, `python-dotenv`, `postgrest`), add 5 imported-never-declared (`pytesseract`, `pyautogui`, `Quartz`, `supabase`, `selenium` if keeping). See [10-dependencies.md §6](10-dependencies.md).
3. **Reconcile the 6-place banned-seller drift.** `kkconsignment` is banned in 4 places, unbanned in 2; CLAUDE.md says "unbanned per-show 2026-04-27". Pick one source of truth. See [05-data-model.md §7.5](05-data-model.md).
4. **Escape user content in `generate_feed.py`** before it lands in `innerHTML`/`href=`. Use `html.escape` on titles/sellers/URLs and a script-safe JSON serializer for the `CARDS` blob.
5. **Add a thin pytest harness** around the 3 flows in [06-data-flows.md](06-data-flows.md) (capture → merge, identify → scrub, load → render). Even 20 tests would cover regressions on the highest-traffic paths.

## Top 3 things the friend got right

1. **CDN-image rule defended in 4 layers.** The "never display CDN images" rule is enforced at the bot, the feed loader, the mazidex service layer, AND the HTTP static-file mount that returns 404 for `cdn_*`/`product_*` ([mazidex/backend/app/main.py:34-44](../mazidex/backend/app/main.py)). The only CLAUDE.md rule with zero drift. See [05-data-model.md §7.4](05-data-model.md).
2. **Single-writer cron pattern via `merge_captures.py`.** Bots append-only to per-PID JSONL; a single cron process owns the master rewrite with file lock + temp-rename atomic write ([merge_captures.py:36-72](../merge_captures.py)). This is the right pattern for the workload and was a real fix for April 2026 corruption.
3. **POSTGRES_MIGRATION_PLAN.md is unusually thorough.** 705 lines, 9-table schema with partial indexes that *enforce CLAUDE.md rules at the DB layer* (CDN excluded from `auction_images_displayable`; OBO excluded from `comps_verified_prices`), 8-phase zero-downtime cutover with dual-write window + reversible read flag, named the right risk surfaces (24 scripts touching master JSON, Mini-only auctions backfill for OOM). See [05-data-model.md §6](05-data-model.md).
