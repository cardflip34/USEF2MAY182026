# Inventory — Mazi / whatnot-sniper

Audit of `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65` at commit `f7174b7 Initial snapshot before Postgres migration` (2026-05-11).

Read-only audit. Raw notes live at [research/raw/inventory-notes.md](raw/inventory-notes.md).

---

## 1. Top-level layout (depth 1)

Flat Python repo: ~133 source files at the root plus four small sub-folders.

### Subdirectories
- [mazidex/backend/](../mazidex/backend) — FastAPI service (the only subproject). Brand new, ~360 LOC of Python.
- [ops/](../ops) — one file: [ops/scheduled_show_planner.py](../ops/scheduled_show_planner.py) (882 LOC).
- [scripts/](../scripts) — three small ops helpers.
- [tools/](../tools) — Swift OCR helper + its compiled binary + a Python validator.

### Root files grouped by role

**Bot / live-capture entry points** (~12 files)
- Whatnot: [run_bot.py](../run_bot.py) 2830 LOC, [bot_manager.py](../bot_manager.py) 1084, [master_bot.py](../master_bot.py) 2740 (legacy), [whatnot_browser.py](../whatnot_browser.py) 1184, [whatnot_screengrabber.py](../whatnot_screengrabber.py) 354, [smart_capture.py](../smart_capture.py) 1701, [whatnot_chat.py](../whatnot_chat.py) 112
- eBay Live: [run_bot_ebay_live.py](../run_bot_ebay_live.py) 382, [bot_manager_ebay_live.py](../bot_manager_ebay_live.py) 370
- Fanatics: [run_bot_fanatics.py](../run_bot_fanatics.py) 371, [fanatics_bot.py](../fanatics_bot.py) 634, [bot_manager_fanatics.py](../bot_manager_fanatics.py) 324
- Experimental: [prototype_video_bot.py](../prototype_video_bot.py) 456

**Scrapers** (~24 files) — eBay (7 variants), Goldin, Fanatics, Heritage, PWCC, Lelands, Iconic, Pristine, Memorylane, MySlabs, Starstock, SCP, PSA, TCGPlayer, COMC, 130point, Alt, Bobs Watches, Whatnot-seeded eBay.

**Scrub / data-quality / identify** (~25 files) — [scrub_data.py](../scrub_data.py) 909, [cross_verify.py](../cross_verify.py) 1504, [batch_identify.py](../batch_identify.py) 221, [reidentify_all.py](../reidentify_all.py) 308, [price_sanity_check.py](../price_sanity_check.py) 1176, [qc_manager.py](../qc_manager.py) 534, [card_id_prompts.py](../card_id_prompts.py) 763, plus card readers, recovery, cleanup, merge, rescan, review helpers.

**Feed generation / export** (5 files)
- [generate_feed.py](../generate_feed.py) 3970 — main HTML feed (called every 5 min by cron)
- [export_feed.py](../export_feed.py) 511 — SQLite/JSON/CSV
- [feed_server.py](../feed_server.py) 107 — local approve/delete HTTP API
- [load_ebay_data.py](../load_ebay_data.py) 93, [sync_to_supabase.py](../sync_to_supabase.py) 279

**Backend** (`mazidex/backend/app/`) — 8 files, ~360 LOC total.

**Ops shell scripts** — 46 at root + 2 in `scripts/`. Cron tasks, watchdogs, monitors, scrape orchestration, multi-machine rsync.

**Docs** — 37 `.md` files at root (orientation + phase command specs + fix postmortems + briefs).

**Reference fossils** (not imported anywhere)
- [chrome_optic_parallel_reference.py](../chrome_optic_parallel_reference.py) 4364
- [prizm_parallel_reference.py](../prizm_parallel_reference.py) 4223
- [insert_grading_reference.py](../insert_grading_reference.py) 1820
- [card_detection_reference.md](../card_detection_reference.md) (34 KB)

**Data files**: zero. Every JSON DB and every image is gitignored (`whatnot_cards/`, `*.json`, `*.html`, `*.log`, etc. — see [.gitignore](../.gitignore)).

---

## 2. Per-area stats

### Aggregate LOC by language

| Language | LOC | Files |
|---|---:|---:|
| Python | 55,042 | 100 |
| Shell | 3,810 | 46 |
| Markdown | 10,871 | 37 |
| Swift | 57 | 1 |
| **Total source** | **~69,780** | **184** |

### Largest files — flagged as god-file risk (>1000 LOC)

| File | LOC | Role |
|---|---:|---|
| [chrome_optic_parallel_reference.py](../chrome_optic_parallel_reference.py) | 4,364 | unused fossil |
| [prizm_parallel_reference.py](../prizm_parallel_reference.py) | 4,223 | unused fossil |
| [generate_feed.py](../generate_feed.py) | **3,970** | active — main HTML feed |
| [run_bot.py](../run_bot.py) | **2,830** | active — primary Whatnot bot |
| [master_bot.py](../master_bot.py) | 2,740 | legacy bot variant |
| [insert_grading_reference.py](../insert_grading_reference.py) | 1,820 | lookup table |
| [smart_capture.py](../smart_capture.py) | **1,701** | active — capture helper |
| [cross_verify.py](../cross_verify.py) | **1,504** | active — eBay-title verifier |
| [whatnot_browser.py](../whatnot_browser.py) | **1,184** | active — Playwright wrapper |
| [price_sanity_check.py](../price_sanity_check.py) | 1,176 | price anomaly detector |

