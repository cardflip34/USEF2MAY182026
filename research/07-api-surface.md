# 07 — API Surface

Audit of the FastAPI backend at `mazidex/backend/` (430 LOC total, single router file, two HTTP endpoints + a static-file mount). Read-only audit; no code modified.

## TL;DR

The HTTP surface is tiny: **two GET endpoints and one static mount**, all unauthenticated.

- `GET /api/stats` — aggregate counts and totals (the only "real" data endpoint).
- `GET /api/health` — liveness ping with `loaded_at` timestamp.
- `/images/*` — static-file mount over `whatnot_cards/`, with a subclass that rejects `cdn_*` and `product_*` filenames at the HTTP layer.

There is **no cards endpoint**, no listings/search/comp-detail endpoint, no sellers endpoint, no schedule endpoint — even though the cache loads all that data into memory at startup (`cache.py:14-25`). Two response schemas (`CardSummary`, `CardsPage`) and three service modules (`dedup`, `category`, parts of `card_loader`) are defined but never wired into a route — orphaned scaffolding ported from `generate_feed.py`, presumably for an upcoming cards endpoint.

The "other callable surface" — top-level CLI scripts run from cron/launchd — is much larger than the HTTP surface and is documented at the bottom of this file.

---

## 1. Endpoint table

| METHOD | PATH | Router file | Handler | Auth | Request shape | Response shape | Description |
|--------|------|-------------|---------|------|---------------|----------------|-------------|
| GET | `/api/stats` | `mazidex/backend/app/routers/stats.py:17` | `get_stats()` | none | none (no params) | `StatsResponse` (`schemas/responses.py:5-18`) | Aggregate counts, eBay totals, 2026 volume, daily high. |
| GET | `/api/health` | `mazidex/backend/app/main.py:49` | `health()` | none | none | bare dict `{"status": "ok", "loaded_at": float}` — **no Pydantic model** | Liveness + cache freshness. |
| GET | `/images/{path:path}` | `mazidex/backend/app/main.py:34-44` | `SafeImages.get_response` | none | URL path | binary image OR 404 | Static mount of `whatnot_cards/`; 404 if filename starts with `cdn_` / `product_`. Mount conditional on `IMAGES_ROOT.exists()`. |

That is the entire FastAPI surface. `mazidex/backend/app/routers/` contains exactly one file (`stats.py`); no other `@app.get/.post/etc` decorators exist anywhere in `mazidex/`.

---

## 2. Per-endpoint deep-dive

### 2.1 `GET /api/stats`

**File:** `mazidex/backend/app/routers/stats.py:17-58`

**Signature (quoted):**

```python
@router.get("/stats", response_model=StatsResponse)
def get_stats() -> StatsResponse:
```

(Synchronous, not `async`. Takes no parameters.)

**Pydantic response model:** `StatsResponse` — `mazidex/backend/app/schemas/responses.py:5-18`.

```python
class StatsResponse(BaseModel):
    total_records: int
    ebay_count: int
    whatnot_count: int
    goldin_count: int
    fanatics_count: int
    heritage_count: int
    player_comps_count: int
    ebay_total_value: float
    ebay_avg_price: float
    daily_high: float | None = None
    sales_2026: int
    volume_2026: float
    loaded_at: float
```

**Service dependencies:** **none from `services/*.py`**. The handler computes everything inline using:
- `cache.get()` (`stats.py:19`) — pulls the current `Snapshot`.
- A local helper `_num()` (`stats.py:10-14`) — safe float coercion.

No call into `services/dedup.py`, `services/category.py`, or `services/card_loader.py`.

**Caching:** Yes — reads `cache.get()` (`stats.py:19`), which returns the in-memory `Snapshot` (`mazidex/backend/app/cache.py:33-34`). The snapshot is refreshed by a daemon thread every `RELOAD_SECONDS` (default 300, `config.py:24`) and once at startup (`main.py:15`). Reads are lock-free; the snapshot is atomically swapped on reload (`cache.py:38-62`).

**Error cases:** None raised.
- `_num()` swallows `ValueError`/`TypeError` and returns 0.0.
- `max()` of an empty sequence is guarded (`if s.whatnot:` and `if same_day:`).
- If the cache snapshot is empty (e.g., all JSON files missing), `StatsResponse` returns zeros for everything — never a 5xx.

**Notable quirks:**
- `sales_2026` is hardcoded to filter `sold_date` starting with `"2026-"` (`stats.py:27`). Stale at the next year boundary — this is a latent bug.
- `daily_high` uses string `max()` on `sold_date` values (`stats.py:33`). Assumes ISO-prefixed strings; mixed formats would silently misorder.
- `total_records` sums `ebay + whatnot + goldin + fanatics + heritage + player_comps` (`stats.py:41-42`) — excludes the `whatnot_live` list, even though it's loaded into the cache.

