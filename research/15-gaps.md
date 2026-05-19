# 15 — Gaps

What's missing relative to a typical production Python codebase.

## 1. Structured logging — ABSENT

- `grep -rn "import logging"` returns **0 files**.
- `logging.getLogger` is never called anywhere.
- All 88 .py files use `print()`. Total >1500 print calls. Top files:
  - `run_bot.py`: 149 prints
  - `master_bot.py`: 129 prints
  - `cross_verify.py`: 88 prints
  - `scrub_data.py`: 63 prints
- `bot_manager.py:142` defines a `log()` helper that is just `print(f"[{ts}] {emoji} {msg}", flush=True)`.
- Logs are tailed via `tail -f logs/bot.log` per CLAUDE.md. No log rotation, no log levels, no machine-parseable format.

## 2. Error handling discipline — WEAK

- **49 bare `except:` clauses** across the codebase (word-bounded grep). Worst: `run_bot_fanatics.py` (7), `run_bot_ebay_live.py` (6).
- **~390 `except Exception: pass` line pairs.** Most are intentional ("don't crash bot over X") but many also silently drop diagnostics.
- The single biggest hot spot is `run_bot.py` with **27 `except Exception:`** blocks for a long-running daemon. Real failures hide inside `pass` branches.
- Specific exception types (`PlaywrightTimeout`, `KeyboardInterrupt`, `BlockingIOError`, `ImportError`, `ValueError`, `OSError`) do appear, but are a minority of the ~410 typed excepts.

## 3. Monitoring / observability — ABSENT

- `grep -rln "sentry\|prometheus\|statsd\|opentelemetry\|datadog"` → **0 files**.
- No error tracker (Sentry, Rollbar, etc.).
- No metrics emitter (Prometheus, StatsD, OTel).
- Backend has a single `/api/health` route (`mazidex/backend/app/main.py:49-52`) that returns `{"status": "ok", "loaded_at": s.loaded_at}` — no DB ping, no dependency check.
- Shell-based "observability": `bot_status.sh`, `bot_status_all.sh`, `live_sales.sh`, `monitor_bots.sh`, `overnight_dashboard.sh`, `autonomous_watchdog.sh`, `load_watchdog.sh`. All output via `tail` / `ps` / `grep`.

## 4. DB migrations — N/A (pre-Postgres)

- No `alembic/`, no `migrations/` directory.
- `POSTGRES_MIGRATION_PLAN.md` (37 KB) sits at root but no Alembic dependency or stubs exist yet. Bot data still lives in JSON files (`whatnot_auctions.json`, `ebay_comps.json`, etc.).

## 5. Backups — INFORMAL

- No scripted off-machine backup routine for JSON files.
- `cleanup_data.py`, `rebuild_json.py`, `recover_database.py` (490 LOC) exist for in-place repair from JSONL write-ahead logs.
- `recover_cards.sh` (596 bytes) is a brief shell script.
- Per CLAUDE.md "Code Sync to Mini" section, `rsync` is the de facto sync — that's mirroring, not backup.
- No documented "how to restore from corruption" runbook (only scenario-specific fix briefs like `CAPTURE_PIPELINE_FIX.md` and `GALLERY_COMPREHENSIVE_FIX.md`).
- The single atomic-write helper (`merge_captures.py:59 atomic_json_write`) is not used by the 68 other files that call `json.dump(`.

## 6. Rate limiting — NONE (backend); custom (scrapers/bots)

- Backend (`mazidex/backend/app/`) has **no rate-limit middleware**. `slowapi`/`fastapi-limiter` are not installed. The single `/api/stats` route is read-only against an in-memory cache.
- Scrapers use `time.sleep()` between requests (294 sleep calls total) — ad hoc pacing, not enforced limits.
- CLAUDE.md "API Usage" rule: `Always use paid tier rate limits (1s sleep or less between calls). Use retry-on-503/429 with backoff, don't pre-throttle.`

## 7. Input validation — MINIMAL (backend); N/A (scrapers)

- Backend has only `GET /api/stats` and `GET /api/health` — **no request bodies**, no query inputs to validate.
- Response shapes are typed via `mazidex/backend/app/schemas/responses.py` Pydantic models (`StatsResponse`, `CardSummary`, `CardsPage`).
- CORS is `allow_origins=["*"]` (`main.py:28`) with `# tighten later` comment — anyone can read the API.
- One image-filtering safeguard exists: `SafeImages(StaticFiles)` (`main.py:34-40`) 404s `cdn_*` and `product_*` filenames at the HTTP layer, enforcing the CLAUDE.md image-source rule.
- Bots/scrapers parse Whatnot DOM and Gemini JSON output — validation is implicit (try/except + skip).

## 8. Accessibility (a11y) — SPARSE

`generate_feed.py` (3970 LOC HTML generator):

- `grep -c "alt=" generate_feed.py` → **5 hits**.
- `grep -c "aria-" generate_feed.py` → **0 hits**.
- Examples (lines 2006, 2019, 2379, 2385, 3339):

  ```python
  '<img class="dh-img" src="..." alt="Daily High Card">'
  '<img id="cmMainImg" src="" alt="card">'
  '<img src="${imgs[0]}" alt="card" loading="lazy">'
  ```

  Most `alt` values are the generic word `"card"`. No descriptive alt text (no player/year/set). Modal images use `alt=""` decorative.
