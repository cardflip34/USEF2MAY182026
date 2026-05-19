# Raw frontend audit notes — sweet-chaum-4bfc65

Working notes captured during the frontend audit. Cleaned-up output in `research/03-frontend.md`.

## Discovery commands run

1. Recursive search for typical frontend assets:
   ```
   find . -type f \( -name "*.html" -o -name "*.css" -o -name "*.js" -o -name "*.jsx" -o -name "*.tsx" -o -name "*.ts" -o -name "*.vue" -o -name "*.svelte" -o -name "*.mjs" -o -name "package.json" -o -name "tsconfig.json" -o -name "vite.config*" -o -name "webpack.config*" -o -name "rollup.config*" -o -name "*.scss" \)
   ```
   Result: **zero matches** outside `.claude/`. No node_modules. No package.json. No TypeScript. No bundler.

2. Top-level directory enumeration:
   - `./` (Python flat layout)
   - `mazidex/backend/app/{routers,schemas,services}` — FastAPI JSON API
   - `tools/` (Swift OCR helper, py validator)
   - `scripts/` (Python + bash housekeeping)
   - `ops/` (one Python script)
   - `research/` (this audit)

3. Python files that emit HTML (grep `<html|<!DOCTYPE|<style|<body`):
   - `generate_feed.py` (174 KB / 3970 lines) — the main feed renderer
   - `scrape_schedules.py` (237 lines) — generates `morning_report.html`

## generate_feed.py structure — line index

Top-level callables, in file order (from `grep -n "^def \|^class \|^async def "`):

| Line | Symbol | Role |
|------|--------|------|
| 33 | `_valid_image(path)` | File-exists + >1KB check |
| 42 | `detect_category(title, search_query, sport)` | Keyword categorizer (pokemon/yugioh/veefriends/watches/coins/sports) |
| 119 | `build_title_ebay_style(player, year, brand, ...)` | Stitches eBay-style listing title from card fields |
| 183 | `_build_ebay_image_map()` | Indexes `ebay_comps.json` by search query for image cross-ref |
| 207 | `_pick_best_ebay_image(query_results, query, card_set, ...)` | Scores eBay matches (card_set +3, parallel weight, etc) |
| 300 | `load_cards()` | Loads `whatnot_auctions.json` → 660+ line transformer to render-ready dicts |
| 668 | `load_generic_comps(filepath, source_name, badge_prefix)` | Generic loader for Goldin/Heritage/COMC/etc |
| 733 | `load_ebay_comps()` | eBay-specific loader; honors title exclusions |
| 990 | `_parse_grade(grade_str)` | Splits e.g. "PSA 10" into (company, num) |
| 1059 | `_norm_insert(text)` | Normalize "insert" field for dedup |
| 1074 | `_norm_set(set_name)` | Normalize set name for dedup |
| 1099 | `_norm_parallel(parallel)` | Normalize parallel |
| 1109 | `_norm_player(name)` | Normalize player name |
| 1121 | `_norm_grade_co(co)` | Normalize PSA/BGS/CGC |
| 1128 | `_norm_grade_num(num)` | Normalize grade number |
| 1135 | `_norm_year(year_str)` | Normalize year |
| 1143 | `_parse_title_fields(title)` | Regex-extract player/year/brand/set/parallel from title |
| 1209 | `_extract_year_brand(title)` | Simpler year+brand extractor |
| 1228 | `load_player_comp_index()` | Loads `player_comps.json` keyed by player |
| 1337 | `generate_html(cards, extra_cards, ...)` | **The mega-function — ~2200 lines of template + JS** |
| 3546 | `main()` | Arg parse, kick off load_* + generate_html + write file |

So `generate_html()` ≈ lines 1337–3543 = **~2206 lines of f-string template**. The rest of the file (~1700 lines) is data shaping.

## generate_html() internal landmarks

