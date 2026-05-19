# Backend audit — raw notes

## Part A: FastAPI backend (mazidex/backend/)

### Tree
```
mazidex/backend/
├── requirements.txt
├── run.sh
└── app/
    ├── __init__.py (empty)
    ├── main.py        (53 LOC)
    ├── cache.py       (80 LOC)
    ├── config.py      (27 LOC)
    ├── routers/
    │   ├── __init__.py (empty)
    │   └── stats.py   (58 LOC)
    ├── services/
    │   ├── __init__.py (empty)
    │   ├── card_loader.py (60 LOC)
    │   ├── category.py    (39 LOC)
    │   └── dedup.py       (61 LOC)
    └── schemas/
        ├── __init__.py (empty)
        └── responses.py (44 LOC)
```
Total: 262 LOC across all .py files. Strict scope: a single read-only stats endpoint plus static image serving.

### requirements.txt (full)
```
fastapi==0.115.5
uvicorn[standard]==0.32.1
pydantic==2.10.2
httpx==0.28.0
apscheduler==3.11.0
```
apscheduler is **declared but not imported anywhere** — the actual cache reloader is a hand-rolled `threading.Thread` daemon (`cache.py:65-79`). httpx is also not imported in any `app/*.py` file — likely intended for future outbound calls.

### main.py (full)
- Line 12-21: `@asynccontextmanager async def lifespan(app)` — loads cache synchronously, prints loaded counts, starts background reloader, then yields.
- Line 24: `app = FastAPI(title="MaziDex API", lifespan=lifespan)`
- Lines 26-31: CORS middleware. `allow_origins=["*"]`, `allow_methods=["GET"]`, comment "tighten later". No auth middleware. No request logging.
- Lines 34-40: `class SafeImages(StaticFiles)` — overrides `get_response` to return 404 if basename starts with `cdn_` or `product_`. Enforces the CLAUDE.md image-source rule at the HTTP layer.
- Lines 43-44: `app.mount("/images", SafeImages(directory=str(config.IMAGES_ROOT)), name="images")` — only if `IMAGES_ROOT` exists.
- Line 46: `app.include_router(stats.router, prefix="/api")` — single router mounted.
- Lines 49-52: `@app.get("/api/health")` — inline endpoint returning `{"status": "ok", "loaded_at": s.loaded_at}`.

### Router layout
Only one router file: `app/routers/stats.py`. Defines exactly one endpoint:
- `GET /api/stats` → `StatsResponse` (lines 17-58)

It pulls from `cache.get()` only (line 19). No DB, no external calls. Computes:
- ebay total_value + avg (filters out 0)
- 2026 sales count + volume (prefix match on `sold_date`)
- "daily_high" = max Whatnot sold_price on most recent `sold_date`
- total_records = sum of 6 list lengths

`/api/health` is inline on `main.py:49-52`, not in routers/.

### Services
**card_loader.py** (60 LOC):
- `load_json_safe(path: Path) -> list | dict | None` — open + json.load with try/except for `(json.JSONDecodeError, OSError)`. Returns None on failure. Handles concurrent-write races (bots write the same JSONs).
- `dedup_by_ebay_item_id(entries: list[dict]) -> list[dict]` — regex `/itm/(\d+)` extraction from `url`, keeps first seen.
- `valid_image_path(path, images_root) -> bool` — rejects `cdn_`/`product_` basenames, requires file exists and `>1024` bytes.
- `pick_display_image(entry, images_root) -> str` — preference order: card_images (skip proof_/cdn_) → proof_images → "". Enforces CLAUDE.md display-image rule.

**dedup.py** (61 LOC) — header note: "Ported from generate_feed.py:2227-2268 (JS → Python)":
- `norm_player(name) -> str` — lowercase, strip suffixes (jr/sr/ii/iii/iv/v) via regex.
- `card_key(c: dict) -> str` — pipe-joined identity key (player, year, set, parallel, insert, grading-company, grading-grade, card_number).
- `IDENTITY_UNKNOWN` constant — placeholder for un-dedupable cards.
- `dedup_keep_newest(cards) -> list[dict]` — two-pass: pass 1 builds rep+counts maps, pass 2 emits unique reps and tags `sold_count`.

