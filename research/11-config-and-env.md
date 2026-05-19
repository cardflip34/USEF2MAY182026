# 11 — Configuration and Environment

Audit of every config knob, env var, and hardcoded magic value across `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`. Read-only.

Raw notes: [research/raw/config-infra-notes.md](raw/config-infra-notes.md). See also [01-inventory.md](01-inventory.md), [07-api-surface.md](07-api-surface.md), [12-infrastructure.md](12-infrastructure.md).

## TL;DR

- **No `.env` file is version-controlled**, no `.env.example`, no shared dotenv loader. Three scripts re-implement a dotenv reader themselves.
- **One Python-level config module exists**: [`mazidex/backend/app/config.py`](../mazidex/backend/app/config.py) (28 LOC). It's the only `config.py` in the entire repo.
- **No YAML/TOML/INI/CFG files anywhere.** The only config-like file in git is [`crontab.mazidex`](../crontab.mazidex).
- **JSON "config" files (`sellers.json`, `active_bots.json`, `daily_schedule.json`, etc.) are all gitignored** — they're per-machine state, not version-controlled.
- **`GEMINI_API_KEY` is consumed in 16 files**, each with its own resolution logic — no single helper.
- **Production secrets live in an out-of-tree `.env` on each Mac** (rsynced by `m4_mini_rsync.sh:45`), plus `~/.gemini_key` fallback in [`rescan_unscanned.py:16`](../rescan_unscanned.py).
- **One real hardcoded credential**: Heritage Auctions password `[REDACTED-PASSWORD]` in [`heritage_scraper.py:56`](../heritage_scraper.py).
- **Bot caps from CLAUDE.md ("MacBook MAX 2", "Mini up to 6/10") ARE in code**, mostly in [`run_bot.py:135-143`](../run_bot.py), [`bot_manager.py:58-63`](../bot_manager.py), [`watchdog.sh:7-8`](../watchdog.sh), [`category_watchdog.sh:19`](../category_watchdog.sh) — duplicated, not centralized.

---

## 1. Env vars catalog

Every `os.environ` / `os.getenv` / shell `${VAR}` reference in production code (worktree-relative paths).

### 1a. Application env vars (Python consumers)

