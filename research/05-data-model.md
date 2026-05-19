# 05 — Data Model

This is the backbone of the audit. Mazi has **no real database yet**. State is JSON files plus an image tree, all written by 24+ scripts with no shared schema. A Postgres migration is planned (Neon) but not started. The recent commit `f7174b7 Initial snapshot before Postgres migration` is the only artifact of Phase 0.

---

## 1. Storage inventory

### 1.1 JSON files

JSON is the primary store. Every data file is gitignored ([.gitignore:18-77](.gitignore:18)) so the worktree itself is empty of data — the real files live one directory up at `/Users/stavrosai/whatnot-sniper/` (parent repo).

| File | Size on disk | Role | Writer(s) |
|------|-------------:|------|-----------|
| `whatnot_auctions.json` | **2.7 GB** | Master auction DB. Single-writer pattern via merge_captures.py | [merge_captures.py:186](merge_captures.py:186) (canonical), [feed_server.py:27](feed_server.py:27), [batch_identify.py:190](batch_identify.py:190), [scrub_data.py:376](scrub_data.py:376), 20+ others |
| `whatnot_auctions_mini.json` | 2.7 GB | Mini machine mirror — manual rsync | (manual) |
| `whatnot_auctions_live.json` | 2 B (empty `[]`) | Separate live capture file mentioned in CLAUDE.md, read by feed | [generate_feed.py:3558](generate_feed.py:3558), [mazidex/backend/app/config.py:10](mazidex/backend/app/config.py:10) |
| `whatnot_auctions_pokemon.json` | 5.1 MB | Pokemon category captures | [run_bot.py:60](run_bot.py:60), CATEGORY_CONFIG routing |
| `coin_auctions.json` | 2 B (empty) | Coin category captures | [run_bot.py:61](run_bot.py:61) |
| `whatnot_watches.json` / `_shoes.json` / `_purses.json` / `_veefriends.json` | — | TEST tier multi-category | [run_bot.py:72-75](run_bot.py:72) |
| `ebay_comps.json` | **804 MB** | eBay sold listings, EB- prefix (~864K rows) | [ebay_bulk_scraper.py:373-426](ebay_bulk_scraper.py:373), [ebay_player_scraper.py:648](ebay_player_scraper.py:648), [ebay_scraper.py:78-89](ebay_scraper.py:78) |
| `fanatics_comps.json` | 9 MB | Fanatics auctions, FN- prefix (21,428 rows) | [fanatics_scraper.py:89-92](fanatics_scraper.py:89) |
| `goldin_comps.json` | 9.8 MB | Goldin auctions, GD- prefix (17,520 rows) | [goldin_scraper.py:110](goldin_scraper.py:110) |
| `pwcc_comps.json` | 246 KB | PWCC auctions, PW- prefix | [pwcc_scraper.py:307](pwcc_scraper.py:307) |
| `heritage_comps.json` | 81 KB | Heritage Auctions | `heritage_scraper.py` |
| `tcgplayer_comps.json` | 48 KB | TCGplayer | `tcgplayer_scraper.py` |
| `130point_comps.json` | 2 B (empty) | 130point | `130point_scraper.py` |
| `psa_comps.json` | 2 B (empty) | PSA | `psa_scraper.py` |
| `comc_comps.json`, `pristine_comps.json`, `starstock_comps.json`, `myslabs_comps.json` | — | Read but no real data | [generate_feed.py:92-95](generate_feed.py:92) |
| `raw_player_comps.json` | **517 MB** | Pre-computed player→comps index | derived |
| `player_comps.json` | **296 MB** | Cleaned player index | derived |
| `comps_lite.json` | 14 MB | Compact feed payload | derived |
| `deleted_archive.json` | 57 MB | Soft-deleted records — no `*.py` references this file, orphaned | (orphaned) |
| `card_prices.json` | 15 KB | Per-card avg price memory | [price_memory.py:6](price_memory.py:6) `PriceMemory` class |
| `sellers.json` | 69 KB | 148 sellers, with `excluded` map and `_meta` block | [run_bot.py:1085-1086](run_bot.py:1085), [bot_manager.py:152-177](bot_manager.py:152), [mazidex/backend/app/cache.py:54-57](mazidex/backend/app/cache.py:54) |
| `coin_sellers.json` | 46 B | Coin-specific seller list | [run_bot.py:103](run_bot.py:103) |
| `fanatics_sellers.json` / `ebay_live_sellers.json` | 36 B each | Per-platform sellers | `bot_manager_fanatics.py`, `bot_manager_ebay_live.py` |
| `active_bots.json` | 523 B | Live fleet state, keyed by PID | [run_bot.py:108, 348-407](run_bot.py:108), [bot_manager.py:43](bot_manager.py:43) |
| `fleet_claims.json` | 531 B | Cross-machine seller dedup, keyed by `<machine>_<pid>` | [run_bot.py:109, 410-438](run_bot.py:410) |
| `daily_schedule.json` | 2 B (empty) | Scheduled show planner output | [ops/scheduled_show_planner.py](ops/scheduled_show_planner.py), [mazidex/backend/app/cache.py:59](mazidex/backend/app/cache.py:59) |
| `fleet_policy.json` | 1.3 KB | | — |
| `ebay_live_auctions.json` | 4 KB | EL- prefix, Whatnot eBay Live | [run_bot_ebay_live.py:15](run_bot_ebay_live.py:15) |
| `fanatics_live_auctions.json` | — | FL- prefix, Fanatics Live | [run_bot_fanatics.py:16](run_bot_fanatics.py:16) |
| `bot_commands.json` | 2 B | Bot manager IPC | `bot_manager.py` |
| `whatnot_accounts.json`, `whatnot_cookies*.json` | ≤1 KB | Auth state | — |
| `whatnot_selectors.json`, `ebay_live_selectors.json`, `fanatics_selectors.json` | 1-2 KB | DOM-selector configs | live config, frequently regenerated |
| `ebay_bulk_progress*.json`, `fanatics_progress.json`, `goldin_progress.json`, `heritage_progress.json`, `player_scrape_progress.json`, `scrub_2026_backfill_progress.json`, `throttled_priority_progress.json` | small | Scraper checkpoints | each scraper |
| `whatnot_dom_recon.json` | 309 KB | DOM exploration output | [dom_recon.py](dom_recon.py) |
| `price_review_queue.json` | 150 KB | Manual review queue | [price_sanity_check.py](price_sanity_check.py) |
| `top_players.json` | 11 KB | Player priority list | [ebay_player_scraper.py](ebay_player_scraper.py) |
| `mini_live_merge.json` | 3.2 MB | Mini→main merge staging | [merge_mini_captures.py](merge_mini_captures.py) |
| `transcripts.json` | 81 B | | `whatnot_chat.py` |
| `chat_comments.json` | 1.2 KB | | — |
| `whatnot_feed.json` | 222 KB | Output of `export_feed.py:302-355` (derived, app-ready feed) | [export_feed.py:355](export_feed.py:355) |
| ~40 `whatnot_auctions_pre_*` / `_backup_*` / `_corrupted_*` / `_recovered*` snapshots | 5 MB → 1.3 MB each | Manual pre-mutation backups | various |

