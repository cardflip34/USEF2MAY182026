# 16 — Risk register (prioritized)

Severity ordering: **CRIT → HIGH → MED → LOW**.
Severity priority: security > data-loss > performance > maintainability.
Every row cites a source already in the 15 section files. Effort: S (≤1d), M (1-5d), L (>1wk).

## Table

| ID | Sev | Title | File:line | Risk in one line | Suggested fix | Effort |
|----|-----|-------|-----------|------------------|---------------|--------|
| R-01 | CRIT | Heritage password committed to git | [heritage_scraper.py:56](../heritage_scraper.py) | Real password `[REDACTED-PASSWORD]` is the env-var default and tracked in git history | Rotate password, replace default with `sys.exit` on missing env | S |
| R-02 | CRIT | Heritage email committed to git | [heritage_scraper.py:55](../heritage_scraper.py) | Real username `astavros34` baked as fallback default | Same as R-01 — env-var only | S |
| R-03 | CRIT | Gemini API key in session_recap doc | [session_recap_20260330.md:25](../session_recap_20260330.md) | `AIza…` key in a tracked markdown file | Rotate the Gemini key (whole project), redact + scrub from git | S |
| R-04 | CRIT | Gemini API key in second session_recap | [session_recap_20260402.md:155](../session_recap_20260402.md) | Same key repeated in `export GEMINI_API_KEY=` example | One rotation covers both | S |
| R-05 | HIGH | eBay PRD- creds in source | [ebay_pricer.py:78-79](../ebay_pricer.py) | `APP_ID` and `CERT_ID` literals look like real eBay production credentials | Rotate eBay app creds, move to env | S |
| R-06 | HIGH | XSS in generate_feed.py | [generate_feed.py:2069, 2412-2456](../generate_feed.py) | Seller names / titles / URLs interpolated into `innerHTML` template literals with no HTML escaping; `json.dumps` not script-safe | `html.escape` user-content fields; script-safe JSON; sanitize `href` (refuse `javascript:`) | M |
| R-07 | HIGH | Unauth bulk-delete on review_server | [review_server.py:34, 65-91](../review_server.py) | POST `/review_action` accepts 5,000-card delete from `0.0.0.0:8080`, `*` CORS, no auth | Bind to localhost OR add shared-secret header; tighten CORS | S |
| R-08 | HIGH | 68 non-atomic JSON writes touching shared files | repo-wide, see [14-tech-debt.md §3](14-tech-debt.md) | Only `merge_captures.py:59` uses atomic temp+rename; everywhere else a crash mid-`json.dump` leaves a truncated file | Extract `atomic_json_write` to a shared `io_utils.py`, switch the 68 sites | M |
| R-09 | HIGH | No tests, no CI | [13-tests-and-quality.md](13-tests-and-quality.md) | 88 .py files, zero pytest assertions, no `pytest.ini`, no `.github/workflows/`; regressions ship by default | Add pytest harness around the 3 flows in [06-data-flows.md](06-data-flows.md) | M |
| R-10 | HIGH | No structured logging | [15-gaps.md §1](15-gaps.md) | 1,500+ `print()` calls, zero `import logging`, no log rotation/levels — triage requires `grep` + memory | Add `logging` module-wide with rotating file handler; keep emoji prefix as formatter | M |
| R-11 | HIGH | 49 bare `except:` + ~390 `except Exception: pass` | repo-wide; [14-tech-debt.md §6](14-tech-debt.md) | `run_bot.py` alone has 27 `except Exception:` — real failures hide in `pass` branches; long-running bot degrades silently | Tighten to typed excepts; log + re-raise where appropriate; specifically address `run_bot_fanatics.py` (7 bare) and `run_bot_ebay_live.py` (6 bare) | M |
| R-12 | HIGH | Single-disk backup only | [watchdog.sh:142-149](../watchdog.sh) | 14-day daily `cp` of master JSON sits on the same disk; `rsync` mirror propagates deletes within 5 min | Add off-LAN backup (R2 / S3 / second disk); script restore-from-JSONL runbook | M |
| R-13 | HIGH | uvicorn `--reload` in production | [mazidex/backend/run.sh:5](../mazidex/backend/run.sh) | Backend runs with filesystem watcher + auto-import in production | Drop `--reload`, run via real launchd / systemd | S |
| R-14 | MED | Banned-seller list disagrees in 6 places | see [05-data-model.md §7.5](05-data-model.md) | `kkconsignment` banned in `generate_feed.py:31`, `mazidex/backend/app/config.py:27`, `fix_all_photos.py:28`, `sellers.json._meta` — but NOT in `run_bot.py:1453` or `bot_manager.py:95`; CLAUDE.md says "unbanned per-show 2026-04-27" — code matches neither | One source of truth in a shared module; per-show qualification when scheduled-scraping ships | S |
| R-15 | MED | eBay OBO flag set by only 2 of 6 scrapers | [05-data-model.md §7.3](05-data-model.md) | `ebay_bulk_scraper.py` + `ebay_player_scraper.py` set `best_offer`; the other 4 wrote rows that silently default to false → treated as verified prices | Backfill `best_offer` by re-parsing existing rows; deprecate the 4 stale scrapers | M |
| R-16 | MED | eBay exclusions list diverges across 6 scrapers | [05-data-model.md §7.2](05-data-model.md) | Older scrapers miss `mystery`/`digital`/`wrappers`/`checklists`/`multiples`; lots/bundles still leak from those rows | Centralize `TITLE_EXCLUSIONS` in one module; re-filter `ebay_comps.json` once | S |
| R-17 | MED | `_verified` field read but never written | [sync_to_supabase.py:54](../sync_to_supabase.py) | Dead key — every record falls through; intent unclear (orphan or unimplemented feature?) | Decide: kill the read or wire the write | S |
| R-18 | MED | Bot-manager has no SIGTERM handler | [15-gaps.md §12](15-gaps.md) | `launchctl unload bot-manager.plist` kills only ~half the child bots (shared session); documented live problem | Install signal handler in `bot_manager.main()`; on SIGTERM, send TERM to all tracked children + wait | S |
| R-19 | MED | Schema drift on `whatnot_auctions.json` | [05-data-model.md §8.1](05-data-model.md) | 24+ scripts mutate the master; `api_scan.version` spans 2→7 across rows; `auction_number` is sometimes str, sometimes int | Add a `validate_auction()` function; one-pass migration to normalize types | M |
| R-20 | MED | Pin drift on `mazidex/backend/requirements.txt` | [10-dependencies.md §2a](10-dependencies.md) | Pin says `pydantic==2.10.2`, user-site has `2.12.5`; `httpx==0.28.0` pinned but never imported anywhere | Drop unused pins (`apscheduler`, `httpx`); align to installed versions; produce a `requirements.lock` | S |
| R-21 | MED | Two Gemini SDKs simultaneously installed | [10-dependencies.md §10](10-dependencies.md) | `google-generativeai` (deprecated) + `google-genai` (new); `rescan_unscanned.py` is the only file on the old SDK | Migrate `rescan_unscanned.py` to `google-genai`; drop deprecated SDK | S |
| R-22 | MED | `feed_server.py` rewrites 2.7 GB JSON per click | [feed_server.py:62, 70, 81](../feed_server.py) | Single-threaded stdlib server; each /approve or /delete races with merge_captures.py and any active scrub | Switch to FastAPI endpoint backed by Postgres UPDATE (planned Phase 5/6) OR use atomic write helper as interim | M |
| R-23 | LOW | No README, no LICENSE | [15-gaps.md §10](15-gaps.md) | Newcomers / future-self entry point missing | Write minimal README pointing at CLAUDE.md; add LICENSE if open-sourcing | S |
| R-24 | LOW | Hardcoded Mini IP `192.168.1.183` in 16+ files | [11-config-and-env.md §4a](11-config-and-env.md) | Single value; `live_ticker.py:22` also has stale `.167` | Centralize via env var or `ssh m4` / `ssh mini` host aliases per CLAUDE.md memory | S |
| R-25 | LOW | Bot caps duplicated across 8+ files | [11-config-and-env.md §4f](11-config-and-env.md) | `watchdog.sh:7-8` still `HARD_CAP=6` on MacBook, contradicts the 2026-04-18 tightening | One `config/limits.py`; reference everywhere | S |
| R-26 | LOW | `chrome_optic_parallel_reference.py` + `prizm_parallel_reference.py` dead (8,587 LOC) | [01-inventory.md §2](01-inventory.md) | Not imported anywhere | Delete | S |
| R-27 | LOW | `master_bot.py` (2,740 LOC) legacy | [04-backend.md B.1](04-backend.md) | Pre-DOM OCR pipeline superseded by `run_bot.py` | Confirm dead, delete | S |
| R-28 | LOW | `ebay_completed_scraper.py` imports uninstalled `selenium` | [10-dependencies.md §9](10-dependencies.md) | Broken at import time; unpinned `webdriver_manager` ChromeDriver download | Delete or port to Playwright | S |
| R-29 | LOW | `card_prices.json` + `deleted_archive.json` orphans | [05-data-model.md §1.1](05-data-model.md) | `PriceMemory` class + `deleted_archive.json` have no readers in `*.py` | Confirm dead, delete or wire | S |
| R-30 | LOW | Two write servers (`feed_server`, `review_server`) overlap | [07-api-surface.md §4.7](07-api-surface.md) | Both writable; unclear which is canonical | Pick one; document; deprecate other | S |
| R-31 | LOW | Plaintext Whatnot cookies | [09-auth-and-security.md §1.2](09-auth-and-security.md) | `browser_state/whatnot_cookies.json` plain JSON, gitignored | macOS Keychain or `cryptography.fernet` wrap if leaving the machine | S |
| R-32 | LOW | No rate limiting on backend | [09-auth-and-security.md §6](09-auth-and-security.md) | `/api/stats` can be hammered; private network mitigates | `slowapi` middleware when scaling | S |
| R-33 | LOW | Pillow 11.3.0 stale | [10-dependencies.md §4](10-dependencies.md) | Pillow has historical CVE pattern; line is 12.2.0 today | Run `pip-audit`, bump | S |
| R-34 | LOW | Two dedup-key drift between merge_captures and feed_refresh.sh | [06-data-flows.md "Open questions"](06-data-flows.md) | `merge_captures.py:170` uses `(auction_number, seller, sold_date)`; inline python in `feed_refresh.sh` uses `(seller, auction_number, timestamp[:16], price)` | Pick one tuple, share | S |

