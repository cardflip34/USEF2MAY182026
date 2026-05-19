# Raw notes — quality / tech debt / gaps audit

## Test inventory
- `find . -name "test_*.py" -o -name "*_test.py" -o -name "tests" -type d` finds:
  - `./test_public_access.py` — Playwright exploratory script that probes Whatnot DOM. Function `test_public()` but no assertions, only `print()`. Not a unit test.
  - `./test_fanatics_rapid.py` — top-level Playwright script (no functions, no assertions). Not a unit test.
- **Zero `tests/` directories** anywhere in the repo (excluding `.git`/`venv`).
- **Zero `pytest.ini`, `tox.ini`, `conftest.py`** anywhere.
- **No `unittest.TestCase` subclasses** confirmed in spot grep.
- The two `test_*.py` files are **exploratory recon scripts**, not a test suite.

## Coverage / Linters / Formatters / CI
- `find` for `ruff.toml`, `pyproject.toml`, `setup.cfg`, `.flake8`, `.pylintrc`, `mypy.ini`, `pyrightconfig.json`, `.pre-commit-config.yaml`, `.coveragerc`, `pytest.ini`, `tox.ini` — all returned **nothing** (only `./mazidex/backend/requirements.txt`).
- `find . -maxdepth 3 -name "setup.py"` — nothing.
- `find . -maxdepth 2 -name "Pipfile*" -o -name "poetry.lock"` — nothing.
- `ls .github` — `No such file or directory`. **No CI.**
- Only dependency manifest: `mazidex/backend/requirements.txt` (5 lines):
  ```
  fastapi==0.115.5
  uvicorn[standard]==0.32.1
  pydantic==2.10.2
  httpx==0.28.0
  apscheduler==3.11.0
  ```
- **Root has no `requirements.txt`.** Bot/scraper deps (`playwright`, `google-genai`, `cv2`, etc.) are not pinned anywhere in the repo.

## Type safety
- `grep -rn "from __future__ import annotations"` → only `ops/scheduled_show_planner.py:21`.
- Return-type arrow `->` counts:
  - `ops/scheduled_show_planner.py`: 16 (heavily annotated, recently written)
  - `generate_feed.py`: 6 (out of 26 functions)
  - `bot_manager.py`: 3 (out of 23 functions)
  - `run_bot.py`: 0 (out of 40 functions)
  - mazidex backend: typed (uses pydantic + return annotations)
- Backend has `pydantic` types via `requirements.txt`, but no mypy/pyright config.

### Sample function signatures
`generate_feed.py`:
- `def _valid_image(path):` (line 33) — no annotations
- `def detect_category(title="", search_query="", sport=""):` (line 42)
- `def load_cards():` (line 300)
- `def generate_html(cards, extra_cards=None, full_db_count=0, full_db_stats=None, ...):` (line 1337)

`run_bot.py`:
- `def _valid_image(path):` (line 33) — duplicate of generate_feed
- `def _is_mini_host():` (line 123)
- `def _read_active_bots():` (line 348)
- `class DOMBot: def __init__(self):` (line 489) — no annotations on any method

`bot_manager.py`:
- `def verify_bot_code():` (line 124)
- `def log(msg, level="INFO"):` (line 142)
- `def score_stream(title, viewers=0, seller="", known_sellers=None, category_hint=None, source_weight=0):` (line 181)
- `def launch_bot(url, category=None, log_name=None, max_bots=None):` (line 608)

`ops/scheduled_show_planner.py` (different style):
- `def _log(msg: str, quiet: bool = False, level: str = "INFO") -> None:`
- `def _is_veefriends(show: dict) -> bool:`
- `def rank_show(show: dict, sellers: dict, banned: set[str]) -> dict:`
- `def build_plan(shows: list[dict], slots_per_category: dict[str, int]) -> dict:`