### 1.2 SQLite

One database in the codebase: **`whatnot_feed.db`**, generated by `export_feed.py`. It's a derived export, **not** a live store.

- Schema declared inline at [export_feed.py:212-254](export_feed.py:212), one table `cards` with 37 columns.
- Indexes at [export_feed.py:256-267](export_feed.py:256): player, sport, brand, year, sold_price, timestamp, seller, grading_company, rookie, auto, card_set, parallel.
- Wiped and recreated each run: [export_feed.py:206-207](export_feed.py:206) `os.remove(SQLITE_FILE)` then `CREATE TABLE`. There is no schema migration.

### 1.3 CSV / TSV

- `whatnot_feed.csv` — derived output of `export_feed.py:364-378`, 37 columns. Same data as the SQLite export but in CSV.
- No other CSV/TSV files. No `data/` or `exports/` directory exists.

### 1.4 JSONL (append-only buffer)

- `captures/bot_<pid>.jsonl` — per-bot write-ahead log.
- Writer: [run_bot.py:607-616](run_bot.py:607) `_append_to_jsonl()` — pure append, no read.
- Reader: [merge_captures.py:75-105](merge_captures.py:75) reads all `bot_*.jsonl` files, merges them into master, then truncates them ([merge_captures.py:191-208](merge_captures.py:191)).
- Designed to fix April 2026 corruption from concurrent bot writers (see [merge_captures.py:1-14](merge_captures.py:1)).

### 1.5 Images

- `whatnot_cards/` — **96 GB**, ~116 K files
- Subdirectories per CATEGORY_CONFIG at [run_bot.py:67-76](run_bot.py:67):
  - `whatnot_cards/` (sports root)
  - `whatnot_cards/pokemon/`
  - `whatnot_cards/coins/`
  - `whatnot_cards/watches/`, `whatnot_cards/shoes/`, `whatnot_cards/purses/`, `whatnot_cards/veefriends/` — TEST tier
- File-naming conventions (from CLAUDE.md and code at [run_bot.py:1094-1099](run_bot.py:1094)):
  - `card_<auction>_<face>_<ts>.jpg|png` — front/back captures
  - `proof_<auction>_<ts>.jpg|png` — full-stream frame with overlay
  - `cdn_<auction>_<ts>.{jpg,png}` — seller's listing photo (never displayed)
- Image-serving guard: [mazidex/backend/app/main.py:34-44](mazidex/backend/app/main.py:34) `SafeImages` static-file mount returns 404 for any `cdn_*` or `product_*` basename.

### 1.6 Cloud — Supabase

Already wired up but not consulted by the feed:

- `sync_to_supabase.py` mirrors `whatnot_auctions.json`, all four `_comps.json` sources, and `sellers.json` to Supabase tables `whatnot_auctions`, `market_comps`, `sellers`.
- Triggered every N runs by `qc_manager.py` at [qc_manager.py:419-424](qc_manager.py:419), [qc_manager.py:510-524](qc_manager.py:510).
- Credentials from `.env`: `SUPABASE_URL`, `SUPABASE_SECRET`/`SUPABASE_KEY` ([sync_to_supabase.py:38-39](sync_to_supabase.py:38)).
- The schema there is **independent** from the Neon migration plan — it appears to be a parallel cloud sync, not a feature of the planned Postgres migration. None of the reads (feed, mazidex backend) actually consult Supabase.

### 1.7 No Redis / no LRU cache

Verified with grep across all `*.py`:

- `lru_cache` — 0 hits
- `from functools` — 0 hits
- `cachetools` — 0 hits
- `redis` / `memcache` — 0 hits
- The only caches in production are:
  - [mazidex/backend/app/cache.py](mazidex/backend/app/cache.py) — module-level `Snapshot` (see §5)
  - [whatnot_screengrabber.py:29-71](whatnot_screengrabber.py:29) — 15-second browser-window-ID TTL cache (not data)

---

## 2. Entity catalog

Every "entity" in this codebase is a **bare Python dict**. There are no dataclasses, TypedDicts, or pydantic models for the row schemas — only one pydantic response model (see §3).

### 2.1 WhatnotAuction (the main entity)

**Where it's defined:** Just a dict. Constructed inline at [run_bot.py:852-881](run_bot.py:852). Enriched later by Gemini ID at [run_bot.py:1248-1253](run_bot.py:1248), by cross-verify at [cross_verify.py:1106-1124](cross_verify.py:1106), by feed_server approve flow at [feed_server.py:66](feed_server.py:66).

**Initial shape** (top-level fields written at capture-time):

```python
{
  "comp_id":           "MC-3387",            # MN-/MC-/WN- prefix per machine
  "auction_number":    127,                  # int from Whatnot DOM
  "sold_price":        39.0,                 # float
  "seller":            "fye2k",              # str
  "buyer":             "abc123",             # str|None
  "timestamp":         "2026-04-03T01:12:27.809247",  # iso
  "sold_date":         "2026-04-03",
  "sold_time":         "01:12:27",
  "card_images":       ["whatnot_cards/card_52_front_*.png", ...],
  "proof_images":      ["whatnot_cards/proof_52_*.png"],
  "cdn_image":         "whatnot_cards/cdn_*",  # NEVER displayed
  "product_image_url": "https://cdn...",
  "image_count":       1,
  "auction_type":      "single",             # single|break|pack|bundle|giveaway|supplies|nuke
  "sport":             None,                 # filled by Gemini
  "card_text":         None,
  "indicators":        {},
  "is_deal":           False,
  "deal_details":      None,
  "source":            "dom_bot_v2",
  "capture_quality":   {"price_detected": bool, "buyer_detected": bool,
                        "images_captured": int, "proof_captured": bool,
                        "proof_ocr_verified": bool|None, "method": "playwright_dom_v2"},
}
```

**Enrichment after Gemini ID** (at [run_bot.py:1248-1253](run_bot.py:1248) and [batch_identify.py:160-165](batch_identify.py:160)):

```python
entry["card_ocr"] = {...}   # see §2.1.1
entry["api_scan"] = {...}   # see §2.1.2
entry["card_count"] = 1
entry["sport"] = "basketball"  # overrides initial None
```

**Enrichment after cross_verify** at [cross_verify.py:1106-1124](cross_verify.py:1106):

```python
entry["cross_verify"] = {
  "verified": bool,
  "confidence": 0.85,
  "match_count": 12,
  "best_match": {"title", "sold_price", "sold_date", "url",
                 "source", "match_score", "match_details"},
  "corrections": {field: suggested_value},
  "price_history": [{"price", "date", "source", "title", "url",
                     "match_score", "best_offer"}, ...],
  "avg_verified_price": 42.50,
  "price_data_points": 8,
  "verified_at": iso,
}
```

**Operational flags** (added by various scripts, no shared owner):