---

## CRIT detail

### R-01 / R-02 — Heritage credentials in git

- **Exposure**: `heritage_scraper.py:55-56` ships username + password as env-var defaults. Anyone with read access to the public repo (or any future fork/exfil) has working Heritage Auctions creds.
- **Blast radius**: account hijack on Heritage; possible MFA challenge but assume single-factor. No financial actions on the account today, but profile data + bidding history is at risk.
- **Concrete fix**: change password on Heritage immediately. Then in code: `HA_EMAIL = os.environ.get("HA_EMAIL")` (no default) and `if not HA_PASSWORD: sys.exit("HA_PASSWORD required")`. Optionally `git filter-repo --replace-text` to scrub history (does NOT prevent old clones; rotation is the actual fix).

### R-03 / R-04 — Gemini API key in session_recap markdown

- **Exposure**: `AIza…` key visible in two committed markdown files. Anyone with repo read can extract it.
- **Blast radius**: arbitrary spend on the user's Gemini account until quota / billing cap hit. Past month's traffic could be replayed. Google's abuse-detection may catch large extractions but not slow drips.
- **Concrete fix**: revoke key in Google Cloud Console → make new key → update `.env` on all 3 Macs → redact the two markdown files (just remove the line) and commit. History rewrite optional; rotation is mandatory.