Five active files in that list (bolded) — each one is a future refactor target. The two `_reference.py` files (~8,600 LOC combined) appear nowhere as imports and are pure dead weight.

### Recency

Worktree mtimes are uniform (`May 18 23:10`) because the worktree was unpacked together. Git history inside the worktree is a single snapshot commit (`f7174b7`, 2026-05-11). True file-by-file recency lives in the main checkout, not the worktree — not citable here without leaving read-only scope.

---

## 3. Entry points

### Bots
- [run_bot.py](../run_bot.py) — Whatnot DOM bot. `python3 -u run_bot.py [--headless] [--auto-hunt] [--category pokemon|coins] [URL]`. The bot.
- [bot_manager.py](../bot_manager.py) — fleet orchestrator. `python3 bot_manager.py [--max-bots N] [--dry-run]`.
- [run_bot_ebay_live.py](../run_bot_ebay_live.py), [run_bot_fanatics.py](../run_bot_fanatics.py) — platform variants.
- [bot_manager_ebay_live.py](../bot_manager_ebay_live.py), [bot_manager_fanatics.py](../bot_manager_fanatics.py) — their managers.
- [master_bot.py](../master_bot.py) — legacy OCR-driven path (superseded by `run_bot.py`).
- [prototype_video_bot.py](../prototype_video_bot.py) — Phase-8 video-record prototype.

### Pipeline (ID → scrub → feed)
- [batch_identify.py](../batch_identify.py) — Gemini ID for unscanned.
- [reidentify_all.py](../reidentify_all.py) — two-step screen + ID.
- [scrub_data.py](../scrub_data.py) — `python3 scrub_data.py [--verify-only|--prices-only|--enhance-only]`.
- [cross_verify.py](../cross_verify.py) — `python3 cross_verify.py [--verify|--rescan|--parse-ebay]`.
- [generate_feed.py](../generate_feed.py) — `python3 generate_feed.py [--open]`.
- [export_feed.py](../export_feed.py) — `python3 export_feed.py [--format sqlite|json|csv]`.
- [ops/scheduled_show_planner.py](../ops/scheduled_show_planner.py) — read-only show planner.

### Servers
- [mazidex/backend/run.sh](../mazidex/backend/run.sh) → `uvicorn app.main:app --port 8090 --reload`.
- [mazidex/backend/app/main.py](../mazidex/backend/app/main.py) — FastAPI app. Mounts `/api/stats`, `/api/health`, and `/images` with a `SafeImages` guard that 404s any `cdn_*` / `product_*` request.
- [feed_server.py](../feed_server.py) — local approve/delete API (default port 8787).
- [review_server.py](../review_server.py) — review dashboard server (Mini, port 8080).

### Cron — [crontab.mazidex](../crontab.mazidex)
```
1 0   * * *   nightly_master_scrub.sh    # 00:01 nightly scrubs, serial
0 5   * * *   scrape_schedules.py        # 05:00 schedule scraper
0 10  * * *   scrub_2026_backfill.py     # 10:00 daily backfill
*/5 * * * *   watchdog.sh                # bot watchdog every 5 min
*/5 * * * *   refresh_feed.sh            # feed regen + rsync every 5 min
*/2 * * * *   merge_captures.py          # every 2 min
*/2 * * * *   load_watchdog.sh           # kills bots if load >30
0 2 * * 0     weekly_player_refresh.sh   # Sunday 02:00
```

---

## 4. Monorepo tooling

Flat Python repo. No monorepo tooling at all.

- No `pnpm-workspace.yaml`, `turbo.json`, `lerna.json`, or `nx.json`.
- No `pyproject.toml`, no `setup.py`, no `setup.cfg`.
- No `Pipfile` or `poetry.lock`.
- One subproject: [mazidex/backend/](../mazidex/backend) — and even that is a plain directory, not an installable package.

Everything runs from a single shared Python env per machine (system `python3`).

---

## 5. Package managers + lockfiles

Only one manifest:

- [mazidex/backend/requirements.txt](../mazidex/backend/requirements.txt) — 5 pinned deps (fastapi 0.115.5, uvicorn[standard] 0.32.1, pydantic 2.10.2, httpx 0.28.0, apscheduler 3.11.0). **Pinned to exact versions** but no lockfile.

The 130+ root-level Python scripts depend on packages (`cv2`, `numpy`, `playwright`, `google-genai`, etc.) that must be installed manually per-machine. There is no project-wide manifest for them. Setup is ad-hoc — see [mini_setup.sh](../mini_setup.sh) and [m4_mini_bootstrap.sh](../m4_mini_bootstrap.sh) for how the Mac Mini's env gets bootstrapped.

No `package.json`, no `package-lock.json`, no `yarn.lock`. The "feed" is server-rendered HTML — no JavaScript build step.

