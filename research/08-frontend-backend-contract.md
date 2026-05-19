# 08 — Frontend / Backend Contract

How (and whether) the FastAPI backend at `mazidex/backend/` agrees on types with its two consumers — the MaziDex Ops Dashboard (`100.111.48.86:8765`, source `~/mazidex-dashboard/` on M4) and the MAZI Public Site (`100.111.48.86:9009`, source `~/mazi-ui-prototype/` on M4). Both consumer repos live on a different machine and **are not in this worktree**, so the audit below is one-sided — limited to what this repo can prove or disprove about the contract.

## TL;DR

- **There is no shared types package.** No OpenAPI export committed, no codegen step, no shared schema artifact in this repo.
- **The de-facto contract is the Pydantic model `StatsResponse`** (`mazidex/backend/app/schemas/responses.py:5-18`). For everything else the FE is on its own.
- **The `/api/health` endpoint has no schema** — it's a hand-built dict literal, which is the only drift risk in the FE-facing surface.
- **CORS is wide open** (`allow_origins=["*"]`) and locked to `GET` only.
- **No versioning prefix** — just `/api/`.
- Two response models (`CardSummary`, `CardsPage`) exist in `responses.py` but no endpoint returns them. If either FE is calling a `/api/cards`-style path, they're getting 404s — open question, not verifiable from this repo.

---

## 1. Type-sharing approach

**None of the standard mechanisms are present.**

| Mechanism | Status in this repo |
|-----------|---------------------|
| Shared Python package consumed by FE | n/a — FEs are JS/TS, not Python |
| Committed `openapi.json` export | NOT PRESENT (`find … -name "openapi*"` → 0 hits in repo) |
| Codegen script (e.g. `openapi-typescript`, `orval`, `swagger-codegen`) | NOT PRESENT (no `tsconfig*`, no codegen scripts in this repo) |
| Runtime fetch of `/openapi.json` from FE | Possible (FastAPI auto-exposes it), but no evidence in this repo |
| Hand-maintained TypeScript types in a shared package | NOT PRESENT in this repo |

FastAPI does auto-generate `/docs`, `/redoc`, and `/openapi.json` at runtime, so the consumer FEs *could* hit `http://m4:8090/openapi.json` at build time. Whether they actually do is **unverifiable from this repo** — the FE source trees (`~/mazidex-dashboard/` and `~/mazi-ui-prototype/`) live on M4.

### Open question

Do `mazidex-dashboard` or `mazi-ui-prototype` re-declare types by hand, fetch `/openapi.json`, or just call `fetch().then(r=>r.json())` and trust the shape? **Cannot answer from this repo.** Action: grep both FE repos for `/api/stats` and `/api/health` callers; check for any `types.ts`, `api.d.ts`, or codegen artifact.

The most likely answer, given the size of the project (one operator, 430 LOC backend), is that the FEs re-define types inline in JS/TS by hand.

---

## 2. Pydantic schemas as the de-facto contract

`mazidex/backend/app/schemas/responses.py:1-44`. Every model and field:

### `StatsResponse` (lines 5-18) — IN USE by `/api/stats`

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| `total_records` | `int` | required | `ebay + whatnot + goldin + fanatics + heritage + player_comps` (excludes `whatnot_live`). |
| `ebay_count` | `int` | required | `len(s.ebay)`. |
| `whatnot_count` | `int` | required | `len(s.whatnot)`. |
| `goldin_count` | `int` | required | `len(s.goldin)`. |
| `fanatics_count` | `int` | required | `len(s.fanatics)`. |
| `heritage_count` | `int` | required | `len(s.heritage)`. |
| `player_comps_count` | `int` | required | `len(s.player_comps)` after `dedup_by_ebay_item_id`. |
| `ebay_total_value` | `float` | required | Sum of `sold_price` over eBay comps, rounded 2dp. |
| `ebay_avg_price` | `float` | required | Mean of positive `sold_price` over eBay comps, rounded 2dp. |
| `daily_high` | `float \| None` | `None` | Max Whatnot sale price on the most recent `sold_date`. `None` if no Whatnot data. |
| `sales_2026` | `int` | required | Count of Whatnot entries with `sold_date` starting `"2026-"`. **Hardcoded year**. |
| `volume_2026` | `float` | required | Sum of `sold_price` for those 2026 sales, rounded 2dp. |
| `loaded_at` | `float` | required | Unix timestamp of last cache reload. |

This is the strongest part of the contract — `response_model=StatsResponse` on the endpoint (`routers/stats.py:17`) means FastAPI **enforces** the shape on every response. A handler bug that produced extra/missing fields would surface immediately as a `ResponseValidationError`.

### `CardSummary` (lines 21-37) — UNUSED

```python
class CardSummary(BaseModel):
    comp_id: str
    title: str
    player: str | None = None
    price: float | None = None
    seller: str | None = None
    source: str
    category: str
    timestamp: str | None = None
    sold_date: str | None = None
    image_url: str | None = None
    url: str | None = None
    tags: list[str] = []
    grade: str | None = None
    year: str | None = None
    brand: str | None = None
    best_offer: bool = False
```

No endpoint references this model. `grep -rn "CardSummary"` finds it only in `responses.py`. Speculative — looks like the shape intended for a future `/api/cards` endpoint.

### `CardsPage` (lines 40-44) — UNUSED

```python
class CardsPage(BaseModel):
    total: int
    page: int
    limit: int
    cards: list[CardSummary]
```

