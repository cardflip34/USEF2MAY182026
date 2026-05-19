# Raw Notes — Data Model Audit

Working notes during the audit. Final write-up in `research/05-data-model.md`.

## Workspace state

- This is a worktree at `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`.
- The data files live in the **parent repo** at `/Users/stavrosai/whatnot-sniper/` (104 JSON files there, ~10 GB total).
- The `.gitignore` (this worktree) excludes every data file and image, so a `find . -name "*.json"` returns almost nothing inside the worktree itself.
- Recent commit: `f7174b7 Initial snapshot before Postgres migration` — matches `POSTGRES_MIGRATION_PLAN.md` Phase 0 "this directory is **not a git repository**".

## Storage inventory

### JSON (the bulk of state)

Real files on disk in `/Users/stavrosai/whatnot-sniper/` (parent repo, not the worktree). Numbers from `ls -lah`:

| File | Size | Notes |
|------|------|-------|
| `whatnot_auctions.json` | 2.7 GB | master auction DB — single writer pattern via merge_captures.py |
| `whatnot_auctions_mini.json` | 2.7 GB | Mini machine mirror — manual rsync drift risk |
| `ebay_comps.json` | 804 MB | eBay sold comps, ~864 K rows, EB- prefix |
| `raw_player_comps.json` | 517 MB | derived |
| `player_comps.json` | 296 MB | derived |
| `deleted_archive.json` | 57 MB | not actually referenced in code — orphaned? |
| `comps_lite.json` | 14 MB | derived |
| `goldin_comps.json` | 9.8 MB | GD- prefix, 17,520 rows |
| `fanatics_comps.json` | 9 MB | FN- prefix, 21,428 rows |
| `pwcc_comps.json` | 246 KB | PW- prefix |
| `tcgplayer_comps.json` | 48 KB | TC?- |
| `heritage_comps.json` | 81 KB | HER- |
| `sellers.json` | 69 KB | 148 sellers + excluded list + _meta |
| `daily_schedule.json` | 2 B | empty `[]` |
| `active_bots.json` | 523 B | live fleet state |
| `fleet_claims.json` | 531 B | cross-machine seller claims |
| `coin_auctions.json` | 2 B | empty `[]` |
| `whatnot_auctions_live.json` | 2 B | empty `[]` |
| `whatnot_auctions_pokemon.json` | 5.1 MB | pokemon-only auctions |
| `ebay_live_auctions.json` | 4 KB | Whatnot's eBay Live capture, EL- prefix |
| `ebay_live_selectors.json` | 1.6 KB | |
| `fanatics_selectors.json` | 2 KB | |
| `whatnot_selectors.json` | 1.4 KB | |
| `price_review_queue.json` | 150 KB | |
| `whatnot_dom_recon.json` | 309 KB | |
| `mini_live_merge.json` | 3.2 MB | |
| `transcripts.json` | 81 B | |
| `chat_comments.json` | 1.2 KB | |
| `card_prices.json` | 15 KB | used by `price_memory.py` (PriceMemory class) |
| `top_players.json` | 11 KB | |
| `whatnot_accounts.json` | 909 B | |
| `coin_sellers.json` | 46 B | |
| `fanatics_sellers.json` | 36 B | |
| `ebay_live_sellers.json` | 36 B | |
| `active_bots_ebay_live.json` | 278 B | |
| `fleet_policy.json` | 1.3 KB | |
| `psa_comps.json` | 2 B | |
| `130point_comps.json` | 2 B | |
| `ebay_sold_comps.json` | 100 B | |
| ~40+ backup snapshots `whatnot_auctions_pre_*` / `_backup_*` / `_corrupted_*` / `_recovered*` | 95 KB → 1.3 MB each | dead weight |

### SQLite

Only `whatnot_feed.db` — output of `export_feed.py:209` via `sqlite3.connect(SQLITE_FILE)`. It's a derived flat export, not a live store. Schema defined inline at `export_feed.py:212-254`.