## God files (LOC ranked)
| LOC | File | Role | def count |
|-----|------|------|-----------|
| 4364 | chrome_optic_parallel_reference.py | Static reference data: Topps Chrome/Donruss Optic parallel tiers 2020-2025 | 10 |
| 4223 | prizm_parallel_reference.py | Static reference data: Panini Prizm parallel tiers | 6 |
| 3970 | generate_feed.py | Build sold-comps HTML feed (huge embedded JS/CSS) | 26 |
| 2830 | run_bot.py | DOMBot capture loop, single class | 40 |
| 2740 | master_bot.py | Legacy OCR/screen-grab bot (predecessor to run_bot) | 54 |
| 1820 | insert_grading_reference.py | Static reference for grading inserts | 5 |
| 1701 | smart_capture.py | Video-frame proof+card capture engine | 36 |
| 1504 | cross_verify.py | Card cross-verification engine (vs eBay comps) | 17 |
| 1184 | whatnot_browser.py | Playwright-based DOM extraction wrapper | 23 |
| 1176 | price_sanity_check.py | Price anomaly detection vs historical comps | 15 |
| 1084 | bot_manager.py | Bot fleet orchestrator v2 | 23 |
| 1055 | ebay_player_scraper.py | Per-player eBay sold-listings scraper | — |
| 984 | heritage_scraper.py | Heritage auction scraper | — |
| 909 | scrub_data.py | Post-capture verification + cleanup | — |

The two largest files (`chrome_optic_parallel_reference.py`, `prizm_parallel_reference.py`) appear to be **data dictionaries** (parallel-tier lookup tables), not logic.

## TODO/FIXME/HACK comments
- `grep -rn -E "\b(TODO|FIXME|HACK)\b"` (word-bounded):
  - `sync_to_supabase.py:81:    "card_image_url": None,  # TODO: fill after image upload`
  - `run_category_tests.sh:18:# TODO: extend auto-hunt to scan whatnot.com/category/{watches,sneakers,...}`
- Only **2 real TODOs** in the entire codebase.
- The 7 hits from looser regex included `$X,XXX` price patterns (false positives).

## Exception handling
- **Bare `except:` count: 49** (across 88 .py files). Top offenders:
  - `run_bot_fanatics.py`: 7
  - `bot_manager_ebay_live.py`: 4
  - `run_bot_ebay_live.py`: 6 (multiple sites are mostly clones)
  - `cleanup_data.py`: 4
  - `ebay_image_grabber.py`: 2 inline `except: pass`
- `except Exception:` files (top counts):
  - run_bot.py: 27, whatnot_browser.py: 11, prototype_video_bot.py: 9, heritage_scraper.py: 8, bot_manager.py: 8, myslabs_scraper.py: 7, alt_scraper.py: 7
- Swallowed exceptions (`except Exception: pass`) ≈ 390 instances (line-pair grep).
- **Specific named excepts: 410 total** (`except [A-Z]`), filtered: includes `Exception`, plus a handful of `PlaywrightTimeout`, `KeyboardInterrupt`, `BlockingIOError`, `ValueError`, `ImportError`, `OSError`. Genuine non-Exception count is small.

## Logging
- `grep -rn "import logging"` → **0 files**.
- `grep -rn "logging.getLogger"` → 0.
- `grep -l "print("` → **88 files** (every Python file).
- run_bot.py: 149 `print()` calls. generate_feed.py: 25. master_bot.py: 129. cross_verify.py: 88. scrub_data.py: 63.
- bot_manager.py rolls its own logger:
  ```py
  def log(msg, level="INFO"):
      ts = datetime.now().strftime("%H:%M:%S")
      prefix = {"INFO": "  ", "LAUNCH": "🟢", "KILL": "🔴", ...}
      print(f"[{ts}] {prefix.get(level, '  ')} {msg}", flush=True)
  ```
- The backend `mazidex/backend/app/main.py:14` uses `print()` even in production code.

## Observability
- `grep -rln "sentry\|prometheus\|statsd\|opentelemetry\|datadog"` — **0 files**.
- No `/metrics` endpoint, no `/api/health` instrumentation, no error tracker.
- Backend has `/api/health` (mazidex/backend/app/main.py:49):
  ```py
  @app.get("/api/health")
  def health():
      s = cache.get()
      return {"status": "ok", "loaded_at": s.loaded_at}
  ```

## DB migrations
- No `alembic/`, no `migrations/` directories.
- `POSTGRES_MIGRATION_PLAN.md` exists (37 KB) — pre-migration planning, no Alembic in repo yet.

