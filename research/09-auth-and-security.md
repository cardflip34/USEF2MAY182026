# 09 — Auth & Security Audit

Scope: `mazidex/backend/` + all Python/shell in the repo root.
Mode: READ-ONLY.
Date: 2026-05-18.

> **TL;DR:** The FastAPI backend has **no authentication, no authorization, and no rate limiting** — it relies entirely on the Tailscale-only deployment for isolation. The two big surprises are **plaintext credentials and a Gemini API key already committed to git**. There is also a **medium-severity XSS surface** in the generated HTML feed. Everything else is "small private-network app" risk, not a hot-on-fire problem.

---

## Severity legend

`[CRIT]` `[HIGH]` `[MED]` `[LOW]` `[INFO]`

---

## 1. Authentication

### 1.1 mazidex/backend/ — no auth layer
```
grep -rniE "session|jwt|oauth|password|bearer|token|api_key|authenticate|authorize|login" mazidex/backend/ --include="*.py"
# zero matches
```

The FastAPI app at `mazidex/backend/app/` ships **zero auth code**.
Three endpoints, all unauthenticated:

| Path | File | Auth |
|---|---|---|
| `GET /api/health` | `mazidex/backend/app/main.py:49-52` | none |
| `GET /api/stats` | `mazidex/backend/app/routers/stats.py:17` | none |
| `GET /images/{path}` | `mazidex/backend/app/main.py:43-44` (StaticFiles) | none |

`run.sh` binds to `0.0.0.0:$MAZIDEX_PORT` (`mazidex/backend/run.sh:5`). The only thing keeping the API "private" is whatever network ACL the user maintains (Tailscale 100.111.48.86 per `CLAUDE.md`). **[INFO]** if intentional, **[MED]** if the Mini also has a LAN-routable IP.

### 1.2 Whatnot bot login — interactive cookie persistence
`whatnot_browser.py:104-181` opens Chromium (Playwright), navigates to the stream URL, then if `_needs_login()` is true it prints `"Login required... Press ENTER here after you've logged in"` and blocks on stdin. After login, cookies are saved to `browser_state/whatnot_cookies.json` (`whatnot_browser.py:310-317`).

- Username (`[REDACTED-BOT-EMAIL]`) is documented in `CLAUDE.md:148`/`AGENTS.md:148` — not a secret per se.
- Password is **never stored in repo**. Manual entry only.
- Cookie file is plain JSON, no encryption. `.gitignore:93-95` excludes `browser_state/` and `whatnot_cookies.json`. **[LOW]** — local-filesystem read by another user/process can hijack the Whatnot session.

### 1.3 Third-party API auth (in code)
- **Gemini key**: read from `GEMINI_API_KEY` env (`run_bot.py:323`, `batch_identify.py:74`, `scrub_data.py:845`, plus ~17 more). Some files also parse `.env` and `~/.zshrc` as fallback (`run_bot.py:336-339`, `scrub_data.py:858-864`).
- **Anthropic key**: `ANTHROPIC_API_KEY` env (`batch_reader.py:474`).
- **eBay OAuth2**: client_credentials flow at `ebay_pricer.py:18-25`.
- **Heritage Auctions**: form-fill login at `heritage_scraper.py:220-380` using `HA_EMAIL`/`HA_PASSWORD` env.
- **Supabase**: service key from `.env` at `sync_to_supabase.py:38-39`.

---

## 2. Authorization

```
grep -rnE "is_admin|@admin|role\s*=|Depends\(|requires_role|RBAC" --include="*.py"
# no FastAPI Depends() usage, no is_admin, no role check
```

`[INFO]` — there is no user model anywhere in the repo, so RBAC is N/A. The only "policy" enforcement is:
- `BANNED_SELLERS` set (`mazidex/backend/app/config.py:27`, `run_bot.py`) — denylist for category routing
- `SafeImages.get_response` (`mazidex/backend/app/main.py:34-40`) — drops files whose basename starts with `cdn_`/`product_` from `/images/*`