### CSV / JSONL

- `whatnot_feed.csv` — also output of `export_feed.py:364-378` (derived)
- `captures/bot_*.jsonl` — per-bot append-only buffer written by `run_bot.py._append_to_jsonl` at [run_bot.py:607-616](run_bot.py:607). Read & truncated by `merge_captures.py`.

### Images

- `whatnot_cards/` — 96 GB, ~116 K files
- Subdirs per `CATEGORY_CONFIG` at [run_bot.py:67-76](run_bot.py:67):
  - `whatnot_cards/` (sports)
  - `whatnot_cards/pokemon/`
  - `whatnot_cards/coins/`
  - `whatnot_cards/watches/` (test tier)
  - `whatnot_cards/shoes/` (test tier)
  - `whatnot_cards/purses/` (test tier)
  - `whatnot_cards/veefriends/` (test tier)
- Naming: `card_<auction>_<face>_<ts>.jpg`, `proof_<auction>_<ts>.jpg`, `cdn_<auction>_<ts>.{jpg,png}` per file-naming in [run_bot.py:1094](run_bot.py:1094) and CLAUDE.md.

### Supabase (cloud)

- `sync_to_supabase.py` pushes JSON → Supabase tables `whatnot_auctions`, `market_comps`, `sellers`.
- Triggered by `qc_manager.py` every N minutes ([qc_manager.py:419](qc_manager.py:419), [qc_manager.py:424](qc_manager.py:424)).
- Credentials via `.env`: `SUPABASE_URL`, `SUPABASE_SECRET`/`SUPABASE_KEY`.
- This is an existing cloud DB but **NOT** the target of the Postgres migration plan — that plan is going to Neon. Could be relevant context for the audit.

### No Redis / no functools.cache / no lru_cache anywhere

Verified: `grep -rln "@lru_cache" *.py` empty; `grep -rln "from functools" *.py` empty; `grep -rln "redis\|memcache" *.py` empty.

## Entity catalog

### WhatnotAuction (the main entity)

**Not** a dataclass anywhere. Bare dict. Built inline at [run_bot.py:852-881](run_bot.py:852):

```python
entry = {
    "comp_id": comp_id,               # "MC-3387" / "MN-3387" / "WN-3387"
    "auction_number": auction_num,     # int from DOM
    "sold_price": sold_price,          # float
    "seller": seller,                  # str (lowercased only on read)
    "buyer": buyer,                    # str (sometimes None)
    "timestamp": datetime.now().isoformat(),  # ISO 8601 str
    "sold_date": "YYYY-MM-DD",
    "sold_time": "HH:MM:SS",
    "card_images": [...],              # list of relative paths under whatnot_cards/
    "proof_images": [...],
    "cdn_image": cdn_path,             # NEVER use for display per CLAUDE.md
    "product_image_url": ...,
    "image_count": int,
    "auction_type": "single|break|pack|bundle|giveaway|supplies|nuke",
    "sport": None,                     # filled in by Gemini ID
    "card_text": None,
    "indicators": {},
    "is_deal": False,
    "deal_details": None,
    "source": "dom_bot_v2",
    "capture_quality": {...},          # nested dict
}
```

Later enrichments (added by `_identify_card_inline` at [run_bot.py:1248-1253](run_bot.py:1248)):

```python
entry["card_ocr"] = build_card_ocr(card_info)
entry["api_scan"] = build_api_scan(card_info, provider="gemini_inline")
entry["auction_type"] = ...
entry["card_count"] = ...
entry["sport"] = ...
```

Later enrichments from cross_verify ([cross_verify.py:1106-1124](cross_verify.py:1106)):

```python
entry["cross_verify"] = {
    "verified": bool,
    "confidence": float,
    "match_count": int,
    "best_match": {...},
    "corrections": {...},
    "price_history": [...],
    "avg_verified_price": float,
    "verified_at": iso ts,
}
```

