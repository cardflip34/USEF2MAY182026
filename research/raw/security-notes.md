# Security audit — raw notes

Repo: `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`
Branch: `claude/sweet-chaum-4bfc65`
Date: 2026-05-18
Mode: READ-ONLY (no edits, no installs)

---

## 1. Authn — keyword search

### 1a. mazidex/backend/ (FastAPI)
Searched: `session|jwt|oauth|password|bearer|api_key|api-key|authenticate|authorize|token|login`
```
grep -rniE "session|jwt|oauth|password|bearer|api_key|api-key|authenticate|authorize|token|login" mazidex/backend/ --include="*.py"
```
Result: **zero matches**. The FastAPI app has no authentication layer at all. Endpoints (`/api/stats`, `/api/health`, `/images/{path}`) are fully open to anyone who can reach the host:port.

### 1b. Repo-wide auth hits (Whatnot bots + scrapers)
184 matches in total (`grep -rniE "session|jwt|oauth|password|bearer|api_key|api-key|authenticate|authorize" --include="*.py"`).

Buckets:
- **Gemini API key reads** — `os.environ.get("GEMINI_API_KEY")` in 14+ files (`run_bot.py:323`, `batch_identify.py:74`, `recrop_cards.py:37`, `scrub_data.py:845`, `rescan_unknowns.py:35`, `phase_c_overnight.py:32`, `phase_c_part_a.py:46`, `reidentify_all.py:116`, `master_bot.py:533,1791,1895`, `card_reader.py:308`, `qc_manager.py:451`, `smart_capture.py:48`, `rescan_unscanned.py:16`, `recover_database.py:61`, `verify_backs.py:38`, `batch_reader.py:445`, `prototype_video_bot.py:111`, `recrop_cards.py:36`)
- **Anthropic key** — `batch_reader.py:474` (`ANTHROPIC_API_KEY` env)
- **eBay OAuth** — `ebay_pricer.py:19` (`oauth2/token` client_credentials flow), Bearer header at line 35
- **Heritage Auctions login** — `heritage_scraper.py:55-56` (HA_EMAIL/HA_PASSWORD), `:240+` form fill
- **Whatnot cookie-based session** — `whatnot_browser.py:105+` (manual interactive login, then cookies saved to `browser_state/whatnot_cookies.json`), `dom_recon.py:229+`, `run_bot.py:2619`
- **Supabase secret** — `sync_to_supabase.py:38-39` reads `SUPABASE_SECRET` from `.env`

### 1c. Hardcoded credentials found
| File | Line | Severity | What |
|---|---|---|---|
| `heritage_scraper.py` | 55-56 | **CRIT** | `HA_EMAIL` and `HA_PASSWORD` have plaintext literal fallbacks (looks like a real credential pair, committed to git via `git ls-files`) |
| `ebay_pricer.py` | 78-79 | **HIGH** | `APP_ID` and `CERT_ID` literal strings in `__main__` block (look like real eBay production credentials — `PRD-` prefix) |
| `session_recap_20260330.md` | 25 | **CRIT** | Looks like a Gemini API key (`AIzaSy…`) committed in markdown |
| `session_recap_20260402.md` | 155 | **CRIT** | Same key duplicated; shown alongside `export GEMINI_API_KEY="…"` |

Both `.md` files are tracked by git (`git ls-files`).

### 1d. Other auth flows
- `master_bot.py:577` — Gemini key in URL query string (`gemini_url + "?key=" + api_key`). Standard for the Gemini public REST API but the key shows up in any HTTP-proxy logs.
- Whatnot login is **manual interactive** on first run, then cookies persist in `browser_state/whatnot_cookies.json` (which IS gitignored, lines 93-95 of `.gitignore`).
- Cookie file is read with no validation/HMAC; an attacker with filesystem access could replace it.

---

## 2. Authz model

Searched for: `is_admin`, `@admin`, `role =`, `Depends(`, `RBAC`, `requires_role`.

Result: **No authorization layer anywhere.** No FastAPI `Depends()` usage in backend. The 6-line CLAUDE.md banned-seller list (`config.py:27`, `BANNED_SELLERS`) is the only "policy" in the backend — it's a denylist for category routing, not a user permission.