**category.py** (39 LOC) — header note: "Ported from generate_feed.py:42-84":
- Keyword tuples for POKEMON, YUGIOH, VEEFRIENDS, WATCHES, COINS.
- `detect_category(title, search_query, sport) -> str` — first-match wins, default "sports".

These services are pure functions — no class state, no globals. They are called from `cache.py` (`load_json_safe`, `dedup_by_ebay_item_id` only) but **`dedup.py` and `category.py` are not currently imported by any router or cache code**. They're prepped for future endpoints but unwired.

### cache.py
- `@dataclass Snapshot` with 9 fields: ebay/goldin/fanatics/heritage/whatnot/whatnot_live/player_comps (lists), sellers (dict), schedule (list), loaded_at (float).
- Module-level `_snapshot: Snapshot = Snapshot()` and `_reload_lock = threading.Lock()`.
- `get()` returns module-level snapshot (no lock — atomic swap).
- `reload_now()` acquires lock, builds new Snapshot from disk, swaps `_snapshot` reference. Calls `load_json_safe` 10 times. Merges `player_comps + raw_player_comps` then `dedup_by_ebay_item_id`. Reshapes `sellers.json` from `{"sellers": [...]}` to `{username: seller_dict}`. Sets `loaded_at = time.time()`.
- `start_background_reloader(interval_seconds=None)` — spawns daemon thread named `mazidex-cache-reloader`, sleeps `RELOAD_SECONDS` (default 300s = 5 min), calls `reload_now()` in `try/except`.

### config.py (full)
- `DATA_ROOT = Path(os.environ.get("MAZIDEX_DATA_ROOT") or Path(__file__).resolve().parents[3])` — env wins, else 3 levels up from config.py (= `whatnot-sniper/` root).
- 10 JSON file path constants: WHATNOT_AUCTIONS, WHATNOT_LIVE, EBAY_COMPS, GOLDIN_COMPS, FANATICS_COMPS, HERITAGE_COMPS, PLAYER_COMPS, RAW_PLAYER_COMPS, SELLERS, DAILY_SCHEDULE.
- `IMAGES_ROOT = DATA_ROOT / "whatnot_cards"`
- `RELOAD_SECONDS = int(os.environ.get("MAZIDEX_RELOAD_SECONDS", "300"))`
- `BANNED_SELLERS = {"kkconsignment", "kksportscards", "collectiblescloset", "tripp_cards"}` — duplicates CLAUDE.md list (note: kkconsignment is unbanned per CLAUDE.md 2026-04-27 — config.py is **stale**).

### schemas/responses.py
Three Pydantic models:
- `StatsResponse` — 12 fields. Used by `/api/stats`.
- `CardSummary` — 15 fields (comp_id, title, player, price, seller, source, category, timestamp, sold_date, image_url, url, tags, grade, year, brand, best_offer).
- `CardsPage` — total/page/limit/cards. **Neither CardSummary nor CardsPage is referenced anywhere** — pre-wired for the next router.

### run.sh
```bash
#!/bin/bash
cd "$(dirname "$0")"
export MAZIDEX_PORT="${MAZIDEX_PORT:-8090}"
exec python3 -m uvicorn app.main:app --host 0.0.0.0 --port "$MAZIDEX_PORT" --reload
```
- Single worker. No `--workers N`.
- `--reload` on — dev mode (uvicorn auto-restarts on code edits). Not production-tuned.
- Port 8090 default. Comment: "keeps 8080 free during parallel rollout."

### Env vars actually read
- `MAZIDEX_DATA_ROOT` (config.py:6)
- `MAZIDEX_RELOAD_SECONDS` (config.py:24)
- `MAZIDEX_PORT` (run.sh:4)

