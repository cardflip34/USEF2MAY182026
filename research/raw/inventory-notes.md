# Raw inventory notes — /Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65

Worktree from branch `claude/sweet-chaum-4bfc65`. Single commit: `f7174b7 Initial snapshot before Postgres migration` (snapshot timestamp `Mon May 11 15:41:42 2026 -0700`).

All file mtimes inside the worktree are uniform (May 18 23:10) because the worktree was unpacked together — git mtimes are not informative. The main repo at `~/whatnot-sniper` has different mtimes; we infer live activity from there only for context. Recency callouts below are best-effort, derived from the snapshot commit + filename pattern.

## Directory tree at depth 1 (everything visible)

```
/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65
├── .claude/                       (local — not in repo; settings.local.json + launch.json)
├── .git                           (gitfile pointing to ../../.git/worktrees/sweet-chaum-4bfc65)
├── .gitignore                     (4 KB — explicitly excludes whatnot_cards/, all JSON data, all logs, etc.)
├── mazidex/                       (FastAPI backend — only subproject)
│   └── backend/
│       ├── app/
│       │   ├── __init__.py
│       │   ├── cache.py           (79 LOC)
│       │   ├── config.py          (27 LOC)
│       │   ├── main.py            (52 LOC)
│       │   ├── routers/
│       │   │   ├── __init__.py
│       │   │   └── stats.py       (58 LOC)
│       │   ├── schemas/
│       │   │   ├── __init__.py
│       │   │   └── responses.py   (44 LOC)
│       │   └── services/
│       │       ├── __init__.py
│       │       ├── card_loader.py (60 LOC)
│       │       ├── category.py    (39 LOC)
│       │       └── dedup.py       (61 LOC)
│       ├── requirements.txt       (5 lines, unpinned)
│       └── run.sh                 (uvicorn launcher)
├── ops/
│   └── scheduled_show_planner.py  (882 LOC)
├── research/                      (this audit's output — pre-created empty)
│   └── raw/
├── scripts/
│   ├── audit_set_normalization.py (147 LOC)
│   ├── scrub_veefriends_now.sh    (shell)
│   └── verify_mini_config.sh      (shell)
├── tools/
│   ├── ocr_verify                 (Mach-O arm64 binary, 71 KB)
│   ├── ocr_verify.swift           (57 LOC — VNRecognizeTextRequest wrapper)
│   └── validate_phase_a.py        (322 LOC)
├── 130+ Python files at root      (god-file central — see below)
├── 46 shell scripts at root       (cron, watchdogs, ops)
├── 37 *.md files at root          (orientation, phase command specs, briefs)
├── crontab.mazidex                (1 KB — the active cron rules)
├── bad_crops_list.txt             (979 bytes — list of broken crops)
└── tools/ocr_verify (Mach-O)      (1 native binary)
```

## Top-level file counts

| Type | Count |
|---|---|
| `.py` (all dirs) | 100 |
| `.sh` | 46 |
| `.md` | 37 |
| `.swift` | 1 |
| Mach-O binary | 1 (`tools/ocr_verify`) |
| `.txt` | 2 (`bad_crops_list.txt`, `mazidex/backend/requirements.txt`) |
| `.json` | 0 (all gitignored) |
| `.html` | 0 (all generated and gitignored) |

## Total LOC

- **Python:** 55,042 LOC across 100 files
- **Shell:** 3,810 LOC across 46 files
- **Markdown:** 10,871 LOC across 37 files
- **Swift:** 57 LOC, 1 file
- **All-up (.py + .sh + .md + .swift):** ~69,780 LOC

## God-file roster — Python files over 1000 LOC (10 files)