| Flag | Set by | Meaning |
|------|--------|---------|
| `_approved` | [feed_server.py:66](feed_server.py:66) | User clicked Approve in feed |
| `_needs_review` / `_review_reason` | [run_bot.py:1216-1217](run_bot.py:1216) | Image screened as non-card |
| `_auction_mismatch` / `_mismatch_details` | [run_bot.py:884-886](run_bot.py:884) | Proof OCR failed |
| `_remove` / `_reason` | [run_bot.py:1444](run_bot.py:1444) | JSONL removal marker for merge_captures |
| `_update` | [run_bot.py:626](run_bot.py:626) | JSONL update marker for merge_captures |
| `_flags` (list) | [generate_feed.py:563-580](generate_feed.py:563) | Display-time annotation |
| `_verified` | read at [sync_to_supabase.py:54](sync_to_supabase.py:54) | Never written anywhere — dead key (finding) |

**Where it's written** (24+ scripts touch `whatnot_auctions.json` directly, per the migration plan [POSTGRES_MIGRATION_PLAN.md:51-54](POSTGRES_MIGRATION_PLAN.md:51)):

Canonical writer: [merge_captures.py:186](merge_captures.py:186) — the only "correct" writer. All other writes should go via JSONL → merge.

Direct writers that bypass the JSONL pattern:
- [feed_server.py:27-28](feed_server.py:27) — `json.dump(data, f, indent=2)` for /approve and /delete (no merge, race risk)
- [batch_identify.py:189-191, 217-219](batch_identify.py:189) — file-locked but full file rewrite
- [scrub_data.py:375-376, 389-390, 885-889](scrub_data.py:375) — full rewrite each save
- [cleanup_data.py](cleanup_data.py), [clean_database.py](clean_database.py), [rebuild_json.py](rebuild_json.py), [recover_database.py](recover_database.py), [cross_verify.py](cross_verify.py), [fix_all_photos.py](fix_all_photos.py), [merge_mini_captures.py](merge_mini_captures.py), [phase_c_overnight.py](phase_c_overnight.py), [phase_c_part_a.py](phase_c_part_a.py), [reidentify_all.py](reidentify_all.py), [rescan_unknowns.py](rescan_unknowns.py), [rescan_unscanned.py](rescan_unscanned.py), [qc_manager.py](qc_manager.py), [master_bot.py](master_bot.py), [whatnot_seeded_ebay_scrape.py](whatnot_seeded_ebay_scrape.py), [prototype_video_bot.py](prototype_video_bot.py), [verify_backs.py](verify_backs.py), [review_processor.py](review_processor.py), [price_sanity_check.py](price_sanity_check.py), [merge_priority_players_into_pc.py](merge_priority_players_into_pc.py).

**Where it's read** (sample of 5 + the FastAPI cache):
- [generate_feed.py:300-313](generate_feed.py:300) — `load_cards()` with retry on JSONDecodeError
- [live_feed.py:13-15](live_feed.py:13) — terminal ticker
- [export_feed.py:484](export_feed.py:484) — SQLite/CSV export
- [feed_server.py:23-24](feed_server.py:23) — feed approve/delete server
- [mazidex/backend/app/cache.py:46](mazidex/backend/app/cache.py:46) — periodic in-memory snapshot for FastAPI
- (plus 20+ others)

#### 2.1.1 card_ocr sub-shape

Constructed by `build_card_ocr()` at [card_id_prompts.py:521-530](card_id_prompts.py:521):

```python
{"player", "brand", "year", "rookie", "auto", "numbered"}
```

#### 2.1.2 api_scan sub-shape

Constructed by `build_api_scan()` at [card_id_prompts.py:533-554](card_id_prompts.py:533):

```python
{"version": 7,         # PROMPT_VERSION
 "provider":           "gemini-2.5-flash"|"gemini_inline"|"gemini_batch",
 "scanned_at":         "YYYY-MM-DD HH:MM:SS",
 "card_set", "card_number", "parallel", "insert_type",
 "graded", "grading_company", "grade", "cert_number",
 "team", "sport", "confidence",
 "auction_type", "card_count", "patch", "custom_card"}
```

Real-disk samples from `whatnot_auctions_recovered.json` show **older records (version 2)** include extra fields no longer set: `auto_type`, `patch_description`, `rpa`, `grade_label`, `subgrades`, `image_side`, `notes`. These are still read by `cross_verify.py` and the feed.

### 2.2 EbayComp

**Defined:** bare dict. Constructed at [ebay_bulk_scraper.py:518-528](ebay_bulk_scraper.py:518):

```python
{"title": str, "sold_price": float, "sold_date": str,
 "condition": str, "bids": str, "url": str, "image_url": str,
 "source": "ebay", "best_offer": bool,
 "comp_id": "EB-N", "scraped_at": iso}
```

Verified against on-disk sample (`ebay_comps.json` first record EB-1).

**Schema drift across three writers** (same file `ebay_comps.json`):

| Writer | Has `best_offer`? | Extra fields | Missing fields |
|--------|------------------:|--------------|----------------|
| [ebay_bulk_scraper.py:518](ebay_bulk_scraper.py:518) | yes | — | — |
| [ebay_player_scraper.py:648, 836](ebay_player_scraper.py:648) | yes | — | (imports EXCLUSIONS from bulk) |
| [ebay_scraper.py:185-198](ebay_scraper.py:185) | **no** | `item_id`, `sale_type`, `link`, `shipping`, `search_term` | `best_offer`, `url` (uses `link`) |

**Where it's written:** Three scrapers above + [ebay_completed_scraper.py](ebay_completed_scraper.py) + [ebay_pricer.py](ebay_pricer.py) + [ebay_scraper_v2.py](ebay_scraper_v2.py).

**Where it's read:**
- [cross_verify.py:1077-1088](cross_verify.py:1077) — price_history reads `comp.get("url")`, `comp.get("title")`, `comp.get("sold_price")`, `comp.get("sold_date")`, `comp.get("source")`, `comp.get("best_offer")`
- [generate_feed.py:183-204](generate_feed.py:183), [733-740](generate_feed.py:733)
- [price_sanity_check.py](price_sanity_check.py), [whatnot_seeded_ebay_scrape.py](whatnot_seeded_ebay_scrape.py), [ebay_image_grabber.py](ebay_image_grabber.py), [mazidex/backend/app/cache.py:42](mazidex/backend/app/cache.py:42)
- [sync_to_supabase.py:188](sync_to_supabase.py:188)

### 2.3 FanaticsComp

**Defined:** bare dict at [fanatics_scraper.py:444-459](fanatics_scraper.py:444):

```python
{"title", "sold_price", "sold_date", "url", "image_url",
 "venue", "sport", "category", "grade", "grader", "condition",
 "source": "fanatics", "comp_id": "FN-N", "scraped_at"}
```

**Drift:** real on-disk first record (FN-1) has an additional `buyers_premium: bool` field that the current writer no longer sets.