### What's not there
- No database / SQLAlchemy / Postgres / SQLite client (despite top-level `POSTGRES_MIGRATION_PLAN.md`).
- No authentication / authorization.
- No request logging or metrics.
- No openapi tags or versioning prefix beyond `/api`.
- No tests (`tests/` dir absent).
- No Dockerfile.
- No structured logger — just `print()` (main.py:14, 17, cache.py:75).

---

## Part B: Python monolith

### File count
- 85 .py at top level (vs. CLAUDE.md's "~88 .py" — close enough).
- 41 shell scripts.
- 1 plist (none in repo — referenced in CLAUDE.md as `~/Library/LaunchAgents/com.mazi.bot-manager.plist`, lives outside repo).

### LOC distribution
Top 10 by LOC:
| LOC   | File                                |
|-------|-------------------------------------|
| 4364  | chrome_optic_parallel_reference.py  |
| 4223  | prizm_parallel_reference.py         |
| 3970  | generate_feed.py                    |
| 2830  | run_bot.py                          |
| 2740  | master_bot.py                       |
| 1820  | insert_grading_reference.py         |
| 1701  | smart_capture.py                    |
| 1504  | cross_verify.py                     |
| 1184  | whatnot_browser.py                  |
| 1176  | price_sanity_check.py               |

Total LOC: 53,271 (just .py top-level).

### Module taxonomy

**Bot / browser** (capture):
- `run_bot.py` (2830) — main DOM bot. Imports `WhatnotBrowser`, `SmartCapture`, optional `whatnot_chat.schedule_chat_comment`, `google.genai`.
- `whatnot_browser.py` (1184) — Playwright-controlled Chromium wrapper. Class `WhatnotBrowser` — start/stop/navigate/read_auction_data/capture_video_frame.
- `master_bot.py` (2740) — older pre-DOM bot. Imports `WhatnotScreenGrabber`, `CardReader`, `CardParser`, `AlertLogic`, `PriceMemory`, `AutoBidder`, `SmartCapture`, `pyautogui`. Includes `AuctionSequenceTracker` (master_bot.py:20).
- `whatnot_screengrabber.py` (354) — pyautogui + cv2 screenshot/crop pipeline (legacy).
- `whatnot_browser.py`, `whatnot_chat.py` (112) — chat-message bot for detection evasion.
- `smart_capture.py` (1701) — cv2/numpy image acquisition + cropping.
- `card_reader.py` (430), `card_parser.py` (52) — legacy OCR card reading.
- `dom_recon.py` (421) — selector discovery tool for Whatnot's React DOM.
- `prototype_video_bot.py` (456) — Phase 8 experimental video-frame bot.
- `fanatics_bot.py` (634), `run_bot_ebay_live.py` (382), `run_bot_fanatics.py` (371) — analogous bots for Fanatics Live and eBay Live.
- `test_fanatics_rapid.py` (117), `test_public_access.py` (123) — ad-hoc tests.

**Orchestration / fleet**:
- `bot_manager.py` (1084) — main fleet orchestrator. Scans category pages, ranks streams, launches/kills `run_bot.py` subprocesses. ~30 functions including `score_stream`, `scan_whatnot_streams`, `launch_bot`, `kill_bot`, `check_health`, `enforce_hard_cap`.
- `bot_manager_ebay_live.py` (370), `bot_manager_fanatics.py` (324) — sibling managers.
- `qc_manager.py` (534) — separate QC daemon, runs on Mini 24/7, processes new captures via Gemini.

**Identification (Gemini)**:
- `card_id_prompts.py` (763) — canonical prompt module. Exports `CARD_ID_PROMPT`, `COIN_ID_PROMPT`, `SCREEN_PROMPT`, `BACK_ID_PROMPT`. `PROMPT_VERSION = 7`. Validators: `validate_card_id`, `validate_watch_id`, `validate_shoe_id`, `validate_purse_id`, `validate_coin_id`. Builders: `build_card_ocr`, `build_api_scan`.
- `batch_identify.py` (221) — scans unscanned cards. Model: `gemini-2.5-flash` (batch_identify.py:121). 503-retry x3 with 2s backoff.
- `reidentify_all.py` (308) — two-step (SCREEN with `gemini-2.5-flash-lite` then full ID with `gemini-2.5-flash`). Filters out non-cards.
- `batch_reader.py` (652) — Gemini OR Claude (`claude-sonnet-4-6-20250220` per line 205) — only file with Claude path.
- `rescan_unknowns.py` (125), `rescan_unscanned.py` (112) — partial re-ID utilities.
- `verify_backs.py` (104) — back-image verification.

**Scrubbing / verification**:
- `cross_verify.py` (1504) — class `CrossVerifier` matches Whatnot IDs to eBay/Fanatics/Goldin comps as ground truth. Standalone CLI + importable module.
- `price_sanity_check.py` (1176) — Phase A "flagging layer". Tiered discrepancy thresholds ($1-50, $50-500, $500-5K, $5K+). Writes `_price_flag` field and `price_review_queue.json`.
- `scrub_data.py` (909) — post-capture quality pipeline. Three layers: cross-verification (proof image overlay vs logged data), price anomaly, front-only enhancement. Model: `gemini-2.5-flash-lite`.
- `scrub_2026_backfill.py` (430), `scrub_mutex.py` (123) — overnight cron sub-pieces.
- `recover_database.py` (490), `rebuild_json.py` (78), `cleanup_data.py` (231), `clean_database.py` (189), `cleanup_images.py` (310) — DB recovery / cleaning utilities.
- `recrop_cards.py` (268), `fix_all_photos.py` (301) — image post-processing.
- `phase_c_overnight.py` (320), `phase_c_part_a.py` (240) — Phase C orphan-recovery.

**Feed / export**:
- `generate_feed.py` (3970) — HTML sold-comps feed generator. Single 4K-line file. (Source of truth ported to backend `services/dedup.py` and `services/category.py`.)
- `export_feed.py` (511) — SQLite/JSON/CSV exporter.
- `feed_server.py` (107) — tiny stdlib HTTP server with `/approve` and `/delete` endpoints (port 8787).
- `live_feed.py` (136), `live_ticker.py` (48) — terminal tickers.
- `review_server.py` (108), `review_processor.py` (167) — review-action queue server + batch processor.

**Scrapers** — by source:
| File                          | Library     | Auth needed                                            |
|------------------------------|-------------|--------------------------------------------------------|
| ebay_scraper.py (337)        | requests + BeautifulSoup | none |
| ebay_scraper_v2.py (717)     | playwright  | none |
| ebay_bulk_scraper.py (731)   | playwright  | none |
| ebay_completed_scraper.py    | **selenium** | none (only file using selenium) |
| ebay_player_scraper.py (1055)| playwright  | none |
| ebay_image_grabber.py (227)  | playwright  | none |
| ebay_pricer.py (189)         | n/a (uses local data) | none |
| 130point_scraper.py (748)    | playwright  | none |
| memorylane_scraper.py (233)  | playwright  | none |
| bobs_watches_scraper.py (220)| playwright  | none |
| myslabs_scraper.py (595)     | playwright  | none |
| psa_scraper.py (701)         | playwright  | none |
| comc_scraper.py (630)        | playwright  | none |
| tcgplayer_scraper.py (585)   | playwright  | none |
| pwcc_scraper.py (498)        | playwright  | none |
| iconic_scraper.py (480)      | playwright  | none |
| lelands_scraper.py (438)     | playwright  | none |
| scp_scraper.py (472)         | playwright  | none |
| alt_scraper.py (587)         | playwright  | none |
| pristine_scraper.py (735)    | playwright  | none |
| starstock_scraper.py (455)   | playwright  | none |
| goldin_scraper.py (452)      | playwright  | none (cookies cached) |
| heritage_scraper.py (984)    | playwright  | **HA_EMAIL/HA_PASSWORD** + CAPTCHA (login_heritage @ line 204) |
| fanatics_scraper.py (564)    | playwright  | none (browser cookies → API) |
| whatnot_seeded_ebay_scrape.py (467) | playwright | none |

**Reference data (huge static files)**:
- `chrome_optic_parallel_reference.py` (4364) — Topps Chrome / Optic parallel reference.
- `prizm_parallel_reference.py` (4223) — Panini Prizm parallel reference.
- `insert_grading_reference.py` (1820) — insert + grading label reference.

**Sync / utilities**:
- `sync_to_supabase.py` (279) — push local data → Supabase tables.
- `merge_captures.py` (249) — **single-writer cron job**. Merges `captures/bot_*.jsonl` into `whatnot_auctions.json` every 2 min via atomic temp+rename. The bots themselves write to JSONL append-only.
- `merge_mini_captures.py` (92) — merge Mini's JSON into MacBook's (dedup by auction_number+seller+sold_date).
- `merge_priority_players_into_pc.py` (159) — rolls priority eBay rows → `player_comps.json`.
- `throttled_priority_backfill.py` (247) — overnight throttled backfill.
- `load_ebay_data.py` (93), `ebay_pricer.py` (189) — pricer + loader helpers.
- `scrape_schedules.py` (237) — daily seller-schedule scraper.
- `whatnot_chat.py` (112) — chat-message bot for detection evasion.

**Shell scripts**:
- `autonomous_watchdog.sh` — cron every 15 min, restarts dead backfill once.
- `load_watchdog.sh` — cron every 2 min, kills `run_bot.py` if load avg > 30. **Only kills `run_bot.py`, never scrapers** — comment in script explicitly lists scrubbers to preserve.
- `nightly_master_scrub.sh` — cron 00:01 daily, sequential scrubs.
- `crontab.mazidex` — declares full cron schedule.

### Lifecycle summaries

**Bot lifecycle (`run_bot.py`)**:
- Start: parse args (`--headless`, `--auto-hunt`, `--category`, URL).
- Boot: `WhatnotBrowser.start()` → Playwright launches Chromium, restores cookies from `browser_state/whatnot_cookies.json`.
- Navigate: direct URL OR auto-hunt scans schedule pages for live streams.
- Loop: `read_auction_data()` from DOM at intervals; on auction-number change → call `SmartCapture` for image, write proof + card image to `whatnot_cards/`; if `MAZI_INLINE_GEMINI=1` runs inline Gemini, else just persists capture record.
- Persist: writes JSONL to `captures/bot_<pid>.jsonl` (NOT directly to whatnot_auctions.json in current code path — `merge_captures.py` does the merge every 2 min). Older code path writes directly with `fcntl.flock`.
- Heartbeat: updates `active_bots.json` with status/auction_count/last_sale_price.
- Exit: SIGTERM from `bot_manager.py`, `load_watchdog.sh`, or Ctrl+C → atexit unregisters from active_bots.json.

**Scraper lifecycle (typical Playwright scraper)**:
- Input: CLI args (query string or `--browse` mode with hardcoded popular searches).
- Boot: `sync_playwright().start()`, Chromium launch with persistent context if cookies are needed.
- Pagination: click "Next" button OR API pagination (Fanatics — fetches API directly from browser context).
- Title filter: `TITLE_EXCLUSIONS` set excludes lots/bundles/packs (CLAUDE.md rule).
- Output: append to `<source>_comps.json` (e.g. `goldin_comps.json`, `heritage_comps.json`); dedup by URL/itemID.
- Progress: persists `<source>_progress.json` for resume.

**Scrub lifecycle (`scrub_data.py`)**:
- Input: `whatnot_auctions.json`.
- Layer 1: cross-verify — for each entry with proof image, call Gemini `gemini-2.5-flash-lite` with `VERIFY_AND_ID_PROMPT` (reads overlay text AND identifies card). Compares proof's auction_number/price/buyer/seller to logged values. Flags mismatches.
- Layer 2: price sanity — `price_sanity_check.py` logic, tier-based deviation thresholds.
- Layer 3: front-only enhancement — re-runs Gemini for cards with missing year/set inferring from design alone.
- Output: writes back to `whatnot_auctions.json` with `_verified`, `_price_flag`, updated `card_ocr`/`api_scan` fields.

### Separation of concerns — verdict: very leaky

- **No data-access layer.** 56 distinct `open(...)` calls to data files across the .py top-level. 32 distinct files import or read `whatnot_auctions.json`. 14 touch `ebay_comps.json`. Every script that needs the DB re-implements: load → mutate → fcntl.flock → write with `indent=2`.
- **A few shared modules exist**:
  - `card_id_prompts.py` — imported by `batch_identify.py`, `reidentify_all.py`, `rescan_unknowns.py`, `cross_verify.py`, `price_sanity_check.py`, `phase_c_overnight.py`, `phase_c_part_a.py`, `rescan_unscanned.py`, `master_bot.py`, `run_bot.py`. **This is the only well-shared module.**
  - `whatnot_browser.py` — imported by `run_bot.py`, plus the bridge bots.
  - `smart_capture.py` — `run_bot.py`, `master_bot.py`.
  - `cross_verify.py` — exported as `CrossVerifier` class (docstring says so). Importers: search shows internal usage in master_bot path.
  - `card_id_prompts.py` — 12 importers (see above).
  - Most other "shared" code lives in `master_bot.py` itself as classes (`AuctionSequenceTracker` is a 400-line nested class) — not refactored.
- **Each scraper reinvents**: `_load_env()`, `load_existing()`, `dedup`, `save()`, `parse_args`, pagination. Imports are nearly identical (`json, os, sys, time, re, argparse, random, playwright`) → high copy-paste.
- **Gemini key loading is duplicated 4x**: `batch_identify.py:67-77`, `reidentify_all.py:116-122`, `batch_reader.py:445-470`, `scrub_data.py:845-861`, `run_bot.py:321-345`. All have identical "env var → .env → ~/.zshrc grep" cascade. **No shared `get_gemini_key()` helper exists.**

### Background work / orchestration

- **`bot_manager.py`** (1084 LOC) is the central orchestrator. Functions: `score_stream` (line 181), `scan_whatnot_streams` (374), `launch_bot` (608), `launch_hunter` (643), `kill_bot` (673), `check_health` (749), `enforce_hard_cap` (806), `process_commands` (703). Reads/writes `active_bots.json`, `bot_commands.json` (file-based IPC). Verifies `run_bot.py` has required features before launching (`verify_bot_code` line 124).
- **Cron** (`crontab.mazidex`):
  - 00:01 daily — `nightly_master_scrub.sh`
  - 05:00 daily — `scrape_schedules.py`
  - 10:00 daily — `scrub_2026_backfill.py --all --resume`
  - every 2 min — `watchdog.sh`, `refresh_feed.sh`, `merge_captures.py`, `load_watchdog.sh`
  - every 5 min — same
- **LaunchAgents** (per CLAUDE.md): `~/Library/LaunchAgents/com.mazi.bot-manager.plist` on M4 and Mini auto-starts `bot_manager.py` at login. (Plists not in this repo.)
- **File-based IPC**: `active_bots.json` (registry), `bot_commands.json` (manager → bot signals), captures/bot_*.jsonl (bot → merge_captures.py), `whatnot_auctions_live.json` (live separate from main DB per CLAUDE.md).
- **Load shedding**: `load_watchdog.sh` SIGTERMs `run_bot.py` if `uptime`'s 1-min load >30. **Only run_bot.py, never scrapers** (explicit comment).

### External integrations / per-source scrapers

All scrapers use **Playwright** except:
- `ebay_scraper.py` — `requests + BeautifulSoup` (oldest scraper).
- `ebay_completed_scraper.py` — **selenium** (only selenium file in repo).

**Auth-required**:
- `heritage_scraper.py` — `HA_EMAIL` / `HA_PASSWORD` env vars (defaults hardcoded `astavros34`/`[REDACTED-PASSWORD]` at lines 55-56 — **password committed in source**).

Other scrapers either need no auth (public scraping) or rely on persisted browser cookies in `browser_state/`.

**Supabase**:
- `sync_to_supabase.py` — pushes 3 tables (whatnot_auctions, market_comps, sellers). Reads env for Supabase URL/key (file not deeply sampled).

### AI integrations

**Gemini Vision (google-genai SDK)** — 17 files use it.

Models used:
- `gemini-2.5-flash` — full card ID (`batch_identify.py:121`, `batch_reader.py:182`).
- `gemini-2.5-flash-lite` — fast screening and cross-verify (`scrub_data.py:202,604,768`, `reidentify_all.py:207`).
- `claude-sonnet-4-6-20250220` — fallback in `batch_reader.py:205` (only Claude usage).

**Prompts (canonical in `card_id_prompts.py`)**:
- `SCREEN_PROMPT` (lines 31-44): pre-flight check ("is there a card? front or back?") — used before full ID to avoid wasted Flash calls.
- `BACK_ID_PROMPT` (lines 49-79): ID from back text only.
- `CARD_ID_PROMPT` (line 85): full card ID prompt v7.
- `COIN_ID_PROMPT` (line 270).
- Validators: `validate_card_id` (line 388), `validate_watch_id`, `validate_shoe_id`, `validate_purse_id`, `validate_coin_id`.
- Builders: `build_card_ocr` (line 521), `build_api_scan` (line 533) — emits `{"version": 7, ...}`.
- `PROMPT_VERSION = 7` — stamped on every record's `api_scan.version`.

**API key cascade** (duplicated 5x as noted): env `GEMINI_API_KEY` → `.env` file → grep `~/.zshrc` for export.

**Inline vs batch**:
- Bots default to capture-only (`MAZI_INLINE_GEMINI` env var defaults off in `run_bot.py:53-55`).
- All ID work happens in batch via `batch_identify.py`, `reidentify_all.py`, `qc_manager.py` (the Mini's QC daemon).

**Rate limiting**:
- Paid tier — no pre-throttle. Retry on 503/429/UNAVAILABLE with 2s linear backoff x3 (`batch_identify.py:118-138`).
- `time.sleep(0.5)` between calls.

---

## Cross-cutting observations

1. **CDN rule enforced consistently**: backend (`main.py:34-40` SafeImages), services (`card_loader.py:39-46`), batch_identify (`batch_identify.py:91-100`), reidentify_all (`reidentify_all.py:186-189`). Same constants reappear, not centralized.

2. **Banned sellers list**: `mazidex/backend/app/config.py:27` has `kkconsignment` still banned — stale per CLAUDE.md 2026-04-27 unban. `bot_manager.py:95-97` has shorter list (3 entries, no kkconsignment). **Lists are diverging.**

3. **Generation source-of-truth duplication**: `dedup.py:1` and `category.py:1` explicitly say "Ported from generate_feed.py:XXXX-YYYY (JS → Python)". The 4K-line `generate_feed.py` is the de-facto data dictionary; backend is replicating it piecemeal.

4. **No tests directory** anywhere in repo. The `test_*.py` files in root are ad-hoc REPL scripts, not pytest.

5. **Backend wired but mostly unused**: backend has CardSummary/CardsPage schemas, dedup/category services, all sitting cold. Only StatsResponse + 1 endpoint is live. The CLAUDE.md "Mazi public site at 100.111.48.86:9009" and "MaziDex Ops Dashboard at 100.111.48.86:8765" are separate apps (live in `~/mazi-ui-prototype/` and `~/mazidex-dashboard/` on M4 per user memory) — not in this repo.
