# Config + infrastructure — raw audit notes

Read-only audit of `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65` for tasks 11 (config & env) and 12 (infrastructure). Worktree of branch `claude/sweet-chaum-4bfc65` off main at `f7174b7 Initial snapshot before Postgres migration`.

## Raw search results

### Config files in the repo (full scan, depth 5)

```
find . -maxdepth 5 -type f \( -name "*.json" -o -name "*.yml" -o -name "*.yaml" -o -name "*.toml" -o -name "*.ini" -o -name "*.cfg" -o -name "*.plist" -o -name "crontab*" \) ! -path "./.git/*" ! -path "./.claude/*" ! -path "./whatnot_cards/*" ! -path "./venv/*"
```

Result: **`./crontab.mazidex`** only.

There are no `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.env`, `*.plist`, `Dockerfile`, `docker-compose*`, `.github/`, `.circleci/`, `.gitlab-ci*`, `.travis*`, `*.tf`, `Pulumi.*`, `*.sst.config*`, `Jenkinsfile` files in the repo. Confirmed by direct globbing.

JSON config files (`sellers.json`, `whatnot_auctions.json`, etc.) are gitignored — see `.gitignore` quoted in 11-config-and-env.md.

### Settings/launcher files in .claude/ (Claude Code local state, also gitignored)

```
./.claude/settings.local.json
./.claude/launch.json
```

Both ignored by `.gitignore:165-167`.

### Env-var references in source

All `os.environ` / `os.getenv` / `getenv(` call sites (worktree-rooted paths):

```
phase_c_overnight.py:32:        key = os.environ.get("GEMINI_API_KEY")
rescan_unknowns.py:35:    key = os.environ.get("GEMINI_API_KEY")
recrop_cards.py:37:    key = os.environ.get("GEMINI_API_KEY")
run_bot.py:55:    return os.environ.get("MAZI_INLINE_GEMINI", "").strip().lower() in {"1", "true", "yes", "on"}
run_bot.py:136:    raw = os.environ.get("MAZI_MAX_BOTS", str(default))
run_bot.py:323:    key = os.environ.get("GEMINI_API_KEY")
run_bot.py:914:        stats_threshold = int(os.environ.get("STATS_WINDOW", "50"))
batch_identify.py:74:    key = os.environ.get("GEMINI_API_KEY")
card_reader.py:308:            api_key = os.getenv("GEMINI_API_KEY")
master_bot.py:533:            api_key = os.getenv("GEMINI_API_KEY")
master_bot.py:1791:                            api_key = os.getenv("GEMINI_API_KEY")
master_bot.py:1895:                            api_key = os.getenv("GEMINI_API_KEY")
review_server.py:23:PORT = int(os.environ.get("DASHBOARD_PORT", "8080"))
whatnot_chat.py:25:_POST_PROBABILITY = float(os.environ.get("CHAT_PROB", "0.70"))
whatnot_chat.py:29:_DELAY_MIN = int(os.environ.get("CHAT_DELAY_MIN", "90"))
whatnot_chat.py:30:_DELAY_MAX = int(os.environ.get("CHAT_DELAY_MAX", "180"))
scrub_data.py:845:    api_key = os.environ.get("GEMINI_API_KEY")
reidentify_all.py:116:    key = os.environ.get("GEMINI_API_KEY")
bot_manager.py:629:    env = os.environ.copy()
bot_manager.py:663:    env = os.environ.copy()
phase_c_part_a.py:46:        key = os.environ.get("GEMINI_API_KEY")
qc_manager.py:451:    api_key = env.get("GEMINI_API_KEY") or os.environ.get("GEMINI_API_KEY")
prototype_video_bot.py:111-112: GEMINI_API_KEY fallback
smart_capture.py:43:    return os.environ.get("MAZI_INLINE_GEMINI", "").strip().lower() in {"1", "true", "yes", "on"}
smart_capture.py:48:    key = os.environ.get("GEMINI_API_KEY")
batch_reader.py:445:        api_key = os.environ.get("GEMINI_API_KEY")
batch_reader.py:474:        api_key = os.environ.get("ANTHROPIC_API_KEY")
recover_database.py:61:        key = os.environ.get("GEMINI_API_KEY")
heritage_scraper.py:51:                    os.environ.setdefault(key.strip(), val.strip())
heritage_scraper.py:55:HA_EMAIL = os.environ.get("HA_EMAIL", "astavros34")
heritage_scraper.py:56:HA_PASSWORD = os.environ.get("HA_PASSWORD", "[REDACTED-PASSWORD]")
mazidex/backend/app/config.py:6:DATA_ROOT = Path(os.environ.get("MAZIDEX_DATA_ROOT") or Path(__file__).resolve().parents[3])
mazidex/backend/app/config.py:24:RELOAD_SECONDS = int(os.environ.get("MAZIDEX_RELOAD_SECONDS", "300"))
rescan_unscanned.py:16:API_KEY = os.environ.get("GEMINI_API_KEY") or open(os.path.expanduser("~/.gemini_key")).read().strip()
```

