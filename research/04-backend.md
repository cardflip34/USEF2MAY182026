# 04 — Backend Audit

Two Python backends coexist in this repo:

- **FastAPI "API server"** at `mazidex/backend/` — 262 LOC, one stats endpoint, in-memory cache of all JSON files.
- **Python "monolith"** at top-level — 85 .py files, 53,271 LOC, runs the bot fleet + scrapers + scrubbers + feed generator.

They share the JSON files on disk; nothing else.

---

## Part A — FastAPI backend

### A.1 Framework & versions

`mazidex/backend/requirements.txt`:

```
fastapi==0.115.5
uvicorn[standard]==0.32.1
pydantic==2.10.2
httpx==0.28.0
apscheduler==3.11.0
```

Notes on what's actually imported:
- `apscheduler` is **declared but never imported** anywhere in `app/`. The periodic cache reload is a hand-rolled `threading.Thread` daemon (`mazidex/backend/app/cache.py:65-79`).
- `httpx` is declared but not yet used.

### A.2 Bootstrap & middleware

Full app entry is `mazidex/backend/app/main.py` (53 LOC). Key sections:

Lifespan (loads cache, starts reloader):
```python
# app/main.py:12-21
@asynccontextmanager
async def lifespan(app: FastAPI):
    print(f"[mazidex] loading from {config.DATA_ROOT}")
    cache.reload_now()
    s = cache.get()
    print(f"[mazidex] loaded: ebay={len(s.ebay):,} whatnot={len(s.whatnot):,} ...")
    cache.start_background_reloader()
    yield
```

App + CORS:
```python
# app/main.py:24-31
app = FastAPI(title="MaziDex API", lifespan=lifespan)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],   # tighten later
    allow_methods=["GET"],
    allow_headers=["*"],
)
```

CDN-guarded static images — enforces the "no CDN for display" rule at the HTTP layer:
```python
# app/main.py:34-44
class SafeImages(StaticFiles):
    async def get_response(self, path, scope):
        base = os.path.basename(path).lower()
        if base.startswith(("cdn_", "product_")):
            from starlette.responses import Response
            return Response(status_code=404)
        return await super().get_response(path, scope)

if config.IMAGES_ROOT.exists():
    app.mount("/images", SafeImages(directory=str(config.IMAGES_ROOT)), name="images")
```

Single router + inline health check:
```python
# app/main.py:46-52
app.include_router(stats.router, prefix="/api")

@app.get("/api/health")
def health():
    s = cache.get()
    return {"status": "ok", "loaded_at": s.loaded_at}
```

What's missing: no auth, no request logging, no metrics, no openapi tags, no version prefix beyond `/api`, no tests.

### A.3 Routers

Only one router file: `mazidex/backend/app/routers/stats.py` (58 LOC).

| Endpoint | Returns | Depends on |
|---|---|---|
| `GET /api/stats` | `StatsResponse` | `cache.get()` only |

`/api/health` is inline on `main.py:49-52`, not in `routers/`.

`stats.py:17-58` computes from the in-memory snapshot:
- ebay total & avg (filters zero-priced)
- 2026 sales count + volume (`sold_date.startswith("2026-")`)
- "daily_high" = max Whatnot `sold_price` on the latest `sold_date`
- `total_records` = sum of 6 source list lengths

No DB or external calls.

### A.4 Services

All in `mazidex/backend/app/services/`. Pure functions, no state.

**`card_loader.py` (60 LOC)** — JSON load + image-source policy:

- `load_json_safe(path: Path) -> list | dict | None` (line 8) — wraps `open + json.load` with `(JSONDecodeError, OSError)` → None. Tolerates the bot writers mid-write.
- `dedup_by_ebay_item_id(entries) -> list[dict]` (line 19) — regex `/itm/(\d+)` on `url`, keeps first.
- `valid_image_path(path, images_root) -> bool` (line 35) — rejects `cdn_`/`product_` basenames, requires `>1024` bytes.
- `pick_display_image(entry, images_root) -> str` (line 49) — preference order: card_images (skip proof_/cdn_) → proof_images → "".