| Line | Content |
|------|---------|
| 1477 | `html = f'''<!DOCTYPE html>` — start of the giant f-string |
| 1486–1487 | External CDN scripts: `chart.js@4.4.0`, `chartjs-adapter-date-fns` |
| 1489 | `<style>` start |
| 1490 | `:root` CSS custom properties — design tokens (`--bg`, `--surface`, `--text`, `--blue`) |
| 1887 | `</style>` |
| 1889 | `<body>` start |
| 1890–1934 | Header: M-A-Z-I logo, stats bar (db count, eBay value/avg, daily high), 6 source tabs |
| 1935–1938 | Search bar (`searchCards`) |
| 1940–1950 | "2026 Sales Tracked" gradient stat strip |
| 1951–1968 | Filter pills row: All / Sports / Pokemon / Yu-Gi-Oh / Coins / Watches / Sneakers / Purses / VeeFriends / Whatnot Live + Slabs/Rookies/Autos/Review + **OBO toggle** |
| 1970–1979 | Review action bar (rescan / flag / delete / clear) — visible when checkboxes selected |
| 1982–1986 | Recent activity ticker |
| 1987–1995 | Sort dropdown (Newest / Price desc / Price asc / Oldest) |
| 1996 | `<div class="feed" id="feed"></div>` — main rendered grid |
| 1997–2000 | Load more button |
| 2002–2012 | Daily High overlay modal |
| 2015–2064 | Card detail modal: photos, title, tags, price/trend, chart wrap, grade comparison table, news (Google News RSS), meta |
| 2066 | `<script>` start |
| 2069–2070 | `let CARDS = {cards_json}; let PC = {pc_json};` — full dataset embedded inline |
| 2076 | `let showOBO = false;` |
| 2084 | `function toggleOBO(checked)` |
| 2089–2270 | `getFiltered()` — OBO + source + category + search + sub-filter + sort + dedup |
| 2272–2278 | `resetAndRender()` |
| 2351–2472 | `renderCards(filteredCards)` — string-builds card grid (image, tags, OBO badge, price, seller, date, eBay link) |
| 2474–2511 | `approveCard(compId, btn)` — POSTs to `feed_server.py` |
| 2550 | `openCardModal(idx)` |
| 2792 | `_normCardKey(c, withGrade)` |
| 2807 | `_collectComps(c, withGrade)` — exact-card comp collector (excludes `best_offer`) |
| 2859 | `_parseDate`, `_gradeLabel`, `_filterByMonths`, `_trendLine`, `_withAlpha` — chart helpers |
| 2918 | `buildAndRenderChart(c)` |
| 2959 | `renderGradeComparison(c)` — grade ladder table |
| 3043 | `_tagOutliers(points)` — flags outliers using median ratio |
| 3062 | `_detectBimodal(points, anchorPrice)` — flag suspected wrong-card matches via price clustering |
| 3092 | `_flagSuspectedMismatch(compId, reason)` — auto-POST to `/review_action` |
| 3107 | `_redrawChart()` |
| 3313 | `showCompDetailPopup(meta)` |
| 3356 | `loadPlayerNews(player)` — fetches via rss2json |
| 3394 | `_renderNews(items)` |
| 3422 | `reviewToggle`, `reviewUpdateBar`, `reviewClearAll`, `reviewToast` |
| 3444 | `reviewAction(action)` — POST `/review_action` to review_server.py |
| 3498 | `renderActivityTicker()` |
| 3540 | `</script>` end |
| 3542 | `</html>` |

## Image source rules — verification

CLAUDE.md says: NEVER use CDN images for display; priority `card_` > `proof_` > skip.

In `generate_feed.py`:

- `load_cards()` block at L497–536 (main path):
  ```python
  for img in imgs:
      ...
      basename = os.path.basename(img).lower()
      if basename.startswith("proof_") or basename.startswith("cdn_"):
          continue       # skip CDN and proof in first pass
      if "_back_" in basename and not back_img:
          back_img = img
      elif not front_img:
          front_img = img
  ...
  # Fallback: if no card_ image, use proof image (NEVER CDN — seller marketing artwork)
  if not front_img:
      for img in imgs:
          ...
          if os.path.basename(img).lower().startswith("cdn_"):
              continue  # CDN images are NOT the card being sold
          front_img = img
          break
  # Last resort: check proof_images list
  if not front_img:
      for pi in a.get("proof_images", []):
          if os.path.exists(pi):
              front_img = pi
              break
  ```
- Live captures block at L3577–3590 enforces the same rule:
  ```python
  for img in imgs:
      if _valid_image(img) and not os.path.basename(img).lower().startswith(("proof_", "cdn_")):
          front = img
          break
  # Fallback: use proof image if no card capture
  if not front:
      for img in (e.get("proof_images") or []):
          ...
  ```
- Pokemon block L3679–3683 and coin block L3751–3755 reuse the same pattern.
- L645 stores `product_image_url` into `product_img` but it's NOT used as display (only stored alongside).
- `has_card_capture` flag at L566 explicitly excludes both `cdn_` and `proof_` for flagging logic.

**Verdict: CDN exclusion is enforced everywhere a display image is selected.**