## Backups
- `grep -rln "BACKUP\|backup\|.bak"` finds many `.py` referencing backup of JSON files internally (e.g., `cleanup_data.py`, `rebuild_json.py`) but **no scripted backup-to-cold-storage** routine.
- `refresh_feed.sh` runs feed builds but doesn't snapshot data.
- Recovery scripts: `recover_database.py` (490 LOC), `recover_cards.sh` (596 bytes) exist for emergency restore from JSONL backups.

## Rate limiting / input validation (backend)
- Backend has CORS wide open: `allow_origins=["*"]` (main.py:28) with `# tighten later` comment.
- No rate-limit middleware (`slowapi`/`fastapi-limiter` not installed).
- Single read-only route `/api/stats` (no inputs to validate).
- Pydantic schemas exist in `mazidex/backend/app/schemas/responses.py` (44 LOC): `StatsResponse`, `CardSummary`, `CardsPage` — only responses, no request models because there are no body inputs.

## Accessibility (generate_feed.py)
- `grep -c "alt=" generate_feed.py` → 5 hits.
- Examples (lines 2006, 2019, 2379, 2385, 3339):
  - `<img class="dh-img" src="..." alt="Daily High Card">`
  - `<img id="cmMainImg" src="" alt="card">`
  - `<img src="..." alt="card" loading="lazy">`
  - One `alt=""` decorative.
- No `aria-` attributes anywhere in generate_feed.py.
- For a 3970-LOC HTML generator with many image cards, only 5 alt tags. Most images miss accessible text.

## Documentation
- 37 .md files at root. Mostly project/phase/session notes:
  - **No README.md.**
  - Phase docs: `PHASE11_GALLERY_COMMAND.md`, `PHASE11A_CONTROLS_COMMAND.md`, `PHASE12B1`...`PHASE12B8` (8 of these), `PHASE12_WRITEPATH_AUDIT_COMMAND.md`.
  - Header redesign command files: `HEADER_RESTRUCTURE_COMMAND.md`, `HEADER_AI_BRANDING_COMMAND.md`, `HEADER_SIMPLIFY_COMMAND.md`.
  - Session/diary: `SESSION_SUMMARY_20260428.md`, `session_recap_20260330.md`, `session_recap_20260402.md`, `MORNING_BRIEF_20260429.md`.
  - Operations: `CLAUDE.md`, `AGENTS.md`, `BACKLOG.md`, `STATUS.md`, `LESSONS.md`, `CHANGELOG.md`, `NEW_ISSUES.md`.
  - Migration plan: `POSTGRES_MIGRATION_PLAN.md`.
  - Fix briefs: `CAPTURE_PIPELINE_FIX.md`, `GALLERY_COMPREHENSIVE_FIX.md`, `MAZI_9009_THROUGHPUT_FIX_BRIEF.md`.
  - Reference: `card_detection_reference.md`, `fleet_allocation.md`, `mazi_vision_data_strategy.md`, `m4_mini_checklist.md`, `PREFLIGHT_DIAGNOSTIC.md`.
- **Gaps:** no API doc (the FastAPI app has `/api/stats` and `/api/health` only — auto-OpenAPI exists at `/docs` via FastAPI default). No formal runbook (`AGENTS.md` and `CLAUDE.md` serve as the dev workflow). No "how to restore from corruption" doc — fix briefs are scenario-specific.

## Health checks / graceful shutdown
- `/api/health` exists in backend (verified above).
- `grep -rln "signal.signal\|atexit"` → only **2 files**:
  - `run_bot.py:2200-2203`:
    ```py
    signal.signal(signal.SIGTERM, _shutdown_handler)
    signal.signal(signal.SIGINT, _shutdown_handler)
    atexit.register(self._safe_browser_stop)
    ```
  - `scrub_mutex.py:120-121` (similar).
- `bot_manager.py` does **not** install a signal handler (per grep). It does install `KeyboardInterrupt`/`ImportError` catches but no `SIGTERM` handler — relies on shell/launchd to kill children.

## Duplicated logic samples