**Writers:** [fanatics_scraper.py](fanatics_scraper.py). **Readers:** [generate_feed.py:668](generate_feed.py:668) (generic comps loader), [cross_verify.py](cross_verify.py), [price_sanity_check.py](price_sanity_check.py), [mazidex/backend/app/cache.py:44](mazidex/backend/app/cache.py:44), [sync_to_supabase.py:190](sync_to_supabase.py:190).

### 2.4 GoldinComp

**Defined:** bare dict at [goldin_scraper.py:342-353](goldin_scraper.py:342):

```python
{"title", "sold_price", "sold_date", "url", "image_url",
 "lot_number", "bids", "source": "goldin",
 "comp_id": "GD-N", "scraped_at"}
```

On-disk sample matches.

**Writers:** [goldin_scraper.py](goldin_scraper.py). **Readers:** [generate_feed.py:668](generate_feed.py:668), [cross_verify.py](cross_verify.py), [price_sanity_check.py](price_sanity_check.py), [mazidex/backend/app/cache.py:43](mazidex/backend/app/cache.py:43), [sync_to_supabase.py:189](sync_to_supabase.py:189).

### 2.5 PwccComp

**Defined:** bare dict at [pwcc_scraper.py:246-253, 297-301, 455-468](pwcc_scraper.py:246):

```python
{"title", "sold_price", "sold_date", "url", "image_url",
 "source": "pwcc", "comp_id": "PW-N", "search_query", "scraped_at"}
```

On-disk sample matches (PW-1 confirms structure).

**Writers:** [pwcc_scraper.py](pwcc_scraper.py). **Readers:** [generate_feed.py](generate_feed.py), [cross_verify.py](cross_verify.py), [sync_to_supabase.py:191](sync_to_supabase.py:191).

### 2.6 Seller

**Defined:** `sellers.json` is a wrapping object, **not** a list:

```python
{
  "sellers": [ {...}, ... ],          # 148 entries
  "excluded": { username: {...} },    # see "Per-Show Qualification" in CLAUDE.md
  "_meta": { "generated", "source", "total_sellers", "banned_excluded": [...] },
  # may have a "banned" key too — see bot_manager.py:173-174
}
```

Each `sellers[]` entry (real on-disk top entry):

```python
{
  "username": "case_hit_kings",
  "url": "https://www.whatnot.com/user/case_hit_kings",
  "priority": 1,                       # 1=best, 2=good, 3+=lower
  "captures": 1584,                    # optional, only on bot-written
  "trusted": True,                     # optional, only on bot-written
  "score": 1148.5,
  "singles_logged": 1140,
  "total_logged": 1142,
  "img_rate": 1.0,                     # ratio 0.0-1.0 in some entries, 0-100 in others
  "id_rate": 30.0,
  "categories": ["basketball", "football", ...],
  "last_seen": "2026-04-16T22:40:08.788064",
  "notes": "Auto-added 2026-04-14",
  "trust_tier": "S",                   # S|A|B|C|D|F
  "sanity_strikes": 0,
  "clean_since_strike": 29,
}
```

**Builder/writer:** [run_bot.py:988-1092](run_bot.py:988) `_update_trusted_seller()` — recalculates scores and writes the whole file. Auto-adds new sellers.

**Schema drift:** `captures` and `trusted` only appear on some entries; `img_rate` uses 0.0-1.0 ratio in [run_bot.py:1073](run_bot.py:1073) but 0-100 elsewhere — real on-disk data has both shapes.

**Readers:** [bot_manager.py:152-177](bot_manager.py:152), [run_bot.py:262-263](run_bot.py:262), [mazidex/backend/app/cache.py:54-57](mazidex/backend/app/cache.py:54), [scrape_schedules.py](scrape_schedules.py), [ops/scheduled_show_planner.py](ops/scheduled_show_planner.py), [qc_manager.py](qc_manager.py), [bot_manager_ebay_live.py](bot_manager_ebay_live.py), [bot_manager_fanatics.py](bot_manager_fanatics.py), [sync_to_supabase.py:222](sync_to_supabase.py:222), [whatnot_seeded_ebay_scrape.py](whatnot_seeded_ebay_scrape.py).

### 2.7 Bot (active_bots.json)

**Defined:** dict keyed by PID. Builder at [run_bot.py:385-395](run_bot.py:385):

```python
{
  "<pid>": {
    "seller":          "suddendeathauctions",
    "status":          "active"|"hunting"|"ended"|"idle",
    "auction_count":   0,
    "last_sale_price": float|None,
    "stream_url":      "https://www.whatnot.com/live/<uuid>",
    "category":        "sports"|"pokemon"|"coins"|"watches"|...,
    "viewers":         int|None,
    "machine":         "macbook"|"mini"|"m4",
    "account_id":      str|None,
    "account_cookie_file": "whatnot_cookies_*.json",
    "session_health":  "ok"|...,
    "exit_reason":     str|None,
    "started":         iso,
    "updated":         iso,
  }
}
```

Verified against on-disk sample.

**Writers:** [run_bot.py:367-408](run_bot.py:367), [bot_manager.py:549](bot_manager.py:549).
**Readers:** [bot_manager.py:549, 590, 757-790, 943-948, 985](bot_manager.py:549), [run_bot.py:445-471](run_bot.py:445) (used to skip sellers already covered).
**Locking:** non-blocking `fcntl.flock(LOCK_SH/LOCK_EX | LOCK_NB)` at [run_bot.py:353-360, 399-405](run_bot.py:353).

`fleet_claims.json` mirrors the same shape, keyed by `<machine>_<pid>` for cross-machine dedup ([run_bot.py:410-437](run_bot.py:410)).

### 2.8 FanaticsLiveAuction / EbayLiveAuction

Different shape than WhatnotAuction:

[run_bot_fanatics.py:253-275](run_bot_fanatics.py:253):
```python
{"comp_id": "FL-N", "platform": "fanatics_live", "source": "fanatics_live",
 "auction_number", "sold_price", "seller", "buyer",
 "timestamp", "sold_date", "sold_time",
 "card_images": [], "proof_images": [], "cdn_image", "product_image_url",
 "image_count", "auction_type", "sport", "card_text",
 "show_id", "show_title", "_dedup_key"}
```

EbayLive (on-disk EL-1) has `event_id` instead of `show_id`/`show_title`. Writer: [run_bot_ebay_live.py:15](run_bot_ebay_live.py:15).

### 2.9 PriceMemory

Standalone JSON store at [price_memory.py:5-36](price_memory.py:5):

```python
class PriceMemory:
    self.prices = {
      "<card_name>": {
        "sales": [{"price": float, "date": "YYYY-MM-DD HH:MM:SS"}, ...],
        "average": float,
      }, ...
    }
```

File: `card_prices.json` (15 KB on disk). Only writer/reader: `PriceMemory` class. Used by — actually, no `*.py` imports it. Looks orphaned at the moment (file exists, class exists, no one uses it). Worth flagging.

---

## 3. Implicit schemas — what little exists

Grep results for typed-schema markers:

| Pattern | Hits | Files |
|---------|-----:|-------|
| `@dataclass` | 1 file | [mazidex/backend/app/cache.py:14](mazidex/backend/app/cache.py:14) — `Snapshot` (a cache *container*, not a row schema) |
| `pydantic` / `BaseModel` | 1 file | [mazidex/backend/app/schemas/responses.py](mazidex/backend/app/schemas/responses.py) |
| `TypedDict` | 0 | — |

The only pydantic/typed models in the whole codebase live in `mazidex/backend/app/schemas/responses.py`:

```python
class StatsResponse(BaseModel):           # responses.py:5-18
    total_records: int
    ebay_count: int
    whatnot_count: int
    goldin_count: int
    fanatics_count: int
    heritage_count: int
    player_comps_count: int
    ebay_total_value: float
    ebay_avg_price: float
    daily_high: float | None
    sales_2026: int
    volume_2026: float
    loaded_at: float

class CardSummary(BaseModel):             # responses.py:21-37
    comp_id: str
    title: str
    player: str | None
    price: float | None
    seller: str | None
    source: str
    category: str
    timestamp: str | None
    sold_date: str | None
    image_url: str | None
    url: str | None
    tags: list[str]
    grade: str | None
    year: str | None
    brand: str | None
    best_offer: bool

class CardsPage(BaseModel):               # responses.py:40-44
    total: int
    page: int
    limit: int
    cards: list[CardSummary]
```

These are **API response shapes**, not entity row schemas. The actual row schemas live nowhere — they're inferred at every read site.

The closest thing to a row-schema constructor: [card_id_prompts.build_card_ocr](card_id_prompts.py:521) and [build_api_scan](card_id_prompts.py:533). Both are factory functions, not types. Anything written before those existed used different fields.

**The `mazi_db/` package mentioned in `POSTGRES_MIGRATION_PLAN.md:378-399` does not exist on disk.** Verified with `ls`. No dataclasses, no SQLAlchemy models, no Alembic — the plan is a plan only.

---

## 4. Referential integrity

There are zero database constraints. Cross-references are by string. Audit:

### 4.1 Auction → Seller

**Reference:** `auction.seller` string → `sellers[].username`.

**How it works:**
- Lookups normalize both sides to lowercase ([bot_manager.py:162](bot_manager.py:162), [run_bot.py:1027](run_bot.py:1027)).
- A new seller name auto-creates a sellers.json row at [run_bot.py:1066-1083](run_bot.py:1066) — no FK constraint to refuse.
- "Banned" lookup is **inconsistent** (see §7.4): hardcoded sets in 6 files, a `banned` key in sellers.json read by [bot_manager.py:173-174](bot_manager.py:173), and a `_meta.banned_excluded` list on disk. None of them check the others.

**Failure mode:** typo in `seller` field → new ghost-seller row gets created, scoring resets to 0.

### 4.2 Auction → Cross-verified comps

**Reference:** `auction.cross_verify.price_history[].url` → `ebay_comps[].url` (or fanatics/goldin/pwcc).

**How it works:** [cross_verify.py:1077-1088](cross_verify.py:1077) — dedupes by URL during match. No persistent link; if the comp is later deleted from `ebay_comps.json`, the auction's `price_history[]` still has the stale URL.

### 4.3 Auction.comp_id uniqueness

**Reference:** primary key (logical).

**How it's enforced:**
- Per-source prefixes: `WN-`, `MN-`, `MC-` (Whatnot, Mini, MacBook), `EB-` (eBay), `FN-` (Fanatics), `GD-` (Goldin), `PW-` (PWCC), `FL-` (Fanatics Live), `EL-` (eBay Live). See [run_bot.py:837-851](run_bot.py:837), [ebay_bulk_scraper.py:367](ebay_bulk_scraper.py:367), [fanatics_scraper.py:457](fanatics_scraper.py:457).
- Uniqueness is enforced *per scraper run* by recomputing `next_id` from `max(comp_id)` in the file ([ebay_bulk_scraper.py:626-642](ebay_bulk_scraper.py:626), [fanatics_scraper.py:75-86](fanatics_scraper.py:75)). File-locked via `fcntl` ([ebay_bulk_scraper.py:373-426](ebay_bulk_scraper.py:373)). Single-process safe.
- For Whatnot bots: machine prefix prevents cross-machine collisions ([run_bot.py:840](run_bot.py:840)). Bot computes `max_id` over the *in-memory* `self.auctions_data` only — race window is dodged by JSONL append + merge_captures dedup.

### 4.4 Auction.auction_number

**Reference:** the in-stream Whatnot sale number — **not** unique across streams.

**Dedup tuple:** `(auction_number, seller, sold_date)` at [merge_captures.py:124-132, 166-174](merge_captures.py:124).

### 4.5 Bot.pid

**Reference:** OS PID, scoped to one machine. No cross-link to auctions or sellers — bots are ephemeral.

---

## 5. Caching layer

### 5.1 The one explicit cache: `mazidex/backend/app/cache.py`

[cache.py:14-25](mazidex/backend/app/cache.py:14) — `@dataclass Snapshot` with fields `ebay`, `goldin`, `fanatics`, `heritage`, `whatnot`, `whatnot_live`, `player_comps`, `sellers` (dict, keyed by lowercased username), `schedule`, `loaded_at`.

Lifecycle:
- Module-level `_snapshot` is swapped atomically by `reload_now()` ([cache.py:37-62](mazidex/backend/app/cache.py:37)).
- Background daemon thread reloads every `RELOAD_SECONDS=300` ([cache.py:65-79](mazidex/backend/app/cache.py:65), default 5 min via [config.py:24](mazidex/backend/app/config.py:24)).
- `get()` is lock-free; readers see a consistent snapshot ([cache.py:33-34](mazidex/backend/app/cache.py:33)).
- Loaded synchronously on FastAPI startup ([main.py:13-21](mazidex/backend/app/main.py:13)).

### 5.2 Other caches — none of significance

- `whatnot_screengrabber.py:29-71` — 15-second TTL cache of the browser window ID. Not a data cache.
- `master_bot.py:1721` — a comment about Vision returning stale cached data (no implementation).
- No `lru_cache`, no `functools.cache`, no `cachetools`, no Redis, no memcached anywhere in the codebase.

The feed (`generate_feed.py`) and the bots have **no in-process cache** — every operation re-reads the relevant JSON file from disk.

---

## 6. Postgres migration target

`POSTGRES_MIGRATION_PLAN.md` is a 705-line draft, status "Draft for review", dated 2026-05-11. Summary:

### 6.1 Target schema

10 tables, defined at [POSTGRES_MIGRATION_PLAN.md:128-356](POSTGRES_MIGRATION_PLAN.md:128):