Neither is access control — they're business-logic filters.

---

## 3. Secrets handling

### 3.1 Committed secrets — the bad news

| Severity | File | Line | What |
|---|---|---|---|
| `[CRIT]` | `heritage_scraper.py` | 56 | `HA_PASSWORD` literal fallback — looks like a real Heritage Auctions password |
| `[CRIT]` | `heritage_scraper.py` | 55 | `HA_EMAIL` literal fallback — looks like a real username (`astavros34`) |
| `[CRIT]` | `session_recap_20260330.md` | 25 | Looks like a Gemini API key (`AIza…` prefix) |
| `[CRIT]` | `session_recap_20260402.md` | 155 | Same Gemini key repeated in an `export GEMINI_API_KEY="…"` example |
| `[HIGH]` | `ebay_pricer.py` | 78-79 | `APP_ID` and `CERT_ID` literals — look like real eBay production credentials (`-PRD-` infix) |

All five files are tracked by git (`git ls-files` confirms). Recommend:
1. Rotate every one of these credentials immediately.
2. Replace literals with `os.environ.get(...)` and `sys.exit` if missing.
3. Optionally rewrite git history (BFG/`git filter-repo`) — but rotation is the only thing that actually mitigates.

### 3.2 Env var inventory (read by code)

`grep -rnE "os\.environ|os\.getenv|getenv\(" --include="*.py"` → 35 hits across these vars:

| Var | Used in | Required? |
|---|---|---|
| `GEMINI_API_KEY` | 16+ files | yes for scrubs/IDs |
| `ANTHROPIC_API_KEY` | `batch_reader.py:474` | optional |
| `HA_EMAIL` / `HA_PASSWORD` | `heritage_scraper.py:55-56` | required for scrape |
| `SUPABASE_URL` / `SUPABASE_SECRET` / `SUPABASE_KEY` | `sync_to_supabase.py:38-39` | required for sync |
| `MAZI_INLINE_GEMINI` | `run_bot.py:55`, `smart_capture.py:43` | toggle |
| `MAZI_MAX_BOTS` | `run_bot.py:136` | tunable |
| `CHAT_PROB`, `CHAT_DELAY_MIN`, `CHAT_DELAY_MAX` | `whatnot_chat.py:25,29,30` | tunable |
| `STATS_WINDOW` | `run_bot.py:914` | tunable |
| `DASHBOARD_PORT` | `review_server.py:23` | tunable |
| `MAZIDEX_PORT`, `MAZIDEX_DATA_ROOT`, `MAZIDEX_RELOAD_SECONDS` | `mazidex/backend/run.sh`, `app/config.py:6,24` | tunable |
| `MAZI_DB_URL` | `POSTGRES_MIGRATION_PLAN.md:409` (not yet code) | planned |

### 3.3 .env handling
`.gitignore:5-10` correctly excludes `.env`, `.env.*`, `*.key`, `*.pem`, `credentials*`, `**/secrets/`. Verified:
- No `.env` files in the worktree (`find . -maxdepth 4 -name ".env*"` empty).
- No `.env` in git index (`git ls-files .env` errors).

Multiple scripts hand-roll `.env` parsing instead of using `python-dotenv` (e.g. `heritage_scraper.py:42-51`, `sync_to_supabase.py:27-35`). Functionally fine; modestly more brittle.

### 3.4 Whatnot cookies
`browser_state/whatnot_cookies.json` — plain JSON, gitignored. Whoever can read this file can impersonate the bot account. `[LOW]` on a personal machine.

### 3.5 Gemini key transmission
`master_bot.py:577` constructs `gemini_url + "?key=" + api_key` — Google's standard pattern for the public REST API, but the key is in the URL, so it will be in any HTTP intermediary's access log. Not a code defect — just be aware. `[INFO]`

---

## 4. Input validation (backend)