| Var | File:line | Default | Controls |
|---|---|---|---|
| `GEMINI_API_KEY` | [`run_bot.py:323`](../run_bot.py), [`batch_identify.py:74`](../batch_identify.py), [`reidentify_all.py:116`](../reidentify_all.py), [`scrub_data.py:845`](../scrub_data.py), [`smart_capture.py:48`](../smart_capture.py), [`card_reader.py:308`](../card_reader.py), [`master_bot.py:533,1791,1895`](../master_bot.py), [`batch_reader.py:445`](../batch_reader.py), [`qc_manager.py:451`](../qc_manager.py), [`prototype_video_bot.py:111-112`](../prototype_video_bot.py), [`phase_c_overnight.py:32`](../phase_c_overnight.py), [`phase_c_part_a.py:46`](../phase_c_part_a.py), [`rescan_unknowns.py:35`](../rescan_unknowns.py), [`rescan_unscanned.py:16`](../rescan_unscanned.py), [`recrop_cards.py:37`](../recrop_cards.py), [`recover_database.py:61`](../recover_database.py) | none — exits or falls back to `~/.gemini_key` | Gemini Vision API key for card identification. Resolved 16+ times; each call site re-implements lookup. |
| `ANTHROPIC_API_KEY` | [`batch_reader.py:474`](../batch_reader.py) | none | Anthropic API key (single use — backup reader). |
| `MAZI_MAX_BOTS` | [`run_bot.py:136`](../run_bot.py) (read), [`bot_manager.py:631,665`](../bot_manager.py) (write) | `10` on Mini host, `2` on MacBook | Per-machine bot cap. Manager injects into child env so children respect manager's adaptive ramp. |
| `MAZI_INLINE_GEMINI` | [`run_bot.py:55`](../run_bot.py), [`smart_capture.py:43`](../smart_capture.py) | falsy → off | If `1/true/yes/on`, bot calls Gemini inline during capture instead of deferring to batch_identify. |
| `STATS_WINDOW` | [`run_bot.py:914`](../run_bot.py) | `"50"` | Sliding window length for capture-rate stats. |
| `CHAT_PROB` | [`whatnot_chat.py:25`](../whatnot_chat.py) | `"0.70"` | Probability bot posts a chat comment (0.0–1.0). |
| `CHAT_DELAY_MIN` | [`whatnot_chat.py:29`](../whatnot_chat.py) | `"90"` (s) | Min delay before posting chat. |
| `CHAT_DELAY_MAX` | [`whatnot_chat.py:30`](../whatnot_chat.py) | `"180"` (s) | Max delay before posting chat. |
| `DASHBOARD_PORT` | [`review_server.py:23`](../review_server.py) | `"8080"` | Port for Mini's review/dashboard HTTP server. |
| `MAZIDEX_DATA_ROOT` | [`mazidex/backend/app/config.py:6`](../mazidex/backend/app/config.py) | `Path(__file__).resolve().parents[3]` (i.e., the `whatnot-sniper/` root) | Where the FastAPI backend looks for JSON databases. |
| `MAZIDEX_RELOAD_SECONDS` | [`mazidex/backend/app/config.py:24`](../mazidex/backend/app/config.py) | `"300"` | Cache reload interval (s). |
| `MAZIDEX_PORT` | [`mazidex/backend/run.sh:4`](../mazidex/backend/run.sh) | `"8090"` | uvicorn port for MaziDex API. |
| `HA_EMAIL` | [`heritage_scraper.py:55`](../heritage_scraper.py) | `"astavros34"` (hardcoded fallback) | Heritage Auctions login. |
| `HA_PASSWORD` | [`heritage_scraper.py:56`](../heritage_scraper.py) | `"[REDACTED-PASSWORD]"` (hardcoded fallback — **leaked credential**) | Heritage Auctions password. |
| `SUPABASE_URL` / `SUPABASE_SECRET` / `SUPABASE_KEY` | [`sync_to_supabase.py:38-39`](../sync_to_supabase.py) | empty (script exits) | Supabase sync target. Loaded from `.env`, never `os.environ` directly. |

### 1b. Shell-script env vars

| Var | File:line | Default | Controls |
|---|---|---|---|
| `MAZIDEX_PORT` | [`mazidex/backend/run.sh:4-5`](../mazidex/backend/run.sh) | `8090` | Backend port; passed to uvicorn. |
| `GEMINI_API_KEY` | [`master_launcher.sh:51`](../master_launcher.sh) | falls back to `grep GEMINI_API_KEY .env` | Exported into the QC manager subprocess. |
| `NEW_MINI_IP` | [`m4_mini_rsync.sh:6-9`](../m4_mini_rsync.sh) | none — script exits | Target IP for fresh Mini bootstrap. |

### 1c. `.env` file (out-of-tree)

The string `.env` is read by ad-hoc loaders in:

- [`sync_to_supabase.py:26-46`](../sync_to_supabase.py) — `load_env()` parses `.env` for `SUPABASE_URL`, `SUPABASE_SECRET`.
- [`heritage_scraper.py:42-53`](../heritage_scraper.py) — `_load_env()` calls `os.environ.setdefault` per line.
- [`qc_manager.py:442-454`](../qc_manager.py) — inline dotenv parse for `GEMINI_API_KEY`.
- [`master_launcher.sh:51`](../master_launcher.sh) — `grep .env | cut -d=`.
- [`m4_mini_rsync.sh:45`](../m4_mini_rsync.sh) — `rsync -avhP ~/whatnot-sniper/.env ...` to new Mini.
- [`prototype_video_bot.py:113-119`](../prototype_video_bot.py) — manual `.env` parse for `GEMINI_API_KEY`, falls through to `~/.zshrc`.

The `.env` file exists on each machine but is gitignored — there is no `.env.example` in the repo to document its expected keys. Inferred shape:

```
GEMINI_API_KEY=...
SUPABASE_URL=...
SUPABASE_SECRET=...
HA_EMAIL=...
HA_PASSWORD=...
```

R2 / Cloudflare keys are *planned* per [`POSTGRES_MIGRATION_PLAN.md:507`](../POSTGRES_MIGRATION_PLAN.md) ("R2_*") but not yet wired in.

---

## 2. Config files in the repo