| Table | Replaces | Key columns |
|-------|----------|-------------|
| `auctions` | `whatnot_auctions.json` | `id BIGSERIAL PK`, `comp_id TEXT UNIQUE`, `auction_number`, `seller`, `buyer`, `sold_price NUMERIC(10,2)`, `sold_at TIMESTAMPTZ`, `auction_type`, `sport`, `category`, `approved`, `needs_review`, `display_eligible`, `raw JSONB`, `capture_quality JSONB`, `indicators JSONB` |
| `auction_identifications` | `api_scan` + `card_ocr` | `auction_id FK`, `provider`, `version`, `player`, `card_set`, `card_number`, `parallel`, `insert_type`, `brand`, `year`, `team`, `sport`, `graded`, `grading_company`, `grade`, `rookie`, `auto`, `numbered`, `confidence`, `raw JSONB`, `is_latest BOOLEAN` |
| `auction_images` | `card_images[]` / `proof_images[]` / `cdn_image` | `auction_id FK`, `role image_role ENUM(card_front, card_back, proof, cdn)`, `storage_url`, `source_path`, `display_priority` |
| `cross_verifications` | nested `cross_verify` object | `auction_id FK`, `verified`, `confidence NUMERIC(4,3)`, `match_count`, `best_match JSONB`, `corrections JSONB` |
| `price_history` | nested `cross_verify.price_history[]` | `auction_id FK`, `comp_source`, `comp_url`, `comp_title`, `sold_price`, `sold_date DATE`, `match_score`, `match_details JSONB` |
| `comps` | `ebay_comps.json` + `fanatics` + `goldin` + `pwcc` + `130point` | `id BIGSERIAL PK`, `comp_id UNIQUE`, `source`, `title`, `title_tsv tsvector GENERATED ALWAYS AS (...)`, `sold_price`, `sold_date`, `condition`, `bids`, `url`, `image_url`, `best_offer BOOLEAN`, `raw JSONB` |
| `sellers` | `sellers.json` | `username UNIQUE`, `priority`, `captures`, `score`, `singles_logged`, `total_logged`, `img_rate`, `id_rate`, `trust_tier`, `trusted`, `banned`, `banned_reason`, `categories TEXT[]`, `sanity_strikes`, `clean_since_strike`, `last_seen` |
| `active_bots` | `active_bots.json` | UNLOGGED TABLE keyed by `bot_id` |
| `deleted_archive` | `deleted_archive.json` | `comp_id`, `payload JSONB`, `deleted_at`, `deleted_by`, `reason` |
| `scrape_progress` | `ebay_bulk_progress*.json` + `fanatics_progress.json` + ... | `(scraper, partition) UNIQUE`, `done`, `scraped`, `last_run_at` |

**Indexes** are spelled out in the plan, including partial indexes that *enforce CLAUDE.md rules at the schema layer*:
- `auction_images_displayable` partial index excludes `role='cdn'` so feed joins literally cannot pull CDN images ([POSTGRES_MIGRATION_PLAN.md:220-221](POSTGRES_MIGRATION_PLAN.md:220)).
- `comps_verified_prices` partial index excludes `best_offer = TRUE` so OBO never sneaks into price averages ([POSTGRES_MIGRATION_PLAN.md:282-283](POSTGRES_MIGRATION_PLAN.md:282)).

JSONB escape hatches are kept for `raw`, `capture_quality`, `indicators`, `corrections`, `match_details` — fields that change shape often and aren't filtered on ([POSTGRES_MIGRATION_PLAN.md:363-370](POSTGRES_MIGRATION_PLAN.md:363)).

### 6.2 Migration tooling

Plan-only. Spec from [POSTGRES_MIGRATION_PLAN.md:378-399](POSTGRES_MIGRATION_PLAN.md:378):
- `mazi_db/migrations/001_initial.sql` — raw SQL migrations, **no Alembic**, no Django-migrations.
- `mazi_db/connection.py` — `psycopg-pool` connection pool, `max_size=8`, `autocommit=False` ([POSTGRES_MIGRATION_PLAN.md:401-415](POSTGRES_MIGRATION_PLAN.md:401)).
- `mazi_db/scripts/import_*.py` — one-time backfill scripts using `ijson` streaming + `COPY` for bulk loads.
- `mazi_db/legacy/json_shim.py` — back-compat: `load_auctions_as_list()` returns dict-of-list shape so `generate_feed.py` doesn't need rewriting day-one.

**Status check:** `ls /Users/stavrosai/whatnot-sniper/mazi_db/` → no such directory. None of this is implemented yet. The only artifact is the `f7174b7 Initial snapshot before Postgres migration` commit.

### 6.3 Phasing

Eight phases from [POSTGRES_MIGRATION_PLAN.md:498-578](POSTGRES_MIGRATION_PLAN.md:498):

- Phase 0 — git init, Neon project, R2 bucket (½ day; the commit `f7174b7` indicates step 1 done)
- Phase 1 — schema + DAL skeleton
- Phase 2 — backfill comps + sellers (read-mostly, safest first)
- Phase 3 — backfill auctions on Mini, not MacBook (OOM risk on 2.7 GB JSON parse)
- Phase 4 — image migration to R2 (unattended, resumable)
- Phase 5 — dual-write JSON+Postgres for **7 days**, gated by `MAZI_DUAL_WRITE=1`
- Phase 6 — flip reads via `MAZI_READ_FROM_DB=1` (reversible)
- Phase 7 — cut JSON writes; archive `whatnot_auctions.json`
- Phase 8 — drop merge_captures.py/clean_database.py; refactor generate_feed.py to SQL

### 6.4 What changes for the bots (write path)

Current ([POSTGRES_MIGRATION_PLAN.md:60-69](POSTGRES_MIGRATION_PLAN.md:60)):
- `run_bot.py._save_to_disk()` → JSONL append ([run_bot.py:618-630](run_bot.py:618))
- `merge_captures.py` cron rewrites 2.7 GB master every 2 minutes ([merge_captures.py:186](merge_captures.py:186))

Target ([POSTGRES_MIGRATION_PLAN.md:422-437](POSTGRES_MIGRATION_PLAN.md:422)):
```python
def save_capture(self, entry):
    with mazi_db.conn() as c, c.transaction():
        auction_id = auctions.upsert(c, entry)
        images.upsert_many(c, auction_id, entry["card_images"],
                                          entry["proof_images"],
                                          entry["cdn_image"])
        if entry.get("api_scan"):
            identifications.insert_latest(c, auction_id, entry["api_scan"])
        if entry.get("cross_verify"):
            cross_verifications.upsert(c, auction_id, entry["cross_verify"])
            price_history.replace(c, auction_id, entry["cross_verify"]["price_history"])
```

One indexed `INSERT ... ON CONFLICT DO UPDATE` touching ~10 KB, atomic per auction. Drops `merge_captures.py` and `merge_mini_captures.py` entirely ([POSTGRES_MIGRATION_PLAN.md:486-489](POSTGRES_MIGRATION_PLAN.md:486)).

### 6.5 What changes for the feed (read path)

Current ([generate_feed.py:300-313](generate_feed.py:300)): `json.load(open(AUCTIONS_FILE))`, retry-on-JSONDecodeError, hold in memory, filter in Python.

