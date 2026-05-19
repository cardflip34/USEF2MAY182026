# 14 — Tech debt

## 1. TODO / FIXME / HACK / XXX comments

`grep -rn -E "\b(TODO|FIXME|HACK|XXX)\b" --include="*.py" --include="*.sh"` (word-bounded; excludes `.git`, `venv`):

| File:line | Comment |
|-----------|---------|
| `sync_to_supabase.py:81` | `"card_image_url": None,  # TODO: fill after image upload` |
| `run_category_tests.sh:18` | `# TODO: extend auto-hunt to scan whatnot.com/category/{watches,sneakers,...}` |

**Only 2 real TODOs in the entire codebase.** The looser regex (no word-boundaries) caught a few more, but those were false positives — `$X,XXX`, `WN-XXX` placeholder strings, and `Sudden Death Singles #XXX $YY` matches from OCR-format docstrings.

No `FIXME` or `HACK` markers found anywhere. The codebase doesn't track tech debt inline — it tracks it in `BACKLOG.md` and `NEW_ISSUES.md` instead.

## 2. God files (LOC ranked, top 10)

`find . -name "*.py" -not -path '*/venv/*' -exec wc -l {} + | sort -rn`:

| LOC | File | Role | `def` count |
|-----|------|------|-------------|
| 4364 | `chrome_optic_parallel_reference.py` | Static reference data — Topps Chrome / Donruss Optic parallel tiers 2020-2025 | 10 |
| 4223 | `prizm_parallel_reference.py` | Static reference data — Panini Prizm parallel tiers | 6 |
| 3970 | `generate_feed.py` | Build sold-comps HTML feed (huge embedded JS/CSS for filter/sort UI) | 26 |
| 2830 | `run_bot.py` | `DOMBot` class — live Whatnot DOM capture loop, all behavior in one class | 40 |
| 2740 | `master_bot.py` | Legacy OCR + screen-grab bot (predecessor to `run_bot.py`) | 54 |
| 1820 | `insert_grading_reference.py` | Static reference data — grading insert lookups | 5 |
| 1701 | `smart_capture.py` | Video-frame proof+card capture engine, Gemini bounding-box cropping | 36 |
| 1504 | `cross_verify.py` | `CrossVerifier` class — match Whatnot identifications vs eBay comp database | 17 |
| 1184 | `whatnot_browser.py` | Playwright-based DOM extraction wrapper | 23 |
| 1176 | `price_sanity_check.py` | Tiered price-anomaly flagging vs historical comps | 15 |

The top two are essentially Python dicts of reference data — not logic god files. The other eight are real god files. `run_bot.py` and `master_bot.py` together contain 5,570 lines and 94 functions for nearly the same concern (Whatnot capture); `master_bot.py` is the legacy OCR pipeline still in the tree.

The seven `ebay_*` scrapers add up to 3,451 LOC of partially-duplicated logic (see §3).

## 3. Duplicated logic

### "save JSON file"

The atomic-write pattern exists once (`merge_captures.py:59 atomic_json_write` — tempfile + `os.replace`). Everywhere else uses bare `with open(path, "w") as f: json.dump(...)`:

- `run_bot.py:404` writes `active_bots.json` non-atomically
- `run_bot.py:437` writes `fleet_claims.json` non-atomically
- `run_bot.py:1086, 1855, 1915, 1959` writes `sellers.json` (uses `fcntl` flock for serialization, but no temp+rename — partial-write corruption is still possible on crash)
- 68 files use `json.dump(` — only `merge_captures.py` uses atomic write

A separate JSONL write-ahead log path exists in `run_bot.py:618 _save_to_disk`:

```python
def _save_to_disk(self):
    """Write updated record to JSONL (for ID updates, removals, etc.).
    Writes a special update line that merge_captures.py applies to master JSON."""
    try:
        if self.auctions_data:
            entry = self.auctions_data[-1]
            entry["_update"] = True  # tells merge to update, not add
            self._append_to_jsonl(entry)
            entry.pop("_update", None)
```

This is a different concurrency strategy than the rest of the codebase. The bot writes JSONL events; a separate process merges them. Most other tools write the master JSON directly.

### eBay scrapers (7 files)

| File | LOC | Mode |
|------|-----|------|
| `ebay_bulk_scraper.py` | 731 | Click-paginate sold listings, subdivide by price range |
| `ebay_player_scraper.py` | 1055 | Per-player graded comps; "Reuses dedup + exclusion logic from `ebay_bulk_scraper.py`" (per docstring L9) |
| `ebay_scraper_v2.py` | 717 | Match Whatnot cards on eBay via Playwright |
| `ebay_scraper.py` | 337 | Older version |
| `ebay_completed_scraper.py` | 195 | Uses Selenium, not Playwright |
| `ebay_pricer.py` | 189 | Pricing utility |
| `ebay_image_grabber.py` | 227 | Image-only utility |

Title-exclusion lists (lots, bundles, sealed, repacks — see CLAUDE.md "eBay Scraper Title Exclusions") are re-implemented in multiple of these files, not centralized.

### Selenium / Playwright driver init

`p.chromium.launch(...)` appears in **51 places across 36 files** with no shared factory. Each scraper repeats the same `headless=True, args=['--disable-blink-features=AutomationControlled']` boilerplate. Examples:

- `lelands_scraper.py:300, :376`
- `pristine_scraper.py:548, :659`
- `scp_scraper.py:334, :410`
- `alt_scraper.py:427, :512`
- `myslabs_scraper.py:436, :520`
- `130point_scraper.py:532, :660`
- `dom_recon.py:208`, `fanatics_scraper.py:362`, `memorylane_scraper.py:178`, `scrub_2026_backfill.py:367`, `bot_manager_ebay_live.py:124`, `run_bot_fanatics.py:105`, `run_bot_ebay_live.py:103`

One legacy file (`ebay_completed_scraper.py:1-19`) still imports `selenium.webdriver.Chrome` instead of Playwright — the only Selenium holdout.

## 4. Magic numbers / hardcoded URLs

- `grep -c "https://"` across .py files → **147** hits.
- `master_bot.py` is dense with magic crop ratios (assumes 1440x900 viewport):
  - L464: `max_x2 = int(w * 0.72)  # Chat panel starts ~72% from left`
  - L491-496: `Stream left edge: x=740 → 0.257, right edge: x=2060 → 0.715`
  - L570: `"generationConfig": {"temperature": 0.0, "maxOutputTokens": 60}` (inline Gemini config)
  - L715, 720, 731, 734, 742, 747, 748, 760, 767 — more crop ratios
- `recrop_cards.py:146`: `if cw * ch > w * h * 0.95:` (95% area threshold for a bad crop)
- `whatnot_chat.py:25`: `_POST_PROBABILITY = float(os.environ.get("CHAT_PROB", "0.70"))` (env-backed, OK)

Cross-ref with `11-config`: most scraper URLs (eBay search, Whatnot category feeds with base64 tag-node IDs) are inlined as Python constants. `ops/scheduled_show_planner.py:53-74` does define `CATEGORY_URLS` as a module constant, which is the cleanest pattern in the repo.

## 5. Dead / commented-out code

- `grep "^[[:space:]]*#.*def "` finds **zero commented-out function defs**.
- The two largest files (`chrome_optic_parallel_reference.py`, `prizm_parallel_reference.py`) are reference dicts — not dead code, but big static data.
- `master_bot.py` (2740 LOC) is **legacy code coexisting with `run_bot.py`** — the OCR pipeline that the Playwright DOM bot replaced. Per `whatnot_browser.py:1-15` docstring, this approach was abandoned. No deletion has happened.
- `prototype_video_bot.py` (16971 bytes) — name suggests prototype, still in the tree.

## 6. Anti-patterns

### Bare `except:`

49 instances across 19+ files. Top offenders (`grep -c "^[[:space:]]*except[[:space:]]*:"`):

| File | Count |
|------|-------|
| `run_bot_fanatics.py` | 7 |
| `run_bot_ebay_live.py` | 6 |
| `bot_manager_ebay_live.py` | 4 |
| `cleanup_data.py` | 4 |
| `bot_manager_fanatics.py` | 4 |
| `fix_all_photos.py` | 1 |
| `ebay_image_grabber.py` | 2 (`except: pass` one-liners on L120, L123) |

The Fanatics/eBay-live variants of `run_bot` and `bot_manager` appear to be cloned from the Whatnot versions and were never tightened.

### `except Exception: pass`

~390 line-pair instances across the codebase. Top per-file counts of `except Exception:`:

| File | Count |
|------|-------|
| `run_bot.py` | 27 |
| `whatnot_browser.py` | 11 |
| `prototype_video_bot.py` | 9 |
| `heritage_scraper.py` | 8 |
| `bot_manager.py` | 8 |
| `myslabs_scraper.py` | 7 |
| `alt_scraper.py` | 7 |
| `smart_capture.py` | 6 |
| `ebay_bulk_scraper.py` | 6 |

Many follow the `try: ... except Exception: pass  # don't crash bot over X` pattern (e.g. `run_bot.py:438-439`). For a long-running scraper this is intentional resilience, but it makes diagnosing real failures painful.

### `print()` as logging

- **88/88 .py files** use `print()` (every Python file).
- Zero `import logging` statements anywhere.
- Tagged-prefix convention everywhere: `[DATA]`, `[GEMINI]`, `[HUNT]`, `[STAGGER]`, `[SIGNAL]` — human-readable for `tail -f` but unparseable.
- `bot_manager.py:142` rolls its own logger using emoji prefixes:

  ```python
  def log(msg, level="INFO"):
      ts = datetime.now().strftime("%H:%M:%S")
      prefix = {"INFO": "  ", "LAUNCH": "🟢", "KILL": "🔴", "SCAN": "🔍",
                "CMD": "⚡", "WARN": "⚠️ ", "FOUND": "📡", "SKIP": "  ⤷"}
      print(f"[{ts}] {prefix.get(level, '  ')} {msg}", flush=True)
  ```
- `mazidex/backend/app/main.py:14` uses `print()` in production FastAPI startup.

### Global mutable state

`global` keyword used in 3 places (`grep -rn "^global \|^    global "`):

- `generate_feed.py:1267: global _KNOWN_PLAYERS_LOWER` (lazy player-name cache)
- `run_bot.py:2789: global MAX_BOTS` (runtime adjustment of cap)
- `mazidex/backend/app/cache.py:38: global _snapshot` (intentional atomic-swap snapshot — documented pattern)

The backend's pattern is deliberate. The other two are bot/feed runtime tunables.

### Sleep-driven loops

`time.sleep()` called **294 times** across the codebase. Bot loops poll on intervals (1-3s), scrapers wait for page loads (5-15s). Bot-fleet logic depends on staggered sleeps to avoid simultaneous hits to the same Whatnot seller (`run_bot.py:2208` `stagger = random.uniform(0, 15)`).