### 2.2 `GET /api/health`

**File:** `mazidex/backend/app/main.py:49-52`

**Signature (quoted):**

```python
@app.get("/api/health")
def health():
    s = cache.get()
    return {"status": "ok", "loaded_at": s.loaded_at}
```

**Pydantic response model:** **None.** This endpoint returns a bare dict literal. There is no `response_model=` argument, no schema in `responses.py` for it.

**Service dependencies:** `cache.get()` only. Same in-memory snapshot path as `/api/stats`.

**Caching:** Reads cache snapshot; no separate caching layer.

**Error cases:** None raised. Returns `{"status": "ok", ...}` even if no data files loaded — `loaded_at` will be `0.0` in that case (`cache.py:25`).

**Drift risk:** Higher than `/api/stats` because there is no model contract enforcement. A typo in the handler would silently change the response shape with no test failure.

### 2.3 `/images/{path:path}` (static mount)

**File:** `mazidex/backend/app/main.py:34-44`

**Class (quoted):**

```python
class SafeImages(StaticFiles):
    async def get_response(self, path, scope):
        base = os.path.basename(path).lower()
        if base.startswith(("cdn_", "product_")):
            from starlette.responses import Response
            return Response(status_code=404)
        return await super().get_response(path, scope)
```

**Mount (quoted):**

```python
if config.IMAGES_ROOT.exists():
    app.mount("/images", SafeImages(directory=str(config.IMAGES_ROOT)), name="images")
```

- `IMAGES_ROOT = DATA_ROOT / "whatnot_cards"` (`config.py:21`).
- **Mount is conditional**: if `whatnot_cards/` doesn't exist at startup, `/images/*` 404s for everything. Silent degradation.
- The subclass enforces the CLAUDE.md rule "NEVER use CDN images" at the HTTP layer — even if the JSON DB references a `cdn_*.jpg`, the FE will get a 404. Same for `product_*` (seller-uploaded listing photos).
- Path-traversal sanitization is upstream in Starlette's `StaticFiles`; this subclass only filters by basename.

---

## 3. Public/internal classification

**Everything public.** There is no auth check anywhere in `mazidex/backend/`.

- No `Depends(...)` for auth.
- No API-key middleware.
- No Bearer-token handling.
- `CORSMiddleware` is configured with `allow_origins=["*"]` (`main.py:28`), confirming the intent is public read-only access.
- HTTP methods are restricted to `GET` only (`main.py:29`: `allow_methods=["GET"]`), which is the actual security boundary — write endpoints simply don't exist.

This is appropriate for the stated use-case (powering a public sold-comps dashboard and ops view), but worth being explicit about: anyone who can reach the host gets every byte the API exposes.

---

## 4. Other callable surfaces — CLI scripts

The repo's "API" in the cron sense is much bigger than the HTTP surface. These scripts are entry points run by `bot_manager`, launchd plists, cron, and operators. Documented as requested.

### 4.1 `run_bot.py` — uses `sys.argv` directly (not argparse). `main()` at line 2788.

Parsing block: lines 2790-2806.

| Flag | Type | Default | Notes |
|------|------|---------|-------|
| `--headless` | bool flag (in-arg test) | False | Per CLAUDE.md, must NOT be used in practice — empty DOM. |
| `--auto-hunt` | bool flag | False | Hunts singles streams when no URL given. |
| `--managed` | bool flag | False | Tells the bot it's running under `bot_manager`. |
| `--category <name>` | string | `"sports"` | Examples in CLAUDE.md: `pokemon`, `coins`. |
| `--max-bots <int>` | int | `MAX_BOTS` const | Capped at 10 on mini, 2 elsewhere (`run_bot.py:2800`). |
| `<url>` | positional | None | First arg starting with `http`. |

Bails out (exit 1) if `_count_running_bots() >= MAX_BOTS` (`run_bot.py:2812-2816`).

### 4.2 `scrub_data.py` — `argparse`. Parser at line 821, `main()` at 820.

| Flag | Type | Default | Help |
|------|------|---------|------|
| `--verify-only` | bool | False | Only run cross-verification. |
| `--prices-only` | bool | False | Only run price anomaly check. |
| `--enhance-only` | bool | False | Only run front-only enhancement. |
| `--types-only` | bool | False | Only run auction-type detection. |
| `--limit <int>` | int | None | Cap auctions processed. |
| `--dry-run` | bool | False | Show what would be done. |
| `--threshold <float>` | float | 0.40 | Price anomaly threshold (40% below). |