| File | LOC | Notes |
|---|---|---|
| `chrome_optic_parallel_reference.py` | 4,364 | "reference" — fossil/static reference copy |
| `prizm_parallel_reference.py` | 4,223 | "reference" — fossil/static reference copy |
| `generate_feed.py` | 3,970 | Main HTML feed generator (called every 5 min by cron) |
| `run_bot.py` | 2,830 | Whatnot DOM bot — the primary capture entry point |
| `master_bot.py` | 2,740 | OCR-driven legacy bot variant |
| `insert_grading_reference.py` | 1,820 | Lookup table for insert/grading designations |
| `smart_capture.py` | 1,701 | Image-capture helper imported by `run_bot.py` |
| `cross_verify.py` | 1,504 | eBay-title verification engine |
| `whatnot_browser.py` | 1,184 | Playwright wrapper used by all Whatnot bots |
| `price_sanity_check.py` | 1,176 | Price anomaly detector |

Also large but under 1000 LOC: `bot_manager.py` (1,084), `ebay_player_scraper.py` (1,055), `heritage_scraper.py` (984), `scrub_data.py` (909), `ops/scheduled_show_planner.py` (882), `card_id_prompts.py` (763), `130point_scraper.py` (748).

The two `*_reference.py` files smell like vendored snapshots. They are *not* imported anywhere by the bots — keeping them around bloats LOC counts unnecessarily.

## File grouping by area

### Bot / live-capture entry points (root)
- `run_bot.py` 2830 — primary Whatnot DOM bot
- `run_bot_ebay_live.py` 382 — eBay Live variant
- `run_bot_fanatics.py` 371 — Fanatics Live variant
- `bot_manager.py` 1084 — orchestrator (scans + launches bots)
- `bot_manager_ebay_live.py` 370
- `bot_manager_fanatics.py` 324
- `master_bot.py` 2740 — older OCR-based bot
- `fanatics_bot.py` 634
- `prototype_video_bot.py` 456 — Phase-8 video-record prototype
- `whatnot_browser.py` 1184 — Playwright wrapper (shared dep)
- `whatnot_screengrabber.py` 354
- `whatnot_chat.py` 112
- `smart_capture.py` 1701 — capture pipeline (shared dep)

### Scrapers (root, ~20 files)
- eBay: `ebay_scraper.py` 337, `ebay_scraper_v2.py` 717, `ebay_bulk_scraper.py` 731, `ebay_completed_scraper.py` 195, `ebay_player_scraper.py` 1055, `ebay_image_grabber.py` 227, `ebay_pricer.py` 189
- Marketplace: `goldin_scraper.py` 452, `fanatics_scraper.py` 564, `heritage_scraper.py` 984, `pwcc_scraper.py` 498, `lelands_scraper.py` 438, `iconic_scraper.py` 480, `pristine_scraper.py` 735, `memorylane_scraper.py` 233, `myslabs_scraper.py` 595, `starstock_scraper.py` 455, `scp_scraper.py` 472, `psa_scraper.py` 701, `tcgplayer_scraper.py` 585, `comc_scraper.py` 630, `130point_scraper.py` 748, `alt_scraper.py` 587, `bobs_watches_scraper.py` 220, `whatnot_seeded_ebay_scrape.py` 467

### Scrub / cross-verify / data quality (root)
- `scrub_data.py` 909 — main scrub pipeline
- `cross_verify.py` 1504 — eBay-title verifier
- `scrub_mutex.py` 123 — process-level lock helper
- `scrub_2026_backfill.py` 430 — 2026 player backfill
- `qc_manager.py` 534 — QC review coordinator
- `price_sanity_check.py` 1176 — price anomaly logic
- `review_processor.py` 167, `review_server.py` 108 — review tooling
- `verify_backs.py` 104 — image-side verification
- `clean_database.py` 189, `cleanup_data.py` 231, `cleanup_images.py` 310, `recover_database.py` 490, `rebuild_json.py` 78
- `recrop_cards.py` 268, `fix_all_photos.py` 301
- `batch_identify.py` 221, `batch_reader.py` 652, `reidentify_all.py` 308
- `rescan_unscanned.py` 112, `rescan_unknowns.py` 125
- `card_id_prompts.py` 763 — Gemini prompts
- `card_reader.py` 430, `card_parser.py` 52, `auto_bidder.py` 30, `alert_logic.py` 27, `price_memory.py` 36
- `phase_c_overnight.py` 320, `phase_c_part_a.py` 240
- `dom_recon.py` 421, `throttled_priority_backfill.py` 247
- `merge_captures.py` 249, `merge_mini_captures.py` 92, `merge_priority_players_into_pc.py` 159
- `live_ticker.py` 48, `live_feed.py` 136