`generate_feed.py` has an `approveCard()` JS function (line 2474) but it stores to `localStorage` only; the corresponding `feed_server.py /approve` endpoint accepts any HTTP POST with a valid JSON body and no auth.

---

## 3. Secrets handling

### 3a. Env var inventory (35 total reads)
```
grep -rnE "os\.environ|os\.getenv|getenv\(" --include="*.py"
```
Vars read:
- `GEMINI_API_KEY` (16+ files)
- `ANTHROPIC_API_KEY` (`batch_reader.py:474`)
- `HA_EMAIL`, `HA_PASSWORD` (`heritage_scraper.py:55-56`)
- `SUPABASE_SECRET`, `SUPABASE_KEY`, `SUPABASE_URL` (`sync_to_supabase.py:38-39`)
- `MAZI_INLINE_GEMINI` (toggle, `run_bot.py:55`, `smart_capture.py:43`)
- `MAZI_MAX_BOTS` (`run_bot.py:136`)
- `CHAT_PROB`, `CHAT_DELAY_MIN`, `CHAT_DELAY_MAX` (`whatnot_chat.py:25,29,30`)
- `STATS_WINDOW` (`run_bot.py:914`)
- `DASHBOARD_PORT` (`review_server.py:23`)
- `MAZIDEX_PORT` (`mazidex/backend/run.sh:4`)
- `MAZIDEX_DATA_ROOT` (`mazidex/backend/app/config.py:6`)
- `MAZIDEX_RELOAD_SECONDS` (`mazidex/backend/app/config.py:24`)
- `MAZI_DB_URL` (planned, `POSTGRES_MIGRATION_PLAN.md:409`)

### 3b. .env files
`.gitignore` (lines 5-10) excludes `.env`, `.env.*`, `*.key`, `*.pem`, `credentials*`, `**/secrets/`. Good.

Disk search `find . -maxdepth 4 -name ".env*"` → no `.env` files currently in the worktree.

`git ls-files .env` → no `.env` file tracked. Good.

### 3c. Secret-prefix scan
```
grep -rnE "AIza[0-9A-Za-z_-]{20,}|sk-[A-Za-z0-9]{20,}|sk_live_|sk_test_|ghp_|xoxb-|xoxp-"
```
Hits:
- `session_recap_20260330.md:25` — `AIza…` (looks like Gemini key)
- `session_recap_20260402.md:155` — same `AIza…` key, also in shown shell snippet

### 3d. Hardcoded creds (other than secret-prefix scan)
- `heritage_scraper.py:56` → `os.environ.get("HA_PASSWORD", "[REDACTED-PASSWORD]")` — looks like a real password as fallback.
- `heritage_scraper.py:55` → `os.environ.get("HA_EMAIL", "astavros34")` — looks like a real username.
- `ebay_pricer.py:78-79` → `APP_ID = "AndyStav-WhatnotC-PRD-…"` and `CERT_ID = "[REDACTED-EBAY-CRED]…"` — looks like eBay production API credentials in `if __name__ == "__main__"` block.

### 3e. Whatnot login creds
- Username: `[REDACTED-BOT-EMAIL]` documented in `CLAUDE.md:148`, `AGENTS.md:148`.
- Password: not stored in repo. Manual entry at first run (`whatnot_browser.py:178-180` prints `"Login required… Press ENTER here after you've logged in"`).
- Auth state: persisted via cookies → `browser_state/whatnot_cookies.json` (gitignored). Plain JSON, no encryption at rest. If anyone reads this file, they can hijack the Whatnot session.

### 3f. Gemini key resolution path
Most consumers do a layered lookup:
1. `os.environ["GEMINI_API_KEY"]` first
2. Falls back to parsing `.env` (e.g. `recrop_cards.py:43-50`, `batch_identify.py:69-76`, `scrub_data.py:849-863`)
3. Some also parse `~/.zshrc` looking for `export GEMINI_API_KEY=...` (e.g. `run_bot.py:336-339`, `scrub_data.py:858-864`)
4. `rescan_unscanned.py:16` falls back to `open(os.path.expanduser("~/.gemini_key"))` — implicit assumption the key is in a dotfile.