## HIGH detail

### R-05 — eBay PRD- production creds

- **Exposure**: `APP_ID`/`CERT_ID` literals at `ebay_pricer.py:78-79`. eBay Browse API uses these for OAuth client-credentials flow; whoever has them gets the full per-app quota.
- **Blast radius**: API quota exhaustion; potential listing impersonation if app has write scopes (likely not); revocation by eBay if abuse detected.
- **Concrete fix**: regenerate the keypair in eBay Developer Portal; move to `EBAY_APP_ID` / `EBAY_CERT_ID` env vars; remove the literals.

### R-06 — XSS in generate_feed.py

- **Exposure**: A malicious Whatnot seller picks a username like `<img src=x onerror=fetch('http://127.0.0.1:8787/delete',{method:'POST',body:JSON.stringify({comp_id:"WN-1"})})>`. Bot captures it, feed regenerates, user opens `sold_comps_feed.html` locally → JS executes in browser context with access to `127.0.0.1:8787` (feed_server `/approve` and `/delete`).
- **Blast radius**: silent deletion of master JSON rows; cross-site-request to any localhost service the user is running; on Tailscale-served feed, also reachable by anyone on the mesh.
- **Concrete fix**: in `generate_feed.py`, wrap all user-content fields with `html.escape` before they enter `slim_cards`. Replace the inline `let CARDS = {cards_json}` with a script-safe serializer (escape `</`, `<!--`, etc.) OR move `CARDS` into a separate `.json` fetched at runtime. Switch the template-literal renders to `textContent`/`createElement`. Validate `href` values against `^https?://`.

### R-07 — review_server.py unauth bulk-delete

- **Exposure**: `POST /review_action` to `http://192.168.1.x:8080/review_action` with `{"action":"delete","comp_ids":[<up to 5000 ids>]}` accepts the request from any LAN/Tailscale peer without auth. Allowlist + JSON-schema cap mitigate but don't prevent intentional misuse.
- **Blast radius**: 5,000 master-JSON deletes per request, soft-deleted into `/tmp/mazi_review_actions.jsonl` then processed by `review_processor.py`. Re-deletion of recovered data possible in tight loops.
- **Concrete fix**: bind to `127.0.0.1` OR require a shared-secret header (`X-Mazi-Token`) checked against env. Drop CORS `*` to a fixed allowlist of consumer origins.

