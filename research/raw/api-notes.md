# Raw notes — API surface audit

Worktree: `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`
Backend root: `mazidex/backend/`
Total LOC: 430 (matches the prompt's "~420 LOC" hint).

## Files & line counts

```
   5 mazidex/backend/requirements.txt
   5 mazidex/backend/run.sh
  27 mazidex/backend/app/config.py
  79 mazidex/backend/app/cache.py
   0 mazidex/backend/app/__init__.py
  52 mazidex/backend/app/main.py
   0 mazidex/backend/app/routers/__init__.py
  58 mazidex/backend/app/routers/stats.py
  44 mazidex/backend/app/schemas/responses.py
   0 mazidex/backend/app/schemas/__init__.py
   0 mazidex/backend/app/services/__init__.py
  60 mazidex/backend/app/services/card_loader.py
  61 mazidex/backend/app/services/dedup.py
  39 mazidex/backend/app/services/category.py
 430 total
```

`routers/` contains exactly one file (`stats.py`). No router for cards, sellers, comps, schedule, etc. — despite their data being loaded into the cache snapshot.

## All FastAPI route decorators in the project

```
mazidex/backend/app/main.py:46:app.include_router(stats.router, prefix="/api")
mazidex/backend/app/main.py:49:@app.get("/api/health")
mazidex/backend/app/routers/stats.py:17:@router.get("/stats", response_model=StatsResponse)
```

That is the complete API surface. Two GET endpoints + a static-file mount.

## Other HTTP servers in the repo (NOT FastAPI, not part of mazidex)

- `feed_server.py` — stdlib `http.server.HTTPServer`, port 8787 default. POST /approve, POST /delete, GET /status. Writes directly to `whatnot_auctions.json`. **Permissive CORS** (`*`).
- `review_server.py` — stdlib `http.server.SimpleHTTPRequestHandler`, port 8080. POST /review_action appends to `/tmp/mazi_review_actions.jsonl`. **Permissive CORS** (`*`).

These appear to be Mini-side tools — not part of the FastAPI backend.

## Endpoint deep-dives

### GET /api/health (main.py:49-52)

```python
@app.get("/api/health")
def health():
    s = cache.get()
    return {"status": "ok", "loaded_at": s.loaded_at}
```

- **Auth:** none.
- **Returns:** plain dict, NOT a Pydantic model. `{"status": "ok", "loaded_at": float}`.
- **Service deps:** `cache.get()` only.
- **Caching:** reads cache snapshot.
- **Errors:** none raised.
- **Drift risk:** YES — dict literal, no schema, no `response_model=`. If FE assumes a stable shape, it's pure convention.

### GET /api/stats (routers/stats.py:17-58)

```python
@router.get("/stats", response_model=StatsResponse)
def get_stats() -> StatsResponse:
```

- **Auth:** none.
- **Response model:** `StatsResponse` (schemas/responses.py:5-18). Enforced via `response_model=`.
- **Service deps:** `cache.get()` only. No service module imports; computes everything inline via list-comprehensions and `_num()` helper.
- **Caching:** reads cache snapshot (background-reloaded every `RELOAD_SECONDS`, default 300s).
- **Errors:** none raised. Defensive: `_num()` swallows ValueError/TypeError → 0.0. `max()` of empty seq guarded by `if s.whatnot:` and `if same_day:`.
- **Notable quirks:**
  - `sales_2026`: hardcoded year prefix (`startswith("2026-")`) — stale at next year boundary.
  - `daily_high`: uses `max((c.get("sold_date") or "") for c in s.whatnot)` — string comparison, assumes ISO format.
  - `total = ebay + whatnot + goldin + fanatics + heritage + player_comps` — excludes `whatnot_live` (and `sellers`/`schedule`, which aren't lists of comps).

### Static mount /images/* (main.py:34-44)

```python
class SafeImages(StaticFiles):
    async def get_response(self, path, scope):
        base = os.path.basename(path).lower()
        if base.startswith(("cdn_", "product_")):
            return Response(status_code=404)
        return await super().get_response(path, scope)
```

- Enforces the CLAUDE.md "never serve CDN images" rule at the HTTP layer. Mount is conditional on `IMAGES_ROOT` existing — silently disabled if `whatnot_cards/` missing.
- Path traversal risk: `os.path.basename(path).lower()` only checks the final basename. StaticFiles itself handles traversal sanitization upstream.

## Cache / snapshot data not exposed via any endpoint

The `Snapshot` dataclass (cache.py:14-25) loads SEVEN lists + 1 sellers dict + 1 schedule list:

```
ebay, goldin, fanatics, heritage, whatnot, whatnot_live,
player_comps, sellers, schedule, loaded_at
```

Only **aggregate counts** of ebay/whatnot/goldin/fanatics/heritage/player_comps surface in /api/stats. None of the actual comps, sellers, or schedule data is queryable via the API. `whatnot_live` is loaded but never counted or returned anywhere.

## Schemas (responses.py)

```python
class StatsResponse(BaseModel):       # lines 5-18 — USED by /api/stats
class CardSummary(BaseModel):          # lines 21-37 — UNUSED, no endpoint references it
class CardsPage(BaseModel):            # lines 40-44 — UNUSED, no endpoint references it
```

`grep -rn "CardSummary\|CardsPage"` finds them only in `responses.py` itself. They're orphans — speculative or anticipating a future cards endpoint.

## Services (which are actually called)

```
services/card_loader.py:
  load_json_safe          ← imported by cache.py:11
  dedup_by_ebay_item_id   ← imported by cache.py:11
  valid_image_path        ← UNUSED (not imported anywhere outside its own file)
  pick_display_image      ← UNUSED (not imported anywhere outside its own file)

services/dedup.py:
  norm_player, card_key, dedup_keep_newest  ← UNUSED, no imports outside the file

services/category.py:
  detect_category, POKEMON_KW, etc.         ← UNUSED, no imports outside the file
```

`dedup_keep_newest` even **mutates** input dicts (`c["sold_count"] = counts[key]`, line 58) — would corrupt the cached snapshot if ever called. Not currently a problem because it's dead.

These look like advance porting from `generate_feed.py` for an upcoming cards endpoint that doesn't exist yet. Header comment on dedup.py confirms: `"""Dedup by normalized card key. Ported from generate_feed.py:2227-2268 (JS → Python)."""`. Same for category.py: `"""Category detection. Ported from generate_feed.py:42-84."""`.

## CORS (main.py:26-31)

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # tighten later
    allow_methods=["GET"],
    allow_headers=["*"],
)
```

Wide open. Acceptable for a read-only public stats endpoint. The `# tighten later` comment is honest dev-debt acknowledgement.

## Versioning

No `/v1/`, no version prefix. Just `/api/`. Two endpoints — `/api/stats` and `/api/health`. No `Accept: application/vnd.x+json` versioning, no header-based versioning.

## OpenAPI / codegen artifacts

Searched the repo:
```
find ... -name "openapi*" -o -name "tsconfig*" -o -name "schema.json"  → no results
grep -rn "openapi\|swagger\|/docs\|/redoc" mazidex/  → no results
```

FastAPI auto-generates `/docs`, `/redoc`, and `/openapi.json` at runtime, but there is no static export of the schema committed to the repo. Both consuming FEs (`~/mazidex-dashboard/` on M4, `~/mazi-ui-prototype/` on M4) — not present in this repo — would have to either:
1. Re-define types in JS by hand (most likely).
2. Hit `http://m4:8090/openapi.json` at build/runtime.

No evidence in this repo for option (2).

## Auth

Zero. No `Depends(...)` auth dependencies, no API keys, no Bearer-token middleware. Both endpoints are unauthenticated. CORS `allow_origins=["*"]` confirms intent: public read-only.

## Error handling

- Zero `HTTPException` raises in the whole `mazidex/` tree.
- Zero `raise HTTPException` calls.
- Both endpoints either return a Pydantic model (`/api/stats`) or a plain dict (`/api/health`).
- The cache's background reloader catches all exceptions and just prints to stdout (`cache.py:73-75`): `except Exception as e: print(f"[cache] reload error: {e}")`.
- StaticFiles subclass returns `Response(status_code=404)` (Starlette response) for `cdn_*`/`product_*` filenames — no JSON body.
- FastAPI default `{"detail": "Not Found"}` would surface for unrouted paths only.

## CLI scripts — argparse / sys.argv flags

Spec asked about `run_bot.py`, `scrub_data.py`, `batch_identify.py`, `generate_feed.py`. Findings:

### run_bot.py — uses `sys.argv` directly (not argparse). main() at line 2788

Flags (parsed via `in sys.argv` and positional sweeps, lines 2790-2806):
- `--headless`            (bool flag)
- `--auto-hunt`           (bool flag)
- `--managed`             (bool flag)
- `--category <name>`     (default `"sports"`; CLAUDE.md examples: `pokemon`, `coins`)
- `--max-bots <int>`      (capped at 10 on mini, 2 elsewhere)
- positional URL          (first arg starting with `http`)

Hardcoded safety: bails if `_count_running_bots() >= MAX_BOTS`.

### scrub_data.py — argparse. main() at line 820, parser at 821

```
--verify-only      action="store_true"
--prices-only      action="store_true"
--enhance-only     action="store_true"
--types-only       action="store_true"
--limit <int>
--dry-run          action="store_true"
--threshold <float>  default=0.40
```

If none of the `--*-only` flags set → runs all layers. Falls back to reading `GEMINI_API_KEY` from env → .env → `~/.zshrc` → `~/.bashrc`.

### batch_identify.py — NO CLI parsing

The script body executes top-level (no `if __name__ == "__main__"`). Reads `whatnot_auctions.json` + env vars. Iterates `needs_id`, calls Gemini, checkpoints every 10 identifications.

### reidentify_all.py — NO CLI parsing

Has a `main()` function and `if __name__ == "__main__":` guard, but `main()` takes no args and parses nothing from `sys.argv`. Config is internal.

### generate_feed.py — argparse. main() near line 3547

```
--open              action="store_true"
--lite              action="store_true"  (top 5K per source)
--max-per-source <int>  default=0 (unlimited)
```

### export_feed.py — argparse. main() at line 471

```
--format {sqlite,json,csv,all}  default="all"
--stats  action="store_true"
```

## Misc

- `requirements.txt`: fastapi==0.115.5, uvicorn[standard]==0.32.1, pydantic==2.10.2, httpx==0.28.0, apscheduler==3.11.0. Note: apscheduler is in deps but NOT used in any file under `mazidex/backend/app/` (cache.py uses `threading.Thread` directly, not APScheduler).
- `run.sh`: hardcodes `--reload` (hot-reload mode). Not production-grade.
- Port: 8090 default (env: `MAZIDEX_PORT`). Comment says "keeps 8080 free during parallel rollout."
- `config.DATA_ROOT`: resolves via env `MAZIDEX_DATA_ROOT` or `Path(__file__).resolve().parents[3]` (i.e., `whatnot-sniper/`).
- Cache reloads every 300s (env `MAZIDEX_RELOAD_SECONDS`).
- Lifespan hook on startup: synchronous full reload (`cache.reload_now()`) blocks startup until all JSONs are loaded.

## Drift-risk summary

| Response shape | Defined as Pydantic? | Built by hand? | Drift risk |
|----------------|----------------------|----------------|------------|
| /api/stats     | YES (StatsResponse)  | NO             | Low — `response_model=` enforces it.
| /api/health    | NO                   | YES (dict)     | Medium — schema-less.
| /images/*      | n/a (binary)         | n/a            | Low.
| 404 for cdn_   | NO                   | Empty Response | Low (FE shouldn't request cdn_).

The two FEs (`mazidex-dashboard`, `mazi-ui-prototype`) are not in this repo. Per memory, they live on M4 at `~/mazidex-dashboard/` and `~/mazi-ui-prototype/`. Cannot verify whether they re-define types or import the live `/openapi.json`. Open question.