Operational flags scattered throughout:
- `_approved` — set by `feed_server.py:66` on POST /approve
- `_needs_review` / `_review_reason` — set by `_identify_card_inline` at [run_bot.py:1216-1217](run_bot.py:1216)
- `_auction_mismatch` / `_mismatch_details` — at [run_bot.py:884-886](run_bot.py:884)
- `_remove` / `_update` — JSONL command-record flags, processed by [merge_captures.py:139-160](merge_captures.py:139)
- `_flags` — list, see [generate_feed.py:563](generate_feed.py:563)
- `_verified` — referenced in sync_to_supabase but never written elsewhere; legacy?

**card_ocr sub-shape** (from [card_id_prompts.py:521-530](card_id_prompts.py:521)):

```python
{"player", "brand", "year", "rookie", "auto", "numbered"}
```

**api_scan sub-shape** (from [card_id_prompts.py:533-554](card_id_prompts.py:533)):

```python
{"version": 7, "provider", "scanned_at",
 "card_set", "card_number", "parallel", "insert_type",
 "graded", "grading_company", "grade", "cert_number",
 "team", "sport", "confidence", "auction_type", "card_count",
 "patch", "custom_card"}
```

Real-disk sample at `/Users/stavrosai/whatnot-sniper/whatnot_auctions_recovered.json` shows older v2 shape with additional fields (`auto_type`, `patch_description`, `rpa`, `grade_label`, `subgrades`, `image_side`) — these are from an older PROMPT_VERSION and would still be present in older records.

**Where it's written:**
- `run_bot.py._save_to_disk()` → JSONL → merge to master ([run_bot.py:618-630](run_bot.py:618))
- `batch_identify.py:189-192` → directly to whatnot_auctions.json (file-locked)
- `scrub_data.py:375-376, 388-390, 885-889` → directly to whatnot_auctions.json
- `cleanup_data.py`, `clean_database.py`, `rebuild_json.py`, `recover_database.py`, `cross_verify.py`, `fix_all_photos.py`, `merge_captures.py` (the canonical writer), `merge_mini_captures.py`, `phase_c_overnight.py`, `phase_c_part_a.py`, `reidentify_all.py`, `rescan_unknowns.py`, `rescan_unscanned.py`, `qc_manager.py`, `master_bot.py`, `whatnot_seeded_ebay_scrape.py`, `prototype_video_bot.py`, `verify_backs.py`, `review_processor.py`, `feed_server.py:70`, `merge_priority_players_into_pc.py`, `price_sanity_check.py` — 24+ scripts all touching this file.

**Where it's read:**
- `generate_feed.py:300-313` → `load_cards()`
- `live_feed.py:13-16`
- `mazidex/backend/app/cache.py:46` → in-memory snapshot for FastAPI
- `export_feed.py:484`
- `feed_server.py:23-24`
- `sync_to_supabase.py:160`
- 24+ others

**Source-of-truth?** Field shape sloops between scripts. `api_scan` schema is *only* canonicalized in `card_id_prompts.build_api_scan()` — but only newly-written records use it. Older records have v2 shape; `cross_verify.py:1014-1028` reads many fallback fields (e.g. `ocr.get("year") or api.get("year")`).

### EbayComp

Bare dict. Schema at [ebay_bulk_scraper.py:518-528](ebay_bulk_scraper.py:518):

```python
{
  "title": str, "sold_price": float, "sold_date": str,
  "condition": str, "bids": str, "url": str, "image_url": str,
  "source": "ebay", "best_offer": bool,
  "comp_id": "EB-N", "scraped_at": iso ts,
}
```

Real first row from `/Users/stavrosai/whatnot-sniper/ebay_comps.json` confirms exactly this shape (verified by reading first 5 KB).

Three different writers use *different* shapes for the same `ebay_comps.json` file:
- `ebay_bulk_scraper.py` — modern shape, includes `best_offer` ([ebay_bulk_scraper.py:518](ebay_bulk_scraper.py:518))
- `ebay_player_scraper.py` — also includes `best_offer` ([ebay_player_scraper.py:648](ebay_player_scraper.py:648), [ebay_player_scraper.py:836](ebay_player_scraper.py:836))
- `ebay_scraper.py:185-198` — older shape, NO best_offer, has `item_id`, `sale_type`, `link`, `shipping`, `search_term`

