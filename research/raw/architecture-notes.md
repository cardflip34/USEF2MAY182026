# Architecture audit raw notes

Read-only audit of `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`.

## Repo shape

- Flat Python repo, ~80 `.py` files at root, mostly long single-file scripts.
- Subdirs: `mazidex/backend/` (FastAPI), `ops/` (1 file), `scripts/` (3 helpers), `tools/` (OCR helper).
- Data: 100+ JSON files at root (gitignored locally per `POSTGRES_MIGRATION_PLAN.md`); images in `whatnot_cards/`.

## Process inventory

### Live capture (per-machine, multi-process)
- `bot_manager.py` — supervisor; scans Whatnot for live streams, launches `run_bot.py` subprocesses, enforces health/cap. Hard cap 10 on Mini, 2 on MacBook (`bot_manager.py:848-859`).
- `run_bot.py` — per-stream Playwright bot, DOM read + video capture + optional inline Gemini ID. Forked by `bot_manager` via `subprocess.Popen` (`bot_manager.py:634`).
- `whatnot_browser.py` — Playwright Chromium wrapper used by `run_bot.py` (`run_bot.py:38`). DOM extraction via `page.evaluate(...)` (`whatnot_browser.py:348`). Hooks `page.on("websocket", ...)` to buffer auction-related WS frames (`whatnot_browser.py:141-160`) but the WS buffer is read-only diagnostics — not the primary data path.
- `smart_capture.py` — in-process frame buffer + best-frame selector (`SmartCapture`), called from `run_bot.py:492`. Saves `proof_*.jpg` and `card_*.jpg`, OCR-verifies proof auction number (`smart_capture.py:863`).
- `whatnot_chat.py` — chat-comment side channel (optional import in `run_bot.py:42`).

### Merge / consolidation (cron, single-writer)
- `merge_captures.py` — cron every 2 min (`crontab.mazidex:*/2`); reads `captures/bot_*.jsonl`, merges into `whatnot_auctions.json`, atomic temp-then-rename write (`merge_captures.py:59,186`).
- `merge_mini_captures.py` — variant that pulls from Mini's JSON snapshot during the dashboard refresh.

### Identification (ad-hoc / nightly)
- `batch_identify.py` — sweeps `whatnot_auctions.json`, sends every unidentified entry to Gemini, writes `card_ocr`/`api_scan` back (`batch_identify.py:108-220`). Uses `fcntl.flock` on the master file (`:177`).
- `reidentify_all.py` — two-step (screen → ID) re-pass with `models/gemini-2.5-flash-lite` then `2.5-flash`, supports back-only IDs (`reidentify_all.py:158-308`).
- `batch_reader.py`, `card_reader.py`, `recover_database.py`, `rescan_unknowns.py`, `rescan_unscanned.py`, `verify_backs.py` — variants of the same idea: read JSON, call Gemini, patch JSON.
- `qc_manager.py` — quality control orchestration; uses Gemini.

### Verification / scrub
- `scrub_data.py` — Layer 1 proof OCR cross-verify (`:134`), Layer 2 price anomaly (`:399`), Layer 3 enhance unidentified (`:538`), Layer 4 detect auction types (`:708`). Gemini-backed.
- `cross_verify.py` — `CrossVerifier` class joins `whatnot_auctions.json` against `ebay_comps.json` etc to validate IDs and build `price_history` (`:857-1438`). Both importable (`from cross_verify import CrossVerifier`) and runnable standalone.
- `scrub_mutex.py` — file-lock module to prevent overlapping scrubs.
- `scrub_2026_backfill.py` — cron 10:00 daily (`crontab.mazidex`), resume-safe player backfill.
- `price_sanity_check.py` (47KB), `nightly_master_scrub.sh` — orchestrator that runs the four nightly scrubs SEQUENTIALLY with load gating (lesson learned 2026-04-18).

### Feed / serving
- `generate_feed.py` — 174KB HTML generator. Reads `whatnot_auctions.json` + `whatnot_auctions_live.json` + `ebay_comps.json` + others; emits `sold_comps_feed.html`. `main()` at `:3546`. Has a self-`fcntl.flock` on `.feed_lock` (`:20-26`).
- `feed_server.py` — tiny stdlib `HTTPServer` for approve/delete buttons (`:30-107`). Reads/writes the 2.7 GB JSON on every click (`:62,70,77,81`).
- `live_feed.py` — terminal ANSI ticker (`:1-137`), polls `whatnot_auctions.json` every 2 s.
- `live_ticker.py` — similar.
- `review_server.py`, `live_scrape.sh`, `live_loop.sh` — adjacent UIs.