Side effects: file reads only. Used by `cache.py` for `load_json_safe` and `dedup_by_ebay_item_id`.

**`dedup.py` (61 LOC)** — header note: "Ported from generate_feed.py:2227-2268 (JS → Python)":

- `norm_player(name)` (line 7) — lowercase, strips Jr/Sr/II/III/IV/V suffixes.
- `card_key(c: dict) -> str` (line 15) — pipe-joined identity key from player/year/set/parallel/insert/grading/card_number.
- `dedup_keep_newest(cards)` (line 32) — two-pass; emits unique reps and tags `sold_count`.

**Not currently imported by routers or cache** — pre-wired for a future cards endpoint.

**`category.py` (39 LOC)** — header note: "Ported from generate_feed.py:42-84":

- Keyword tuples: POKEMON_KW, YUGIOH_KW, VEEFRIENDS_KW, WATCHES_KW, COINS_KW.
- `detect_category(title, search_query, sport) -> str` (line 27) — first-match wins, default "sports".

Also unused by routers — pre-wired.

### A.5 Cache

`mazidex/backend/app/cache.py` (80 LOC).

```python
# cache.py:14-25
@dataclass
class Snapshot:
    ebay: list = field(default_factory=list)
    goldin: list = ...
    fanatics: list = ...
    heritage: list = ...
    whatnot: list = ...
    whatnot_live: list = ...
    player_comps: list = ...    # deduped merge of player + raw
    sellers: dict = ...
    schedule: list = ...
    loaded_at: float = 0.0
```

- Module-level `_snapshot: Snapshot = Snapshot()` + `_reload_lock = threading.Lock()` (lines 28-30).
- `get()` returns the module ref (no lock — atomic swap).
- `reload_now()` (lines 37-62) — acquires lock, loads 10 JSON files via `load_json_safe`, merges player + raw player comps with `dedup_by_ebay_item_id`, reshapes `sellers.json` from `{"sellers": [...]}` to `{username: seller_dict}`.
- `start_background_reloader(interval)` (lines 65-79) — spawns daemon thread `mazidex-cache-reloader`, sleeps `RELOAD_SECONDS` (default 300), reloads in try/except.

**What's cached:** ebay, goldin, fanatics, heritage, whatnot, whatnot_live, player_comps (lists); sellers (dict); schedule (list). **TTL:** 300s default, configurable via `MAZIDEX_RELOAD_SECONDS`. **External:** none — all in-process.

### A.6 Config

`mazidex/backend/app/config.py` (27 LOC), full:

```python
DATA_ROOT = Path(os.environ.get("MAZIDEX_DATA_ROOT") or Path(__file__).resolve().parents[3])
# config.py:6 — env wins, else 3 dirs up from config.py → whatnot-sniper/ root

WHATNOT_AUCTIONS = DATA_ROOT / "whatnot_auctions.json"
WHATNOT_LIVE = DATA_ROOT / "whatnot_auctions_live.json"
EBAY_COMPS = DATA_ROOT / "ebay_comps.json"
GOLDIN_COMPS = DATA_ROOT / "goldin_comps.json"
FANATICS_COMPS = DATA_ROOT / "fanatics_comps.json"
HERITAGE_COMPS = DATA_ROOT / "heritage_comps.json"
PLAYER_COMPS = DATA_ROOT / "player_comps.json"
RAW_PLAYER_COMPS = DATA_ROOT / "raw_player_comps.json"
SELLERS = DATA_ROOT / "sellers.json"
DAILY_SCHEDULE = DATA_ROOT / "daily_schedule.json"

IMAGES_ROOT = DATA_ROOT / "whatnot_cards"
RELOAD_SECONDS = int(os.environ.get("MAZIDEX_RELOAD_SECONDS", "300"))
BANNED_SELLERS = {"kkconsignment", "kksportscards", "collectiblescloset", "tripp_cards"}
```

**Env vars read:** `MAZIDEX_DATA_ROOT`, `MAZIDEX_RELOAD_SECONDS`, plus `MAZIDEX_PORT` in `run.sh`.