That's the schema drift problem — same file, three writers, three shapes.

### FanaticsComp

[fanatics_scraper.py:444-459](fanatics_scraper.py:444):
```python
{"title", "sold_price", "sold_date", "url", "image_url", "venue",
 "sport", "category", "grade", "grader", "condition",
 "source": "fanatics", "comp_id": "FN-N", "scraped_at"}
```

Real on-disk first row also has `buyers_premium: bool` — looks like an extra field that's no longer set by the current writer. Schema drift again.

### GoldinComp

[goldin_scraper.py:342-353](goldin_scraper.py:342):
```python
{"title", "sold_price", "sold_date", "url", "image_url",
 "lot_number", "bids", "source": "goldin", "comp_id": "GD-N", "scraped_at"}
```

Confirmed by on-disk sample.

### PwccComp

[pwcc_scraper.py:246-253, 297-301](pwcc_scraper.py:246):
```python
{"title", "sold_price", "sold_date", "url", "image_url",
 "source": "pwcc", "comp_id": "PW-N", "search_query", "scraped_at"}
```

On-disk sample matches.

### Seller

`sellers.json` is a dict-wrapping, not a list:
```python
{
  "sellers": [ {...}, ... ],
  "excluded": { username: {...}, ... },
  "_meta": { "generated", "source", "total_sellers", "banned_excluded": [...] },
  # may have "banned" key too, per bot_manager.py:173
}
```

Each seller (from real disk + [run_bot.py:1065-1083](run_bot.py:1065) build + observed):
```python
{"username", "url", "priority", "captures", "trusted", "score",
 "singles_logged", "total_logged", "img_rate", "id_rate",
 "categories": [...], "last_seen", "notes",
 "trust_tier": "S|A|B|C|D|F",
 "sanity_strikes", "clean_since_strike"}
```

Note: `captures` and `trusted` only appear in *some* entries — schema drift between bot-written and manually-curated entries.

The "banned" list is consulted in three different ways:
- Hardcoded set in `run_bot.py:1453`, `bot_manager.py:95`, `generate_feed.py:31`, `fix_all_photos.py:28`, `ops/scheduled_show_planner.py:94`, `mazidex/backend/app/config.py:27`
- Per `bot_manager.py:172-174`: `data.get("banned", [])` from `sellers.json`
- Per `_meta.banned_excluded` on disk
- Three different hardcoded sets in the codebase actually differ:
  - run_bot.py: {kksportscards, collectiblescloset, tripp_cards} — only 3
  - bot_manager.py: {kksportscards, collectiblescloset, tripp_cards} — only 3
  - generate_feed.py: {kkconsignment, kksportscards, collectiblescloset, tripp_cards} — 4
  - mazidex config: {kkconsignment, kksportscards, collectiblescloset, tripp_cards} — 4
  - fix_all_photos.py: {kksportscards, kkconsignment} — only 2
  - CLAUDE.md says kkconsignment was UNBANNED 2026-04-27 → docs say one thing, several scripts have it banned, run_bot does NOT have it banned. **This is the worst schema-drift offender for banned-seller enforcement.**

### Bot (active_bots.json)

Per [run_bot.py:385-395](run_bot.py:385) writer + real disk sample. Dict keyed by PID:

```python
{
  "<pid>": {
    "seller": str,
    "status": "active|hunting|ended|idle",
    "auction_count": int,
    "last_sale_price": float|None,
    "stream_url": str|None,
    "category": str|None,
    "viewers": int|None,
    "machine": "macbook|mini|m4",
    "account_id": ..., "account_cookie_file": ..., "session_health": "ok|...",
    "exit_reason": ...,
    "started": iso, "updated": iso,
  }
}
```