### Feed-generation / export (root)
- `generate_feed.py` 3970 — emits `sold_comps_feed.html` (gitignored)
- `export_feed.py` 511 — SQLite/JSON/CSV exports
- `feed_server.py` 107 — approve/delete actions over HTTP
- `load_ebay_data.py` 93
- `sync_to_supabase.py` 279

### Backend / API (`mazidex/backend/app/`)
- `main.py` 52 — FastAPI bootstrap, mounts `/api` + `/images` (rejects `cdn_*`)
- `cache.py` 79 — in-memory snapshot reloaded every 300 s
- `config.py` 27 — DATA_ROOT resolution + banned-seller set
- `routers/stats.py` 58 — `/api/stats` endpoint
- `schemas/responses.py` 44 — Pydantic models
- `services/card_loader.py` 60, `services/category.py` 39, `services/dedup.py` 61

### Ops / shell scripts (46 total at root + 2 in scripts/)
Categories of shell scripts:
- Cron tasks: `nightly_master_scrub.sh`, `nightly_scrape.sh`, `weekly_player_refresh.sh`, `watchdog.sh`, `load_watchdog.sh`, `refresh_feed.sh`, `feed_refresh.sh`
- Bot monitoring: `bot_status.sh`, `bot_status_all.sh`, `bot_dashboard.sh`, `monitor_bots.sh`, `monitor_scraper.sh`, `overnight_dashboard.sh`, `autonomous_watchdog.sh`, `category_watchdog.sh`
- Bot launch: `launch_coin_bot.sh`, `launch_backfill_after_shaq.sh`, `master_launcher.sh`, `auto_launch_shaq_backfill.sh`, `deploy_category_fleet.sh`, `send_bot.sh`
- Scrape orchestration: `scrape_all.sh`, `scrape_everything.sh`, `scrape_round2.sh`, `scrape_monitor.sh`, `ebay_queue.sh`, `ebay_coin_queue.sh`, `run_ebay_queue.sh`, `resume_ebay_scrapes.sh`, `batch2_players.sh`, `batch3_combined.sh`, `thin_player_batch.sh`, `live_scrape.sh`, `live_sales.sh`, `live_feed.sh`, `live_loop.sh`, `hourly_tracker.sh`
- Recovery: `recover_cards.sh`, `veefriends_scrub.sh`, `scripts/scrub_veefriends_now.sh`
- Multi-machine: `m4_mini_bootstrap.sh`, `m4_mini_rsync.sh`, `mini_setup.sh`, `scripts/verify_mini_config.sh`
- Categories: `run_category_tests.sh`

### Test files
Two at root, no `tests/` dir:
- `test_fanatics_rapid.py` 117 — Fanatics-specific probe
- `test_public_access.py` 123 — public access probe

No `pytest.ini`, `conftest.py`, or CI config. Neither file is an actual unit test — both look like one-shot scripts.

### Tools (`tools/`)
- `validate_phase_a.py` 322 — phase A validator
- `ocr_verify.swift` 57 — Apple Vision OCR wrapper
- `ocr_verify` — compiled Mach-O arm64 binary of the above

### Scripts (`scripts/`)
- `audit_set_normalization.py` 147
- `scrub_veefriends_now.sh`
- `verify_mini_config.sh`