The FastAPI `SafeImages` static-files mount at `mazidex/backend/app/main.py:34-40` is the second layer of defense — even if a CDN path leaked through, the API returns 404:
```python
class SafeImages(StaticFiles):
    async def get_response(self, path, scope):
        base = os.path.basename(path).lower()
        if base.startswith(("cdn_", "product_")):
            from starlette.responses import Response
            return Response(status_code=404)
        return await super().get_response(path, scope)
```

## OBO handling — verification

CLAUDE.md says: ALWAYS flag with `best_offer: true/false`; exclude from price averages by default; orange "OBO" badge.

- L1288, L1319, L1460: `best_offer` field set on every card record / slim card.
- L1560–1563: CSS for `.obo-toggle`, `.obo-label`, `.obo-info`.
- L1967: HTML checkbox + tooltip explaining OBO meaning.
- L2076: `let showOBO = false;` (default-excluded).
- L2084: `toggleOBO(checked)` flips state.
- L2093–2094: Source filter explicitly excludes OBO unless toggle on.
- L2130: Search filter also respects OBO.
- L2409: `'<span class="tag" style="background:rgba(255,149,0,0.12);color:#ff9500">OBO</span>'` — orange badge.
- L2616, L2620, L2814, L2971: comp-collector functions exclude `best_offer: true` from price stats / charts.

**Verdict: OBO rule fully enforced; orange badge present.**

## Banned sellers — verification

L31:
```python
BANNED_SELLERS = {"kkconsignment", "kksportscards", "collectiblescloset", "tripp_cards"}
```

Note: `kkconsignment` is in the in-code set, but CLAUDE.md memory says "kkconsignment: unbanned 2026-04-27, judged per-show" (Per-Show Qualification rule). **Drift between code and policy.** Out of audit scope but flagged.

## Templating approach

f-string with `{{ }}` to escape braces for the inner JS/CSS. One single ~2200-line f-string inside `generate_html()`. No Jinja2, no template engine. Some smaller f-strings nested for image data URIs.

## CSS approach

- Inline `<style>` block, lines 1489–1887 (~400 lines).
- Design tokens via CSS custom properties at L1490 (`:root` block: `--bg`, `--surface`, `--text`, `--blue`, etc.).
- Dark theme: `--bg: #0a0a0a`, `--text: #e5e5e5`.
- External dep: Google Fonts (Inter family, L1485).
- No SCSS, no Tailwind, no PostCSS.

## JS approach

- Inline `<script>` block, lines 2066–3540 (~1475 lines).
- 50+ top-level `function`s. No modules, no classes (one `cmChart` global var pattern).
- Data embedded inline as JSON at script start: `let CARDS = {cards_json}; let PC = {pc_json};`
- External CDN scripts:
  - `chart.js@4.4.0` for sales-history line charts
  - `chartjs-adapter-date-fns` for date axis
- Fetches:
  - `POST /approve` and `POST /delete` to `feed_server.py` on port 8787
  - `POST /review_action` to `review_server.py` on port 8080
  - Google News via `api.rss2json.com` (player news in modal)
- `localStorage` use:
  - `mazi_approved` — list of approved comp_ids
  - `mazi_suspected_mismatch` — auto-flagged cards from bimodal detection
- Client-side state (CARDS array transformations, dedup, filtering, sort, paginate).

## Other HTML producers

### scrape_schedules.py — morning_report.html
- Single function `render_html(rows)` at L149.
- One-shot inline f-string at L175: `f"<!DOCTYPE html><html><head>...<style>{css}</style></head><body>{body}</body></html>"`.
- 3 sections: Auto-Approved (green), Needs Review (orange), Auto-Skipped (gray).
- Auto-refresh meta tag every 300s.
- Very simple: just tables. Not a "feed" UI.

### Other "feeds" that are NOT HTML
- `live_feed.py` — ANSI terminal ticker.
- `live_ticker.py` — ANSI terminal ticker (tails SSH log).
- `export_feed.py` — SQLite/JSON/CSV exports, no HTML.

## "Servers" inventory

- `feed_server.py` (108 lines) — stdlib `http.server`; approve/delete/status endpoints on :8787, writes back to `whatnot_auctions.json`. No HTML.
- `review_server.py` (108 lines) — stdlib `http.server.SimpleHTTPRequestHandler` extension; serves static files (the generated HTML feed) on :8080 + POST `/review_action` appends to `/tmp/mazi_review_actions.jsonl`. Replacement for `python -m http.server`. No HTML rendering.
- `mazidex/backend/` — FastAPI on (port via uvicorn); JSON-only API. Single router `/api/stats`. `/api/health`. Static mount `/images` with CDN-blocking wrapper. **No HTML, no templates.**