`fleet_claims.json` is the same shape but keyed by `<machine>_<pid>` (cross-machine dedup at [run_bot.py:435](run_bot.py:435)).

### FanaticsLiveAuction

Different shape than WhatnotAuction. [run_bot_fanatics.py:253-275](run_bot_fanatics.py:253):
```python
{"comp_id": "FL-N", "platform": "fanatics_live", "source": "fanatics_live",
 "auction_number", "sold_price", "seller", "buyer", "timestamp", "sold_date",
 "sold_time", "card_images": [], "proof_images": [], "cdn_image",
 "product_image_url", "image_count", "auction_type", "sport", "card_text",
 "show_id", "show_title", "_dedup_key"}
```

### EbayLiveAuction

Confirmed from on-disk sample (`ebay_live_auctions.json`):
```python
{"comp_id": "EL-N", "platform": "ebay_live", "source": "ebay_live",
 "auction_number", "sold_price", "seller", "buyer", "timestamp", "sold_date",
 "sold_time", "card_images": [], "proof_images": [], "cdn_image",
 "product_image_url", "image_count", "auction_type", "sport", "card_text",
 "event_id", "_dedup_key"}
```

## Implicit schemas / dataclasses / pydantic / TypedDict

The full picture:

- `mazidex/backend/app/cache.py:14-25` — `@dataclass Snapshot` — but this is a *cache container*, not a record schema; its fields are `list` of arbitrary dicts.
- `mazidex/backend/app/schemas/responses.py:5-44` — pydantic `BaseModel` definitions:
  - `StatsResponse` (lines 5-18)
  - `CardSummary` (lines 21-37) — closest thing to a card-row schema in the codebase
  - `CardsPage` (lines 40-44)
- `card_id_prompts.py:520-554` — `build_card_ocr` and `build_api_scan` — these are *constructor functions*, not type definitions, but they're the closest source-of-truth for what ID payloads look like.
- `mazi_db/` directory mentioned in `POSTGRES_MIGRATION_PLAN.md` does NOT exist on disk (verified `ls -la /Users/stavrosai/whatnot-sniper/mazi_db/` empty).

Verified — `grep -rn "TypedDict" --include="*.py"` returns zero hits across the codebase. Pydantic is *only* in `mazidex/backend/app/schemas/responses.py`. No `@dataclass` for the actual entity rows, only for the API response cache.

## Referential integrity

