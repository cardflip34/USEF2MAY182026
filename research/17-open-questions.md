# 17 — Open questions

Things only you can answer — answerable by checking a live machine, recalling intent, or making a product call. Not by reading more code.

> **2026-05-19 update:** Codex handoff resolved several of these. Resolved items are marked **[RESOLVED]** with the answer; see [19-m4-prod-drift-update.md](19-m4-prod-drift-update.md) for the full live-fleet picture.

## 1. Operational state — what's running where right now?

- The committed [crontab.mazidex](../crontab.mazidex) reflects M3's schedule, but CLAUDE.md memory says "M4 load watchdog runs hourly not every-2-min." What's the actual cron on M4 today? On Mini? (`crontab -l` on each.)
- The LaunchAgent plist `~/Library/LaunchAgents/com.mazi.bot-manager.plist` is not in this repo. What does it contain on M4? On Mini? Memory says "Mini's instance is WRONG (pending cleanup)" — has that cleanup happened?
- Is the older Mini still running `bot_manager.py` via launchd, or only `review_server.py` + scrubs?
- **[RESOLVED]** M4 drift vs `f7174b7` = **353 tracked file changes** (166 added · 174 deleted · 10 modified · 3 renamed). M4 HEAD = `08ae6c4`. See [19 §1](19-m4-prod-drift-update.md).
- **[RESOLVED]** Prod JSON sizes on M4: `whatnot_auctions.json` = 144 MB / 31,368 rows. `whatnot_auctions_from_m3.json` = **2.7 GB** (archive). `ebay_comps.json` = **missing on M4 root**. See [19 §4](19-m4-prod-drift-update.md).
- Is `feed_refresh.sh` running as a long-running `nohup` loop on M3 right now, or only via the `*/5m` cron?
- **[RESOLVED]** `mazidex/backend` is **deleted on M4 prod**. No FastAPI router exists on M4. Port `:8090` is not in use. See [19 §2](19-m4-prod-drift-update.md).
- **[NEW]** What's running on port `9019` (`/api/decision`)? It's the only live HTTP endpoint the 9009 prototype hits. File path, framework, auth model?
- **[NEW]** `merge_captures.py` vs `merge_captures_v2.py` — both dirty on M4. Which is canonical?

## 2. Business intent — semantic ambiguity in the code

- **[RESOLVED]** **kkconsignment**: canonical rule = **not globally banned, per-show qualified**. `run_bot.py` and `bot_manager.py` are correct. Snapshot-era ban sites in `generate_feed.py:31`, `mazidex/backend/app/config.py:27`, `fix_all_photos.py:28`, `sellers.json._meta` are **stale** and should be reconciled to the canonical rule. Per-show acceptance = singles-safe shows only (reject packs, breaks, boxes, sealed, mystery, lots, giveaway-only). See [19 §1](19-m4-prod-drift-update.md).
- The `_verified` field is read at `sync_to_supabase.py:54` but written nowhere in the codebase. Is this a planned feature (write it from scrub_data.py?) or a dead key to delete?
- The "live captures" file `whatnot_auctions_live.json` is read by `generate_feed.py:3558` and rsync'd by `refresh_feed.sh`, but no script in this checkout writes it. Where does it come from — Mini-side wrapper? A previous version of `run_bot.py`? Should it survive the Postgres migration?
- Two dedup tuples for the same merge: `merge_captures.py:170` uses `(auction_number, seller, sold_date)`, inline python in `feed_refresh.sh` uses `(seller, auction_number, timestamp[:16], price)`. Which is correct? Are records being either lost or doubled?
- `feed_server.py` (`:8787`) and `review_server.py` (`:8080`) both write to data. Which is canonical? Are they both actively used by the M4 consumer apps?
- `card_prices.json` exists (15 KB) and `PriceMemory` class exists, but no `*.py` imports `PriceMemory`. Designed-for-future or dead?
- `deleted_archive.json` is 57 MB but no `*.py` references it. Manually populated? Should the Postgres migration's `deleted_archive` table backfill from it?