After excluding `whatnot_cards/`, `.git/`, `venv/`, `node_modules/`, `.claude/`, only **one** config file is version-controlled:

| Path | Role | Schema |
|---|---|---|
| [`crontab.mazidex`](../crontab.mazidex) | Cron schedule on MacBook (M3). 8 entries. Documented as "MAZIDEX CRON SCHEDULE (updated 2026-04-18)". | macOS crontab format. See [12-infrastructure.md](12-infrastructure.md) for the table of entries. |

Notably **absent** (verified by exhaustive `find`):

- No `*.yaml` / `*.yml`
- No `*.toml` / `pyproject.toml`
- No `*.ini` / `*.cfg`
- No `*.plist` (LaunchAgent plists referenced by CLAUDE.md memory live in `~/Library/LaunchAgents/` on each Mac, not in repo)
- No `.env*` / `.env.example`
- No `Dockerfile`, `docker-compose.yml`
- No `package.json`, `Pipfile`, `poetry.lock`, `setup.py`, `setup.cfg`, `Makefile`
- No `*.cron` files; only `crontab.mazidex`

The repo's "config" is mostly:

1. Python-literal constants in scripts (see §4).
2. JSON state files at the repo root, all gitignored (`sellers.json`, `active_bots.json`, `daily_schedule.json`, …). See `.gitignore` quoted in §5 — these are written by bots, not edited by humans.
3. The one Python module described in §3.

---

## 3. `mazidex/backend/app/config.py`

Full contents (28 LOC):

```python
"""Paths and settings. DATA_ROOT is the whatnot-sniper directory with all JSON files."""
import os
from pathlib import Path

# Resolve data root: env var wins, else assume mazidex/ sits inside whatnot-sniper/
DATA_ROOT = Path(os.environ.get("MAZIDEX_DATA_ROOT") or Path(__file__).resolve().parents[3])

# JSON data files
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

# Image serving
IMAGES_ROOT = DATA_ROOT / "whatnot_cards"

# Cache reload interval (seconds)
RELOAD_SECONDS = int(os.environ.get("MAZIDEX_RELOAD_SECONDS", "300"))

# Banned sellers (from CLAUDE.md)
BANNED_SELLERS = {"kkconsignment", "kksportscards", "collectiblescloset", "tripp_cards"}
```

Settings exposed:

| Setting | Source | Default |
|---|---|---|
| `DATA_ROOT` | env `MAZIDEX_DATA_ROOT` | `parents[3]` of this file → `whatnot-sniper/` |
| `WHATNOT_AUCTIONS` through `DAILY_SCHEDULE` | derived (`DATA_ROOT / "<name>.json"`) | — |
| `IMAGES_ROOT` | derived (`DATA_ROOT / "whatnot_cards"`) | — |
| `RELOAD_SECONDS` | env `MAZIDEX_RELOAD_SECONDS` | `300` |
| `BANNED_SELLERS` | literal `set` | `{"kkconsignment", "kksportscards", "collectiblescloset", "tripp_cards"}` |

Note: `kkconsignment` is in this set but CLAUDE.md memory says it was **unbanned 2026-04-27** ("Per-Show Qualification") — this constant is **stale** relative to operator intent. [`bot_manager.py:95-97`](../bot_manager.py) has a separate `BANNED_SELLERS` set that already drops `kkconsignment`. Two sources of truth.

---

## 4. Hardcoded values that should be config

### 4a. IP addresses

`192.168.1.183` — Mac Mini LAN IP — appears in **16+ files** of Python and shell. Not parameterised.

| File:line | Context |
|---|---|
| [`bot_status.sh:14`](../bot_status.sh) | `MINI_HOST="stavrosaimini@192.168.1.183"` |
| [`live_sales.sh:18`](../live_sales.sh) | same |
| [`overnight_dashboard.sh:17`](../overnight_dashboard.sh) | same |
| [`monitor_bots.sh:15,52`](../monitor_bots.sh) | inline SSH commands |
| [`refresh_feed.sh:16,18,31,36,42`](../refresh_feed.sh) | rsync targets (cron */5) |
| [`feed_refresh.sh:13`](../feed_refresh.sh) | rsync target (long-running loop) |
| [`live_loop.sh:13`](../live_loop.sh) | scp target |
| [`nightly_scrape.sh:17,18`](../nightly_scrape.sh) | rsync pull |
| [`autonomous_watchdog.sh:71,73,89`](../autonomous_watchdog.sh) | rsync push + ssh + remote ps |
| [`m4_mini_rsync.sh:34,40,45`](../m4_mini_rsync.sh) | template uses `$NEW_MINI_IP` but example shows `192.168.1.xxx` |