**Stale data:** `BANNED_SELLERS` includes `kkconsignment` but CLAUDE.md notes it was unbanned 2026-04-27. `bot_manager.py:95-97` has a shorter (correct) banned list. Lists are diverging — see findings.

### A.7 Schemas

`mazidex/backend/app/schemas/responses.py` (44 LOC). Three Pydantic models:

| Model | Fields | Used by |
|---|---|---|
| `StatsResponse` | total_records, ebay_count, whatnot_count, goldin_count, fanatics_count, heritage_count, player_comps_count, ebay_total_value, ebay_avg_price, daily_high, sales_2026, volume_2026, loaded_at | `GET /api/stats` |
| `CardSummary` | comp_id, title, player, price, seller, source, category, timestamp, sold_date, image_url, url, tags, grade, year, brand, best_offer | **unused** |
| `CardsPage` | total, page, limit, cards | **unused** |

`CardSummary`/`CardsPage` are pre-wired for a future cards endpoint that doesn't exist yet.

### A.8 Run mode

`mazidex/backend/run.sh`:

```bash
#!/bin/bash
cd "$(dirname "$0")"
export MAZIDEX_PORT="${MAZIDEX_PORT:-8090}"
exec python3 -m uvicorn app.main:app --host 0.0.0.0 --port "$MAZIDEX_PORT" --reload
```

- **Port:** 8090 default. Comment line 2: "keeps 8080 free during parallel rollout."
- **Workers:** single (no `--workers` flag).
- **Mode:** `--reload` on — dev/auto-restart mode, not production-tuned.
- **Host:** binds 0.0.0.0.
- No Dockerfile, no systemd/launchd file in repo for this service.

---

## Part B — Python "monolith"

### B.1 Module taxonomy

85 top-level `.py` files, 53,271 LOC. Grouped by role:

| File | Category | LOC | Role (one line) |
|---|---|---|---|
| `run_bot.py` | bot | 2830 | DOM bot — capture seller/price/auction#/buyer/timer + card images from a Whatnot stream |
| `whatnot_browser.py` | bot | 1184 | Playwright Chromium wrapper, reads DOM auction overlay, captures video frame |
| `master_bot.py` | bot (legacy) | 2740 | Pre-DOM bot — pyautogui screenshots + OCR + AuctionSequenceTracker |
| `whatnot_screengrabber.py` | bot (legacy) | 354 | pyautogui+cv2 screen capture for master_bot |
| `smart_capture.py` | bot | 1701 | cv2/numpy capture + crop pipeline |
| `card_reader.py` | bot (legacy) | 430 | OCR card text reader |
| `card_parser.py` | bot (legacy) | 52 | Parses OCR output into card fields |
| `dom_recon.py` | bot/util | 421 | DOM selector discovery for Whatnot's React UI |
| `prototype_video_bot.py` | bot (phase 8) | 456 | Experimental video-frame bot |
| `fanatics_bot.py` | bot | 634 | Fanatics Live capture bot |
| `run_bot_ebay_live.py` | bot | 382 | eBay Live capture bot |
| `run_bot_fanatics.py` | bot | 371 | Fanatics capture bot launcher |
| `whatnot_chat.py` | bot | 112 | Posts viewer-style chat for detection evasion |
| `bot_manager.py` | orchestration | 1084 | Fleet manager — scans + scores + launches/kills `run_bot.py` |
| `bot_manager_ebay_live.py` | orchestration | 370 | eBay-Live fleet manager |
| `bot_manager_fanatics.py` | orchestration | 324 | Fanatics fleet manager |
| `qc_manager.py` | orchestration | 534 | Mini-resident QC daemon (screens + IDs) |
| `card_id_prompts.py` | identification | 763 | Canonical Gemini prompts (v7) + validators + builders |
| `batch_identify.py` | identification | 221 | Batch ID unscanned cards via Gemini Flash |
| `reidentify_all.py` | identification | 308 | Two-step re-ID (Flash-Lite screen → Flash ID) |
| `batch_reader.py` | identification | 652 | Vision ID with Gemini OR Claude fallback |
| `rescan_unknowns.py` | identification | 125 | Rescan UNKNOWN fields |
| `rescan_unscanned.py` | identification | 112 | Rescan records missing api_scan via proof images |
| `verify_backs.py` | identification | 104 | Back-image verification via Gemini |
| `cross_verify.py` | scrubbing | 1504 | Cross-verify Whatnot IDs against eBay/Fanatics/Goldin comps |
| `price_sanity_check.py` | scrubbing | 1176 | Tiered price-deviation flagging |
| `scrub_data.py` | scrubbing | 909 | Three-layer post-capture scrub pipeline |
| `scrub_2026_backfill.py` | scrubbing | 430 | Overnight player backfill via eBay |
| `scrub_mutex.py` | scrubbing | 123 | File mutex so heavy scrubs don't pile up |
| `recover_database.py` | recovery | 490 | Rebuild auction entries from orphan images |
| `rebuild_json.py` | recovery | 78 | Rebuild whatnot_auctions.json from backups |
| `cleanup_data.py` | cleanup | 231 | Strip phantom entries, fix quality |
| `clean_database.py` | cleanup | 189 | Dedup + card-switch detection |
| `cleanup_images.py` | cleanup | 310 | Strip popup-affected images |
| `recrop_cards.py` | cleanup | 268 | Re-crop existing images via Gemini bounding box |
| `fix_all_photos.py` | cleanup | 301 | Definitive image cleanup pass |
| `phase_c_overnight.py` | recovery | 320 | Phase C orphan recovery + ID |
| `phase_c_part_a.py` | recovery | 240 | Phase C mismatched-record fixer |
| `generate_feed.py` | feed | 3970 | HTML sold comps feed generator |
| `export_feed.py` | feed | 511 | Export to SQLite/JSON/CSV |
| `feed_server.py` | feed | 107 | Tiny http.server with /approve and /delete (port 8787) |
| `live_feed.py` | feed | 136 | Terminal sold-comps ticker |
| `live_ticker.py` | feed | 48 | Pipe-friendly ticker |
| `review_server.py` | feed | 108 | Dashboard server + /review_action POST |
| `review_processor.py` | feed | 167 | Processes review-action queue |
| `ebay_scraper.py` | scraper | 337 | requests+BS4 search-based scraper (oldest) |
| `ebay_scraper_v2.py` | scraper | 717 | Playwright successor |
| `ebay_bulk_scraper.py` | scraper | 731 | Click-pagination bulk scraper w/ price subdivision |
| `ebay_completed_scraper.py` | scraper | 195 | **selenium** completed-listings scraper (only selenium file) |
| `ebay_player_scraper.py` | scraper | 1055 | Player-based scraper |
| `ebay_image_grabber.py` | scraper | 227 | Grab all images from eBay listings |
| `ebay_pricer.py` | scraper | 189 | Local price computer over comps |
| `whatnot_seeded_ebay_scrape.py` | scraper | 467 | Whatnot captures → seeded eBay queries |
| `130point_scraper.py` | scraper | 748 | 130point.com aggregator |
| `memorylane_scraper.py` | scraper | 233 | Memory Lane completed sales |
| `bobs_watches_scraper.py` | scraper | 220 | Bob's Watches completed sales |
| `myslabs_scraper.py` | scraper | 595 | MySlabs marketplace |
| `psa_scraper.py` | scraper | 701 | PSA auction prices |
| `comc_scraper.py` | scraper | 630 | COMC listings |
| `tcgplayer_scraper.py` | scraper | 585 | TCGPlayer (Pokemon/MTG/YuGiOh) |
| `pwcc_scraper.py` | scraper | 498 | PWCC marketplace |
| `iconic_scraper.py` | scraper | 480 | Iconic Auctions |
| `lelands_scraper.py` | scraper | 438 | Lelands |
| `scp_scraper.py` | scraper | 472 | SCP Auctions |
| `alt_scraper.py` | scraper | 587 | Alt.xyz |
| `pristine_scraper.py` | scraper | 735 | Pristine Auction |
| `starstock_scraper.py` | scraper | 455 | StarStock |
| `goldin_scraper.py` | scraper | 452 | Goldin |
| `heritage_scraper.py` | scraper | 984 | Heritage Auctions (login + CAPTCHA) |
| `fanatics_scraper.py` | scraper | 564 | Fanatics Collect via cookies → API |
| `scrape_schedules.py` | scraper | 237 | Daily seller-schedule scraper |
| `chrome_optic_parallel_reference.py` | reference | 4364 | Static Topps Chrome/Optic parallel data |
| `prizm_parallel_reference.py` | reference | 4223 | Static Panini Prizm parallel data |
| `insert_grading_reference.py` | reference | 1820 | Insert/grading-label reference |
| `sync_to_supabase.py` | sync | 279 | Push 3 tables to Supabase |
| `merge_captures.py` | sync | 249 | **Single-writer** cron merging bot JSONL → master JSON |
| `merge_mini_captures.py` | sync | 92 | Merge Mini's JSON into MacBook's |
| `merge_priority_players_into_pc.py` | sync | 159 | Roll priority eBay rows → player_comps.json |
| `throttled_priority_backfill.py` | sync | 247 | Overnight throttled player backfill |
| `load_ebay_data.py` | util | 93 | NFL rookie data loader |
| `alert_logic.py` | util (legacy) | 27 | AlertLogic class for master_bot |
| `price_memory.py` | util (legacy) | 36 | Price-memory persistence |
| `auto_bidder.py` | util (legacy) | 30 | AutoBidder stub |
| `test_fanatics_rapid.py` | test | 117 | Ad-hoc Fanatics test |
| `test_public_access.py` | test | 123 | Ad-hoc public-access test |