## 3. Scope — what's WIP vs production vs paused vs dead?

- **[RESOLVED]** `services/dedup.py`, `services/category.py`, `CardSummary`, `CardsPage` — **never wired**, and `mazidex/backend/` is deleted on M4. Confirmed orphans, safe to drop from any future revival. See [19 §3](19-m4-prod-drift-update.md).
- `qc_manager.py` (534 LOC) imports `supabase` and calls `sync_to_supabase` every N runs. Is this the canonical sync path, or superseded by the Postgres plan and you just haven't pulled the trigger to disable it?
- `master_bot.py` (2,740 LOC) — confirmed legacy per [whatnot_browser.py:1-15](../whatnot_browser.py) docstring. Safe to delete or is anything still using it?
- `chrome_optic_parallel_reference.py` (4,364 LOC) and `prizm_parallel_reference.py` (4,223 LOC) are not imported anywhere. Delete?
- `insert_grading_reference.py` (1,820 LOC) — same question.
- `prototype_video_bot.py` (456 LOC) — Phase-8 prototype. Still on the roadmap, or dead-end?
- `auto_bidder.py` (30 LOC) — stub for an auto-bidding feature, or dead?
- `alert_logic.py` (27 LOC, used only by `master_bot.py`) — dead?
- The 8 `PHASE12B*.md` command spec files — are these completed, paused, or backlog?

## 4. Credential rotation status