No defaults to a hardcoded key in any of the `.py` files; the only literal Gemini keys are the leaked ones in `.md`.

---

## 4. Input validation (FastAPI backend)

### Endpoints in `mazidex/backend/`
- `GET /api/health` (`main.py:49-52`) — no params
- `GET /api/stats` (`routers/stats.py:17`) — no query params, no path params
- `GET /images/{path}` (`main.py:43-44`) — Starlette `StaticFiles` mount, path is interpreted by Starlette's safe-join logic (handles `..` properly per Starlette's own guarantees). `SafeImages` subclass further rejects `cdn_*`/`product_*` prefixes by `basename`.

### Pydantic
- Response models exist (`StatsResponse`, `CardSummary`, `CardsPage` in `schemas/responses.py`)
- No request models — there are no POST endpoints in the FastAPI backend.

### `feed_server.py` validation
- `comp_id = body.get("comp_id", "")` (`feed_server.py:59`) — no shape validation, but used only as a JSON-dict-filter key, never as a path.

### `review_server.py` validation
- `action` is checked against `VALID_ACTIONS = {"rescan","flag","delete"}` (line 46-47).
- `comp_ids` checked to be `list[str]`, length capped to 5000 (lines 49-53).
- Length cap on POST body 1 MB (line 39-41). Good.

---

## 5. Vulnerability classes

### 5.1 SQL injection
- Current backend has no DB; the only `cursor.execute` calls are in `export_feed.py:212+` and they're all parameterized (`?` placeholders, `executemany` not used but tuples are passed positionally).
- `POSTGRES_MIGRATION_PLAN.md` describes a clean DAL (`mazi_db/`) using `psycopg`/`psycopg-pool`. The example code uses upsert with named/positional params — no string-built SQL shown.
- **Finding**: clean today, planned migration is clean. **[INFO]**

### 5.2 Command injection
- `shell=True` count: **0** repo-wide (`grep -rnE "shell=True"` empty).
- `os.system` count: 1 (`live_feed.py:47` — `os.system("clear")`, static string).
- `subprocess.run`/`subprocess.Popen`: 29 hits, all use list-form args. Audited the suspect ones:
  - `bot_manager.py:634,668,694` — `cmd` is a list; line 694 uses `["bash","-c", static-string]` with no interpolation.
  - `run_bot.py:2058,2064,2735` — list-form, no user input.
  - `live_ticker.py:21-25` — hardcoded SSH command.
- **Verdict**: no command injection paths found. **[INFO]**

### 5.3 Path traversal
- `feed_server.py /approve|/delete` use `comp_id` only as JSON-key filter; never as filename.
- `mazidex/backend/app/main.py` SafeImages: Starlette's StaticFiles is responsible for safe path resolution. Extra `basename().startswith("cdn_"|"product_")` check is denylist on filename only.
- `mazidex/backend/app/services/card_loader.py:43` — `Path(path)` from JSON entry, but JSON content is produced by the bots, not user input.
- No CLI scripts found taking user-supplied filenames from network requests.
- **Verdict**: no traversal exposure on the API. **[INFO]**

### 5.4 XSS in generate_feed.py
This is the big finding for this audit.

- `generate_feed.py` produces a static HTML file (`sold_comps_feed.html`) intended for local viewing and ALSO served via `python -m http.server` / `review_server.py` to network clients.
- Card data is interpolated as JSON into a `<script>` block:
  - `generate_feed.py:1474` → `cards_json = json.dumps(slim_cards)`
  - `generate_feed.py:2069` → `let CARDS = {cards_json};`
- `json.dumps()` does **not** escape `</` by default. A seller name or card title containing `</script><script>alert(1)</script>` could break out of the script context.
- Within the JS, `feed.innerHTML = filteredCards.map(c => ...)` interpolates values directly via template literals without HTML escaping:
  - `${{titleText}}` (line 2456) — `c.title` from card data
  - `${{c.seller}}` (line 2418) — seller name from Whatnot DOM
  - `${{r.toUpperCase()}}` (line 2412) — flag reason
  - `${{c.url}}` (line 2430) — used in `<a href="${{c.url}}">` — `javascript:` URI risk
  - `${{c.comp_id}}` (multiple) — flows into `onclick` handlers
  - tags forEach (line 2397-2406) — tag strings into `<span class="tag…">${{t}}</span>`