### B.2 Lifecycle equivalents

**Bot (`run_bot.py`):**
- Start: parses `--headless` / `--auto-hunt` / `--category` / URL.
- Boot: `WhatnotBrowser.start()` (`whatnot_browser.py:40-…`) launches Playwright Chromium; restores cookies from `browser_state/whatnot_cookies.json`.
- Watch: polls `read_auction_data()` from DOM every few seconds. On auction-number change → `SmartCapture` grabs the video frame, writes `proof_*.jpg` + `card_*_front_*.jpg` to `whatnot_cards/`.
- Persist: bot appends to `captures/bot_<pid>.jsonl`. `merge_captures.py` (cron every 2 min, single-writer) atomically merges into `whatnot_auctions.json`. Older code path inside `run_bot.py:300-…` also supports direct write with `fcntl.flock`. Sellers detected as Pokemon route to `whatnot_auctions_pokemon.json` (`run_bot.py:67-76`).
- Heartbeat: writes `active_bots.json` with status, auction_count, last_sale_price (`run_bot.py:348-…`).
- Exit: SIGTERM from `bot_manager.py` / `load_watchdog.sh` / Ctrl+C → atexit unregisters from `active_bots.json`.

**Scraper (typical Playwright scraper):**
- Input: CLI args (a query string, or `--browse` mode with hardcoded popular searches; `--resume` to continue from `<source>_progress.json`).
- Boot: `sync_playwright().start()`, Chromium launch; persistent cookies if auth needed.
- Pagination: click "Next" button (DOM) OR API call from within browser context (Fanatics — see `fanatics_scraper.py:35` API_BASE).
- Title filter: same `TITLE_EXCLUSIONS` set re-defined per file (lots/bundles/packs/etc. — CLAUDE.md rule).
- Output: append to `<source>_comps.json`. Dedup by URL or item ID. Save progress to `<source>_progress.json` for resume.

**Scrub (`scrub_data.py`):**
- Input: `whatnot_auctions.json`.
- Layer 1: cross-verify — `gemini-2.5-flash-lite` with `VERIFY_AND_ID_PROMPT` (`scrub_data.py:55-…`) reads overlay text from proof image AND identifies card. Flags mismatches between proof and logged auction#/price/buyer/seller.
- Layer 2: price sanity — tiered deviation thresholds (commodity/mid/premium/high-end), 3+ comps minimum, writes `_price_flag`.
- Layer 3: front-only enhancement — re-prompts Gemini for cards missing year/set, inferring from design.
- Output: in-place update to `whatnot_auctions.json` (`_verified`, `_price_flag`, updated `card_ocr`/`api_scan`).