No `Dockerfile`, no `docker-compose.yml`.

---

## 6. READMEs, licenses, CI, tests

- **README** — Nothing found. [CLAUDE.md](../CLAUDE.md) is the de-facto orientation doc.
- **License** — Nothing found.
- **CI** — Nothing found. No `.github/`, `.circleci/`, `.gitlab-ci.yml`, `Jenkinsfile`, `.travis.yml`, or `azure-pipelines.yml`.
- **Tests** — No `tests/` directory. Two root-level files exist but neither is a unit-test suite:
  - [test_fanatics_rapid.py](../test_fanatics_rapid.py) (117 LOC) — Fanatics probe.
  - [test_public_access.py](../test_public_access.py) (123 LOC) — public access probe.

Functionally zero automated coverage. Verification is empirical: bots run, output goes to JSON, [scrub_data.py](../scrub_data.py) cross-verifies, and a human reviews the generated HTML feed.

---

## 7. Documentation surface — 37 .md files

Classified by filename (without reading bodies):

**Orientation / always-on (5)** — [CLAUDE.md](../CLAUDE.md), [AGENTS.md](../AGENTS.md), [STATUS.md](../STATUS.md), [BACKLOG.md](../BACKLOG.md), [CHANGELOG.md](../CHANGELOG.md) (51 KB).

**Phase-12 command specs (10)** — `PHASE12B1_ACUNA_INSPECT…`, `PHASE12B2_CLUSTER_LAUNCH_BLOCK_DESIGN…`, `PHASE12B3_FAILURE_TAXONOMY…`, `PHASE12B5_LAUNCH_BLOCK…`, `PHASE12B6_EVIDENCE_FLAGS…`, `PHASE12B7_PRICE_GUARD…`, `PHASE12B8_CLUSTER_PICKER…`, `PHASE12B8_ULTRAREVIEW…`, `PHASE12_WRITEPATH_AUDIT…`.

**Phase-11 command specs (2)** — `PHASE11_GALLERY_COMMAND.md`, `PHASE11A_CONTROLS_COMMAND.md`.

**Header / branding command specs (4)** — `HEADER_AI_BRANDING_COMMAND.md`, `HEADER_RESTRUCTURE_COMMAND.md`, `HEADER_SIMPLIFY_COMMAND.md`, `AI_BRANDING_ADDON.md`.

**Other command specs (3)** — `CROSS_VERIFY_COMMAND.md`, `GIT_PROTECT_COMMAND.md`, `MAZI_9009_THROUGHPUT_FIX_BRIEF.md`.

**Postmortems / fix notes (3)** — `CAPTURE_PIPELINE_FIX.md`, `GALLERY_COMPREHENSIVE_FIX.md`, `PREFLIGHT_DIAGNOSTIC.md`.

**Session recaps / briefs (4)** — `SESSION_SUMMARY_20260428.md`, `MORNING_BRIEF_20260429.md`, `session_recap_20260330.md`, `session_recap_20260402.md`.

**Postgres / migration (1)** — [POSTGRES_MIGRATION_PLAN.md](../POSTGRES_MIGRATION_PLAN.md) (37 KB — the big one).

**Strategy / planning (3)** — `mazi_vision_data_strategy.md`, `fleet_allocation.md`, `m4_mini_checklist.md`.

**References (2)** — `card_detection_reference.md` (34 KB), `LESSONS.md`.

**Open issues (1)** — `NEW_ISSUES.md`.

Heavy bias toward operational / one-off "command specs" rather than evergreen architecture docs. The two reference-heavy docs (`card_detection_reference.md`, `POSTGRES_MIGRATION_PLAN.md`) account for ~70 KB of the 137 KB Markdown surface.

---

## Quick takeaways for the refactor

1. **Flat Python repo, one tiny FastAPI subproject** ([mazidex/backend/](../mazidex/backend)) — the migration target.
2. **Five active files >1000 LOC** are the highest-risk god-files: [generate_feed.py](../generate_feed.py) (3,970), [run_bot.py](../run_bot.py) (2,830), [smart_capture.py](../smart_capture.py) (1,701), [cross_verify.py](../cross_verify.py) (1,504), [whatnot_browser.py](../whatnot_browser.py) (1,184).
3. **~8,600 LOC of dead `_reference.py` files** — `chrome_optic_parallel_reference.py` and `prizm_parallel_reference.py` aren't imported anywhere.
4. **[master_bot.py](../master_bot.py) (2,740 LOC) overlaps [run_bot.py](../run_bot.py)** — legacy OCR-driven path superseded by the DOM bot. Confirm before deletion but it smells dead.
5. **No tests, no CI, no README, no LICENSE.** Pre-migration is the moment to set those up.
6. **No project-wide Python dependency manifest** — only `mazidex/backend/requirements.txt`. Everything else runs against a hand-managed env per machine.
7. **The new FastAPI cache** ([mazidex/backend/app/cache.py](../mazidex/backend/app/cache.py)) is the bridge to be replaced by Postgres — it currently reads the same JSON files [generate_feed.py](../generate_feed.py) does.