There are zero foreign-key constraints (it's all JSON dicts). Cross-references happen by string match:

- `auction.seller` → `sellers[].username` — case-folded match on lookup ([bot_manager.py:152-177](bot_manager.py:152), [run_bot.py:994-1019](run_bot.py:994)). No enforcement; if a typo creates a new "seller", a new sellers.json row gets auto-created at [run_bot.py:1066-1083](run_bot.py:1066).
- `auction.cross_verify.price_history[].url` → `ebay_comps[].url` — same URL string used to dedup ([cross_verify.py:1077-1088](cross_verify.py:1077)). No constraint.
- `comp.comp_id` strings like `EB-N`, `FN-N`, `GD-N`, `PW-N`, `WN-N`, `MC-N`, `MN-N`, `FL-N`, `EL-N` — prefix-per-source, but **uniqueness is only enforced within each scraper's `save_comps()`**, not globally. Two scrapers writing to the same file (e.g. ebay) use file locks ([ebay_bulk_scraper.py:373-426](ebay_bulk_scraper.py:373)) but the *next_id* calculation runs only once per process — concurrent scrapers could in principle race ([ebay_bulk_scraper.py:626-642](ebay_bulk_scraper.py:626) calculates next_id from the current file then writes back).
- `auction.auction_number` is the Whatnot in-stream number, not unique outside one stream — see secondary dedup `(auction_number, seller, sold_date)` in [merge_captures.py:124-132](merge_captures.py:124).
- `bot.pid` → no link to auctions; bot writes to `active_bots.json` are ephemeral.

## Caching layer

The single explicit cache in production:

- `mazidex/backend/app/cache.py` — `Snapshot` dataclass + module-level `_snapshot`, atomic swap on reload. Reloads every `RELOAD_SECONDS=300` (5 min) via daemon thread at [cache.py:65-79](mazidex/backend/app/cache.py:65). Lock-free reads.

Plus implicit caching:

- `whatnot_screengrabber.py:29-71` — has a 15-second TTL cache of the browser window ID. Not data-cache, just window-handle cache.

No Redis, no memcached, no `lru_cache`, no `functools.cache`. Verified with grep.

## Postgres migration plan summary

From `POSTGRES_MIGRATION_PLAN.md`:

- **Target**: Managed Postgres on Neon (`Launch` tier, $19/mo) + Cloudflare R2 for images ($2/mo).
- **Tables proposed** ([POSTGRES_MIGRATION_PLAN.md:128-356](POSTGRES_MIGRATION_PLAN.md:128)):
  - `auctions` — replaces whatnot_auctions.json (BIGSERIAL id, comp_id unique, sold_at, seller, buyer, sold_price, auction_type, sport, category, raw JSONB, capture_quality JSONB, indicators JSONB, approved/needs_review/display_eligible bools)
  - `auction_identifications` — replaces api_scan + card_ocr (player, card_set, card_number, parallel, insert_type, brand, year, team, sport, graded, grading_company, grade, rookie, auto, numbered, confidence, raw JSONB, is_latest bool)
  - `auction_images` — replaces card_images[]/proof_images[]/cdn_image (enum role: card_front, card_back, proof, cdn; storage_url, source_path, dimensions, display_priority)
  - `cross_verifications` — replaces nested cross_verify object
  - `price_history` — promotes nested `cross_verify.price_history[]` to own table
  - `comps` — replaces ebay_comps/fanatics_comps/goldin_comps/pwcc_comps (source, title, tsvector for full-text, sold_price, sold_date, best_offer, raw JSONB)
  - `sellers` — replaces sellers.json (username unique, score, trust_tier, banned, banned_reason, sanity_strikes)
  - `active_bots` — UNLOGGED TABLE for ephemeral fleet state
  - `deleted_archive` — replaces deleted_archive.json
  - `scrape_progress` — replaces ebay_bulk_progress / fanatics_progress / etc.
- **Migration tooling**: SQL migrations in `mazi_db/migrations/` ([POSTGRES_MIGRATION_PLAN.md:378-399](POSTGRES_MIGRATION_PLAN.md:378)) — no Alembic, just raw SQL files. Plan also proposes a DAL module `mazi_db/` with `connection.py`, `models/`, `scripts/`, `legacy/json_shim.py`.
- **Phases**:
  - Phase 0 — git init + Neon project + R2 bucket
  - Phase 1 — schema + DAL skeleton
  - Phase 2 — backfill comps/sellers (read-mostly)
  - Phase 3 — backfill auctions (run on Mini, not MacBook OOM risk)
  - Phase 4 — image migration to R2
  - Phase 5 — dual-write to JSON+Postgres for 7 days
  - Phase 6 — flip reads to Postgres (env flag `MAZI_READ_FROM_DB=1`)
  - Phase 7 — cut JSON writes
  - Phase 8 — cleanup
- **Bot write-path change**: instead of `_save_to_disk()` → JSONL → merge_captures, bots will do one indexed `INSERT ... ON CONFLICT (comp_id) DO UPDATE` per auction touching ~10 KB instead of rewriting 2.7 GB ([POSTGRES_MIGRATION_PLAN.md:422-437](POSTGRES_MIGRATION_PLAN.md:422)).
- **Feed read-path change**: legacy shim `load_auctions_as_list()` at [POSTGRES_MIGRATION_PLAN.md:441-449](POSTGRES_MIGRATION_PLAN.md:441) drops in for `json.load(open(...))` calls without changing downstream logic.
- **Status**: Plan is a draft. `mazi_db/` does not exist in the repo yet. The "Initial snapshot before Postgres migration" commit is the only artifact of Phase 0.

Existing Supabase wiring (`sync_to_supabase.py`) is **not part of this plan** — appears to be a parallel path or a previous attempt. The plan goes to Neon, not Supabase.

## Data integrity invariants — code-citation map

### Bot re-reads disk before saving (comp_id merge invariant)

Per CLAUDE.md "`_save_to_disk()` merges by comp_id to prevent overwriting external cleanups".

What's *actually* implemented:
- `run_bot.py._save_to_disk()` at [run_bot.py:618-630](run_bot.py:618) — does **NOT** re-read disk. It just appends an `_update`-flagged JSONL record. The actual merge-by-comp_id happens in `merge_captures.py:122-127, 162-178` which (a) reads master JSON, (b) builds `cid_map`, (c) skips records whose comp_id is already present unless `_update` was set, (d) atomic-writes new master. This is the *correct* invariant — but it's enforced in merge_captures, not in the bot.
- `batch_identify.py:176-192` — file-locks, reads disk fresh, merges by comp_id, writes back. Correct.
- `feed_server.py:22-28` — `_load`/`_save` does NO file lock, NO comp_id merge. Just `json.load`, mutate, `json.dump`. **Race condition window**: a bot's `_update` JSONL → merge_captures.py rewrite of master concurrent with a `/approve` HTTP call can lose either change.

### eBay scraper title exclusions

Per CLAUDE.md "ALWAYS exclude: lots, bundles, collections, packs, boxes, sealed, mystery, repacks, supplies, multiples, digital, wrappers, checklists".

Code enforcement:
- [ebay_bulk_scraper.py:36-57](ebay_bulk_scraper.py:36) — biggest exclusion list, includes lots, bundles, collection, bulk, sealed, packs, boxes, mystery, breaks, supplies, multiples, digital, wrappers, checklists. Checked at [ebay_bulk_scraper.py:95-98, 505-506](ebay_bulk_scraper.py:95).
- [ebay_player_scraper.py:?] — not yet inspected, but has best_offer field so uses similar pattern
- [ebay_scraper_v2.py:37-40](ebay_scraper_v2.py:37) — shorter list: lots, bundles, collection, pack, sealed, sleeve, case break, repack. Missing: mystery, digital, wrappers, checklists. **Partial enforcement.**
- [ebay_scraper.py] — older scraper, exclusions not visible (would need to check)
- [ebay_completed_scraper.py:21](ebay_completed_scraper.py:21) — `["lot", "bundle", "collection", "pack", "sealed", "factory", "box"]`. **Missing**: mystery, repack, supplies, multiples, digital, wrappers, checklists. **Partial.**
- [ebay_pricer.py:12](ebay_pricer.py:12) — same shorter list as ebay_completed. **Partial.**
- [fanatics_scraper.py:44-49](fanatics_scraper.py:44) — TITLE_EXCLUSIONS, mostly matches rule
- [goldin_scraper.py:?] — needs check; saw exclusion applied at [goldin_scraper.py:334-335](goldin_scraper.py:334)
- [pwcc_scraper.py:225](pwcc_scraper.py:225) — uses `should_exclude(title)` — would need to check its definition

**Finding**: rule is enforced inconsistently. The newer scrapers (`ebay_bulk_scraper.py`, `ebay_player_scraper.py`, `fanatics_scraper.py`) have the full list; older ones (`ebay_completed_scraper.py`, `ebay_pricer.py`, `ebay_scraper_v2.py`) have only a subset.

### OBO (best_offer) flag

Per CLAUDE.md "ALWAYS flag eBay listings with `best_offer: true/false` field".

Code enforcement:
- [ebay_bulk_scraper.py:527](ebay_bulk_scraper.py:527) — `"best_offer": item.get("bestOffer", False)` — set
- [ebay_bulk_scraper.py:173, 186-187](ebay_bulk_scraper.py:173) — JS in extract_listings detects "best offer|or best" regex and sets `bestOffer = true`
- [ebay_player_scraper.py:648, 836](ebay_player_scraper.py:648) — set on each new comp
- `ebay_scraper.py` and `ebay_completed_scraper.py` and `ebay_pricer.py` — **NO best_offer field**. Comps written by these scrapers will not have the flag, defaulting to falsy.
- Filter usage: [cross_verify.py:1101-1104, 1087](cross_verify.py:1087) — `non_obo_prices = [p for p in price_history if not p.get("best_offer") and p["price"] > 0]` — correctly excludes from averages.

**Finding**: rule is partially enforced — the canonical bulk scraper sets it, but older scrapers don't. Records written by older scrapers will silently default to `best_offer=False` (i.e., be treated as verified sale prices) which is the wrong default for the rule's intent (the rule wants `false` to mean "we checked, not OBO" but absence means "we didn't check").

### Image rule (NEVER use CDN images for display)

Per CLAUDE.md "NEVER use CDN images for display in the feed. Display priority: card_ capture > proof_ image > skip".

Code enforcement:
- [generate_feed.py:497-535](generate_feed.py:497) — main feed loop. Loops `card_images`, filters out `proof_` and `cdn_` prefixes, falls back to `proof_images` list. Correct.
- [generate_feed.py:3580](generate_feed.py:3580), [3680](generate_feed.py:3680), [3752](generate_feed.py:3752) — live captures, pokemon, coin loaders — all filter `proof_` and `cdn_` correctly.
- [mazidex/backend/app/services/card_loader.py:35-60](mazidex/backend/app/services/card_loader.py:35) — `valid_image_path()` rejects basenames starting with `cdn_` or `product_`; `pick_display_image()` walks card_images skipping cdn_/proof_, then falls back to proof_images.
- [mazidex/backend/app/main.py:34-44](mazidex/backend/app/main.py:34) — `SafeImages` static-file mount returns 404 for any path basename starting `cdn_` or `product_`. **This is the strongest enforcement** — it operates at the HTTP layer.
- [run_bot.py:805-810](run_bot.py:805), [run_bot.py:962-971](run_bot.py:962), comments at [run_bot.py:806-807](run_bot.py:806) — bot saves cdn separately as `cdn_image` field, never appends into `card_images[]`. Also at [run_bot.py:965](run_bot.py:965) the ID flow only picks from `card_images`/`proof_images`, skips cdn.

**Finding**: rule is enforced consistently across feed, mazidex backend, and bot ID flow. The CDN images are stored but never displayed.

## Schema drift risk — worst offender

`whatnot_auctions.json` records have been written by at least 24 distinct scripts over the lifespan of the project. Field shape varies:

- Older entries (from `whatnot_auctions_old2.json` and pre-WN- comp_id era) use `seller_name` instead of `seller`, lack `comp_id`, lack `buyer`, `sold_date`, `sold_time`, `proof_images`, `source`, `capture_quality`.
- `api_scan.version` ranges from 2 → 7 across the dataset.
- `_verified` is checked by `sync_to_supabase.py:54` but I can't find anywhere that writes it.
- Various `_flag` annotations (`_approved`, `_needs_review`, `_remove`, `_update`, `_auction_mismatch`) all written by different scripts with no shared spec.
- 24+ scripts all do `data = json.load(open(AUCTIONS_FILE))` and mutate dicts inline — no defensive normalization step.

The `whatnot_auctions.json` master is the **worst offender** for schema drift: too many writers, no canonical schema, no validation, and the migration plan calls this out explicitly ([POSTGRES_MIGRATION_PLAN.md:51-54](POSTGRES_MIGRATION_PLAN.md:51)).

Second worst: `sellers.json` — different shape for bot-written entries vs. manually-curated, plus the `banned` enforcement is sprinkled across 6 hardcoded sets that don't agree.

Third: `ebay_comps.json` — three different writer schemas, only the latest one sets `best_offer`.