## Build tooling

None.

- No `package.json` in repo root or under `mazidex/` or any other production location.
- No `tsconfig.json`, `vite.config.*`, `webpack.config.*`, `rollup.config.*`.
- No node_modules anywhere outside `.claude/`.
- No CSS preprocessor configs (`.scss`/`.sass`/`postcss.config.*`).

## Sub-responsibility seams in generate_feed.py

If refactoring, natural module boundaries:

1. **Loaders module** (~1300 lines):
   - `load_cards()` → `load_whatnot.py`
   - `load_ebay_comps()`, `load_generic_comps()` → `load_external.py`
   - `load_player_comp_index()` → `load_player_comps.py`
   - The live/pokemon/coin merge blocks in `main()` (L3558–3806) should join the whatnot loader.

2. **Normalizers** (~250 lines, L990–1227):
   - `_parse_grade`, `_norm_*`, `_parse_title_fields`, `_extract_year_brand`.
   - Pure functions, no I/O. Easy unit-testable extraction.

3. **Image selection** (~50 lines scattered):
   - The `card_ > proof_ > skip` rule appears in **5+ places**. DRY violation. Extract `pick_display_image(entry)`.

4. **Title builder** (~60 lines):
   - `build_title_ebay_style()` is already a clean function.

5. **eBay image matching** (~100 lines):
   - `_build_ebay_image_map()` + `_pick_best_ebay_image()`. Already cleanly separated.

6. **Category detection** (~50 lines):
   - `detect_category()` is its own function. Could move to a `categorize.py`.

7. **HTML template** (~2200 lines = the bulk):
   - The `generate_html()` function is the biggest violation. Sub-seams:
     - **CSS block** (L1489–1887, ~400 lines) → `templates/feed.css` literal string.
     - **Body skeleton** (header, tabs, filters, sort, modals) (L1889–2065, ~175 lines) → `templates/feed_body.html`.
     - **JS payload** (L2066–3540, ~1475 lines) → could split into:
       - filter/render core (`getFiltered`, `renderCards`, pagination)
       - modal + chart (Chart.js wiring, grade comparison, news)
       - review actions (approve/delete/flag/rescan POSTs)
       - activity ticker
     - **Stats computation prelude** (L1337–1476) → keep in Python; this is where Python computes `count_2026`, `volume_2026_str`, `slim_cards`.

A reasonable target: shrink `generate_feed.py` to a ~400-line orchestrator that imports `loaders/`, `normalize/`, `image_select.py`, `templates/` (containing the HTML/CSS/JS pieces).

## Render output

`OUTPUT_FILE = "sold_comps_feed.html"` (L101) is written at L3948–3949 by `main()`. **The file is NOT checked into the repo** (verified — `ls *.html` returns nothing at repo root). It's a build artifact regenerated on each run.

Size print at L3951 (`size_kb` from `os.path.getsize`) — operators see it on every run.

## Out-of-scope but worth noting

Per CLAUDE.md MEMORY.md:
- **MaziDex Ops Dashboard** at `100.111.48.86:8765`, source on M4 at `~/mazidex-dashboard/` — **not in this repo**.
- **MAZI Public Site** at `100.111.48.86:9009`, source on M4 at `~/mazi-ui-prototype/` — **not in this repo**.

The `mazidex/backend/` directory IS in this repo and is the API layer presumably consumed by one of those external UIs (most likely the public site). It serves no HTML itself.

## Open questions

- Is `mazidex/backend/` consumed by `~/mazi-ui-prototype/` (M4)? Probably yes given names + memory notes — verify with that repo when auditing it.
- The CARDS array is embedded inline in HTML — for 1M-scale claims, what's the actual file size of `sold_comps_feed.html`? `--lite` flag caps eBay at 10K but everything else stays. L3951 prints the size on each run; would need a runtime measurement.
- `kkconsignment` is hard-coded as banned at L31 of generate_feed.py but memory says it was unbanned 2026-04-27. Code drift, not frontend issue, but flagged.
- `feed_server.py` and `review_server.py` overlap: both write side-effects from the feed. `feed_server.py` writes directly to `whatnot_auctions.json`; `review_server.py` queues actions to a jsonl. Unclear which is canonical or whether both run simultaneously.