`mazidex/backend/` accepts no user input today. All three endpoints are zero-parameter GETs.
- `/images/{path}` — path is decoded by Starlette's `StaticFiles`, which has its own path-safety guarantee. Extra denylist in `SafeImages` only checks `os.path.basename(path).lower().startswith(("cdn_","product_"))`.
- `routers/stats.py` reads everything from the in-memory cache. No SQL, no filesystem reads from input.

Pydantic response models exist (`StatsResponse`, `CardSummary`, `CardsPage` in `schemas/responses.py`) — but there's nothing for them to validate **on input** since there's no request body anywhere.

The standalone HTTP servers do validate JSON payloads:
- `review_server.py:38-53` — caps body to 1 MB, validates `action` against an allowlist, validates `comp_ids` shape and caps to 5000.
- `feed_server.py:56-87` — pulls `comp_id` from JSON dict; only used as a filter key, never as a path.

`[INFO]` for backend, `[LOW]` for the standalone servers.

---

## 5. Vulnerability classes

### 5.1 SQL injection — `[INFO]`
- No DB in backend today.
- Only SQL in the repo: `export_feed.py:212-291` — sqlite3 with `?` placeholders. Parameterized.
- `POSTGRES_MIGRATION_PLAN.md:422-435` shows the planned DAL using `psycopg` transactions; the example code uses an upsert pattern that doesn't string-build queries. Plan looks clean.

### 5.2 Command injection — `[INFO]`
- `shell=True` count repo-wide: **0**.
- `os.system` count: 1 (`live_feed.py:47` — static `"clear"`).
- 29 `subprocess.run`/`Popen` hits, all list-form. Audited the suspect ones:
  - `bot_manager.py:694` uses `["bash","-c","...static string..."]` — no interpolation.
  - `run_bot.py:2058-2068` — `pgrep` then `python3 generate_feed.py`, no user input.
  - `live_ticker.py:21-25` — hardcoded SSH command.

### 5.3 Path traversal — `[INFO]`
- No request-supplied file paths used by the backend (StaticFiles handles `..`).
- The HTTP servers use `comp_id` as a JSON-key filter, not a path.

### 5.4 XSS in generate_feed.py — `[MED]`
This is the most concrete vuln I found.

`generate_feed.py` produces `sold_comps_feed.html`, served via `python -m http.server` / `review_server.py`. Data flows like:

```
# generate_feed.py:1474, 2069
cards_json = json.dumps(slim_cards)
...
let CARDS = {cards_json};
```

Then JS:
```js
// generate_feed.py:2456 (template literal)
return `<div ...>${titleText}</div>`;
// :2418
sellerHtml = c.seller ? `<div><span class="seller-name">@${c.seller}</span></div>` : '';
// :2430
linkHtml = isEbay && c.url ? `<a href="${c.url}" target="_blank">...</a>` : '';
// :2412
tagsHtml += `<span class="tag tag-flagged">${r.toUpperCase()}</span>`;
```

Issues:
1. `json.dumps()` does **not** escape `</` — a card title containing `</script><script>alert(1)</script>` breaks out of the surrounding `<script>` block.
2. All template-literal interpolations go straight into `innerHTML` with no HTML escaping — a hostile seller name like `<img src=x onerror=alert(1)>` would execute.
3. `c.url` is used in `href="${c.url}"` — a `javascript:` URI would fire on click.

`grep -nE "html\.escape|markupsafe|escape\(" generate_feed.py` returned only `re.escape` (line 1010, unrelated).

Source: seller usernames are captured from the Whatnot DOM (attacker-controlled at source). Player names are from Gemini OCR; buyer names from chat DOM. **A motivated bad-actor seller can pick an XSS payload as their Whatnot username.**

Blast radius: the feed file is opened locally by the user and is also served on the LAN/Tailscale. So a hostile seller's stream → bot captures → feed regenerates → user opens feed → JS runs in user's browser with access to localhost endpoints (`feed_server.py:127.0.0.1:8787` which has `/delete`).