- The dynamic React-style template strings build hundreds of card tiles with no `aria-label`, no `role`, no semantic landmarks beyond standard HTML tags.

## 9. Internationalization — N/A

Single-language tool (English). No i18n is in scope.

## 10. Documentation — VOLUMINOUS BUT UNSTRUCTURED

37 .md files at repo root. **No `README.md`.** Existing docs (selected):

- **Project ops:** `CLAUDE.md` (project rules), `AGENTS.md` (dev workflow), `BACKLOG.md` (16 KB), `STATUS.md`, `LESSONS.md`, `CHANGELOG.md` (51 KB), `NEW_ISSUES.md`.
- **Phase command files (cumulative):** `PHASE11_GALLERY_COMMAND.md`, `PHASE11A_CONTROLS_COMMAND.md`, `PHASE12B1`–`PHASE12B8` (8 files), `PHASE12_WRITEPATH_AUDIT_COMMAND.md`.
- **Header redesign command files:** `HEADER_RESTRUCTURE_COMMAND.md`, `HEADER_AI_BRANDING_COMMAND.md`, `HEADER_SIMPLIFY_COMMAND.md`.
- **Session diaries:** `SESSION_SUMMARY_20260428.md`, `session_recap_20260330.md`, `session_recap_20260402.md`, `MORNING_BRIEF_20260429.md`.
- **Migration plan:** `POSTGRES_MIGRATION_PLAN.md` (37 KB).
- **Scenario fix briefs:** `CAPTURE_PIPELINE_FIX.md`, `GALLERY_COMPREHENSIVE_FIX.md`, `MAZI_9009_THROUGHPUT_FIX_BRIEF.md`.
- **Reference:** `card_detection_reference.md` (34 KB), `fleet_allocation.md`, `mazi_vision_data_strategy.md`, `m4_mini_checklist.md`, `PREFLIGHT_DIAGNOSTIC.md`, `AI_BRANDING_ADDON.md`, `CROSS_VERIFY_COMMAND.md`, `GIT_PROTECT_COMMAND.md`.

### Gaps

- **No `README.md`** — newcomer entry point.
- **No formal API doc.** FastAPI auto-generates `/docs` via OpenAPI but no narrative doc explains routes/endpoints/auth model.
- **No runbook** — `CLAUDE.md` and `AGENTS.md` have ops commands, but no incident playbook ("if bot fleet stalls, do X").
- **No disaster recovery doc** — `recover_database.py` exists but no doc explains when to run it, what backups exist, or how to restore from JSONL after corruption.
- **No onboarding doc** — install deps, run a bot, generate the feed end-to-end.
- **Phase docs accumulate** — 8 PHASE12B*.md files, 3 HEADER_*.md files. No mechanism to archive completed phases (per `BACKLOG.md` they should track open work).

## 11. Health checks

- `/api/health` exists at `mazidex/backend/app/main.py:49-52`:

  ```python
  @app.get("/api/health")
  def health():
      s = cache.get()
      return {"status": "ok", "loaded_at": s.loaded_at}
  ```

- Returns 200 unconditionally — no dependency check, no liveness vs readiness distinction. If the cache failed to load, callers see `loaded_at: 0.0` but the route still says `status: ok`.
- No `/healthz`, no `/readyz`, no Kubernetes probe support.

## 12. Graceful shutdown

`grep -rln "signal.signal\|atexit"` returns only **2 files**:

- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/run_bot.py:2200-2203`:

  ```python
  signal.signal(signal.SIGTERM, _shutdown_handler)
  signal.signal(signal.SIGINT, _shutdown_handler)
  atexit.register(self._safe_browser_stop)
  ```

  The handler calls `self._safe_browser_stop()` (closes Playwright cleanly), unregisters the bot via `_register_bot(os.getpid(), "")`, then `sys.exit(0)`.

- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/scrub_mutex.py:118-121` does the same for the scrub mutex file:

  ```python
  atexit.register(_remove_if_ours, my_pid)
  signal.signal(signal.SIGTERM, _signal_handler)
  signal.signal(signal.SIGINT, _signal_handler)
  ```

- **`bot_manager.py` installs no SIGTERM handler.** The orchestrator relies on its launchd plist / shell parent to kill child bots. Per memory note "Launchctl Unload Cascade": `launchctl unload bot-manager.plist` kills only ~half the children because they share manager's session — unclean shutdown is a known issue.
- The 7 other clones of `run_bot` (`run_bot_fanatics.py`, `run_bot_ebay_live.py`, etc.) don't appear to register signal handlers either.

## Summary of gap severity (most-to-least critical for a data-capture system)

1. **No tests / no CI** — high impact: regressions ship by default. (See `13-tests-and-quality.md`.)
2. **Bare/swallowed exceptions in long-running bots** — high impact: silent failures degrade data quality.
3. **No structured logging or error tracker** — medium-high: triage requires `grep` + memory.
4. **Non-atomic JSON writes** — medium: data-corruption risk; mitigated by `fcntl` locks + JSONL write-ahead in `run_bot.py`.
5. **bot_manager has no SIGTERM handler** — medium: documented as live problem.
6. **No formal backup routine** — medium: rsync mirrors only.
7. **No `README.md` / runbook** — low-medium for solo founder, high for onboarding.
8. **Accessibility absent in feed HTML** — low for current internal use, high if/when the feed ships as a public mobile app.
9. **CORS wide-open + no rate limit on backend** — low currently (single read-only route, local network) but `# tighten later` is unaddressed.
