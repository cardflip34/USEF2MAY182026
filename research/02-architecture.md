# 02 — Architecture

Snapshot of the Mazi / whatnot-sniper system as of 2026-05-18. Read-only audit; no edits made.

## 1. System diagram

```mermaid
flowchart LR
    %% External
    WN[(Whatnot live streams)]:::ext
    EB[(eBay site + Browse API)]:::ext
    FN[(Fanatics, Heritage, Goldin,<br/>PWCC, PSA, 130point, ...)]:::ext
    GM[(Gemini API<br/>gemini-2.5-flash / flash-lite)]:::ext
    SB[(Supabase<br/>legacy sync)]:::ext

    %% Machines
    subgraph M3[M3 MacBook 8GB - dev]
      M3FEED[generate_feed.py + feed_server.py]
      M3CRON[cron: refresh_feed.sh<br/>merge_captures.py<br/>nightly_master_scrub.sh]
    end

    subgraph MINI[Mini - scrubbing]
      MINISCRUB[scrub_data.py<br/>cross_verify.py<br/>batch_identify.py<br/>reidentify_all.py]
    end

    subgraph M4[M4 Mac Mini - production capture]
      BM[bot_manager.py<br/>launchd supervisor]
      BOTS[run_bot.py x6<br/>Playwright Chromium]
      SMART[smart_capture.py<br/>frame buffer]
      WB[whatnot_browser.py<br/>DOM + WS hook]
      M4API[mazidex FastAPI<br/>uvicorn :8090]
      M4OPS[ops/scheduled_show_planner.py]
    end

    %% Datastores
    JSONL[(captures/bot_*.jsonl<br/>append-only)]
    MASTER[(whatnot_auctions.json<br/>2.7 GB master)]
    LIVE[(whatnot_auctions_live.json)]
    COMPS[(ebay_comps.json 804MB<br/>goldin/fanatics/pwcc/heritage)]
    SELLERS[(sellers.json<br/>active_bots.json<br/>fleet_claims.json)]
    IMAGES[(whatnot_cards/<br/>96 GB images)]
    HTML[(sold_comps_feed.html)]
    PG[(Postgres on Neon<br/>+ R2 images<br/>FUTURE)]:::future

    %% Capture flow
    WN -->|playwright DOM + video frames| WB
    WB --> BOTS
    BOTS --> SMART
    SMART --> IMAGES
    BOTS --> JSONL
    BM -->|subprocess.Popen| BOTS
    BM -->|scan for streams| WN
    BM <--> SELLERS

    %% Merge flow
    JSONL -->|cron */2m| M3CRON
    M3CRON -->|atomic rewrite| MASTER

    %% Inline + batch ID
    BOTS -.->|inline opt-in| GM
    MINISCRUB -->|batch + scrub| GM
    MINISCRUB <--> MASTER
    MINISCRUB <--> IMAGES

    %% Scrapers
    EB --> SCRAPERS[ebay_*_scraper.py<br/>requests + playwright]
    FN --> SCRAPERS
    SCRAPERS --> COMPS

    %% Feed render
    MASTER --> M3FEED
    LIVE --> M3FEED
    COMPS --> M3FEED
    IMAGES --> M3FEED
    M3FEED --> HTML
    M3FEED -->|cron */5m via refresh_feed.sh| HTML

    %% FastAPI
    MASTER --> M4API
    COMPS --> M4API
    SELLERS --> M4API
    IMAGES -->|/images/ SafeImages| M4API

    %% External sync legacy
    MASTER -.-> SB

    %% rsync between machines
    M4 <-->|rsync| M3
    MINI <-->|rsync| M3

    %% Future
    MASTER -.->|migration plan| PG
    IMAGES -.->|migration plan| PG

    classDef ext fill:#2b2b2b,stroke:#999,color:#fff
    classDef future fill:#1a3a1a,stroke:#5b5,color:#9f9,stroke-dasharray:4 4
```

Machine roles per CLAUDE.md "Machine Roles" memory + `bot_manager.py:848-859`: **M4 Mini = bots only**, **other Mini = scrubbing only**, **M3 MacBook = dev + feed**. CLAUDE.md's older description (M3 captures, Mini scrubs) is superseded by user-confirmed 2026-05-12 notes; both machines still run the LaunchAgent.

## 2. Component table