### Reference fossils
- `chrome_optic_parallel_reference.py` 4364
- `prizm_parallel_reference.py` 4223
- `insert_grading_reference.py` 1820
- `card_detection_reference.md` (34 KB)

None of these are imported anywhere — they're snapshots kept around as documentation.

## Entry points

### Python bot entry points
- `run_bot.py` — Whatnot DOM bot. `python3 -u run_bot.py [--headless] [--auto-hunt] [--category pokemon|coins] [URL]`
- `bot_manager.py` — fleet orchestrator. `python3 bot_manager.py [--max-bots N] [--dry-run]`
- `run_bot_ebay_live.py` / `run_bot_fanatics.py` — per-platform variants
- `bot_manager_ebay_live.py` / `bot_manager_fanatics.py` — per-platform managers
- `master_bot.py` — legacy OCR-driven bot (deprecated by `run_bot.py` based on size + name)
- `prototype_video_bot.py` — Phase-8 prototype

### Python pipeline entry points
- `batch_identify.py` — Gemini ID for unscanned cards
- `reidentify_all.py` — two-step screen + ID
- `scrub_data.py` — `python3 scrub_data.py [--verify-only|--prices-only|--enhance-only]`
- `cross_verify.py` — `python3 cross_verify.py [--verify|--rescan|--parse-ebay]`
- `generate_feed.py` — `python3 generate_feed.py [--open]`
- `export_feed.py` — `python3 export_feed.py [--format sqlite|json|csv]`
- `scrape_schedules.py` — cron-driven schedule scraper
- `merge_captures.py` — cron-driven (every 2 min)
- `scrub_2026_backfill.py` — daytime cron-driven backfill
- `ops/scheduled_show_planner.py` — read-only scheduled-shows planner

### Server entry points
- `mazidex/backend/run.sh` → `python3 -m uvicorn app.main:app --port 8090 --reload`
- `mazidex/backend/app/main.py` — FastAPI app, port 8090 (configurable via `MAZIDEX_PORT`)
- `feed_server.py` — small approve/delete API, default port 8787
- `review_server.py` — review dashboard server on Mini (port 8080)

### Cron entries (from `crontab.mazidex`)
```
1 0 * * *     nightly_master_scrub.sh         (00:01 nightly scrubs, serial)
0 5 * * *     scrape_schedules.py             (05:00 schedule scraper)
0 10 * * *    scrub_2026_backfill.py --all    (10:00 daily backfill, resume-safe)
*/5 * * * *   watchdog.sh                     (bot watchdog every 5 min)
*/5 * * * *   refresh_feed.sh                 (feed regen + rsync every 5 min)
0 2 * * 0     weekly_player_refresh.sh        (Sunday 02:00)
*/2 * * * *   merge_captures.py               (every 2 min)
*/2 * * * *   load_watchdog.sh                (kills bots if load >30)
```

## Package management

- **Only one** `requirements.txt`: `mazidex/backend/requirements.txt` (5 deps for FastAPI/uvicorn/pydantic/httpx/apscheduler, version-pinned).
- **Zero** root-level `requirements.txt`. The 130+ Python files at root run from system `python3` against a shared env on each machine — there is no project-level dependency manifest. Required packages (cv2, numpy, playwright, google-genai, etc.) are installed manually per-machine.
- No `pyproject.toml`, no `Pipfile`, no `poetry.lock`, no `setup.py`, no `setup.cfg`.
- No JS at all: no `package.json`, no `pnpm-workspace.yaml`, no `turbo.json`, no `lerna.json`, no `node_modules/`. HTML feed is generated by Python — pure templating.
- No `Dockerfile`, no `docker-compose.yml`.

## CI / tests / READMEs / licenses