`192.168.1.167` — different host — single occurrence at [`live_ticker.py:22`](../live_ticker.py). Likely an old Mini IP. Inconsistent with the `.183` everywhere else — almost certainly a bug.

`100.111.48.86` — Tailscale dashboard IP — appears **only in markdown docs** (`MORNING_BRIEF_20260429.md`, `SESSION_SUMMARY_20260428.md`, `PHASE11A_CONTROLS_COMMAND.md`). No code reference. Per CLAUDE.md memory ([SSH Aliases]), the recommended pattern is `ssh m4` / `ssh mini` host aliases that route via LAN-or-Tailscale — but the shell scripts still embed the raw `.183` literal.

### 4b. Environment-specific URLs

These are hardcoded but **legitimately public Whatnot/Heritage/Homebrew endpoints**, not env-specific — they should NOT be moved to config:

- Whatnot category feed URLs in [`bot_manager.py:68-91`](../bot_manager.py), [`run_bot.py:89-99`](../run_bot.py), [`ops/scheduled_show_planner.py`](../ops/scheduled_show_planner.py).
- Heritage Auctions: [`heritage_scraper.py:61-62`](../heritage_scraper.py) — `https://www.ha.com/c/login.zx`, `https://sports.ha.com`.
- Homebrew installer: [`m4_mini_bootstrap.sh:10`](../m4_mini_bootstrap.sh).
- Local dashboard at `http://192.168.1.183:8080/sold_comps_feed.html` referenced in [`refresh_feed.sh:45`](../refresh_feed.sh) comment and [`CHANGELOG.md:3,4`](../CHANGELOG.md) — this *is* environment-specific.

### 4c. Hardcoded ports

| Port | Default file | Env override | Used for |
|---:|---|---|---|
| 8080 | [`review_server.py:23`](../review_server.py) | `DASHBOARD_PORT` | Mini's dashboard + review-action POST queue |
| 8090 | [`mazidex/backend/run.sh:4`](../mazidex/backend/run.sh), [`app/main.py`](../mazidex/backend/app/main.py) | `MAZIDEX_PORT` | FastAPI backend |
| 8787 | [`feed_server.py:102`](../feed_server.py) | `--port` CLI | local approve/delete API |
| 9008 / 9009 | docs only | — | public-site preview (not in repo code) |

### 4d. User accounts

| Account | File:line | Notes |
|---|---|---|
| `stavrosaimini` | 16+ shell scripts (see §4a) + [`live_ticker.py:22`](../live_ticker.py) | SSH user for the Mini. Should be config. |
| `cardflippers3434` | [`AGENTS.md:148`](../AGENTS.md), CLAUDE.md memory | Whatnot bot login. **Not in source code** — login uses `whatnot_cookies.json` (gitignored). Documented only. |
| `astavros34` | [`heritage_scraper.py:55`](../heritage_scraper.py) | Heritage login default. |

### 4e. Hardcoded credentials

[`heritage_scraper.py:55-56`](../heritage_scraper.py):

```python
HA_EMAIL = os.environ.get("HA_EMAIL", "astavros34")
HA_PASSWORD = os.environ.get("HA_PASSWORD", "[REDACTED-PASSWORD]")
```

This is a **plaintext password in source code as the env default**. It has been committed to git. The repo is gitignoring `.env` to keep secrets out, but this line bypasses the protection. Flagging as a finding — recommend removing the default and failing fast if the env var is missing.

### 4f. Magic numbers — bot caps

CLAUDE.md asserts: *"MacBook MAX 2 bots. NEVER more."* and *"Mac Mini: up to 6 bots."* Reality on disk:

| File:line | Constant | Value | Notes |
|---|---|---:|---|
| [`run_bot.py:135`](../run_bot.py) | `default` | 10 (Mini) / 2 (MacBook) | host-detected; clamped at `:141-143` |
| [`run_bot.py:2800`](../run_bot.py) | inline `min()` clamp | 10 / 2 | duplicated logic |
| [`bot_manager.py:58`](../bot_manager.py) | `MINI_RAMP_TARGETS` | `[6, 8, 10]` | adaptive ramp on Mini |
| [`bot_manager.py:59`](../bot_manager.py) | `MACBOOK_RAMP_TARGETS` | `[2]` | matches CLAUDE.md |
| [`bot_manager.py:63`](../bot_manager.py) | `MAX_HUNTING_BOTS` | 2 | |
| [`watchdog.sh:7-8`](../watchdog.sh) | `HARD_CAP=6`, `TARGET_BOTS=6` | 6 | **Contradicts CLAUDE.md MacBook-MAX-2 rule**. Per CLAUDE.md memory ([MacBook Hard Limits]) this script targeted MacBook at one point with cap 6 — and the policy was tightened later. The script value is stale. |
| [`category_watchdog.sh:18-19`](../category_watchdog.sh) | `MAX_UPTIME=14400`, `HARD_CAP=6` | 6 | Mini multi-category fleet |
| [`master_launcher.sh:36`](../master_launcher.sh) | `--max-bots 8` | 8 | starts `bot_manager.py` with cap 8 |
| [`bot_manager_fanatics.py:229`](../bot_manager_fanatics.py) | `max_bots = 4` | 4 | Fanatics fleet default |
| [`bot_manager_ebay_live.py:266`](../bot_manager_ebay_live.py) | `max_bots = 4` | 4 | eBay Live fleet default |
| [`bot_manager.py:309-319`](../bot_manager.py) | `category_slot_limit()` | per-category | sports=full, pokemon=`cap//4`, veefriends=1@>=6, coins=1@>=8 |

Host detection (used to pick caps): [`run_bot.py:125-126`](../run_bot.py) and [`bot_manager.py:601-605`](../bot_manager.py) match on `hostname` containing `"mini"`, `"mazidex"`, or `"stavross-mini"`.

### 4g. Magic numbers — load gates and intervals

| File:line | Constant | Value |
|---|---|---:|
| [`load_watchdog.sh:12`](../load_watchdog.sh) | kill if load > … | 30 |
| [`category_watchdog.sh:28`](../category_watchdog.sh), [`deploy_category_fleet.sh:25`](../deploy_category_fleet.sh), [`nightly_master_scrub.sh:55`](../nightly_master_scrub.sh) | load gate before action | 10 |
| [`bot_manager.py:61`](../bot_manager.py) | `RAMP_LOAD_LIMIT` | 12.0 |
| [`bot_manager.py:62`](../bot_manager.py) | `LOAD_SOFT_LIMIT` | 20.0 |
| [`bot_manager.py:50-56`](../bot_manager.py) | scan/health/heartbeat/idle/hunting intervals | 60 / 180 / 30 / 300 / 600 / 900 s |
| [`watchdog.sh:35-36`](../watchdog.sh) | `TIER_S_CAP` / `DEFAULT_CAP` | 7200 / 14400 s |
| [`feed_refresh.sh:59`](../feed_refresh.sh) | sleep loop | 300 s |
| [`autonomous_watchdog.sh:19`](../autonomous_watchdog.sh) | `MERGE_EVERY_MIN` | 60 |
| [`mazidex/backend/app/config.py:24`](../mazidex/backend/app/config.py) | `RELOAD_SECONDS` | 300 |

None of these knobs are centralized; each script picks its own value. Tuning the fleet requires editing multiple files.

---

## 5. `.gitignore`

Full file (181 lines, [`.gitignore`](../.gitignore)). What's excluded:

- **Secrets**: `.env`, `.env.*`, `.env.save`, `*.key`, `*.pem`, `credentials*`, `**/secrets/` (lines 4-10).
- **Images** (96 GB worth): `whatnot_cards/`, `*.jpg`, `*.jpeg`, `*.png`, `*.webp`, `*.gif` (lines 15-19).
- **Data files** — most JSON in the repo root:
  - Whatnot captures: `whatnot_auctions*.json`, `whatnot_watches.json`, `whatnot_shoes.json`, `whatnot_purses.json`, `whatnot_veefriends.json`, `coin_auctions.json` (lines 26-31)
  - Comps: `ebay_comps.json`, `fanatics_comps.json`, `goldin_comps.json`, `pwcc_comps.json`, `130point_comps.json`, `ebay_sold_comps.json`, `ebay_live_*.json` (lines 34-40)
  - Derived: `comps_lite.json`, `player_comps.json`, `raw_player_comps.json`, `deleted_archive.json`, `card_prices.json` (lines 43-47)
  - Sellers / fleet: `sellers.json`, `coin_sellers.json`, `fanatics_sellers.json`, `ebay_live_sellers.json` (lines 50-53)
- **Backups**: `*.bak*`, `*_backup_*.json`, `*_pre_*.json`, `*_corrupted_*.json`, `*_recovered*.json`, `*_old*.json`, `archive/` (lines 58-68).
- **Large binaries**: `*.tar`, `*.tar.gz`, `*.tgz`, `*.zip`, `*.gz`, `*.7z`, `*.rar`, `*.db`, `*.sqlite*` (lines 73-83).
- **Runtime / ephemeral**:
  - Bot write-ahead log: `captures/`, `*.jsonl` (lines 89-90)
  - Browser state + cookies: `browser_state/`, `whatnot_cookies.json`, `*.cookie*` (lines 93-95)
  - Fleet coordination: `active_bots.json`, `active_bots_ebay_live.json`, `bot_commands.json`, `fleet_claims.json`, `daily_schedule.json` (lines 98-102)
  - Scraper resume state: `ebay_bulk_progress*.json`, `fanatics_progress.json`, `goldin_progress.json`, `heritage_progress.json`, `player_scrape_progress.json`, `scrub_2026_backfill_progress.json`, `throttled_priority_progress.json` (lines 105-111)
  - Locks: `.feed_lock`, `.feed_refresh_lock`, `.autonomous_backfill_restarted`, `.merge_lock` (lines 129-132)
  - Logs: `logs/`, `*.log` (lines 135-136)
  - Selectors: `*_selectors.json` (line 139)
- **Python venv / caches**: `__pycache__/`, `*.pyc`, `venv/`, `.venv/`, `env/`, `.pytest_cache/`, `.mypy_cache/`, `*.egg-info/` (lines 144-153).
- **OS**: `.DS_Store`, `Thumbs.db` (lines 159-160).
- **Claude Code local state**: `.claude/settings.local.json*`, `.claude/launch.json` (lines 165-167).
- **Stray markers**: `ID:`, `LOGGED:` (lines 172-173) — literal filenames created by buggy script paths.
- **Generated artefacts**: `sold_comps_feed.html`, `auction_viewer.html`, `morning_report.html` (lines 178-180).

Header comment line 23 says "DATA FILES — migrated to Postgres" — these files are being phased out per [`POSTGRES_MIGRATION_PLAN.md`](../POSTGRES_MIGRATION_PLAN.md).

### Observations / risks

1. **Hardcoded credentials**: [`heritage_scraper.py:56`](../heritage_scraper.py) ships a plaintext password as the env-var default. It IS in git history.
2. **Two `BANNED_SELLERS` sources** drift apart: [`mazidex/backend/app/config.py:27`](../mazidex/backend/app/config.py) still bans `kkconsignment`; [`bot_manager.py:95-97`](../bot_manager.py) does not (matches per-show-qualification memo).
3. **Bot caps + load thresholds are duplicated** across 8+ files. There's no `config/limits.py` or equivalent — a CLAUDE.md policy change (e.g., the 2026-04-18 MacBook hard-cap tightening) cannot be applied in one place.
4. **No `.env.example`** despite scripts requiring `GEMINI_API_KEY`, `SUPABASE_URL`, `SUPABASE_SECRET`, `HA_EMAIL`, `HA_PASSWORD` to function. New-machine bootstrap relies on rsyncing the `.env` from an existing Mini ([`m4_mini_rsync.sh:45`](../m4_mini_rsync.sh)).
5. **`192.168.1.167` in [`live_ticker.py:22`](../live_ticker.py)** is inconsistent with the `192.168.1.183` Mini IP used everywhere else — likely stale.