| Module | Role | Runs where | Inputs | Outputs |
|---|---|---|---|---|
| [run_bot.py:1](run_bot.py:1) | DOM bot, one per stream | child of `bot_manager` (Popen) or manual `nohup`; non-headless on Mini, headless on MacBook | `whatnot_auctions.json` (load only, `:570`), Whatnot live stream | `captures/bot_<pid>.jsonl` (`:613`), `whatnot_cards/card_*.jpg`, `whatnot_cards/proof_*.jpg`, `active_bots.json` |
| [whatnot_browser.py:40](whatnot_browser.py:40) | Playwright Chromium wrapper | imported by `run_bot.py:38` | stream URL, `browser_state/whatnot_cookies.json` | `read_auction_data()` dict (`:319`), `capture_video_frame()` ndarray (`:800`), WS buffer (`:925`) |
| [smart_capture.py:76](smart_capture.py:76) | Frame buffer + best-frame picker | in-process inside `run_bot.py:492` | `(video_frame, proof_frame, phase)` (`:143`) | saves `proof_*.jpg` + `card_*.jpg` via `process_auction()` (`:816`) |
| [bot_manager.py:1](bot_manager.py:1) | Fleet supervisor | daemon (launchd plist `com.mazi.bot-manager.plist`) or manual | Whatnot category pages, `sellers.json`, `coin_sellers.json`, `bot_commands.json` | `subprocess.Popen` of `run_bot.py` (`:619-639`), `active_bots.json`, `logs/mgr_*.log` |
| [merge_captures.py:1](merge_captures.py:1) | Single-writer merger | cron `*/2m` (`crontab.mazidex`) | `captures/bot_*.jsonl` | `whatnot_auctions.json` (atomic temp-rename, `:59,186`) |
| [batch_identify.py:1](batch_identify.py:1) | Batch Gemini ID | ad-hoc CLI | `whatnot_auctions.json`, `whatnot_cards/card_*` | enriched `whatnot_auctions.json` (`api_scan`, `card_ocr`) (`:204-218`) |
| [reidentify_all.py:158](reidentify_all.py:158) | Two-step screen → ID | ad-hoc CLI | `whatnot_auctions.json`, card images | rewrites entries; deletes "no card visible" (`:301-305`) |
| [scrub_data.py:1](scrub_data.py:1) | 6-layer cross-verify + price + enhance + auction type | ad-hoc + step in `nightly_master_scrub.sh` | `whatnot_auctions.json`, proof images, Gemini | rewrites `_verified` block + `card_ocr` (`:316-368`) |
| [cross_verify.py:857](cross_verify.py:857) | Match WN entries to comp DB | importable (used by `run_bot.py` inline path) + standalone | `whatnot_auctions.json`, `ebay_comps.json` (+goldin/fanatics) | `cross_verify` + `price_history` blocks in entries |
| [generate_feed.py:3546](generate_feed.py:3546) | Build HTML feed | cron `*/5m` via `refresh_feed.sh` | `whatnot_auctions.json` (`:302`), `whatnot_auctions_live.json` (`:3558`), `ebay_comps.json` (`:733`), goldin/fanatics/heritage, `whatnot_cards/`, `player_comps.json` | `sold_comps_feed.html` (174KB script writes static HTML) |
| [feed_server.py:30](feed_server.py:30) | Approve/delete buttons | port 8787, stdlib `HTTPServer` (blocking) | POST `/approve`, `/delete` | rewrites entire `whatnot_auctions.json` per click (`:70,81`) |
| [live_feed.py:1](live_feed.py:1) | Terminal ANSI ticker | ad-hoc, polls every 2 s | `whatnot_auctions.json` | stdout |
| [mazidex/backend/app/main.py:24](mazidex/backend/app/main.py:24) | FastAPI app | `uvicorn` on `:8090` (per `run.sh`) | JSON snapshot via `cache.reload_now()` | `GET /api/stats`, `GET /api/health`, `GET /images/*` (`SafeImages` blocks `cdn_`/`product_`, `:34-44`) |
| [mazidex/backend/app/cache.py:37](mazidex/backend/app/cache.py:37) | In-memory snapshot + 300 s reloader thread | inside FastAPI process | 9 JSON files (`config.py:9-19`) | `Snapshot` dataclass swapped atomically (`:38-62`) |
| [ops/scheduled_show_planner.py:1](ops/scheduled_show_planner.py:1) | Daily show planner + ranker | non-headless manual (per memory, LaunchAgent paused) | Whatnot scheduled-shows page, `sellers.json` | daily plan + report |
| [sync_to_supabase.py:1](sync_to_supabase.py:1) | Legacy cloud sync | ad-hoc | local JSON | Supabase tables (`:46`) — superseded by Neon plan |
| [export_feed.py:1](export_feed.py:1) | SQLite/JSON/CSV export | ad-hoc | `whatnot_auctions.json` | `mazi_feed.sqlite` (`:209`) |
| [scrub_2026_backfill.py:1](scrub_2026_backfill.py:1) | Yearly backfill | cron daily 10:00 | `whatnot_auctions.json`, eBay seeded queries | enriched entries |
| Scrapers (`ebay_bulk_scraper.py`, `goldin_scraper.py`, `heritage_scraper.py`, `fanatics_scraper.py`, `pwcc_scraper.py`, `pristine_scraper.py`, `lelands_scraper.py`, `myslabs_scraper.py`, `iconic_scraper.py`, `memorylane_scraper.py`, `bobs_watches_scraper.py`, `tcgplayer_scraper.py`, `starstock_scraper.py`, `comc_scraper.py`, `130point_scraper.py`, `psa_scraper.py`, `scp_scraper.py`, `alt_scraper.py`, `whatnot_seeded_ebay_scrape.py`) | Source-specific scrapers | ad-hoc / nightly bash wrappers (`nightly_master_scrub.sh`, `scrape_everything.sh`) | Playwright DOM (one source each) | `<source>_comps.json` + resume `*_progress.json` |
| [ebay_pricer.py:10](ebay_pricer.py:10) | eBay Browse API client | imported by scrapers needing real eBay API | OAuth client-credentials | item summary search results |