- Sources: seller usernames captured from Whatnot DOM (attacker-controlled at the source — a malicious seller can pick a hostile username); player names extracted by Gemini (less attacker-controlled but still external input); buyer names from chat DOM.
- The feed file is opened locally by the user and is also served over HTTP via `review_server.py` (`port 8080`) bound to all interfaces on the Mini — accessible to anyone on the LAN/Tailscale.
- **Severity: MED**. Tailscale/LAN limits blast radius, but a hostile Whatnot seller could theoretically inject into the feed.

No `html.escape` / `markupsafe` usage anywhere in `generate_feed.py` (grep returned only `re.escape`).

### 5.5 CSRF
- `feed_server.py /approve|/delete` accept JSON POST with no CSRF token, no origin check, and `Access-Control-Allow-Origin: *` (lines 32, 78, 85, 91 in feed_server.py / review_server.py).
- `feed_server.py` binds to `127.0.0.1` (line 107) — localhost only, so CSRF is moot from external attackers but in-scope for any browser tab the user has open.
- `review_server.py` binds to all interfaces by default and POSTs JSON to `/review_action` — combined with `*` CORS, any web page in any tab on any device sharing the Tailscale/LAN can issue these requests.
- **Severity: MED** for `review_server.py`, **LOW** for `feed_server.py`.

### 5.6 SSRF
- All `requests.get`/`requests.post` calls go to known third-party domains (eBay, ha.com, Google APIs, Whatnot, Fanatics, Goldin, PWCC, 130point, Heritage). No user-supplied URL parameter is fed to `requests`.
- The FastAPI backend doesn't proxy URLs from clients.
- **Verdict**: no SSRF. **[INFO]**