### B.3 Separation of concerns — verdict: leaky

- **No data-access layer.** 56 direct `open(...)` calls to data files across top-level scripts. 32 distinct files import or read `whatnot_auctions.json`. 14 touch `ebay_comps.json`. Each script re-implements load → mutate → `fcntl.flock` → atomic write with `indent=2`.
- **One shared abstraction does exist and works**: `card_id_prompts.py`. Imported by ~12 files. Houses prompts (v7), validators, builders. This is the only well-shared module — most other "shared" logic still lives inside `master_bot.py` as classes (e.g. the 400-LOC `AuctionSequenceTracker`).
- **Per-scraper copy-paste is heavy**: each scraper has its own `_load_env()`, `load_existing()`, dedup function, save function, `argparse` block. Imports across all 16 Playwright scrapers are nearly identical:
  ```python
  # repeated almost verbatim across all Playwright scrapers
  import json, os, sys, time, re, argparse, random
  from datetime import datetime
  from playwright.sync_api import sync_playwright, TimeoutError as PlaywrightTimeout
  ```
- **Gemini key cascade is duplicated 5x** with the same env-var → `.env` → grep `~/.zshrc` pattern: `batch_identify.py:67-77`, `reidentify_all.py:116-122`, `batch_reader.py:445-470`, `scrub_data.py:845-861`, `run_bot.py:321-345`. No `get_gemini_key()` helper exists.
- **Backend vs. monolith drift**: backend's `services/dedup.py` and `services/category.py` self-document as "Ported from generate_feed.py:2227-2268 (JS → Python)" — so the 4K-line `generate_feed.py` is the de-facto data dictionary the backend is incrementally replicating.

### B.4 Orchestration & background work

**`bot_manager.py` (1084 LOC)** is the central orchestrator. Functions (line numbers):

- `verify_bot_code()` (124) — refuses to launch if `run_bot.py` is missing required markers `_screen_image` and `_current_bids`.
- `load_seller_rankings()` (152), `score_stream()` (181), `detect_category()` (277).
- `scan_whatnot_streams()` (374) — Playwright session scrapes 9 schedule/category URLs (`SCAN_TARGETS`, lines 81-91), scores discovered streams.
- `launch_bot()` (608), `launch_hunter()` (643), `kill_bot()` (673).
- `check_health()` (749) — kills stale hunters (15-min `HUNTING_TIMEOUT`) and idle bots (10-min `IDLE_TIMEOUT` with 0 captures).
- `enforce_hard_cap()` (806), `process_commands()` (703) — reads `bot_commands.json` for IPC from outside.
- `main()` (843).

Tuning constants live at the top:
- `SCAN_INTERVAL = 60`, `HEARTBEAT_TIMEOUT = 300`, `IDLE_TIMEOUT = 600`, `HUNTING_TIMEOUT = 900`, `MAX_STREAMS_PER_SCAN = 2`.
- `MINI_RAMP_TARGETS = [6, 8, 10]`, `MACBOOK_RAMP_TARGETS = [2]`, `RAMP_LOAD_LIMIT = 12.0`.

**Cron** (`crontab.mazidex`):
```
1 0  * * *   nightly_master_scrub.sh                     # 00:01 daily
0 5  * * *   scrape_schedules.py                          # 05:00 daily
0 10 * * *   scrub_2026_backfill.py --all --resume        # 10:00 daily
*/5  * * * * watchdog.sh
*/5  * * * * refresh_feed.sh
0 2  * * 0   weekly_player_refresh.sh                     # Sunday 02:00
*/2  * * * * merge_captures.py                            # the single-writer merge
*/2  * * * * load_watchdog.sh                             # SIGTERM run_bot.py if load>30
```