### Mazidex FastAPI backend
- `mazidex/backend/app/main.py` — FastAPI app, lifespan loads cache + spawns reloader thread (`:13-20`).
- `mazidex/backend/app/cache.py` — `Snapshot` dataclass; `reload_now()` loads all JSON into memory under a lock; daemon thread reloads every `RELOAD_SECONDS` (300 default, `config.py:24`).
- `mazidex/backend/app/routers/stats.py` — single `GET /api/stats` endpoint.
- `mazidex/backend/app/services/card_loader.py` — `load_json_safe`, `dedup_by_ebay_item_id`, `pick_display_image`.
- `mazidex/backend/app/main.py:34-44` — `SafeImages` `StaticFiles` subclass refuses any request whose basename starts with `cdn_` or `product_` → enforces the CLAUDE.md image rule at the HTTP layer.
- `run.sh` launches `uvicorn app.main:app --reload` on port 8090 (or `$MAZIDEX_PORT`).
- Requirements: `fastapi 0.115.5`, `uvicorn 0.32.1`, `pydantic 2.10.2`, `httpx 0.28.0`, `apscheduler 3.11.0`.

### Scrapers (one per market source, Playwright OR requests)
- Playwright-based: `ebay_bulk_scraper.py`, `ebay_player_scraper.py`, `ebay_scraper_v2.py`, `fanatics_scraper.py`, `goldin_scraper.py`, `heritage_scraper.py`, `pwcc_scraper.py`, `pristine_scraper.py`, `lelands_scraper.py`, `myslabs_scraper.py`, `iconic_scraper.py`, `memorylane_scraper.py`, `bobs_watches_scraper.py`, `tcgplayer_scraper.py`, `starstock_scraper.py`, `comc_scraper.py`, `130point_scraper.py`, `psa_scraper.py`, `scp_scraper.py`, `alt_scraper.py`, `scrape_schedules.py`.
- HTTP/`requests`-based: `ebay_pricer.py` (`requests.post/get`, `ebay_pricer.py:23,47`), `ebay_scraper.py` (`requests.get`, `:111`), `ebay_completed_scraper.py`. Only **3** `requests.get/post` call sites across the entire repo.
- Adjacent bot infra: `bot_manager_ebay_live.py`, `bot_manager_fanatics.py`, `run_bot_ebay_live.py`, `run_bot_fanatics.py`, `fanatics_bot.py` — Fanatics-domain bots that mirror Whatnot stack.
- `whatnot_seeded_ebay_scrape.py` — uses Whatnot captures as eBay search seeds.

### Sync / cloud
- `sync_to_supabase.py` — `from supabase import create_client` (`:45`). Pushes `whatnot_auctions.json`, comps, sellers into Supabase tables. Optional/manual. The migration plan supersedes this with Neon.
- `qc_manager.py` — uses `supabase` package too (saw it in the grep).
- `export_feed.py` — exports to local SQLite (`:21,209`), JSON, CSV. Local-only.

### Scheduling / supervision (cron + launchd)
- `crontab.mazidex`:
  - `1 0 * * *` → `nightly_master_scrub.sh` (sequential scrubs with load gate)
  - `0 5 * * *` → `scrape_schedules.py`
  - `0 10 * * *` → `scrub_2026_backfill.py --all --resume`
  - `*/5 * * * *` → `watchdog.sh`
  - `*/5 * * * *` → `refresh_feed.sh` (syncs Mini → MacBook + regenerates HTML)
  - `0 2 * * 0` (Sunday 2am) → `weekly_player_refresh.sh`
  - `*/2 * * * *` → `merge_captures.py` (master JSONL merger)
  - `*/2 * * * *` → `load_watchdog.sh` (kills bots if `load > 30`)