### 5.7 IDOR
- `/api/stats` is a global aggregate — there's no per-user data and no auth concept.
- `/images/{path}` serves the entire `whatnot_cards/` tree to anyone on the network. No ownership concept exists because there are no users — but if "exposing card images publicly" is undesired, anyone reaching the host can list/download them.
- `feed_server.py /delete` accepts any `comp_id` from anyone (with no auth) and deletes it from `whatnot_auctions.json`. There is no concept of "ownership" but data-destruction by a network neighbor is possible if they reach localhost (they can't unless they SSH in, which separately requires auth).
- **Severity: LOW** (no user model to violate, but data destruction via `review_server.py` POST is a real concern — see CSRF).

---

## 6. Rate limiting
- No FastAPI rate-limiter middleware (no `slowapi`, no `limiter`, no `@limit`).
- The internal Whatnot/eBay/130point scrapers have polite sleeps (`rate_limit_delay` in `myslabs_scraper.py:75`, `130point_scraper.py:66`, `alt_scraper.py:75`, `fanatics_scraper.py:485`) — but these protect the **third-party site**, not us from being abused.
- The Mazidex API has no per-IP cap. Any client can hammer `/api/stats` or `/images/*`.
- **Severity: LOW** (private network; abuse risk is bounded).

---

## 7. CORS
Three permissive configs:
- `mazidex/backend/app/main.py:26-31` — `allow_origins=["*"]`, methods `["GET"]`, headers `["*"]`. Comment: `# tighten later`.
- `feed_server.py:32,33,34,78,79,80,85,91` — `Access-Control-Allow-Origin: *`, methods `POST, GET, OPTIONS`.
- `review_server.py:65-91` — `Access-Control-Allow-Origin: *` on POST and OPTIONS.

Already covered in `08-frontend-backend-contract.md`. Cross-link.

---

## 8. Logging risk
- No request-body logging in FastAPI backend (custom log_message in review_server silences default).
- Cookie counts are logged, never values (`whatnot_browser.py:134` → `Loaded {len(cookies)} cookies`).
- API key VALUES are never logged — only presence/absence (`print("No GEMINI_API_KEY")` etc.).
- `master_bot.py:577` sends Gemini key as URL query parameter — would appear in any proxy access log if traffic ever goes through one (Google's own logs).
- **Verdict**: no secret-leaking log statements. **[INFO]**

---

## 9. Dependency-level vulns
- `mazidex/backend/requirements.txt` pins: `fastapi==0.115.5`, `uvicorn[standard]==0.32.1`, `pydantic==2.10.2`, `httpx==0.28.0`, `apscheduler==3.11.0`.
- Could not run `pip-audit` — explicit read-only constraint blocks installing it.
- See `10-dependencies.md` for details once that audit lands.
- Note: `uvicorn --reload` is enabled in `mazidex/backend/run.sh:5`. **Reload mode in production is a known footgun** — watches filesystem and re-imports; harmless on LAN but unnecessary attack surface.

---

## 10. Supply chain / scraper-specific
- `m4_mini_bootstrap.sh:10` runs the **Homebrew install one-liner** (`bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`). This is the canonical Homebrew install command — accepted practice but technically a `curl | bash` pattern. **[LOW]**
- `m4_mini_bootstrap.sh:24-36` pins playwright, opencv, pillow, etc. to specific versions. Good.
- `ebay_completed_scraper.py:5,19` uses `webdriver_manager.chrome.ChromeDriverManager().install()` which **downloads the latest ChromeDriver from chromedriver.chromium.org on first run**. No version pin. **[LOW]** — supply-chain risk if upstream is compromised.
- `m4_mini_bootstrap.sh:39` — `playwright install chromium` downloads Chromium from playwright's CDN. Pinned via `playwright==1.58.0` so the binary is the version playwright shipped. OK.
- No `pyproject.toml` lockfile; top-level monolith has no `requirements.txt` (confirmed in `06-config-infra.md` / `10-dependencies.md` adjacent notes).

---

## 11. Other observations
- `mazidex/backend/run.sh:5` binds `0.0.0.0` — exposed on all interfaces (Tailscale + LAN). Combined with no auth + permissive CORS, the API is fully open to anyone on the user's networks. On a Tailscale node this is bounded to the user's tailnet, but on a public coffee-shop wifi the Mini's LAN IP could be probed.
- `review_server.py` defaults to port 8080 on all interfaces, `feed_server.py` defaults to 127.0.0.1:8787 (good).
- 5 hardcoded LAN IPs (`192.168.1.183`, `192.168.1.167`) in shell scripts — not a security issue per se but tied to assumption "trusted private network".

---

## 12. Severity summary

| # | Finding | Severity |
|---|---|---|
| 1 | Plaintext `HA_PASSWORD` literal in `heritage_scraper.py:56` (tracked in git) | CRIT |
| 2 | Gemini API key value leaked in `session_recap_20260330.md:25` and `session_recap_20260402.md:155` (tracked in git) | CRIT |
| 3 | eBay `APP_ID`/`CERT_ID` literals in `ebay_pricer.py:78-79` (tracked in git) | HIGH |
| 4 | XSS surface in `generate_feed.py` (titles/sellers into innerHTML, json.dumps not script-safe) | MED |
| 5 | `review_server.py` POST /review_action: no auth, `*` CORS, bound to all interfaces | MED |
| 6 | `feed_server.py /delete` no auth, but localhost-only | LOW |
| 7 | FastAPI binds `0.0.0.0` + `--reload`, CORS `*`, no auth | LOW (private net) |
| 8 | `webdriver_manager` downloads unpinned ChromeDriver | LOW |
| 9 | No FastAPI rate limiter | LOW |
| 10 | Whatnot cookie jar `browser_state/whatnot_cookies.json` plaintext (gitignored) | LOW |
| 11 | No CSRF/origin check on POST endpoints | LOW |
| 12 | Homebrew `curl | bash` in bootstrap | LOW |
| 13 | Gemini key in URL query (`master_bot.py:577`) | INFO |
| 14 | All `requests.*` calls go to known fixed third-party domains | INFO (no SSRF) |
| 15 | All `cursor.execute(...)` calls are parameterized | INFO (no SQLi) |
| 16 | No `shell=True` anywhere | INFO (no shell injection) |
| 17 | mazidex backend has no auth model at all | INFO (likely intentional — Tailscale-only) |
| 18 | No RBAC / role checks anywhere | INFO (no user model exists) |