**LaunchAgents (per CLAUDE.md, plists not in repo):** `~/Library/LaunchAgents/com.mazi.bot-manager.plist` auto-starts `bot_manager.py` on M4 and Mini.

**File-based IPC:**
- `active_bots.json` — bot registry, read/written with `fcntl.flock`.
- `bot_commands.json` — `bot_manager.py` ← external commands.
- `captures/bot_*.jsonl` — bots → `merge_captures.py`.
- `whatnot_auctions_live.json` — separate from `whatnot_auctions.json` so audits can run while bots write.

**Load shedding (`load_watchdog.sh`):**
```bash
# load_watchdog.sh — cron every 2 min
LOAD=$(uptime | awk -F'load averages:' '{print $2}' | awk '{print int($1)}')
if [ "$LOAD" -gt 30 ]; then
    pgrep -f "run_bot.py" | xargs -r kill -TERM
    sleep 3
    pgrep -f "run_bot.py" | xargs -r kill -9
```
Comment explicitly says **do not** touch Playwright scrapers — they're the core dataset.

### B.5 External integrations / per-source scrapers

| Source | File | Library | Auth |
|---|---|---|---|
| eBay (legacy) | `ebay_scraper.py` | requests + BeautifulSoup | none |
| eBay v2 | `ebay_scraper_v2.py` | playwright | none |
| eBay bulk | `ebay_bulk_scraper.py` | playwright | none |
| eBay completed | `ebay_completed_scraper.py` | **selenium** | none |
| eBay player | `ebay_player_scraper.py` | playwright | none |
| eBay images | `ebay_image_grabber.py` | playwright | none |
| 130point | `130point_scraper.py` | playwright | none |
| Memory Lane | `memorylane_scraper.py` | playwright | none |
| Bob's Watches | `bobs_watches_scraper.py` | playwright | none |
| MySlabs | `myslabs_scraper.py` | playwright | none |
| PSA | `psa_scraper.py` | playwright | none |
| COMC | `comc_scraper.py` | playwright | none |
| TCGPlayer | `tcgplayer_scraper.py` | playwright | none |
| PWCC | `pwcc_scraper.py` | playwright | none |
| Iconic | `iconic_scraper.py` | playwright | none |
| Lelands | `lelands_scraper.py` | playwright | none |
| SCP | `scp_scraper.py` | playwright | none |
| Alt.xyz | `alt_scraper.py` | playwright | none |
| Pristine | `pristine_scraper.py` | playwright | none |
| StarStock | `starstock_scraper.py` | playwright | none |
| Goldin | `goldin_scraper.py` | playwright | none (cookies) |
| Heritage | `heritage_scraper.py` | playwright | **`HA_EMAIL`/`HA_PASSWORD` + CAPTCHA** |
| Fanatics Collect | `fanatics_scraper.py` | playwright (browser cookies → API) | none |

**One selenium file:** `ebay_completed_scraper.py`. **One auth-required scraper:** `heritage_scraper.py`. **Library counts:** 36 files import Playwright, 14 import `requests`, 1 imports `selenium`.

**Supabase outbound:** `sync_to_supabase.py` pushes 3 tables (whatnot_auctions, market_comps, sellers).

### B.6 AI integrations (Gemini Vision)

17 files import `from google import genai`. Code paths:

**Models in use:**
- `gemini-2.5-flash` — full card ID (`batch_identify.py:121`, `batch_reader.py:182`).
- `gemini-2.5-flash-lite` — fast screening + cross-verify (`scrub_data.py:202, 604, 768`; `reidentify_all.py:207`).
- `claude-sonnet-4-6-20250220` — fallback in `batch_reader.py:205` (only Claude usage in repo).

**Canonical prompts in `card_id_prompts.py` (763 LOC), v7:**
- `SCREEN_PROMPT` (line 31) — pre-flight "is there a card?" check. Returns `card_visible/front_visible/back_only/back_text/what_i_see`.
- `BACK_ID_PROMPT` (line 49) — ID from back text only.
- `CARD_ID_PROMPT` (line 85) — full card ID.
- `COIN_ID_PROMPT` (line 270).
- Validators: `validate_card_id` (388), `validate_watch_id` (678), `validate_shoe_id` (703), `validate_purse_id` (722), `validate_coin_id` (742).
- Builders: `build_card_ocr` (521), `build_api_scan` (533) — emits `{"version": 7, ...}`.
- `PROMPT_VERSION = 7` (line 25) — stamped on every record's `api_scan.version`.