Recommendation: in `generate_feed.py`, either:
- Use `markupsafe.Markup`/`html.escape` on all user-content fields before they enter `slim_cards`, or
- Switch the JS interpolations from `innerHTML` to `textContent`/`createElement`, and use a script-safe JSON serializer (or `JSON.stringify` with `<` replacement) for the `CARDS` blob.

### 5.5 CSRF — `[MED]` for review_server, `[LOW]` for feed_server
- `feed_server.py` POSTs (`/approve`, `/delete`) — `*` CORS, no CSRF token. Localhost-bound (`127.0.0.1`, line 107), so external sites can't reach it directly. But any local browser tab can, given the open CORS policy.
- `review_server.py` POST `/review_action` — `*` CORS, **bound to all interfaces** (`0.0.0.0:8080`). Anyone on the Tailscale/LAN can POST to it. Mitigations in place: 1 MB body cap, action allowlist, comp_id type/length checks. Worst case: an attacker forces a bulk `"action":"delete"` request that drops up to 5000 cards.

### 5.6 SSRF — `[INFO]` — none found
All `requests.*` / `httpx.*` calls hit known fixed third-party domains. No URL-from-input pattern.

### 5.7 IDOR — `[LOW]`
- There is no user model, so no "identifier" can refer to another user's data.
- `/images/{path}` exposes all captures to anyone on the network — not IDOR, but a data-exposure concern if the host is reachable beyond Tailscale.

---

## 6. Rate limiting

`grep -rnE "slowapi|limiter|rate.?limit|throttle"` returns only scraper-side delays (e.g. `myslabs_scraper.py:75`, `130point_scraper.py:66`) — those throttle US to be polite to third parties.

The Mazidex API has **no rate limiting**. A client can request `/api/stats` thousands of times per second. `[LOW]` because the network is private and the work is just an in-memory dict read.

---

## 7. CORS — see also `08-frontend-backend-contract.md`

Three permissive configurations:

| File | Line | Config |
|---|---|---|
| `mazidex/backend/app/main.py` | 26-31 | `allow_origins=["*"]`, methods `["GET"]`, headers `["*"]` — comment says "tighten later" |
| `feed_server.py` | 32-34 | `Access-Control-Allow-Origin: *`, methods POST/GET/OPTIONS |
| `review_server.py` | 65-91 | `Access-Control-Allow-Origin: *` on every response |

For read-only Tailscale deployments, GET-only `*` CORS is mostly fine. For the two write-capable servers (`feed_server.py`, `review_server.py`), this is the CSRF concern noted above.

---

## 8. Logging risk — `[INFO]`

- No secret VALUES are printed anywhere. The `print("No GEMINI_API_KEY found")` family (16 sites) only signals absence.
- Cookie counts are logged, not values (`whatnot_browser.py:134`, `dom_recon.py:229`).
- `review_server.py:88-91` quiets default per-request logging — POST bodies are not logged unless action error.
- The one place a key transits in a way that intermediaries see it: `master_bot.py:577` — Gemini key in URL query string. Standard for the Gemini public REST API; would only matter if outbound proxying is added.

---

## 9. Dependency vulns

Backend pins:
```
fastapi==0.115.5
uvicorn[standard]==0.32.1
pydantic==2.10.2
httpx==0.28.0
apscheduler==3.11.0
```

I could not run `pip-audit` (explicit read-only constraint blocks the install). Defer to `10-dependencies.md`.

One concrete dependency-related note: `mazidex/backend/run.sh:5` runs uvicorn with `--reload` flag. Reload mode watches the filesystem and re-imports on changes — not appropriate for production (`[LOW]`).

---

## 10. Supply chain / scraper-specific