Same as above — not wired into any endpoint.

---

## 3. Drift risk per endpoint

I searched for places where the response is built by hand (i.e., a dict literal or non-Pydantic shape) rather than via the declared Pydantic model.

### `/api/stats` — LOW drift risk

`routers/stats.py:44-57` constructs and returns `StatsResponse(...)` with named kwargs. `response_model=StatsResponse` on the decorator (line 17) gives FastAPI a second chance to reject any shape divergence. The function body matches the schema field-by-field.

### `/api/health` — MEDIUM drift risk

`main.py:51-52`:

```python
def health():
    s = cache.get()
    return {"status": "ok", "loaded_at": s.loaded_at}
```

- No `response_model=`.
- No schema in `responses.py`.
- Dict literal — any typo silently changes the contract.

The FE's expected shape for `/api/health` is undocumented in this repo. If the FE simply does `if (data.status === "ok")` then drift is bounded; if it reads `loaded_at` for cache-freshness display, an accidental rename (e.g. `loadedAt`) would break it without backend tests catching it.

**Recommendation (out of scope for audit, but worth flagging):** add a `HealthResponse` Pydantic model alongside `StatsResponse`, even though it's trivial.

### `/images/*` — LOW drift risk

Binary content; shape is fixed by HTTP semantics. The only "contract" is the URL pattern (`/images/{filename}`) and the 404-on-cdn rule. Both consumers would need to know:
- Files starting `cdn_` or `product_` return 404 (this is by design — CLAUDE.md says never display CDN images).
- The image path stored in the JSON DB is relative to `whatnot_cards/` and must be mapped through `/images/` for HTTP access.

### Dead-code drift risk

`services/dedup.py:58` mutates input dicts in place (`c["sold_count"] = counts[key]`). If a future endpoint ever calls this on cache snapshot data, it will corrupt the shared snapshot — but no endpoint calls it today, so this is a latent risk, not an active drift.

---

## 4. Error-handling consistency

**The backend never raises `HTTPException`.** `grep -rn "HTTPException\|raise HTT" mazidex/` returns zero hits.

| Surface | Error shape |
|---------|-------------|
| `/api/stats` | Cannot fail at the handler level — all unsafe ops are guarded (`_num`, `if s.whatnot:`, `if same_day:`). Would only 500 if a Pydantic validation fails on the way out (which would itself be FastAPI's default `{"detail": ...}` shape). |
| `/api/health` | Cannot fail. Returns OK unconditionally. |
| `/images/*` | Returns a Starlette `Response(status_code=404)` with empty body for blocked filenames (`cdn_*`, `product_*`). For missing files, the underlying `StaticFiles` returns FastAPI's default 404. So mixed: empty-body 404 vs JSON 404. |
| Unrouted paths | FastAPI default: `{"detail": "Not Found"}` with status 404. |
| Invalid method (e.g. POST `/api/stats`) | FastAPI default `{"detail": "Method Not Allowed"}` with 405. |
| Pre-flight or cross-origin issues | CORSMiddleware handles; no body. |

**Inconsistency:** `/images/*` returns an empty-body 404 for blocked CDN paths, but `{"detail": "Not Found"}` for genuinely-missing files. Both surface to the FE as `response.status === 404` so it likely doesn't matter, but a FE that branches on `response.body` would see different shapes.

**No custom exception handlers.** No `@app.exception_handler` registered anywhere.

---

## 5. CORS

`mazidex/backend/app/main.py:26-31`:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # tighten later
    allow_methods=["GET"],
    allow_headers=["*"],
)
```

- **Origins:** wildcard. Any origin can call the API. Comment `# tighten later` is an honest TODO.
- **Methods:** `GET` only. Effectively the security boundary — the API exposes only reads, so wildcard origin is acceptable.
- **Headers:** wildcard.
- **No `allow_credentials`** — defaults to `False`, which means the wildcard origin is legal under the CORS spec (browsers reject `allow_origins="*"` combined with `allow_credentials=True`).

The two known consumer FEs (`100.111.48.86:8765`, `100.111.48.86:9009`) are not in the whitelist explicitly — they're covered by the `*` wildcard.

---

## 6. Versioning

**None.** No `/v1/` prefix, no `/api/v1/`, no header-based versioning, no content-type negotiation.

All endpoints sit directly under `/api/`:
- `/api/stats`
- `/api/health`

Plus the un-prefixed `/images/*` static mount.

Adding versioning later would require breaking-change coordination with both FEs — but at the current scale (two endpoints, ~430 LOC, one operator), the un-versioned `/api/` prefix is fine.

---

## Summary

The "contract" between this backend and its two consumers is:

1. **`StatsResponse` (Pydantic, enforced)** — the only structured contract. Reliable.
2. **The `/api/health` dict literal (unstructured)** — convention only, minor drift risk.
3. **The `/images/*` URL convention + the cdn/product 404 rule** — implicit, but baked into the CLAUDE.md product rules so unlikely to drift.

There is **no formal type-sharing mechanism** between this backend and the consuming FEs. Most likely each FE re-declares the shapes by hand in JS/TS (cannot verify without their source trees). The single biggest "is the contract holding?" question — whether either FE calls a `/api/cards` or similar that doesn't exist yet — is unanswerable from this repo and is the main open question.

---

## Appendix — relevant file paths

- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/main.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/schemas/responses.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/routers/stats.py`
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/research/07-api-surface.md` (companion file — endpoint table)
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/research/raw/api-notes.md` (raw audit notes)