## 3. Sync vs async boundaries

- **HTTP servers (2)**: `mazidex/backend` FastAPI on `:8090` (uvicorn, sync handlers, no DB); `feed_server.py` on `:8787` (stdlib BaseHTTPRequestHandler, blocking, single-threaded, rewrites 2.7 GB JSON per click — `feed_server.py:62,70,81`).
- **Background loops**: only one — `cache.start_background_reloader()` daemon thread in `mazidex/backend/app/cache.py:65-79`, sleeps `RELOAD_SECONDS=300` then reruns `reload_now()`. Inside `bot_manager.py:918` is also a `while True` poll loop with `SCAN_INTERVAL=60`, `HEALTH_CHECK_INTERVAL=30` — that process is a daemon, not a server.
- **Cron**: 8 entries in `crontab.mazidex` (every 2 min: `merge_captures.py`, `load_watchdog.sh`; every 5 min: `watchdog.sh`, `refresh_feed.sh`; daily 00:01: `nightly_master_scrub.sh`; daily 05:00: `scrape_schedules.py`; daily 10:00: `scrub_2026_backfill.py`; weekly Sun 02:00: `weekly_player_refresh.sh`).
- **launchd**: `~/Library/LaunchAgents/com.mazi.bot-manager.plist` autostarts `bot_manager.py` on M4 + Mini (Mini's is wrong per memory).
- **One-shot CLIs**: every scrub/scrape/identify script is a `python3 foo.py` invocation that loads JSON, processes, atomic-writes, exits.
- **Subprocess fleet**: `bot_manager.py:634` uses `subprocess.Popen([...python3, run_bot.py, --managed, url])` to spawn per-stream child processes. Children write to `captures/bot_<pid>.jsonl` (append-only), parent supervises via `ps` count + `active_bots.json` heartbeats.
- **Websockets — incoming only**: `whatnot_browser.py:141` hooks `page.on("websocket", ...)` to buffer 100 frames from Whatnot's WS for diagnostic `get_websocket_messages()` (`:925`). The bot's primary path is `page.evaluate()` DOM scraping (`whatnot_browser.py:348`). No websocket *server*.
- **Queues**: none. No SQS, no Rabbit, no Redis, no Kafka. The append-only JSONL + cron merge is the entire message bus.
- **IPC**: `bot_commands.json` is a polled inbox the user writes to and `bot_manager.py:954` reads. `active_bots.json` is a polled heartbeat file the children write and the manager reads. `fleet_claims.json` is rsync'd between M3 and Mini in `refresh_feed.sh` for cross-machine seller dedup.

## 4. External integrations

| API | SDK / mechanism | Used in |
|---|---|---|
| **Whatnot live streams** | Playwright sync Chromium, DOM `page.evaluate` + `page.on("websocket")` for buffering | [whatnot_browser.py:108-141](whatnot_browser.py:108), [dom_recon.py](dom_recon.py:1), [bot_manager.py:374](bot_manager.py:374), [scrape_schedules.py:69](scrape_schedules.py:69), [ops/scheduled_show_planner.py:350](ops/scheduled_show_planner.py:350) |
| **Gemini API** | `from google import genai` + `genai.Client(api_key=...)` → `client.models.generate_content(model="gemini-2.5-flash" \| "flash-lite", ...)` | [run_bot.py:47,501,1144](run_bot.py:1144), [batch_identify.py:63,78,121](batch_identify.py:121), [reidentify_all.py:113,164,134](reidentify_all.py:134), [scrub_data.py:38,157,201](scrub_data.py:201), [smart_capture.py:1168](smart_capture.py:1168), [card_reader.py](card_reader.py:1), [batch_reader.py](batch_reader.py:1), `phase_c_*.py`, `recover_database.py`, `rescan_*.py`, `recrop_cards.py`, `qc_manager.py`, `verify_backs.py`, `prototype_video_bot.py` (17 files total) |
| **eBay Browse API** | `requests` + OAuth client-credentials | [ebay_pricer.py:10,23,47](ebay_pricer.py:23) — only file calling real eBay API |
| **eBay sold-listings HTML** | `requests.get` (HTML) + Playwright (logged-in / dynamic) | [ebay_scraper.py:111](ebay_scraper.py:111) (requests), [ebay_bulk_scraper.py](ebay_bulk_scraper.py:1), [ebay_scraper_v2.py](ebay_scraper_v2.py:1), [ebay_player_scraper.py](ebay_player_scraper.py:1), [ebay_completed_scraper.py](ebay_completed_scraper.py:1), [whatnot_seeded_ebay_scrape.py](whatnot_seeded_ebay_scrape.py:1) |
| **Fanatics Live** | Playwright | [fanatics_scraper.py](fanatics_scraper.py:1), [fanatics_bot.py](fanatics_bot.py:1), [bot_manager_fanatics.py](bot_manager_fanatics.py:1), [run_bot_fanatics.py](run_bot_fanatics.py:1) |
| **Heritage Auctions** | Playwright (login required) | [heritage_scraper.py:32](heritage_scraper.py:32) |
| **Goldin / PWCC / Pristine / Lelands / MySlabs / Iconic / MemoryLane / Bob's Watches / TCGPlayer / StarStock / COMC / 130point / PSA / SCP / Alt** | Playwright | one scraper per source (see Component table) |
| **Supabase** (legacy) | `from supabase import create_client` | [sync_to_supabase.py:45](sync_to_supabase.py:45), [qc_manager.py](qc_manager.py:1). Superseded by the Neon migration. |

Only **3 `requests.get/post` call sites** exist in the entire codebase ([ebay_pricer.py:23,47](ebay_pricer.py:23) and [ebay_scraper.py:111](ebay_scraper.py:111)). Every other "scraper" is a Playwright DOM bot.

## 5. Process orchestration

```mermaid
flowchart TB
    LD[launchd<br/>com.mazi.bot-manager.plist]
    CRON[cron<br/>crontab.mazidex]
    USER[user shell<br/>nohup or bot_dashboard.sh]

    BM[bot_manager.py<br/>SCAN_INTERVAL=60s<br/>HEALTH=30s<br/>RAMP=300s]
    SCAN[scan loop<br/>Playwright scans 9 category URLs]
    CMDQ[bot_commands.json<br/>poll inbox]
    HC[health check<br/>ps + heartbeat]

    RB[run_bot.py<br/>--managed URL --category cat<br/>OR --auto-hunt]
    AB[active_bots.json<br/>heartbeat]
    JL[captures/bot_PID.jsonl<br/>append only]

    MC[merge_captures.py<br/>cron */2m<br/>SINGLE WRITER]
    LW[load_watchdog.sh<br/>cron */2m]
    WD[watchdog.sh<br/>cron */5m]
    RF[refresh_feed.sh<br/>cron */5m]
    NM[nightly_master_scrub.sh<br/>cron 00:01]

    MASTER[(whatnot_auctions.json)]

    LD --> BM
    CRON --> MC
    CRON --> LW
    CRON --> WD
    CRON --> RF
    CRON --> NM
    USER --> BM
    USER --> RB

    BM --> SCAN
    BM --> CMDQ
    BM --> HC
    BM -- subprocess.Popen --> RB
    RB --> AB
    RB --> JL
    HC --> AB
    LW -. kills bots if load>30 .-> RB

    JL --> MC
    MC --> MASTER
    RF -- rsync M3 ↔ Mini --> MASTER
    RF --> NM
```

Supervisor model:
- launchd starts `bot_manager.py` on boot (M4 + Mini per memory).
- Manager spawns N children via `subprocess.Popen`, where N is capped by `is_mini() ? 10 : 2` (`bot_manager.py:848`).
- Children: heartbeat into `active_bots.json` (`run_bot.py:398`); append captures to per-PID JSONL.
- Manager kills idle/stale children (`HEARTBEAT_TIMEOUT=300`, `IDLE_TIMEOUT=600`, `HUNTING_TIMEOUT=900`).
- Independent `load_watchdog.sh` cron kills bots when 1-min load > 30 (CLAUDE.md "MacBook Hard Limits").
- No restart-on-crash for bots — manager's next scan loop fills the slot.

Cron orchestration:
```
*/2m  merge_captures.py            (single-writer master JSON)
*/2m  load_watchdog.sh             (load > 30 → pkill bots)
*/5m  watchdog.sh                  (general health)
*/5m  refresh_feed.sh              (rsync + regen HTML)
00:01 nightly_master_scrub.sh      (4 scrubs sequentially with load<10 gate)
05:00 scrape_schedules.py          (Whatnot daily schedule)
10:00 scrub_2026_backfill.py       (resume-safe player backfill)
Sun 02:00  weekly_player_refresh.sh
```

The CLAUDE.md memory notes M4's load_watchdog runs **hourly not every-2-min** despite the crontab — operator should re-sync.

## 6. Postgres migration — target architecture (5 bullets)

Source: [POSTGRES_MIGRATION_PLAN.md:75-115](POSTGRES_MIGRATION_PLAN.md:75)

- **Compute**: managed **Postgres on Neon** (Launch tier, ~$19/mo). Primary branch for prod; dev branch for migration/scrub tests; logical replica reserved for analytics. PgBouncer pooler built-in to handle 1–8 concurrent bot writers; `psycopg_pool.ConnectionPool(min_size=1, max_size=8)` per process ([POSTGRES_MIGRATION_PLAN.md:404-414](POSTGRES_MIGRATION_PLAN.md:404)).
- **Storage**: **Cloudflare R2** bucket `mazi-cards` for 96 GB of images (~$2/mo, no egress). Bots upload to R2 first, then insert `auction_images` row with `r2://...` URL; `cdn_` images either skipped or kept under `role='cdn'` and excluded via partial index ([POSTGRES_MIGRATION_PLAN.md:206-221, 660-663](POSTGRES_MIGRATION_PLAN.md:206)).
- **Schema**: 9 first-cut tables — `auctions` (hot fields normalised, `raw`/`capture_quality`/`indicators` left as JSONB), `auction_identifications`, `auction_images`, `cross_verifications`, `price_history` (promoted out of nested `cross_verify.price_history[]` to kill 2.7 GB JSON bloat), `comps` (with `tsvector` + `pg_trgm` GIN for full-text + OBO partial index per CLAUDE.md rule), `sellers`, `active_bots` (UNLOGGED), `deleted_archive`, `scrape_progress` ([POSTGRES_MIGRATION_PLAN.md:128-356](POSTGRES_MIGRATION_PLAN.md:128)).
- **DAL**: new `mazi_db/` package — `connection.py` (psycopg pool), `models/auctions.py|comps.py|sellers.py|images.py|bots.py` with `upsert/fetch/query`, `migrations/00N_*.sql`, `scripts/import_*.py` (one-shot backfills using `ijson` + COPY for 864 K eBay rows in ~3 min), `legacy/json_shim.py` returning legacy-shaped dicts so `generate_feed.py` and friends can flip behind one env flag ([POSTGRES_MIGRATION_PLAN.md:378-449](POSTGRES_MIGRATION_PLAN.md:378)).
- **Cutover**: 8 phases over ~3 weeks, zero downtime — Phase 0 git init, Phase 1 schema+DAL, Phase 2 sellers/comps backfill, Phase 3 auctions backfill on Mini (not M3 — OOM risk), Phase 4 image upload to R2, Phase 5 `MAZI_DUAL_WRITE=1` for 7 days with nightly diff script, Phase 6 `MAZI_READ_FROM_DB=1` flip reads, Phase 7 cut JSON writes & retire `merge_captures.py` + `whatnot_auctions_mini.json` rsync, Phase 8 cleanup + optional pgvector ([POSTGRES_MIGRATION_PLAN.md:499-577](POSTGRES_MIGRATION_PLAN.md:499)). After Phase 7 every Mac talks to one pooled Neon DSN; no more `merge_captures.py`, no more cross-machine rsync of capture data.

Non-goals (explicit): no Kafka/Redis/RabbitMQ, no GraphQL, no microservices, no ML/embeddings (yet) ([POSTGRES_MIGRATION_PLAN.md:690-700](POSTGRES_MIGRATION_PLAN.md:690)).