If none of the `--*-only` flags is set, all layers run. Reads `GEMINI_API_KEY` from env → `.env` → `~/.zshrc` → `~/.bashrc` (`scrub_data.py:842-865`).

### 4.3 `batch_identify.py` — **no CLI parsing**.

The script has no `if __name__ == "__main__":` guard and no `argparse`/`sys.argv` reads. Top-level code runs unconditionally on import. Config comes from env vars + reading `whatnot_auctions.json`. Checkpoints every 10 identifications.

### 4.4 `reidentify_all.py` — **no CLI parsing**.

Has a `main()` and `if __name__ == "__main__":` guard, but `main()` takes no arguments and reads nothing from `sys.argv`. All config is internal.

### 4.5 `generate_feed.py` — `argparse`. `main()` near line 3547.

| Flag | Type | Default | Help |
|------|------|---------|------|
| `--open` | bool | False | Open the generated HTML in browser. |
| `--lite` | bool | False | Lite mode: top 5K per source (fast loading). |
| `--max-per-source <int>` | int | 0 | Cap comps per source (0 = unlimited). |

### 4.6 `export_feed.py` — `argparse`. `main()` at line 471.

| Flag | Type | Default | Help |
|------|------|---------|------|
| `--format {sqlite,json,csv,all}` | choice | `"all"` | Output format. |
| `--stats` | bool | False | Print summary stats. |

### 4.7 Other stdlib HTTP servers in the repo (NOT part of `mazidex/`)

These are separate from the FastAPI backend but represent additional HTTP callable surfaces in the same repo:

| File | Server | Port | Endpoints |
|------|--------|------|-----------|
| `feed_server.py` | `http.server.HTTPServer` | 8787 (CLI: `--port`) | `POST /approve`, `POST /delete`, `GET /status` — writes directly to `whatnot_auctions.json`. CORS `*`. |
| `review_server.py` | `http.server.SimpleHTTPRequestHandler` | 8080 (env: `DASHBOARD_PORT`) | `POST /review_action` (appends to `/tmp/mazi_review_actions.jsonl`), serves static files. CORS `*`. |

These are review/approve tools that bypass the FastAPI app entirely. They mutate JSON files on disk while the FastAPI cache is unaware — relevant for understanding why `cache.py` reloads on a 5-min interval.

---

## 5. Dead / orphan endpoints and code

There are no dead **endpoints** (only two exist, both used). But there is significant dead **API scaffolding** that implies an endpoint that was never wired up:

### Orphaned schemas (`mazidex/backend/app/schemas/responses.py`)

- `CardSummary` (lines 21-37): full per-card response model — `comp_id`, `title`, `player`, `price`, `seller`, `source`, `category`, `timestamp`, `sold_date`, `image_url`, `url`, `tags`, `grade`, `year`, `brand`, `best_offer`. **No endpoint returns this.**
- `CardsPage` (lines 40-44): paginated wrapper `{total, page, limit, cards: list[CardSummary]}`. **No endpoint returns this.**

`grep -rn "CardSummary\|CardsPage" mazidex/` returns hits only in `responses.py` itself.

### Orphaned service code

- `services/card_loader.py:35-46`: `valid_image_path` — defined, never imported externally.
- `services/card_loader.py:49-60`: `pick_display_image` — defined, never imported externally.
- `services/dedup.py` (entire file, lines 1-61): `norm_player`, `card_key`, `dedup_keep_newest` — none imported anywhere else. Header docstring confirms it's a port from `generate_feed.py:2227-2268`.
- `services/category.py` (entire file, lines 1-39): `detect_category` and keyword constants — never imported elsewhere. Header: `"""Category detection. Ported from generate_feed.py:42-84."""`

These look like preparatory work for a future `GET /api/cards` endpoint that hasn't landed yet. Worth confirming with the operator before any cleanup.

**Note on `dedup_keep_newest` (dedup.py:58):** the function mutates input dicts (`c["sold_count"] = counts[key]`). If/when it's wired up against the shared cache snapshot, it would corrupt the snapshot's entries. Currently dormant.

### Open question (cannot resolve from this repo)

Whether any of the consuming web apps (`~/mazidex-dashboard/` and `~/mazi-ui-prototype/` on M4, per memory) call paths that this backend doesn't serve — i.e., are they expecting a `/api/cards` that 404s? Cannot verify from this repo. Recommend grepping those frontends for `/api/` calls and comparing.

---

## Appendix — relevant file paths

- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/main.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/routers/stats.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/schemas/responses.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/cache.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/config.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/services/card_loader.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/services/dedup.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/services/category.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/run.sh`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/requirements.txt`