Target (Phase 6 — [POSTGRES_MIGRATION_PLAN.md:555-562](POSTGRES_MIGRATION_PLAN.md:555)):
```python
# Phase 6: shim returns same dict-list shape
def load_auctions_as_list():
    with mazi_db.conn() as c:
        return auctions.fetch_all_as_legacy_dicts(c)
```

Drop-in replacement; no other change in `generate_feed.py` for Phase 6. Phase 8a converts the script to issue SQL directly.

The mazidex backend cache ([mazidex/backend/app/cache.py:42-60](mazidex/backend/app/cache.py:42)) similarly stays — it just changes its loader from `load_json_safe()` to a DB query.

---

## 7. Data integrity invariants — code vs. CLAUDE.md

Audit of every CLAUDE.md "Critical Rule" against the code.

### 7.1 Bot re-reads disk before saving (comp_id merge)

**CLAUDE.md:** "Bots re-read disk before saving (`_save_to_disk()` merges by comp_id) — this prevents overwriting external cleanups."

**Reality:**
- `run_bot.py._save_to_disk()` ([run_bot.py:618-630](run_bot.py:618)) does **not** re-read disk and does **not** merge. It just appends a `_update`-tagged JSONL record.
- The comp_id merge happens in `merge_captures.py:122-178` — that file reads master JSON, builds a comp_id index, and skips/updates accordingly. Atomic write via temp-file + rename at [merge_captures.py:59-72, 186](merge_captures.py:59).
- `batch_identify.py:176-192` does correctly file-lock + re-read + merge-by-comp_id + write back.
- **`feed_server.py:22-28`** does naive `json.load` → mutate → `json.dump`. No lock, no merge, no comp_id awareness. **Race risk** between bot JSONL → merge_captures and a user clicking /approve.

**Finding:** The invariant is enforced by `merge_captures.py`, not by the bot itself. The CLAUDE.md statement that "`_save_to_disk()` merges" is misleading — `_save_to_disk()` just appends. The merge is one layer deeper. And `feed_server.py` bypasses the safety entirely.

### 7.2 eBay scraper title exclusions

**CLAUDE.md:** "ALWAYS exclude: lots, bundles, collections, packs, boxes, sealed, mystery, repacks, supplies, multiples, digital, wrappers, checklists."

**Coverage by writer:**

| Script | Exclusion list location | Includes mystery? digital? wrappers? checklists? multiples? |
|--------|-------------------------|:-------------------------------------------------------------|
| [ebay_bulk_scraper.py:37-57](ebay_bulk_scraper.py:37) | full canonical list | yes / yes / yes / yes / yes |
| [ebay_player_scraper.py:47](ebay_player_scraper.py:47) | imports `EXCLUSIONS` from bulk_scraper | yes (inherited) |
| [fanatics_scraper.py:53-58](fanatics_scraper.py:53) | own list | yes / yes / yes / yes / yes |
| [goldin_scraper.py:53-58](goldin_scraper.py:53) | own list | yes / yes / yes / yes / yes |
| [pwcc_scraper.py:40-42](pwcc_scraper.py:40) | own list | yes / **no** / **no** / **no** / **no** |
| [ebay_scraper_v2.py:38-40](ebay_scraper_v2.py:38) | own list | **no** / **no** / **no** / **no** / **no** |
| [ebay_completed_scraper.py:21](ebay_completed_scraper.py:21) | `["lot", "bundle", "collection", "pack", "sealed", "factory", "box"]` | **no** / **no** / **no** / **no** / **no** |
| [ebay_pricer.py:12](ebay_pricer.py:12) | same shorter list as completed | **no** / **no** / **no** / **no** / **no** |

**Finding:** Rule is enforced inconsistently. Older eBay scrapers (`ebay_scraper_v2.py`, `ebay_completed_scraper.py`, `ebay_pricer.py`) miss most of the listed exclusions. Records written by those scrapers are still in `ebay_comps.json` and will leak through. PWCC also misses several. The migration plan's text-search/title-filtering wouldn't fix this — it'd have to be done at backfill time.

### 7.3 eBay Best Offer flag

**CLAUDE.md:** "ALWAYS flag eBay listings with `best_offer: true/false` field. OBO listings show the ASKING price, not the actual sale price."

**Coverage:**

| Writer | Sets `best_offer`? |
|--------|---:|
| [ebay_bulk_scraper.py:527](ebay_bulk_scraper.py:527) | yes |
| [ebay_player_scraper.py:648, 836](ebay_player_scraper.py:648) | yes |
| [ebay_scraper.py:185-198](ebay_scraper.py:185) | **no** |
| [ebay_completed_scraper.py](ebay_completed_scraper.py) | **no** |
| [ebay_pricer.py](ebay_pricer.py) | **no** |
| [ebay_scraper_v2.py](ebay_scraper_v2.py) | **no** |

**JS-side detection** at [ebay_bulk_scraper.py:173, 186-187](ebay_bulk_scraper.py:173):
```javascript
} else if (/best\s*offer|or\s*best/i.test(line)) {
    bestOffer = true;
}
```

**Filter sites** (downstream filters that respect the flag):
- [cross_verify.py:1101-1104](cross_verify.py:1101) — `non_obo_prices = [p for p in price_history if not p.get("best_offer") and p["price"] > 0]` — correct
- [cross_verify.py:1087](cross_verify.py:1087) — propagates `best_offer` into `price_history[]`
- [generate_feed.py:1288, 1319, 1460](generate_feed.py:1288) — surfaces flag in feed
- [generate_feed.py:2094](generate_feed.py:2094) — JS filter `c => !c.best_offer` when "Include OBO" is off

**Finding:** Rule is partially enforced. The "modern" scrapers set the flag; the older scrapers don't, so any rows they wrote to `ebay_comps.json` silently default to `best_offer = falsy` → treated as verified sale prices. This breaks the rule's intent.

### 7.4 Image rule (never use CDN images for display)

**CLAUDE.md:** "NEVER use CDN images for display. Display priority: card_ capture > proof_ image > skip entry entirely."

**Code enforcement** (consistent across the codebase):
- [run_bot.py:805-810](run_bot.py:805) — bot stores cdn as separate `cdn_image` field, *never* appends into `card_images[]`. Comment makes the rule explicit.
- [run_bot.py:962-971](run_bot.py:962) — Gemini ID flow picks first valid `card_` image, falls back to `proof_`, never cdn.
- [generate_feed.py:497-535](generate_feed.py:497) — feed loop filters `proof_` and `cdn_` basenames; falls back to `proof_images` list; skips entry if neither found.
- [generate_feed.py:3580](generate_feed.py:3580), [3680](generate_feed.py:3680), [3752](generate_feed.py:3752) — live captures, pokemon, coin loaders all do the same filter.
- [mazidex/backend/app/services/card_loader.py:35-60](mazidex/backend/app/services/card_loader.py:35) — `valid_image_path()` and `pick_display_image()` both filter `cdn_` and `product_` basenames.
- [mazidex/backend/app/main.py:34-44](mazidex/backend/app/main.py:34) — `SafeImages` static-files mount returns 404 for any basename matching `cdn_*` or `product_*`. **Strongest enforcement** — at HTTP layer.