### R-08 — 68 non-atomic JSON write sites

- **Exposure**: Any write to `whatnot_auctions.json`, `sellers.json`, `ebay_comps.json`, etc. that uses bare `with open(path, "w"): json.dump(...)` can leave a half-written file if the process is killed (load_watchdog at load>30, OOM, SIGKILL, power loss, etc.). 2.7 GB master = a multi-second write window.
- **Blast radius**: corrupted master JSON breaks every reader (feed, FastAPI, scrubs, bots). `recover_database.py` exists but the runbook is undocumented.
- **Concrete fix**: extract `merge_captures.py:59 atomic_json_write` to a shared `io_utils.atomic_json_write(path, obj)`. Add a CI check (when CI exists) for `json.dump` against shared files. Top priority sites: `feed_server.py`, `batch_identify.py`, `scrub_data.py`, `cross_verify.py`, all `_save_to_disk` paths.

### R-09 — No tests, no CI

- **Exposure**: Refactor changes ship by default; the only verification is operator running a bot and looking at the feed. Every prior fix postmortem (`CAPTURE_PIPELINE_FIX.md`, `GALLERY_COMPREHENSIVE_FIX.md`) describes a regression that tests would have caught.
- **Blast radius**: future refactors (especially the Postgres migration) ship breakage to production. No safety net for the dual-write Phase 5 reconciliation.
- **Concrete fix**: minimal pytest harness covering: (1) `merge_captures.py` dedup logic with a small JSONL fixture, (2) `generate_feed.load_cards()` with a hand-crafted 5-row `whatnot_auctions.json`, (3) `cross_verify._score_match` with golden inputs. ~30 tests buys 60% of the protection at <2 days of work. Add `.github/workflows/test.yml` even though there's no GitHub Actions billing concern at this scale.

### R-10 — No structured logging

- **Exposure**: When a bot stalls at 3am, the only debug surface is `tail -f logs/bot_xxx.log` and visual scan of emoji-prefixed prints. No level filtering, no correlation IDs, no per-bot rotation (logs grow until disk).
- **Blast radius**: incident response time. The `feedback_proactive_alerts.md` memory says the operator wants 5-min-gap alerts on capture flow — impossible to build robustly without structured logs.
- **Concrete fix**: top-level `logging.basicConfig` with `RotatingFileHandler` + a `[bot:<pid>][seller:<x>]` formatter; keep the emoji as a logger filter for human readers. Migrate `bot_manager.log()` first (it's already a helper), then progressively replace `print(`. Don't try to do all 1,500 in one pass.

### R-11 — Bare `except:` and swallowed exceptions

- **Exposure**: Already biting. `run_bot.py` has 27 `except Exception:` blocks; failures from network blips, Playwright timeouts, JSON parse errors all funnel into the same silent-skip branch. Bot keeps running but stops capturing.
- **Blast radius**: idle-but-alive bots, missed sales, no signal in logs.
- **Concrete fix**: prioritize the 11 bare `except:` in `run_bot_fanatics.py` + `run_bot_ebay_live.py` (cloned-and-never-tightened sibling code). For each: replace with `except Exception as e: log.warning("...: %s", e)`. Where the intent is truly "best-effort, swallow", document with `# noqa: BLE001` or a typed `except (TimeoutError, BlockingIOError):`.

### R-12 — Backup is single-disk

- **Exposure**: `watchdog.sh:142-149` copies master JSON to `whatnot_auctions_backup_YYYYMMDD.json` daily, retains 14 days. Same disk, same machine. `refresh_feed.sh` rsync is bidirectional mirror — a corrupted write or accidental delete propagates to Mini within 5 minutes.
- **Blast radius**: 1.5 years of capture data + the only product moat could go in one disk failure or `rm` typo.
- **Concrete fix**: add an off-machine backup target. Cheapest viable: nightly `aws s3 cp whatnot_auctions.json s3://mazi-backups/$(date +%Y%m%d)/` with 90-day lifecycle (~$0.05/mo for 2.7 GB compressed); or Cloudflare R2 (no egress, free 10 GB tier). Document restore procedure. Coupled with the planned R2 migration this just becomes "Phase 4 happens earlier".

### R-13 — uvicorn `--reload` in production

- **Exposure**: The backend's `run.sh` invokes `uvicorn --reload`. Reload mode watches the filesystem and re-imports on changes. If the data file paths change or a stray `.py` is touched, the server restarts mid-request.
- **Blast radius**: brief request errors, lost in-memory cache state (re-loads 800MB+ of comps on each restart), extra CPU.
- **Concrete fix**: drop `--reload` from `run.sh`; rely on launchd to restart on crash. Add a `run-dev.sh` for the dev case if needed.