Plus shell scripts referencing env vars:

```
m4_mini_bootstrap.sh:55: echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
master_launcher.sh:51: export GEMINI_API_KEY="${GEMINI_API_KEY:-$(grep GEMINI_API_KEY .env ...)}"
mazidex/backend/run.sh:4: export MAZIDEX_PORT="${MAZIDEX_PORT:-8090}"
```

### Other .env / dotenv code paths

Several scripts implement their own dotenv reader because the project has no shared loader:

```
sync_to_supabase.py:26-46:        load_env() reads .env line-by-line
heritage_scraper.py:42-53:        _load_env() reads .env; os.environ.setdefault per line
qc_manager.py:442-454:           env = {} ; reads .env line-by-line
m4_mini_rsync.sh:45:             rsync .env to new mini (.env exists on Mini but gitignored)
master_launcher.sh:51:           grep .env for GEMINI_API_KEY
```

### Hardcoded IPs / accounts in code

192.168.1.183 (Mac Mini LAN IP — older role; Mini was bot host before role swap):

- `live_sales.sh:18`, `monitor_bots.sh:15,52`, `refresh_feed.sh:16,18,31,36,42,45`, `overnight_dashboard.sh:17`, `autonomous_watchdog.sh:71,73,89`, `live_loop.sh:13`, `bot_status.sh:14`, `m4_mini_rsync.sh:34,40,45`, `feed_refresh.sh:13`, `nightly_scrape.sh:17,18`, `scrape_schedules.py:12 (docstring)`, `CHANGELOG.md:3,4,535,605`.

192.168.1.167 (another address — single reference, `live_ticker.py:22`):
- `subprocess.Popen(["ssh", "stavrosaimini@192.168.1.167", "tail -0 -f ~/whatnot-sniper/logs/..."])`

100.111.48.86 (Tailscale IP for dashboard) — only in markdown docs (`MORNING_BRIEF_20260429.md`, `SESSION_SUMMARY_20260428.md`, `PHASE11A_CONTROLS_COMMAND.md`) — not in code. Mentioned in memory file [MaziDex Ops Dashboard].

stavrosaimini — user account hardcoded across 16+ shell scripts and one Python file. Same files as above.

cardflippers3434 — only in `AGENTS.md:148` (and CLAUDE.md memory). Not used by code — Whatnot login cookie is in `whatnot_cookies.json` (gitignored).

astavros34 — `heritage_scraper.py:55` — Heritage Auctions login default; password `[REDACTED-PASSWORD]` hardcoded as default on line 56.

### Hardcoded ports

| Port | Purpose | File:line |
|---:|---|---|
| 8080 | review_server.py default + dashboard | `review_server.py:23`, `feed_refresh.sh` comment, `scrape_schedules.py:12` |
| 8090 | MaziDex FastAPI default | `mazidex/backend/run.sh:4`, `mazidex/backend/app/main.py` |
| 8787 | feed_server.py default | `feed_server.py:102` |
| 9008/9009 | Public-site previews | `MORNING_BRIEF_20260429.md`, `PHASE11A_CONTROLS_COMMAND.md` — docs only |

### Bot-cap magic numbers (caps named in CLAUDE.md but coded as literals)

Per CLAUDE.md: "MacBook MAX 2", "Mini up to 6 (or 10)". Where these live in code:

- `run_bot.py:135`: `default = 10 if _is_mini_host() else 2`
- `run_bot.py:141-143`: clamps to `min(value, 2)` MacBook, `min(value, 10)` Mini
- `run_bot.py:2800`: `MAX_BOTS = min(requested, 10) if _is_mini_host() else min(requested, 2)`
- `bot_manager.py:58-59`: `MINI_RAMP_TARGETS = [6, 8, 10]`; `MACBOOK_RAMP_TARGETS = [2]`
- `bot_manager.py:63`: `MAX_HUNTING_BOTS = 2`
- `bot_manager.py:309-319`: `category_slot_limit` — sports=full, pokemon=cap//4, veefriends=1@>=6, coins=1@>=8
- `watchdog.sh:7-8`: `HARD_CAP=6`, `TARGET_BOTS=6` (MacBook Air production target — note: CLAUDE.md memory line 'MacBook MAX 2' contradicts this script)
- `category_watchdog.sh:18-19`: `MAX_UPTIME=14400`, `HARD_CAP=6` (Mini multi-category fleet)
- `master_launcher.sh:36`: `bot_manager.py --max-bots 8`
- `bot_manager_fanatics.py:229`, `bot_manager_ebay_live.py:266`: `max_bots = 4` defaults
- `load_watchdog.sh:12`: `LOAD > 30` → kill bots
- `category_watchdog.sh:28`, `deploy_category_fleet.sh:25`, `nightly_master_scrub.sh:55`: load gate threshold `10`
- `bot_manager.py:61`: `RAMP_LOAD_LIMIT = 12.0`
- `bot_manager.py:62`: `LOAD_SOFT_LIMIT = 20.0`

Host detection (`_is_mini_host`):
- `run_bot.py:125-126`: `host = socket.gethostname().lower(); return "mini" in host or "mazidex" in host`
- `bot_manager.py:601-605`: same idea plus `"stavross-mini"`

### Interval/timeout magic numbers (selected)

| File:line | Constant | Value |
|---|---|---|
| `bot_manager.py:50` | `SCAN_INTERVAL` | 60 s |
| `bot_manager.py:51` | `SCAN_INTERVAL_EMPTY` | 180 s |
| `bot_manager.py:52` | `HEALTH_CHECK_INTERVAL` | 30 s |
| `bot_manager.py:53` | `HEARTBEAT_TIMEOUT` | 300 s |
| `bot_manager.py:54` | `IDLE_TIMEOUT` | 600 s |
| `bot_manager.py:55` | `HUNTING_TIMEOUT` | 900 s |
| `bot_manager.py:56` | `MAX_STREAMS_PER_SCAN` | 2 |
| `bot_manager.py:60` | `RAMP_CHECK_INTERVAL` | 300 s |
| `watchdog.sh:35-36` | `TIER_S_CAP / DEFAULT_CAP` | 7200 / 14400 s |
| `feed_refresh.sh:59` | sleep loop | 300 s |
| `autonomous_watchdog.sh:19` | `MERGE_EVERY_MIN` | 60 |
| `mazidex/backend/app/config.py:24` | `RELOAD_SECONDS` | 300 (env-overridable) |
| `whatnot_chat.py:25,29,30` | post prob/delay | 0.70 / 90 / 180 |
| `run_bot.py:914` | `stats_threshold` | 50 (env `STATS_WINDOW`) |

### crontab.mazidex full text

```
# === MAZIDEX CRON SCHEDULE (updated 2026-04-18) ===
1 0 * * *      cd ~/whatnot-sniper && bash nightly_master_scrub.sh
0 5 * * *      cd ~/whatnot-sniper && /usr/bin/python3 scrape_schedules.py >> /tmp/schedule_scrape.log 2>&1
0 10 * * *     cd ~/whatnot-sniper && /usr/bin/python3 scrub_2026_backfill.py --all --resume >> logs/backfill_$(date +\%Y\%m\%d).log 2>&1
*/5 * * * *    cd ~/whatnot-sniper && bash watchdog.sh
*/5 * * * *    cd ~/whatnot-sniper && bash refresh_feed.sh
0 2 * * 0      cd ~/whatnot-sniper && bash weekly_player_refresh.sh
*/2 * * * *    cd ~/whatnot-sniper && python3 merge_captures.py >> /tmp/merge_captures.log 2>&1
*/2 * * * *    /Users/stavrosai/whatnot-sniper/load_watchdog.sh
```