| Severity | File | Line | Finding |
|---|---|---|---|
| `[LOW]` | `m4_mini_bootstrap.sh` | 10 | `bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` — canonical Homebrew installer, but it's the textbook `curl | bash` pattern |
| `[LOW]` | `ebay_completed_scraper.py` | 5, 19 | `webdriver_manager.chrome.ChromeDriverManager().install()` downloads the latest ChromeDriver from `chromedriver.chromium.org`; no version pin |
| `[INFO]` | `m4_mini_bootstrap.sh` | 24-44 | Playwright/Chromium are downloaded by `playwright install`, but the playwright pip version is pinned (`playwright==1.58.0`), so the binary is whatever that version shipped |

No `requirements.txt` exists at the repo root for the monolith — only `mazidex/backend/requirements.txt` is pinned.

---

## 11. Cross-cutting "the API is wide open" summary

Combined, these add up to: **any client that can reach the host can read everything and (for the standalone HTTP servers) destroy data.**

- `mazidex/backend/run.sh:5` → `--host 0.0.0.0` + `--reload` flag
- `mazidex/backend/app/main.py:28` → `allow_origins=["*"]`
- No auth on any endpoint
- No rate limiting
- `review_server.py` → `0.0.0.0:8080` + permissive CORS + POST endpoints with allowlist but no auth

This is fine **IF** the Mini and M4 are firewall-isolated to Tailscale, AND no port-forward exists on the home router. Worth confirming both physically.

---

## 12. Findings sorted by severity

### `[CRIT]`
1. `heritage_scraper.py:56` — `HA_PASSWORD` literal fallback (looks like a real password, tracked in git)
2. `heritage_scraper.py:55` — `HA_EMAIL` literal fallback (tracked in git)
3. `session_recap_20260330.md:25` — looks like a real Gemini API key (tracked in git)
4. `session_recap_20260402.md:155` — same Gemini key repeated (tracked in git)

**Action:** rotate Heritage password, rotate Gemini key, replace literals with env-var reads, scrub from git history (optional but recommended).

### `[HIGH]`
5. `ebay_pricer.py:78-79` — `APP_ID` and `CERT_ID` literals look like real eBay production credentials.

**Action:** rotate eBay app credentials, move to env vars.

### `[MED]`
6. `generate_feed.py:2069 + 2456 + 2418 + 2430 + 2412 + 2400 + ...` — XSS surface: seller usernames / titles / URLs interpolated into `innerHTML` with no HTML escaping; `json.dumps` not script-safe.
7. `review_server.py:34 + 65-91` — POST `/review_action` accepts up to 5000-comp delete with no auth, `*` CORS, bound to `0.0.0.0:8080`.

**Action:** wrap user-content fields with `html.escape` (or switch to `textContent`-based rendering); restrict review_server to localhost or add an auth token.

### `[LOW]`
8. `feed_server.py` — no auth on `/approve`/`/delete`; localhost-only mitigates external risk.
9. `mazidex/backend/run.sh:5` — `--host 0.0.0.0` + `--reload` + no auth + `*` CORS — Tailscale-bounded but trust your network ACLs.
10. `ebay_completed_scraper.py:19` — `webdriver_manager` unpinned ChromeDriver download.
11. No rate limiting on any endpoint.
12. Whatnot cookie jar at `browser_state/whatnot_cookies.json` plaintext.
13. No CSRF/origin check on any POST endpoint.
14. `m4_mini_bootstrap.sh:10` — Homebrew `curl | bash` install pattern.

### `[INFO]`
15. `master_bot.py:577` — Gemini key in URL query string (Google's documented pattern).
16. All HTTP outbound calls go to known fixed third-party domains (no SSRF).
17. All `cursor.execute(...)` calls are parameterized (no SQLi).
18. No `shell=True` anywhere; no `os.system` with user input.
19. mazidex backend has no auth model at all (likely intentional — Tailscale-only).
20. No RBAC / role checks anywhere (no user model exists).

---

## 13. Cross-references

- CORS / contract details: `research/08-frontend-backend-contract.md`
- Dependency audit (pip-audit deferred): `research/10-dependencies.md` (when produced)
- Backend overview: `research/04-backend.md`
- Raw notes: `research/raw/security-notes.md`