- **No CI config** anywhere (`.github/`, `.circleci/`, `.gitlab-ci.yml`, `Jenkinsfile`, `.travis.yml` — all absent).
- **No `tests/`** directory. Two root-level `test_*.py` files exist but neither is a pytest suite — both look like ad-hoc probes (`test_fanatics_rapid.py`, `test_public_access.py`).
- **No README**, no `LICENSE`, no `CONTRIBUTING.md`. `CLAUDE.md` doubles as orientation doc.

## 37 markdown files at root — classification

| Bucket | Files |
|---|---|
| Orientation / always-on (5) | `CLAUDE.md`, `AGENTS.md`, `STATUS.md`, `BACKLOG.md`, `CHANGELOG.md` |
| Phase-12 command specs (10) | `PHASE12B1_…INSPECT…`, `PHASE12B2_…CLUSTER_LAUNCH_BLOCK_DESIGN…`, `PHASE12B3_…FAILURE_TAXONOMY…`, `PHASE12B5_LAUNCH_BLOCK…`, `PHASE12B6_EVIDENCE_FLAGS…`, `PHASE12B7_PRICE_GUARD…`, `PHASE12B8_CLUSTER_PICKER…`, `PHASE12B8_ULTRAREVIEW…`, `PHASE12_WRITEPATH_AUDIT…` |
| Phase-11 command specs (2) | `PHASE11_GALLERY_COMMAND.md`, `PHASE11A_CONTROLS_COMMAND.md` |
| Header / branding command specs (4) | `HEADER_AI_BRANDING_COMMAND.md`, `HEADER_RESTRUCTURE_COMMAND.md`, `HEADER_SIMPLIFY_COMMAND.md`, `AI_BRANDING_ADDON.md` |
| Other command specs (3) | `CROSS_VERIFY_COMMAND.md`, `GIT_PROTECT_COMMAND.md`, `MAZI_9009_THROUGHPUT_FIX_BRIEF.md` |
| Postmortems / fix notes (3) | `CAPTURE_PIPELINE_FIX.md`, `GALLERY_COMPREHENSIVE_FIX.md`, `PREFLIGHT_DIAGNOSTIC.md` |
| Session recaps / briefs (4) | `SESSION_SUMMARY_20260428.md`, `MORNING_BRIEF_20260429.md`, `session_recap_20260330.md`, `session_recap_20260402.md` |
| Postgres / migration (1) | `POSTGRES_MIGRATION_PLAN.md` (37 KB — the big one) |
| Strategy / planning (3) | `mazi_vision_data_strategy.md`, `fleet_allocation.md`, `m4_mini_checklist.md` |
| References (2) | `card_detection_reference.md`, `LESSONS.md` |
| Issues (1) | `NEW_ISSUES.md` |

Heavy bias toward operational / one-off "command specs" rather than evergreen architecture docs.

## Key observations for the refactor

1. **Repo is a flat Python monorepo with one FastAPI subproject.** No workspace tooling.
2. **`generate_feed.py` (3,970 LOC) is one of the highest-risk god-files** — touched by every refactor since the comp pipeline serves both the legacy HTML and now the new FastAPI cache.
3. **`run_bot.py` (2,830 LOC) and `master_bot.py` (2,740 LOC)** clearly overlap; one is the active path, one is legacy. `master_bot.py` imports `whatnot_screengrabber` (different DOM strategy), `run_bot.py` imports `whatnot_browser` + `smart_capture`.
4. **Two `*_reference.py` files (~8,600 LOC combined) are unused fossils** — nothing imports them.
5. **The FastAPI backend is brand new and tiny (~360 LOC).** It reads the same JSON files the legacy pipeline produces. The "before Postgres migration" snapshot means the JSON-loading code in `cache.py` + `card_loader.py` is the bridge that's about to be replaced.
6. **Zero test coverage.** Two `test_*.py` files exist but they're probes, not assertions.
7. **CLAUDE.md is the only entry-point doc.** There's no README; new contributors must read `CLAUDE.md` + `POSTGRES_MIGRATION_PLAN.md`.
