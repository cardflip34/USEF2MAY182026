# 12 — Infrastructure

Audit of how this project deploys, runs, and supervises itself. Read-only.

Raw notes: [research/raw/config-infra-notes.md](raw/config-infra-notes.md). See also [11-config-and-env.md](11-config-and-env.md), [01-inventory.md](01-inventory.md), [07-api-surface.md](07-api-surface.md).

## TL;DR

- **No cloud hosting.** Three local Macs on a LAN/Tailscale mesh: an M3 MacBook Air (dev), an M4 Mac Mini ("mazidex", bots), and an older Mac Mini ("mini", scrubbing). Confirmed — no Dockerfile, no terraform/pulumi/sst, no CI/CD config.
- **Process supervision = `bot_manager.py` + cron + (off-repo) LaunchAgents.** Cron file is [`crontab.mazidex`](../crontab.mazidex); LaunchAgent plists live at `~/Library/LaunchAgents/com.mazi.bot-manager.plist` on each Mac (per CLAUDE.md memory) but are not in the repo.
- **Deploy = rsync over SSH.** No CI/CD pipeline. The "deploy" is `rsync -avz` from M3 to the Mini, documented in CLAUDE.md and embedded in 6+ shell scripts.
- **Backups = a daily `cp` of `whatnot_auctions.json` from inside the watchdog**, kept for 14 days. No off-Mac or off-LAN backup. **Single point of failure.**
- **Two LANs of trust**: scripts use raw IP `192.168.1.183` (Mini's LAN address) plus Tailscale IP `100.111.48.86` (mentioned in docs only). No code uses the `ssh m4` / `ssh mini` host aliases CLAUDE.md memory recommends.

---

## 1. Machine layout

Per CLAUDE.md memory ([Machine Roles], [M4 Production Directory], [Machine Naming]):

```mermaid
graph LR
    M3[MacBook Air M3<br/>8GB RAM<br/>~/whatnot-sniper/<br/>dev only, max 0-2 bots]
    M4[M4 Mac Mini "mazidex"<br/>16GB RAM<br/>~/whatnot-sniper-m4/<br/>bot fleet only]
    MINI[Older Mac Mini "mini"<br/>~/whatnot-sniper/<br/>scrubbing only]

    M3 -- rsync -avz --> M4
    M3 -- rsync -avz --> MINI
    M4 -- whatnot_auctions.json --> M3
    MINI -- proof images,<br/>scrubs --> M3

    M3 -. SSH 192.168.1.183 .-> MINI
    M3 -. Tailscale 100.111.48.86 .-> M4
```

- `ssh m4` and `ssh mini` are **both** Mac Minis — different hosts ([Machine Naming]).
- The repo's scripts hardcode `192.168.1.183` for "the Mini"; the host-alias-based pattern is documented in memory but **not used in code** (see [11-config-and-env.md §4a](11-config-and-env.md)).
- The CLAUDE.md *file* (lines 13-16) describes a 2-machine layout (MacBook + Mini); operator memory ([Machine Roles]) corrects this to 3 machines with different roles.

---

## 2. Hosting

No cloud hosting. Confirmed by exhaustive search — no Dockerfile, docker-compose, terraform, pulumi, sst, AWS/GCP/Azure SDK imports for hosting (Supabase client exists in [`sync_to_supabase.py:45`](../sync_to_supabase.py) but is a one-shot data pusher, not hosting).

### Long-running daemons on each Mac

| Daemon | Started by | Hosts | Role |
|---|---|---|---|
| `bot_manager.py` | LaunchAgent (off-repo plist) + `master_launcher.sh` | M4, Mini | Supervisor; scans Whatnot, spawns/kills `run_bot.py` children. See [01-inventory.md](01-inventory.md) and `research/raw/architecture-notes.md` for the deep dive. |
| `run_bot.py` (×N) | `bot_manager.py` subprocess | M4 (≤10), MacBook (≤2) | Per-stream Playwright capture worker. |
| `feed_refresh.sh` loop | `nohup ... &` from operator | M3 | Long-running 300 s loop: rsync from Mini + regenerate HTML feed. |
| `mazidex/backend` uvicorn | [`mazidex/backend/run.sh`](../mazidex/backend/run.sh) | M3/M4 (port 8090) | FastAPI stats backend. `--reload` flag enabled — dev mode. |
| `review_server.py` | manual / `python3` | Mini (port 8080) | Serves dashboard + accepts review actions ([`review_server.py:23`](../review_server.py)). |
| `feed_server.py` | manual | M3 (port 8787) | Approve/delete API ([`feed_server.py:102`](../feed_server.py)). |
| `throttled_priority_backfill.py` | manual / `autonomous_watchdog.sh` | M3 | Long-running player backfill. Restartable. |
| Various scrapers | nightly cron, manual | M3 | One-off per scraper. |

The `bot_manager_fanatics.py` and `bot_manager_ebay_live.py` are parallel supervisors for sibling marketplaces ([`master_launcher.sh:40-46`](../master_launcher.sh)).

### LaunchAgents

**Not in the repo.** CLAUDE.md memory ([Launchd Autostart]) says:

> Both M4 & Mini run `bot_manager` via `~/Library/LaunchAgents/com.mazi.bot-manager.plist` (2026-05-10) — Mini's instance is WRONG (see Machine Roles), pending cleanup.

No repo file references `launchctl`. The plist itself is not version-controlled. CLAUDE.md memory ([Launchctl Unload Cascade]) notes a behaviour gotcha: `launchctl unload bot-manager.plist` kills ~half the `run_bot.py` children because they share the manager's session.

### Cron jobs ([`crontab.mazidex`](../crontab.mazidex))

The one config file in the repo. 8 entries:

| Schedule | Command | Purpose | Defined where |
|---|---|---|---|
| `1 0 * * *` (00:01 daily) | `bash nightly_master_scrub.sh` | Serial run of 4 nightly scrubs with load-gate (was parallel; crashed MacBook 2026-04-18) | [`nightly_master_scrub.sh`](../nightly_master_scrub.sh) |
| `0 5 * * *` (05:00 daily) | `/usr/bin/python3 scrape_schedules.py` | Daily Whatnot show schedule scrape | [`scrape_schedules.py`](../scrape_schedules.py) |
| `0 10 * * *` (10:00 daily) | `python3 scrub_2026_backfill.py --all --resume` | Daytime 2026 player backfill, resume-safe | [`scrub_2026_backfill.py`](../scrub_2026_backfill.py) |
| `*/5 * * * *` | `bash watchdog.sh` | Bot fleet watchdog (HARD_CAP 6, TARGET_BOTS 6, 4h max uptime, chrome zombie cleanup, daily auction-DB backup) | [`watchdog.sh`](../watchdog.sh) |
| `*/5 * * * *` | `bash refresh_feed.sh` | Bidir Mini↔MacBook fleet_claims + auctions rsync + feed regen | [`refresh_feed.sh`](../refresh_feed.sh) |
| `0 2 * * 0` (Sunday 02:00) | `bash weekly_player_refresh.sh` | Weekly priority-player comp refresh | [`weekly_player_refresh.sh`](../weekly_player_refresh.sh) |
| `*/2 * * * *` | `python3 merge_captures.py` | Merge per-bot JSONL → master `whatnot_auctions.json` | [`merge_captures.py`](../merge_captures.py) |
| `*/2 * * * *` | `/Users/stavrosai/whatnot-sniper/load_watchdog.sh` | Kill `run_bot.py` if 1-min load > 30 | [`load_watchdog.sh`](../load_watchdog.sh) |

The crontab uses an **absolute path** in only the load_watchdog line — others rely on `cd ~/whatnot-sniper`.

**Conflict with memory**: CLAUDE.md memory ([M4 Watchdog Hourly]) says "M4 load watchdog runs hourly not every-2-min; crisis response lags up to 59min." So the M4's installed crontab differs from this committed `crontab.mazidex` — the committed file is the M3 schedule. The Mini's own schedule is implied by [`scripts/verify_mini_config.sh:40-43`](../scripts/verify_mini_config.sh) which audits for entries matching `merge_captures`, `watchdog.sh`, `dashboard_watchdog`, and `review_processor` — again, a different cron schedule from the committed one.

### Other shell-script orchestration (non-cron, manual or `nohup`)

| Script | What it does |
|---|---|
| [`master_launcher.sh`](../master_launcher.sh) | Boots `bot_manager.py` (--max-bots 8), `bot_manager_fanatics.py` (4), `bot_manager_ebay_live.py` (4), `qc_manager.py`. `--kill` flag teardown. |
| [`bot_dashboard.sh`](../bot_dashboard.sh) | Live terminal dashboard for 3 MacBook bots (5 s refresh loop). |
| [`bot_status.sh`](../bot_status.sh) | One-shot fleet status — local + Mini-via-SSH. |
| [`bot_status_all.sh`](../bot_status_all.sh) | Broader bot status. |
| [`category_watchdog.sh`](../category_watchdog.sh) | Mini-side 6-slot multi-category fleet keeper (sports/pokemon/watches/coins/shoes/purses), load<10 gate, 4h max uptime, chrome zombie cleanup. Invoked by cron every 5 min per the script's own header (matches `dashboard_watchdog` slot expected by `verify_mini_config.sh`). |
| [`load_watchdog.sh`](../load_watchdog.sh) | Cron entry above. Kills only `run_bot.py` if load > 30; explicitly preserves scrubbers. |
| [`watchdog.sh`](../watchdog.sh) | MacBook bot watchdog with `HARD_CAP=6`, `TARGET_BOTS=6`, `TIER_S_CAP=7200s`, `DEFAULT_CAP=14400s`. Also does Chromium zombie cleanup and daily DB backup. |
| [`autonomous_watchdog.sh`](../autonomous_watchdog.sh) | Higher-level (manual/cron?) watchdog for the `throttled_priority_backfill.py` process + 60-min merger trigger + Mini sync + regen. Uses `flock` for single-instance safety. |
| [`auto_launch_shaq_backfill.sh`](../auto_launch_shaq_backfill.sh), [`launch_backfill_after_shaq.sh`](../launch_backfill_after_shaq.sh), [`launch_coin_bot.sh`](../launch_coin_bot.sh) | One-off task launchers. |
| [`deploy_category_fleet.sh`](../deploy_category_fleet.sh) | Mini fleet bootstrap — one bot per category with load<10 gate and 15 s inter-launch delay. |
| [`monitor_bots.sh`](../monitor_bots.sh), [`monitor_scraper.sh`](../monitor_scraper.sh), [`overnight_dashboard.sh`](../overnight_dashboard.sh) | Manual observability. |
| [`live_sales.sh`](../live_sales.sh), [`live_feed.sh`](../live_feed.sh), [`live_loop.sh`](../live_loop.sh), [`live_scrape.sh`](../live_scrape.sh) | Terminal ticker UIs that SSH to Mini and tail logs. |

Total shell scripts at repo root: **43**. See [01-inventory.md §1 / §2](01-inventory.md) for the full file count.

---

## 3. CI/CD

**Nothing found.** No `.github/`, no `.github/workflows/`, no `.circleci/`, no `.gitlab-ci.yml`, no `.travis.yml`, no `Jenkinsfile`, no `bitbucket-pipelines.yml`. Confirmed by direct `find`.

Quality gates rely on operator habits: bot startup includes [`bot_manager.py:124-138`](../bot_manager.py) `verify_bot_code()` which refuses to launch a fleet if `run_bot.py` is missing two known markers (`_screen_image`, `_current_bids`) — a sanity check against stale rsyncs. [`scripts/verify_mini_config.sh`](../scripts/verify_mini_config.sh) is a manual PASS/FAIL audit script the operator runs on Mini after sync.

---

## 4. Docker / containers

**Nothing found.** No `Dockerfile`, `Dockerfile.*`, `docker-compose.yml`, `docker-compose.*`, `.dockerignore`. Everything runs as bare `python3` against the system interpreter or homebrew Python (`/opt/homebrew/bin/python3.11`, per [`m4_mini_bootstrap.sh:20`](../m4_mini_bootstrap.sh)).

---

## 5. IaC

**Nothing found.** No terraform (`*.tf`), no pulumi (`Pulumi.yaml`), no sst (`*.sst.config*`), no CloudFormation. Confirmed.

The closest things to "infrastructure-as-code" in this repo are:

- [`m4_mini_bootstrap.sh`](../m4_mini_bootstrap.sh) — imperative bash that brew-installs the entire Python stack on a fresh M4 Mini (Python 3.11, Playwright + Chromium, OpenCV, NumPy, google-genai, FastAPI, Node + pnpm, Caffeine cask).
- [`m4_mini_rsync.sh`](../m4_mini_rsync.sh) — clone existing Mini to a new Mini, including the `.env`.
- [`mini_setup.sh`](../mini_setup.sh) — one-shot unattended setup: `sudo pmset -a sleep 0 displaysleep 0 autorestart 1`, Tailscale check, SSH check, watchdog cron check.

These cover the bootstrap, but no machine state is reproducible from version control — installed packages can drift silently.

---

## 6. Deploy mechanism

**Deploy = `rsync -avz` over SSH from the M3 MacBook to the Mini.** Documented in [`CLAUDE.md:163-165`](../CLAUDE.md) and the duplicate at [`AGENTS.md:163-165`](../AGENTS.md):

```bash
rsync -avz ~/whatnot-sniper/*.py ~/whatnot-sniper/*.sh ~/whatnot-sniper/sellers.json stavrosaimini@192.168.1.183:~/whatnot-sniper/
rsync -avz ~/whatnot-sniper/whatnot_auctions.json ~/whatnot-sniper/ebay_comps.json stavrosaimini@192.168.1.183:~/whatnot-sniper/
rsync -avz ~/whatnot-sniper/whatnot_cards/ stavrosaimini@192.168.1.183:~/whatnot-sniper/whatnot_cards/
```

These are operator-typed commands, not a script. Other rsync call sites in checked-in scripts (data flow, not pure deploys) — quoted excerpts:

[`refresh_feed.sh:16-42`](../refresh_feed.sh) — bidirectional sync every 5 min via cron:

```bash
# Push MacBook claims to Mini
rsync -az -e "ssh -o ConnectTimeout=5" fleet_claims.json stavrosaimini@192.168.1.183:~/whatnot-sniper/fleet_claims.json 2>/dev/null
# Pull Mini claims to MacBook
rsync -az -e "ssh -o ConnectTimeout=5" stavrosaimini@192.168.1.183:~/whatnot-sniper/fleet_claims.json ./fleet_claims_mini.json 2>/dev/null
# ... merge ...
# Pull Mini captures → MacBook
rsync -az -e "ssh -o ConnectTimeout=5" stavrosaimini@192.168.1.183:~/whatnot-sniper/whatnot_auctions.json ./whatnot_auctions_mini.json 2>/dev/null
# Push merged DB back to Mini
rsync -az -e "ssh -o ConnectTimeout=5" whatnot_auctions.json stavrosaimini@192.168.1.183:~/whatnot-sniper/whatnot_auctions.json 2>/dev/null
```

[`m4_mini_rsync.sh:20-50`](../m4_mini_rsync.sh) — one-shot Mini→new-Mini clone, including the `.env`:

```bash
rsync -avhP --stats \
  --exclude '.venv' --exclude '__pycache__' --exclude 'logs/' --exclude '/tmp' \
  --exclude '.feed_lock' --exclude '.feed_refresh_lock' \
  --exclude 'whatnot_auctions_backup_*.json' ... \
  ~/whatnot-sniper/ stavrosaimini@$NEW_MINI_IP:~/whatnot-sniper/
# ...
rsync -avhP ~/whatnot-sniper/.env stavrosaimini@$NEW_MINI_IP:~/whatnot-sniper/.env
crontab -l > /tmp/old_mini_crontab.txt
scp /tmp/old_mini_crontab.txt stavrosaimini@$NEW_MINI_IP:~/whatnot-sniper/old_mini_crontab.txt
```

[`autonomous_watchdog.sh:70-75`](../autonomous_watchdog.sh) — post-merge data sync:

```bash
rsync -az --partial player_comps.json ebay_comps.json \
    stavrosaimini@192.168.1.183:~/whatnot-sniper/ >> "$LOG" 2>&1
ssh -o ConnectTimeout=10 stavrosaimini@192.168.1.183 \
    'cd ~/whatnot-sniper && rm -f .feed_lock && nohup python3 -u generate_feed.py > /tmp/auto_regen_$(date +%H%M).log 2>&1 &'
```

[`nightly_scrape.sh:17-18`](../nightly_scrape.sh) — nightly pull:

```bash
rsync -avz stavrosaimini@192.168.1.183:~/whatnot-sniper/whatnot_auctions.json ./whatnot_auctions_mini.json
rsync -avz stavrosaimini@192.168.1.183:~/whatnot-sniper/whatnot_cards/ ./whatnot_cards/
```

[`feed_refresh.sh:13`](../feed_refresh.sh) — long-running pull loop (every 300 s):

```bash
rsync -az stavrosaimini@192.168.1.183:~/whatnot-sniper/whatnot_auctions_live.json ./whatnot_auctions_live.json
```

There is no atomic deploy, no rollback path, no version stamping. CLAUDE.md memory ([Checkpoint Commit/Push Split]) handles git hygiene; the actual code propagation to the Mini is by manual rsync.

---

## 7. Cross-machine code sync

Same as Deploy — `rsync` over SSH. Mapping who runs what (per CLAUDE.md memory [Machine Roles] and the scripts that hit each machine):

| Machine | Path | Cron entries | Long-running processes |
|---|---|---|---|
| M3 MacBook Air | `~/whatnot-sniper/` | All entries in [`crontab.mazidex`](../crontab.mazidex) | None expected (dev). `feed_refresh.sh` loop runs here when active. |
| M4 Mac Mini ("mazidex") | `~/whatnot-sniper-m4/` (NOT `~/whatnot-sniper/` — [M4 Production Directory]) | Per memory, runs `bot_manager` via LaunchAgent + an **hourly** load watchdog (memory [M4 Watchdog Hourly]) | `bot_manager.py`, `run_bot.py` (×≤10), the planner ([`ops/scheduled_show_planner.py`](../ops/scheduled_show_planner.py)). |
| Older Mac Mini ("mini") | `~/whatnot-sniper/` | Per [`scripts/verify_mini_config.sh:40-43`](../scripts/verify_mini_config.sh): `merge_captures`, `watchdog.sh`, `dashboard_watchdog` (= `category_watchdog.sh`), `review_processor` | `review_server.py` on port 8080. Originally bot host; now scrubbing per memory ([Machine Roles]). LaunchAgent for `bot_manager` still installed but marked WRONG. |

CLAUDE.md (file, not memory) says "MacBook ↔ Mini" 2-machine architecture (lines 13-16). Memory says 3 machines. Trust the memory.

---

## 8. Backups

**Minimal.** Only one mechanism in the repo:

[`watchdog.sh:142-149`](../watchdog.sh):

```bash
# Daily backup
TODAY=$(date +%Y%m%d)
BACKUP="whatnot_auctions_backup_${TODAY}.json"
if [ ! -f "$BACKUP" ]; then
    cp whatnot_auctions.json "$BACKUP" 2>/dev/null
    echo "$(date): Daily backup: $BACKUP" >> "$LOG_FILE"
fi
find . -name 'whatnot_auctions_backup_*.json' -mtime +14 -delete 2>/dev/null
```

Every 5 min the watchdog checks if today's backup exists; if not, `cp` the 2.7 GB `whatnot_auctions.json` to `whatnot_auctions_backup_YYYYMMDD.json`. 14-day retention. **Same disk, same machine.** No off-Mac copy.

[`m4_mini_rsync.sh:38-41`](../m4_mini_rsync.sh) does sync "2 most recent DB backups" to the new Mini during migration, so there's a one-time replication on bootstrap — but not as a routine backup.

The Mini↔MacBook rsync (`refresh_feed.sh`) is a **bidirectional mirror**, not a backup — a delete on one side would propagate.

[`sync_to_supabase.py`](../sync_to_supabase.py) optionally pushes to Supabase but is described in the file header as ad-hoc / manual; CLAUDE.md does not list a cron entry for it. [`POSTGRES_MIGRATION_PLAN.md`](../POSTGRES_MIGRATION_PLAN.md) supersedes it with a Neon-based plan.

**Risk flag**: A `rm whatnot_auctions.json` on the MacBook, or a corrupted write, propagates to the Mini within ~5 minutes via `refresh_feed.sh`. The 14-day local backup is the only safety net, and it's on the same disk as the live file. No off-LAN backup. No git-LFS / object-store snapshot.

---

## 9. Process supervision — `bot_manager.py` at a glance

Briefly noted here; deep dive belongs in the backend/architecture writeup (see `research/raw/architecture-notes.md`).

[`bot_manager.py`](../bot_manager.py) (1084 LOC) is the supervisor:

- Scans curated Whatnot category-feed URLs every 60 s (constants at [`bot_manager.py:50-91`](../bot_manager.py)).
- Spawns `run_bot.py` children via `subprocess.Popen` with a per-child `MAZI_MAX_BOTS` env injected ([`:629-634`](../bot_manager.py), [`:663-668`](../bot_manager.py)).
- Adapts cap with ramp targets — `MINI_RAMP_TARGETS = [6, 8, 10]`, `MACBOOK_RAMP_TARGETS = [2]` ([`:58-59`](../bot_manager.py)); only ramps up when 1-min load < `RAMP_LOAD_LIMIT = 12.0` ([`:61`](../bot_manager.py)).
- Detects host via `socket.gethostname()` containing `"mini"` / `"mazidex"` / `"stavross-mini"` ([`:601-605`](../bot_manager.py)).
- Health-checks per heartbeat (300 s), idle bots (600 s), hunting bots (900 s).
- Refuses to launch if [`run_bot.py`](../run_bot.py) is missing critical markers ([`:118-138`](../bot_manager.py)) — guards against stale rsync.
- Reads commands from `bot_commands.json` IPC inbox.

Companions: [`bot_manager_fanatics.py`](../bot_manager_fanatics.py) and [`bot_manager_ebay_live.py`](../bot_manager_ebay_live.py) supervise sibling marketplaces; [`qc_manager.py`](../qc_manager.py) supervises Gemini-based QC.

Children of these managers + the cron-spawned merger and watchdog scripts form the entire MAZI runtime. No systemd, no supervisord, no docker, no kubernetes — just three Macs, `nohup`, cron, and one rsync command.