**Finding:** Rule is consistently enforced. This is the only CLAUDE.md rule where I found no drift.

### 7.5 Banned sellers — schema-drift worst offender for invariant

**CLAUDE.md:** "Banned Sellers: kksportscards, collectiblescloset, tripp_cards. Per-Show Qualification: kkconsignment unbanned 2026-04-27."

**Six hardcoded banned-seller sets across the codebase, none in agreement:**

| Location | Members |
|----------|---------|
| [run_bot.py:1453-1457](run_bot.py:1453) | `{kksportscards, collectiblescloset, tripp_cards}` (3) |
| [bot_manager.py:95-97](bot_manager.py:95) | `{kksportscards, collectiblescloset, tripp_cards}` (3) |
| [generate_feed.py:31](generate_feed.py:31) | `{kkconsignment, kksportscards, collectiblescloset, tripp_cards}` (4) |
| [mazidex/backend/app/config.py:27](mazidex/backend/app/config.py:27) | `{kkconsignment, kksportscards, collectiblescloset, tripp_cards}` (4) |
| [fix_all_photos.py:28](fix_all_photos.py:28) | `{kksportscards, kkconsignment}` (2) |
| [ops/scheduled_show_planner.py:94](ops/scheduled_show_planner.py:94) | `{kksportscards, collectiblescloset, tripp_cards}` (3) |

Plus:
- `sellers.json` has its own `excluded` map + `_meta.banned_excluded` list. Real on-disk `_meta.banned_excluded`: `[kkconsignment, kkconsignement, collectiblescloset, joehollywoodshow, tripp_cards, kksportscards, cardboard47, kkconsigns, krakenhits]` — 9 entries, several aliases.
- [bot_manager.py:172-177](bot_manager.py:172) reads `data.get("banned", [])` from sellers.json and unions it into `banned_from_file`.

**Finding:** `kkconsignment` is banned in generate_feed and the mazidex backend (and fix_all_photos), banned in `_meta.banned_excluded`, but **not banned** in run_bot.py or bot_manager.py — so bots will happily capture from kkconsignment, those captures appear in `whatnot_auctions.json`, and then the feed filters them out on display. This wastes capture budget and disk. CLAUDE.md says kkconsignment was *unbanned* per-show 2026-04-27; the code state doesn't match either the "unbanned" or "fully banned" interpretation.

---

## 8. Schema drift risk

### 8.1 Worst offender: `whatnot_auctions.json`

24+ scripts mutate the master file. No shared schema, no validation step. Field shape varies across rows by age:

- **Pre-WN- comp_id era** (real entries in `whatnot_auctions_old2.json`): use `seller_name` not `seller`, lack `comp_id`, `buyer`, `sold_date`, `sold_time`, `proof_images`, `source`, `capture_quality`.
- **`api_scan.version`** ranges from 2 → 7 across the dataset, with v2 carrying extra fields (`auto_type`, `patch_description`, `rpa`, `grade_label`, `subgrades`, `image_side`, `notes`) that newer writers no longer set.
- **Operational flags** are sprinkled (`_approved`, `_needs_review`, `_remove`, `_update`, `_auction_mismatch`, `_flags`, `_verified`) with no shared owner.
- **`_verified`** is read by [sync_to_supabase.py:54](sync_to_supabase.py:54) but written nowhere — dead field, every record falls through.
- **No type coercion** anywhere. `auction_number` is sometimes a str (`"127"` in [whatnot_auctions_old2.json](whatnot_auctions_old2.json)) and sometimes an int (after Apr 2026 refactor).
- **`img_rate` and `id_rate`** in seller entries use either 0.0-1.0 ratio (newer bot-written) or 0-100 percent (older) depending on script.

The migration plan calls this out explicitly: [POSTGRES_MIGRATION_PLAN.md:51-54](POSTGRES_MIGRATION_PLAN.md:51) names 24 scripts as the surface area to fix.

### 8.2 Second-worst: `sellers.json`

- Bot-written entries have `captures` and `trusted` fields; manually-curated do not.
- Top-level is `{"sellers": [...], "excluded": {...}, "_meta": {...}}` with a wrapping object — but some old code paths accept a bare list too ([bot_manager.py:160](bot_manager.py:160): `sellers = data.get("sellers", []) if isinstance(data, dict) else data`). Both shapes work.
- Banned-seller enforcement diverges in six places (§7.5).

### 8.3 Third-worst: `ebay_comps.json`

Three different writer shapes (§2.2). Only the two newest scrapers (`ebay_bulk_scraper.py`, `ebay_player_scraper.py`) set `best_offer`. The other ~864 K rows have an unknown OBO state.

---

## 9. Findings summary

1. **No type system** — every entity is a bare dict. Only pydantic models in the whole codebase are 3 API response shapes in `mazidex/backend/app/schemas/responses.py`. No TypedDict anywhere.
2. **`_save_to_disk()` doesn't merge** — CLAUDE.md says it merges by comp_id; actually [run_bot.py:618-630](run_bot.py:618) just appends to JSONL. The merge invariant is enforced one layer deeper in `merge_captures.py`, and `feed_server.py:22-28` bypasses it entirely.
3. **Banned-seller list disagrees in six places** — `kkconsignment` banned in feed/mazidex/`_meta`, not banned in bot/manager. CLAUDE.md says "unbanned per-show 2026-04-27"; code doesn't match either reading.
4. **eBay exclusions + OBO flag only enforced in 2 of 6 eBay scrapers** — older scrapers (`ebay_scraper_v2.py`, `ebay_completed_scraper.py`, `ebay_pricer.py`, original `ebay_scraper.py`) don't set `best_offer` and have abbreviated exclusion lists. Their rows pollute `ebay_comps.json`.
5. **`_verified` field is read, never written** — dead key in `sync_to_supabase.py:54`.
6. **`deleted_archive.json`** (57 MB) and **`card_prices.json`** (15 KB) are not referenced in any `*.py` import path — likely orphaned.
7. **CDN-image rule is the one rule that's enforced consistently** — at the bot, the feed, the mazidex backend service layer, and the HTTP static-file mount. All four layers filter.
8. **Caching is one-layered and read-only** — `mazidex/backend/app/cache.py` snapshots all JSON every 5 min. No Redis, no `lru_cache`, no `functools.cache` anywhere.
9. **The "Postgres migration" exists only as a plan document** — 705-line spec, 8 phases, target Neon + R2. The only artifact in code is the `f7174b7 Initial snapshot before Postgres migration` commit. The proposed `mazi_db/` package does not exist.
10. **Supabase is already wired in parallel** — `sync_to_supabase.py` pushes JSON → 3 Supabase tables (`whatnot_auctions`, `market_comps`, `sellers`), triggered by `qc_manager.py`. **None of the reads consult Supabase.** This is separate from the Neon migration plan.