### "save JSON file"
- `merge_captures.py` defines `atomic_json_write()` (line 59) using temp+rename — this is the **only place** with atomic writes.
- Everywhere else uses naive `with open(path, "w") as f: json.dump(...)`:
  - `run_bot.py:404` (active_bots.json), `:437` (fleet_claims.json), `:1086, :1855, :1915, :1959` (sellers.json)
  - 68 files in total grep `json\.dump` (no atomic pattern).
- `run_bot._save_to_disk()` (line 618) uses JSONL append (write-ahead log) — different pattern; explicitly "no read-modify-write".

### eBay scrapers (7 files, 3,451 LOC total)
- `ebay_bulk_scraper.py` (731 LOC) — broad sold-listings scrape with click-pagination and price-subdivide.
- `ebay_player_scraper.py` (1055 LOC) — per-player graded scrape, "Reuses dedup + exclusion logic from ebay_bulk_scraper.py" (per docstring).
- `ebay_scraper_v2.py` (717 LOC) — Whatnot-card-matching scrape on eBay using Playwright.
- `ebay_scraper.py` (337 LOC) — older version.
- `ebay_completed_scraper.py` (195 LOC) — uses Selenium, not Playwright.
- `ebay_pricer.py` (189 LOC), `ebay_image_grabber.py` (227 LOC) — narrow utilities.
- Heavy overlap of: title-exclusion logic, URL building, sold-price parsing.

### Selenium / Playwright init
- `chromium.launch(...)` appears in **51 places** across **36 files**.
- One file still uses Selenium: `ebay_completed_scraper.py` (lines 1-19) with `webdriver.Chrome(service=Service(ChromeDriverManager().install())...)`.
- No shared "browser factory" — every scraper re-inlines the launch args and user-agent. E.g., `lelands_scraper.py:300`, `pristine_scraper.py:548`, `scp_scraper.py:334`, `alt_scraper.py:427`, `myslabs_scraper.py:436` all repeat `p.chromium.launch(headless=True)`.

## Magic numbers / hardcoded URLs / globals
- `grep https://` → 147 hits across .py files. Heavy concentration in scrapers (search URLs, eBay/Whatnot/Fanatics endpoints).
- `master_bot.py` lines 464, 491, 715, 720, 731, 734, 742, 747, 748, 760, 767 — dozens of magic crop ratios (0.257, 0.72, 0.68, etc.).
- `master_bot.py:570: "generationConfig": {"temperature": 0.0, "maxOutputTokens": 60}` — inline Gemini config.
- `recrop_cards.py:146: if cw * ch > w * h * 0.95:`
- `global` keyword used in 3 files: `generate_feed.py:1267`, `run_bot.py:2789`, `mazidex/backend/app/cache.py:38` (intentional cache swap pattern).

## File locking
- `fcntl` used in 10+ files: `batch_identify.py`, `review_processor.py`, `run_bot.py`, `generate_feed.py`, `merge_priority_players_into_pc.py`, `ebay_image_grabber.py`, `ebay_bulk_scraper.py`, `reidentify_all.py`, `qc_manager.py`, `bot_manager.py` — pattern is `flock(LOCK_SH | LOCK_NB)` for shared read, `LOCK_EX | LOCK_NB` for write; if lock fails, skip rather than block (44 fcntl/flock calls total). Defensive against multi-bot concurrent JSON writes.

## Sleep usage
- `time.sleep` called **294 times**. Heavy use in scrapers (page-load waits) and bot loops (polling intervals).

## Print as anti-pattern
- 88/88 .py files use `print()`. No structured logging anywhere. Most output is intentional for live-monitoring via `tail -f`.
- Tagged-prefix convention used everywhere: `[DATA]`, `[GEMINI]`, `[HUNT]`, `[STAGGER]`, `[SIGNAL]` — operator-readable but unparseable for tools.

## Backend stats
- Total backend LOC: **420** (very small).
- 2 routes: `GET /api/stats`, `GET /api/health`.
- Image serving via custom `SafeImages(StaticFiles)` that 404s `cdn_*` and `product_*` filenames (main.py:34-40) — implements the CLAUDE.md image-source rule at the HTTP layer.
- CORS: `allow_origins=["*"]` with comment `# tighten later`.
- No auth middleware. No rate limiting. No request logging.