> **[RESOLVED PARTIALLY — UNGOOD NEWS]** Per Codex repo-evidence audit on 2026-05-19: **none of the 4 leaked credentials have been rotated**. All are still operator-blocked. The literals remain in the repo. See [19 §1 TL;DR #5](19-m4-prod-drift-update.md). **Rotation is the gating action before any public/external publication of this audit.**

- Heritage password `[REDACTED-PASSWORD]` (heritage_scraper.py:56) — **not rotated**. Rotate at Heritage Auctions.
- Gemini key in `session_recap_20260330.md:25` and `session_recap_20260402.md:155` — **not rotated**. Revoke + reissue at Google AI Studio.
- eBay PRD- creds at `ebay_pricer.py:78-79` — **not rotated**. Rotate eBay developer keys.
- `[REDACTED-BOT-EMAIL]` Whatnot bot login — password storage? Is the `whatnot_cookies.json` jar the only persistence?
- Supabase service key in your local `.env` — still active or revoked since the Postgres plan?

## 5. Consumers on M4

- **[RESOLVED]** `~/mazidex-dashboard/` @ `:8765` = FastAPI + Uvicorn with server-rendered HTML/JS. Own routes: `/sales.json`, `/audio-evidence-summary.json`, `/fleet-live.json`, `/gauges.json`, `/numbers.json`, `/gauges`, `/capture-summary.json`. FE fetches `/gauges`, `/capture-summary.json?range=...&chart=...`. **Does NOT call `mazidex/backend` `/api/stats`** (which doesn't exist anymore anyway). No reference to `CardSummary`/`CardsPage`/`dedup.py`/`category.py`. See [19 §3](19-m4-prod-drift-update.md).
- **[RESOLVED]** `~/mazi-ui-prototype/` @ `:9009` = static HTML/CSS/JS. Fetches `data/whatnot_trusted_live.json`, `data/whatnot_pending_live.json`, `data/external_comps_index.json`, `data/ebay_comps_index.json`, `data/goldin_comps.json`, `data/fanatics_comps.json`, `data/pwcc_comps.json`, `data/ebay_comps/{shardKey}.json`, plus `http://127.0.0.1:9019/api/decision`. No backend wiring of orphaned services. See [19 §3](19-m4-prod-drift-update.md).
- **[NEW]** What's on port `9019`? `/api/decision` is the only live HTTP endpoint and is undocumented in the snapshot.
- **[NEW]** Does `mazidex-dashboard`'s FastAPI server read JSON files directly, query Neon, or both? Cache.py-style reload risk at 2.7 GB data?

## 6. Migration timing + ownership

> **[RESOLVED]** Postgres migration is **partially live on Neon**, not "plan only." Owner lanes:
> - Primary: **`9009 TO NEON`**
> - Shared: **`EXTERNAL COMPS`** (comp tables), **`CAPTURE ARCHITECTURE`** (capture/image contract)
>
> Already on Neon: `auctions`, `auction_identifications`, `auction_images`, `cross_verifications`, `price_history`, `comps`, `sellers`, `active_bots`, `deleted_archive`, `scrape_progress`, `image_assets` + External Comps Phase 1 tables (`comp_sources`, `comp_import_runs`, `comp_scrub_targets/jobs/runs`, `legacy_external_transactions_staging`, `external_transactions`, `external_transaction_items`, `comp_match_candidates`).
>
> **Cutover surface = `mazi_db/` + Neon + 9009 bridge** (NOT `mazidex/backend/`). See [19 §5](19-m4-prod-drift-update.md).

Remaining migration questions:
- Unfinished work per Codex: `trusted_sales_current`, `operational_pending_sales`, External Comps Phase 1 tables in progress, "publish-ready / image-state" gate, 9009 compatibility bridge. What's the order + ETA?
- Neon tier currently running? Budget actuals?
- Dual-write window status — fully on Neon yet, or still writing to both?
- R2 vs. Cloudflare Images vs. local for the 96 GB `whatnot_cards/` — decided?

## 7. Repo / sync split

- The audit footprint is `~/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`. The parent worktree (where data lives) is `~/whatnot-sniper/`. M4's prod is `~/whatnot-sniper-m4/`. Are all three of these on the same git remote, or is M4 standalone?
- The memory mentions `USEF1` and `USEF2` — what's the two-repo split? Same content with one as backup, or split by topic (data vs code vs docs)?
- Is the parent (`~/whatnot-sniper/`) the canonical commit target, or is M4's `~/whatnot-sniper-m4/` ahead?

## 8. Smaller intent questions

- The `--reload` flag in `mazidex/backend/run.sh:5` — is the backend actually expected to be in production mode, or is `:8090` only meant for local dev and the M4 consumer apps read JSON directly?
- `192.168.1.167` in `live_ticker.py:22` (everywhere else is `.183`) — bug, or intentional second host?
- `coin_auctions.json` and `whatnot_auctions_live.json` are both empty `[]` on disk per [05-data-model.md §1.1](05-data-model.md). Expected (no captures yet), or broken?
- The `_meta.banned_excluded` list in `sellers.json` has aliases (`kkconsignement`, `kkconsigns`, `cardboard47`, `joehollywoodshow`, `krakenhits`). Are these all confirmed-bad or speculative?
- Memory says "M3 = dev". But `crontab.mazidex` runs `nightly_master_scrub.sh`, `refresh_feed.sh`, `merge_captures.py` on M3. Is M3 still doing production work, or has that fully moved to M4/Mini?
- LaunchAgent plists are not in git. Should they be (committed but gitignored locally)?
- `whatnot_auctions_pokemon.json` (5.1 MB) is separate from the main file. Long-term plan to merge, or stay separate by category?

## 9. Strategic / product

- Is the mobile app the primary goal (per CLAUDE.md "What This Is"), or has the website become the de-facto product?
- Are eBay sold comps the only "data nobody else captures", or also Whatnot live captures? The 864 K eBay rows are scraped from a public site — what's the moat there vs the Whatnot live data?
- Is the Whatnot partnership (long-term image upgrade per memory) still on the table?
- Seller sponsorships / partnerships (per memory) — any active deals affecting which sellers can or can't be banned/shown?