- CLAUDE.md memory: M4 + Mini also run `bot_manager` via `~/Library/LaunchAgents/com.mazi.bot-manager.plist` (Mini's instance is wrong per "Machine Roles").
- `monitor_bots.sh`, `monitor_scraper.sh`, `overnight_dashboard.sh`, `bot_status.sh`, `bot_status_all.sh`, `bot_dashboard.sh` — shell observability.

### Ops planner
- `ops/scheduled_show_planner.py` — Whatnot show schedule scraper + ranker; produces a daily plan. CLAUDE.md memory says non-headless GUI path verified, LaunchAgent runner is the next step.

## Data files (per `POSTGRES_MIGRATION_PLAN.md:1.1`)

| file | role | written by |
|---|---|---|
| `whatnot_auctions.json` (2.7 GB) | master capture DB | `merge_captures.py` (cron), `feed_server.py`, `batch_identify.py`, `reidentify_all.py`, `scrub_data.py`, `cross_verify.py` |
| `whatnot_auctions_live.json` | live bot working set | (per CLAUDE.md, separate to prevent corruption during audits) |
| `whatnot_auctions_pokemon.json` | pokemon subset | pokemon bots |
| `coin_auctions.json` | coin subset | coin bots |
| `whatnot_auctions_mini.json` | Mini's mirror (drift) | rsync, manual |
| `ebay_comps.json` (804 MB, 864 K rows) | eBay comps source | `ebay_*_scraper.py` |
| `goldin_comps.json`, `fanatics_comps.json`, `pwcc_comps.json`, `heritage_comps.json` | other market comps | each scraper |
| `player_comps.json`, `raw_player_comps.json`, `comps_lite.json` | derived/cleaned | `merge_priority_players_into_pc.py`, etc |
| `sellers.json` | seller + banned list | `bot_manager.py`, manual |
| `active_bots.json`, `fleet_claims.json`, `daily_schedule.json` | ephemeral fleet state | bots + manager + planner |
| `captures/bot_*.jsonl` | per-bot write-ahead log | `run_bot.py:603-614` |
| `ebay_bulk_progress.json`, `fanatics_progress.json` | scraper resume state | scrapers |
| `deleted_archive.json` | soft-deleted records | scrub scripts |
| `bot_commands.json` | manager IPC inbox | user → `bot_manager.py:954` |

## External APIs / SDKs

| API | client | files | call site |
|---|---|---|---|
| Gemini (`google.genai`) | `genai.Client(api_key=...)`, model `gemini-2.5-flash` or `flash-lite` | 17 files (see grep) | `batch_identify.py:78,121`; `reidentify_all.py:164,134`; `scrub_data.py:157,201`; `run_bot.py:501,1144`; `smart_capture.py`; etc. |
| Whatnot (no official API) | Playwright headed/headless Chromium | `whatnot_browser.py:111`, `bot_manager.py:37`, `dom_recon.py`, `scrape_schedules.py`, `ops/scheduled_show_planner.py` | DOM scrape + screenshot |
| eBay Browse API | `requests` + OAuth client-credentials | `ebay_pricer.py:10-47` | `https://api.ebay.com/buy/browse/v1/item_summary/search` |
| eBay site HTML | `requests.get` + Playwright | `ebay_scraper.py:111`, `ebay_bulk_scraper.py`, `ebay_scraper_v2.py`, `ebay_player_scraper.py`, `ebay_completed_scraper.py` | scrape sold listings |
| Fanatics Live | Playwright | `fanatics_scraper.py`, `fanatics_bot.py`, `bot_manager_fanatics.py` | DOM scrape |
| Heritage Auctions | Playwright (login required) | `heritage_scraper.py:32` | DOM scrape |
| Goldin, PWCC, Pristine, Lelands, MySlabs, Iconic, MemoryLane, Bob's Watches, TCGPlayer, StarStock, COMC, 130point, PSA, SCP, Alt | Playwright | one scraper file each | DOM scrape |
| Supabase | `from supabase import create_client` | `sync_to_supabase.py:45`, `qc_manager.py` | manual sync target (legacy; superseded by Neon plan) |

No queues. No Kafka. No Redis. No RabbitMQ. No websocket server. No SQS.

Only websockets used are **incoming** from Whatnot's live stream player, captured for buffering only (`whatnot_browser.py:141-160`).

## Sync vs async boundaries

| boundary | mechanism |
|---|---|
| Bot ↔ stream | Playwright sync API + `page.on("websocket", ...)` for buffering |
| Bot ↔ Gemini | sync `client.models.generate_content(...)` (inline path in `run_bot.py:1144`, batch in `batch_identify.py:120`) |
| Bot ↔ disk | append-only JSONL via `with open(jsonl_path, "a") as f:` (`run_bot.py:613`) |
| JSONL → master JSON | cron-driven `merge_captures.py`, single writer, file lock |
| Master JSON ↔ feed | `generate_feed.py` cron-triggered every 5 min by `refresh_feed.sh` |
| Feed ↔ user | static HTML + `feed_server.py` HTTPServer (stdlib BaseHTTPRequestHandler, blocking, single-threaded) |
| Mazidex FastAPI ↔ data | in-memory `Snapshot` reloaded by background thread every 300 s; reads are lock-free (`cache.py:33-79`) |
| Mazidex HTTP | sync Pydantic endpoint; uvicorn worker; no DB |
| Bot manager ↔ bot | `subprocess.Popen` + `active_bots.json` + signal handlers; commands via `bot_commands.json` polling |
| Scraper ↔ master JSON | scraper rewrites its own `*_comps.json` atomically, then `cross_verify.py` consumes |
| Macbook ↔ Mini | rsync over SSH (`refresh_feed.sh`) every 5 min, bidirectional fleet_claims, unidirectional capture copy |

Everything is **batched cron + atomic file rewrite**. No queues, no IPC server. The only true HTTP service is the FastAPI in `mazidex/backend` and the toy `feed_server.py`.

## Process orchestration model

- `bot_manager.py` is a long-running supervisor. It:
  - Owns a scan loop (`SCAN_INTERVAL = 60`) that uses its own Playwright session to find live streams (`bot_manager.py:50`).
  - `launch_bot(url, category, ...)` → `subprocess.Popen(["python3","-u","run_bot.py", "--headless"?, "--managed", url, "--category", category], cwd=SCRIPT_DIR, env={...})` (`bot_manager.py:619-639`).
  - `launch_hunter(...)` → spawns a `run_bot.py --auto-hunt` for when scan finds nothing (`:643-670`).
  - Health check every 30 s; idle bots and stale hunters killed.
  - Ramps capacity 6 → 8 → 10 on Mini if load < 12 (`:58-62`).
  - Enforces hard cap by counting `ps -eo pid,command | grep python.*run_bot.py` (`:691-694`).
- launchd plist (per memory) auto-starts `bot_manager.py` on M4 + Mini.
- Cron handles all batch/maintenance steps (see crontab table above).
- No systemd, no supervisor, no docker, no k8s.

## Postgres migration plan summary (`POSTGRES_MIGRATION_PLAN.md`)

5 bullets:
1. **Target**: Managed Postgres on **Neon** (primary + dev branch + future logical replica), pooled via PgBouncer; images on **Cloudflare R2** (`mazi-cards` bucket); ~$21/mo all-in (`POSTGRES_MIGRATION_PLAN.md:101-115, 645-655`).
2. **Schema**: 9 first-cut tables — `auctions`, `auction_identifications`, `auction_images` (with `image_role` enum incl. `cdn` excluded from feed via partial index), `cross_verifications`, `price_history`, `comps` (with `tsvector` + `pg_trgm` full-text), `sellers`, `active_bots` (UNLOGGED), `deleted_archive`, `scrape_progress`. Hot fields normalised; `raw`/`capture_quality`/`indicators` stay JSONB (`:132-356, 363-369`).
3. **DAL**: New `mazi_db/` package (`connection.py` with `psycopg_pool`, `models/auctions.py`, `models/comps.py`, …, `legacy/json_shim.py` for back-compat) so the 24+ scripts that touch `whatnot_auctions.json` can be migrated incrementally (`:374-449`).
4. **Phased rollout, 8 phases, zero downtime**: Phase 0 git init → Phase 1 schema/DAL → Phase 2 backfill sellers/comps via `COPY` → Phase 3 backfill auctions on Mini (not 8 GB MacBook) with `ijson` streaming → Phase 4 images → R2 with resumable hash key → Phase 5 dual-write `MAZI_DUAL_WRITE=1` for 7 days + nightly diff → Phase 6 flip reads via `MAZI_READ_FROM_DB=1` → Phase 7 cut JSON writes, retire `merge_captures.py` → Phase 8 cleanup + optional pgvector (`:499-577`).
5. **Multi-machine**: every Mac talks to one Neon pooled endpoint; retire `merge_mini_captures.py`, rsync, and `whatnot_auctions_mini.json`; risky operations use Neon branches per scrub (`:476-495, 626-641`).

Deliberate non-goals: no Kafka, no Redis, no GraphQL, no microservices, no ML/embeddings, no rewrite of `generate_feed.py` until post-flip (`:690-700`).

## Flow gaps / open questions

1. `whatnot_auctions_live.json` — CLAUDE.md says bots write here separately, but `run_bot.py:59` shows `AUCTIONS_FILE = "whatnot_auctions.json"` as the live in-memory target, and the per-bot JSONL is the actual write path. `whatnot_auctions_live.json` is read by `generate_feed.py:3558` and synced by `feed_refresh.sh`. Open question: who writes `whatnot_auctions_live.json` now? Likely a Mini-side path; not visible in this worktree.
2. The DOM bot reads via `page.evaluate()` (`whatnot_browser.py:348`) but also hooks WebSocket frames (`:141-160`). The WS buffer is exposed via `get_websocket_messages()` (`:925`) but I didn't see it consumed by `run_bot.py` — it looks diagnostic only.
3. Live feed merge in `feed_refresh.sh` uses a different dedup key than `merge_captures.py` — it keys on `(seller, auction_number, timestamp[:16], price)` (`feed_refresh.sh` inline python) while `merge_captures.py:170-174` keys on `(auction_number, seller, sold_date)`. Slight inconsistency.
4. `qc_manager.py` imports `supabase` but isn't on the cron — verify if it's still active or dead code (Phase 8 cleanup candidate).