Note: every-2-min for load_watchdog conflicts with CLAUDE.md memory ("M4 Watchdog Hourly — M4 load watchdog runs hourly via cron"). The repo crontab is the MacBook copy; memory says M4 (mazidex Mini) has a different schedule. Memory also says `verify_mini_config.sh` expects different cron entries on Mini: `merge_captures`, `watchdog.sh`, `dashboard_watchdog`, `review_processor` (`scripts/verify_mini_config.sh:40-43`).

### LaunchAgents

No `.plist` files in repo. CLAUDE.md memory says `~/Library/LaunchAgents/com.mazi.bot-manager.plist` exists on both M4 and Mini but it's not version-controlled. No script in the repo references `launchctl`.

### rsync deploy commands (from CLAUDE.md:163-165 and AGENTS.md)

```
rsync -avz ~/whatnot-sniper/*.py ~/whatnot-sniper/*.sh ~/whatnot-sniper/sellers.json stavrosaimini@192.168.1.183:~/whatnot-sniper/
rsync -avz ~/whatnot-sniper/whatnot_auctions.json ~/whatnot-sniper/ebay_comps.json stavrosaimini@192.168.1.183:~/whatnot-sniper/
rsync -avz ~/whatnot-sniper/whatnot_cards/ stavrosaimini@192.168.1.183:~/whatnot-sniper/whatnot_cards/
```

Other rsync sites in scripts (data flow, not pure deploys):
- `refresh_feed.sh:16,18,31,36,42`: bidir sync of fleet_claims.json + whatnot_auctions.json + Mini (cron */5)
- `nightly_scrape.sh:17,18`: pull Mini auctions + images
- `feed_refresh.sh:13`: pull Mini live captures (long-running loop, 300 s)
- `autonomous_watchdog.sh:70-71`: push player_comps + ebay_comps to Mini after merger
- `m4_mini_rsync.sh:20-50`: one-shot project + data + .env clone for new Mini bootstrap

### Process supervision summary

`bot_manager.py` (43 KB) supervises the fleet — see `research/raw/architecture-notes.md` for the deep dive. Highlights for this audit:
- Scans Whatnot category URLs (`bot_manager.py:68-91`) every 60s
- `launch_bot()` / `launch_hunter()` (lines 608, 643): subprocess.Popen of run_bot.py with `MAZI_MAX_BOTS` env injected
- `is_mini()` (`:601`) gates `--headless` flag and ramp targets
- `verify_bot_code()` (`:124`) refuses to launch bots if run_bot.py lacks `_screen_image` or `_current_bids` (defense against stale rsyncs)

### What's NOT in this repo

- No Dockerfile / docker-compose
- No terraform/pulumi/sst
- No `.github/workflows`, `.gitlab-ci.yml`, `.circleci/`, `.travis.yml`, `Jenkinsfile`
- No `.env*` file (gitignored; lives on each machine)
- No `Makefile`
- No backup scripts (rsync to Mini is mirror-write, not backup) — see findings

### Notable hardcoded URLs (legit literals, not env-specific)

- Whatnot stream/category URLs in `bot_manager.py:68-91`, `run_bot.py:89-99`, `ops/scheduled_show_planner.py` — these are public Whatnot endpoints, environment-agnostic.
- Heritage `https://www.ha.com/c/login.zx` / `https://sports.ha.com` — `heritage_scraper.py:61-62`. Legit.
- Homebrew install URL in `m4_mini_bootstrap.sh:10` — legit.

These should NOT be moved to config — they ARE the target URLs.

### Versioned dependency manifests

Only one in repo: `mazidex/backend/requirements.txt`:

```
fastapi==0.115.5
uvicorn[standard]==0.32.1
pydantic==2.10.2
httpx==0.28.0
apscheduler==3.11.0
```

`m4_mini_bootstrap.sh:24-43` installs Python dependencies for the bot/scrape stack imperatively (playwright, google-genai, opencv, etc.) — not version-controlled as a manifest.

## Cross-references

- See `research/raw/architecture-notes.md` for process inventory and data file map.
- See `research/raw/api-notes.md` for the backend stats endpoint details.
- See `research/raw/inventory-notes.md` for top-level file counts and CI/CD null result.