**API key cascade (duplicated 5x; one example from `run_bot.py:321-345`):**

```python
def _find_gemini_key():
    key = os.environ.get("GEMINI_API_KEY")
    if key and key != "your-key-here":
        return key
    env_file = os.path.join(os.path.dirname(os.path.abspath(__file__)), ".env")
    if os.path.exists(env_file):
        with open(env_file) as f:
            for line in f:
                if line.startswith("GEMINI_API_KEY="):
                    ...
    for profile in [os.path.expanduser("~/.zshrc"), os.path.expanduser("~/.bashrc")]:
        if os.path.exists(profile):
            ...
                if "GEMINI_API_KEY" in line and "export" in line:
                    match = re.search(r'["\']([A-Za-z0-9_-]{20,})["\']', line)
```

Same pattern is duplicated in `batch_identify.py:67-77`, `reidentify_all.py:116-122`, `batch_reader.py:445-470`, `scrub_data.py:845-861`.

**Inline vs. batch:**
- Bots default to capture-only — `MAZI_INLINE_GEMINI` env var off by default (`run_bot.py:53-55`).
- All identification happens in batch jobs: `batch_identify.py`, `reidentify_all.py`, `qc_manager.py` (the Mini's QC daemon).

**Rate limit handling:**
- Paid tier — no pre-throttle, just `time.sleep(0.5)` between requests.
- Retry on 503/429/UNAVAILABLE with 2s linear backoff x 3 (`batch_identify.py:118-138`).

---

## Cross-cutting findings

1. **The "CDN images never displayed" rule is enforced consistently** at four layers: HTTP (`main.py:34-40` SafeImages), services (`card_loader.py:39-46`), identification skip-lists (`batch_identify.py:91-100`, `reidentify_all.py:186-189`). Same constant string-prefix logic, not centralized in a shared module.

2. **Banned-sellers list has drifted between locations.** Backend `config.py:27` still lists `kkconsignment` as banned, but CLAUDE.md (2026-04-27) and `bot_manager.py:95-97` no longer ban it. Three sources of truth, two of them stale.

3. **No data-access layer.** 56 direct `open()` calls to JSON files across 21+ files use the `AUCTIONS_FILE` constant. Each call site re-implements locking and writeback. This is the biggest architectural risk if the project moves to Postgres (and `POSTGRES_MIGRATION_PLAN.md` at root suggests it's planned).

4. **`generate_feed.py` is the de-facto data spec.** At 3970 LOC it contains feed normalization, dedup, category detection, eBay matching, and HTML rendering. The backend's `services/` modules are explicit ports of slices of it (line ranges quoted in their docstrings). Until that file is decomposed, every backend feature requires porting another chunk.

5. **Backend is mostly cold.** Only `GET /api/stats` and `GET /api/health` exist. The CardSummary/CardsPage Pydantic models, dedup service, and category service are pre-wired but unwired. The CLAUDE.md-referenced "MaziDex Ops Dashboard" (port 8765) and "MAZI Public Site" (port 9009) are separate apps living on the M4 in `~/mazidex-dashboard/` and `~/mazi-ui-prototype/` — **not in this repo**. The FastAPI backend here looks like the future replacement substrate, not a currently load-bearing service.

6. **Hardcoded credentials.** `heritage_scraper.py:55-56` has `HA_EMAIL = "astavros34"` and `HA_PASSWORD = "[REDACTED-PASSWORD]"` as fallback defaults baked into source. Env vars override, but the defaults are still committed.

7. **Test surface is zero.** No `tests/` directory exists anywhere. `test_fanatics_rapid.py` and `test_public_access.py` at root are ad-hoc REPL scripts, not pytest. The two backends share zero tests.
