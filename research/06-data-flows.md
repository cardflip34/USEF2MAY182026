# 06 — Data flows

Three end-to-end flows traced with file:line citations. All paths absolute to the worktree root.

---

## Flow 1: Live capture — Whatnot stream → bot → image saved → JSON entry

### 1.1 Manager spawns bot

[bot_manager.py:608-640](bot_manager.py:608) — `launch_bot(url, category)` after a scan loop discovers a live stream.

```python
cmd = ["python3", "-u", os.path.join(SCRIPT_DIR, "run_bot.py")]
if not is_mini():
    cmd.append("--headless")
cmd.extend(["--managed", url])
if category:
    cmd.extend(["--category", category])
proc = subprocess.Popen(cmd, stdout=lf, stderr=subprocess.STDOUT, cwd=SCRIPT_DIR, env=env)
```

- Reads: `sellers.json`, `coin_sellers.json`, Whatnot category pages via the manager's own Playwright session ([bot_manager.py:374](bot_manager.py:374)).
- Writes: child PID into `active_bots.json`, log line to `logs/mgr_*.log`.
- Transformation: stream score → priority queue ([bot_manager.py:468-561](bot_manager.py:468) `rank_show` via shared logic).

### 1.2 Bot opens browser + navigates

[run_bot.py:2213-2216](run_bot.py:2213) and [whatnot_browser.py:104-138](whatnot_browser.py:104) — `WhatnotBrowser.start()` then `navigate_to_stream(url)`.

```python
self.browser = self.playwright.chromium.launch(headless=headless, args=[...])
self.context = self.browser.new_context(viewport={'width':1440,'height':900},
                                        device_scale_factor=2, user_agent=...)
if os.path.exists(self.cookie_file):
    self.context.add_cookies(json.load(open(self.cookie_file)))
self.page = self.context.new_page()
self.page.on("websocket", self._handle_websocket)
```

- Reads: `browser_state/whatnot_cookies.json` (auth state), `whatnot_selectors.json` if present.
- Writes: refreshed cookies after navigation ([whatnot_browser.py:174](whatnot_browser.py:174)).
- Transformation: Playwright Chromium becomes the bot's eyes; `device_scale_factor=2` doubles capture resolution.

### 1.3 Bot reads auction overlay from DOM

[run_bot.py:_run_loop → whatnot_browser.read_auction_data():319-358](whatnot_browser.py:319).

```python
raw = self.page.evaluate(self._build_extraction_js())
# JS searches the page for price/timer/auction#/seller/buyer/status by regex+DOM walk
return self._parse_raw_data(raw)
```

- Reads: live DOM (`page.evaluate` is one round-trip, ~50-100 ms).
- Writes: nothing yet — returns dict of `{seller, price, auction_number, timer_seconds, bid_count, buyer, status}`.
- WebSocket frames are simultaneously buffered into `self._ws_messages` ([whatnot_browser.py:145-160](whatnot_browser.py:145)) but **not used** by the primary path — diagnostic only.

### 1.4 Bot captures video frames into smart-capture buffer

[run_bot.py:2118-2150](run_bot.py:2118) — every `CAPTURE_INTERVAL` and on new-auction transitions.

```python
video_frame = self.browser.capture_video_frame()        # whatnot_browser.py:800
if self.smart_capture.capture_active:
    result = self.smart_capture.add_frame(video_frame, proof_frame, phase=phase)
```

[whatnot_browser.py:800-856](whatnot_browser.py:800) screenshots the `<video>` element (or `LivePlayer` container, or viewport crop). [smart_capture.py:143-265](smart_capture.py:143) appends frames to `video_buffer` / `proof_buffer` with sharpness + auction-number tags.

- Reads: live `<video>` pixels.
- Writes: in-memory frame buffers; no disk yet.
- Transformation: tagged with `auction_number` so fast-scrolling sellers (nukes) don't bleed frames across auctions ([smart_capture.py:829-844](smart_capture.py:829)).

### 1.5 When auction settles, bot picks best frames + saves images

[run_bot.py:767-810](run_bot.py:767) calls [smart_capture.py:816-901](smart_capture.py:816) `process_auction(auction_num, save_dir, skip_back)`.

```python
# whatnot_browser proof + sharpness select
proof_frame = self.select_best_proof()
proof_cropped = proof_frame[:int(ph * 0.91), :]    # trim bid bar
self._save_jpg(proof_path, proof_cropped)
# OCR verify auction # on proof image — fall back to other proofs if mismatch
ocr_num = self._ocr_verify_auction_number(proof_path)
```

- Reads: the in-memory frame buffer; uses macOS `tools/ocr_verify` for OCR if available.
- Writes: `whatnot_cards/proof_<auction>_<ts>.jpg`, `whatnot_cards/card_<auction>_front_<ts>.jpg`, optionally `card_<auction>_back_<ts>.jpg`.
- Then [run_bot.py:789-803](run_bot.py:789) one-call Gemini "is this a card?" check ([run_bot.py:1163-1201](run_bot.py:1163) `_gemini_is_card`) → deletes the front image if `no`.
- Optional CDN download ([run_bot.py:808-810, 1090-1131](run_bot.py:808)) writes `cdn_<auction>_<ts>.jpg` purely as reference (never used for ID or display).

### 1.6 Bot builds entry, appends to per-PID JSONL

[run_bot.py:837-882](run_bot.py:837) — builds the auction dict with machine-prefixed `comp_id`.

```python
import socket
_prefix = "MN" if "mini" in socket.gethostname().lower() else "MC"
comp_id = f"{_prefix}-{max_id + 1}"
entry = {
    "comp_id": comp_id, "auction_number": auction_num, "sold_price": sold_price,
    "seller": seller, "buyer": buyer, "timestamp": datetime.now().isoformat(),
    "sold_date": ..., "sold_time": ..., "card_images": card_paths,
    "proof_images": proof_paths, "cdn_image": cdn_path, "image_count": ...,
    "auction_type": dom_atype, "source": "dom_bot_v2",
    "capture_quality": {"price_detected": ..., "method": "playwright_dom_v2"}, ...
}
```

Then [run_bot.py:578-616](run_bot.py:578) writes:

```python
def _save_auction(self, entry):
    self.auctions_data.append(entry)
    self._append_to_jsonl(entry)

def _append_to_jsonl(self, entry):
    jsonl_path = self._get_jsonl_path()       # captures/bot_<pid>.jsonl
    line = json.dumps(entry, default=str)
    with open(jsonl_path, "a") as f:
        f.write(line + "\n")
```

- Reads: `whatnot_auctions.json` (once at bot startup, [run_bot.py:560-576](run_bot.py:560)) to seed `max_id`.
- Writes: `captures/bot_<pid>.jsonl` — **append-only, no read-modify-write, no lock**.
- Transformation: machine prefix (`MC-`/`MN-`) + monotonically increasing `comp_id` to avoid cross-machine collisions.

### 1.7 Inline Gemini ID (opt-in, background thread)

[run_bot.py:963-986](run_bot.py:963) — only for `auction_type == "single"`, only if `MAZI_INLINE_GEMINI` env var set ([run_bot.py:53-55](run_bot.py:53)).

```python
if self.gemini_client and dom_atype == "single":
    real_card_imgs = [p for p in card_paths if "card_" in os.path.basename(p)]
    id_img = real_card_imgs[0] if real_card_imgs else proof_paths[0]
    thread = threading.Thread(target=self._identify_card_inline,
                              args=(entry, id_img), daemon=True)
    thread.start()
```

[run_bot.py:1203-1258](run_bot.py:1203) does `client.models.generate_content(model="gemini-2.5-flash", ...)` with `CARD_ID_PROMPT`, parses JSON, runs `validate_card_id`, then writes back:

```python
entry["card_ocr"] = build_card_ocr(card_info)
entry["api_scan"] = build_api_scan(card_info, provider="gemini_inline")
entry["auction_type"] = card_info.get("auction_type", "single")
self._save_to_disk()      # appends `_update`-flagged record to same JSONL
```

- Reads: card image file as base64.
- Writes: same `captures/bot_<pid>.jsonl` with an `_update`-flagged record ([run_bot.py:618-630](run_bot.py:618)).

### 1.8 Cron merger consolidates JSONL → master JSON

Cron line in [crontab.mazidex](crontab.mazidex): `*/2 * * * * python3 merge_captures.py`.

[merge_captures.py:108-188](merge_captures.py:108):

```python
master = json.load(open(MASTER_FILE))
cid_map = {e.get("comp_id"): i for i,e in enumerate(master)}
auction_keys = {(str(an), seller.lower(), date) for ... in master}
for record in records:
    if record.get("_remove"): remove_cids.add(record["comp_id"]); continue
    if record.get("_update"):  # merge id fields into existing entry
        for key in ("api_scan","card_ocr","sport","auction_type", ...):
            if record.get(key): master[cid_map[cid]][key] = record[key]
        continue
    if (str(an), seller, date) in auction_keys: continue   # dedup
    master.append(record); added += 1
atomic_json_write(MASTER_FILE, master)    # temp + os.replace
truncate_processed_files(files)            # only after successful write
```

- Reads: every `captures/bot_*.jsonl`, current `whatnot_auctions.json`.
- Writes: new `whatnot_auctions.json` via temp-file + `os.replace` ([merge_captures.py:59-72](merge_captures.py:59)).
- Transformation: dedup by `comp_id` AND `(auction_number, seller, sold_date)`; apply `_update` field-merge; apply `_remove`. Single-writer guaranteed by file lock at [merge_captures.py:36-49](merge_captures.py:36).

**Pipeline endpoint**: `whatnot_auctions.json` now has a new entry. The 2.7 GB file is fully rewritten — this is the failure mode the Postgres plan addresses ([POSTGRES_MIGRATION_PLAN.md:62](POSTGRES_MIGRATION_PLAN.md:62)).

---

## Flow 2: Identify + scrub — image → Gemini → identified → cross-verified → final

This flow has multiple entry points. I trace the **nightly** version: `batch_identify.py` → `scrub_data.py` → `cross_verify.py`.

### 2.1 Batch identify unscanned entries

CLI entry: `python3 batch_identify.py` (ad-hoc; not in cron). [batch_identify.py:82-104](batch_identify.py:82):

```python
data = json.load(open(AUCTIONS_FILE))     # whatnot_auctions.json
needs_id = []
for i, e in enumerate(data):
    if e.get("card_ocr"): continue
    card_imgs = [img for img in e.get("card_images",[])
                 if os.path.exists(img)
                 and not os.path.basename(img).startswith(("proof_","cdn_"))]
    if not card_imgs:
        card_imgs = [img for img in e.get("proof_images",[]) if os.path.exists(img)]
    if card_imgs:
        needs_id.append((i, e, card_imgs[0]))
```

- Reads: full master JSON; image files from `whatnot_cards/`.
- **Image source rule** enforced ([batch_identify.py:91-100](batch_identify.py:91)): `card_*` first, `proof_*` fallback, `cdn_*` **never**.

[batch_identify.py:108-201](batch_identify.py:108):

```python
b64 = base64.b64encode(open(img_path,"rb").read()).decode("utf-8")
response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents=[{"role":"user","parts":[
        {"inline_data":{"mime_type":mime,"data":b64}},
        {"text": CARD_ID_PROMPT}
    ]}])
card_info = json.loads(text[start:end])
v = validate_card_id(card_info); card_info = v["cleaned"]
entry["card_ocr"] = build_card_ocr(card_info)
entry["api_scan"] = build_api_scan(card_info, provider="gemini_batch")
```

Every 10 successful IDs ([batch_identify.py:175-193](batch_identify.py:175)):

```python
with open(AUCTIONS_FILE, "r+") as f:
    fcntl.flock(f, fcntl.LOCK_EX)
    disk_data = json.load(f)
    disk_map = {e.get("comp_id"): e for e in disk_data}
    for _, e, _ in needs_id[:idx+1]:
        if e.get("card_ocr"):
            disk_map[cid]["card_ocr"] = e["card_ocr"]
            disk_map[cid]["api_scan"] = e["api_scan"]
            ...
    f.seek(0); json.dump(disk_data, f, indent=2); f.truncate()
    fcntl.flock(f, fcntl.LOCK_UN)
```

- Writes: `whatnot_auctions.json` (fcntl-locked, full rewrite every 10 entries).
- Transformation: Gemini's JSON → normalized fields via `build_card_ocr` + `build_api_scan` from `card_id_prompts.py`.

### 2.2 Scrub — 6-layer cross-verify via proof image

[scrub_data.py:134-394](scrub_data.py:134). Runs as part of `nightly_master_scrub.sh` (cron 00:01 with load<10 gate).

```python
for auction in to_verify:
    proof_path = auction["proof_images"][0]
    b64 = base64.b64encode(open(proof_path,"rb").read()).decode("utf-8")
    response = client.models.generate_content(
        model="gemini-2.5-flash-lite",
        contents=[{"role":"user","parts":[
            {"inline_data":{"mime_type":"image/png","data":b64}},
            {"text": VERIFY_AND_ID_PROMPT}      # asks for overlay AND card ID
        ]}])
    result = _parse_gemini_json(response.text)
    overlay = result.get("overlay", {}); card = result.get("card", {})
```

Then [scrub_data.py:254-368](scrub_data.py:254) computes:
- Layer 1: auction # match (proof overlay vs logged).
- Layer 2: price match (within 5% of logged).
- Layer 3: buyer match (case-insensitive).
- Layer 4: seller match.
- Layer 5: timestamp match (proof image filename vs entry `sold_date`).
- Layer 6: card identification from the same Gemini response (`player`, `brand`, `year`, `rookie`, `auto`, `graded`).

```python
is_match = (max_score == 0) or (match_score >= max_score * 0.6)
auction["_verified"] = {"status": "match" if is_match else "mismatch",
                        "match_score": match_score, "max_score": max_score,
                        "proof_auction": proof_num, "proof_price": proof_price, ...}
if card.get("player"):
    auction["card_ocr"] = {"player": ..., "brand": ..., "year": ..., "rookie": ...}
```

- Reads: master JSON, proof images.
- Writes: `_verified` block + (when match) `card_ocr` back into master JSON every 50 entries ([scrub_data.py:388-391](scrub_data.py:388)).
- Transformation: 6 binary signals → match/mismatch verdict.

### 2.3 Cross-verify against comp database

[cross_verify.py:992-1126](cross_verify.py:992) — runnable as `python3 cross_verify.py --verify` or imported.

```python
cv = CrossVerifier()
cv.load_comps()                              # ebay_comps.json + fanatics + goldin
ocr = entry.get("card_ocr") or {}
api = entry.get("api_scan") or {}
player = ocr.get("player"); brand = ocr.get("brand") or api.get("brand"); ...
last_name, full_name = normalize_name(player)
candidates = self.player_index.get(last_name, [])
scored = []
for comp in candidates:
    score, details = self._score_match(comp, player=..., brand=..., year=...,
                                       card_set=..., parallel=..., serial=...,
                                       graded=..., grading_co=..., grade=...,
                                       sport=..., rookie=..., auto_signed=...)
    if score > 0: scored.append((score, comp, details))
scored.sort(key=lambda x: x[0], reverse=True)
```

[cross_verify.py:1360-1438](cross_verify.py:1360) `verify_all_whatnot`:

```python
with open(WHATNOT_FILE) as f: auctions = json.load(f)
for entry in auctions:
    if entry.get("cross_verify") and not rescan: continue
    result = cv.verify_card(entry)
    entry["cross_verify"] = result
with open(WHATNOT_FILE, "w") as f:
    json.dump(auctions, f, indent=2)
```

- Reads: `whatnot_auctions.json`, `ebay_comps.json` (864 K rows), `fanatics_comps.json`, `goldin_comps.json` — built into a `player_index` keyed on normalized last name.
- Writes: `cross_verify: {verified, confidence, match_count, best_match, corrections, price_history[]}` field per entry, then full-rewrite the master JSON.
- Transformation: per-comp scoring (`_score_match` at [cross_verify.py:1126](cross_verify.py:1126)) on player/brand/year/set/parallel/number/serial/grade; top score → `best_match`; matches within 70% of top → `price_history` ([cross_verify.py:1070-1071](cross_verify.py:1070)).

### 2.4 Re-identify variant (when batch_identify fails)

[reidentify_all.py:158-308](reidentify_all.py:158) is a two-step alternative:
1. Step 1 — `SCREEN_PROMPT` on `gemini-2.5-flash-lite` ([reidentify_all.py:207](reidentify_all.py:207)): `card_visible`, `front_visible`, `back_only`.
2. Step 2 — `CARD_ID_PROMPT` on `gemini-2.5-flash` (front) or `BACK_ID_PROMPT` (back-only) ([reidentify_all.py:228-234](reidentify_all.py:228)).
3. Deletes entries with `card_visible=false` ([reidentify_all.py:301-305](reidentify_all.py:301)) — destructive.
4. Backs up to `whatnot_auctions_pre_reid_<ts>.json` before starting ([reidentify_all.py:171-174](reidentify_all.py:171)).

**Pipeline endpoint**: a typical entry now carries `card_ocr`, `api_scan` (v7 schema), `_verified` (6-layer), `cross_verify` (with `price_history[]`) — i.e. five different blobs from three different Gemini passes plus the comp-DB join.

---

## Flow 3: Feed render — scrubbed JSON → HTML → comp match → display

Triggered every 5 minutes by [refresh_feed.sh](refresh_feed.sh) cron entry, or manually `python3 generate_feed.py [--open]`.

### 3.1 Pre-render: rsync + merge Mini captures

[refresh_feed.sh](refresh_feed.sh) (cron `*/5 * * * *`):

```bash
# Push MacBook claims, pull Mini claims, merge, push back
rsync -az ... fleet_claims.json stavrosaimini@192.168.1.183:.../fleet_claims.json
rsync -az ... stavrosaimini@192.168.1.183:.../fleet_claims.json ./fleet_claims_mini.json
# (python merges by machine field)

# Pull Mini's master snapshot, run merge_mini_captures.py
rsync -az ... stavrosaimini@192.168.1.183:.../whatnot_auctions.json ./whatnot_auctions_mini.json
python3 merge_mini_captures.py

# Push merged master back to Mini
rsync -az whatnot_auctions.json stavrosaimini@192.168.1.183:.../whatnot_auctions.json

rm -f .feed_lock
python3 generate_feed.py
```

- Reads: Mini's `whatnot_auctions.json` over SSH.
- Writes: merged master JSON on both machines.

### 3.2 Load Whatnot captures + filter

[generate_feed.py:300-666](generate_feed.py:300) `load_cards()`:

```python
with open(AUCTIONS_FILE) as f: data = json.load(f)
ebay_query_imgs = _build_ebay_image_map()
```

For each entry the loader applies multiple gates:
- `_is_bad_image()` ([generate_feed.py:321-386](generate_feed.py:321)) — rejects purple/green tints, low-edge logos, "Won the auction" overlay banners, person/skin photos.
- `_img_score()` ([generate_feed.py:388-408](generate_feed.py:388)) — favours card-shaped aspect ratio 0.55–0.85.
- `_dedup_candidates()` ([generate_feed.py:427-449](generate_feed.py:427)) — HSV histogram correlation > 0.90 → duplicate, drop.
- Banned sellers filter ([generate_feed.py:31](generate_feed.py:31)): `BANNED_SELLERS = {"kkconsignment","kksportscards","collectiblescloset","tripp_cards"}`.
- Image source rule ([generate_feed.py:3580](generate_feed.py:3580)): never accept a `cdn_` or `product_` filename for display.

### 3.3 Merge live captures (separate file to avoid race)

[generate_feed.py:3558-3680](generate_feed.py:3558):

```python
live_file = os.path.join(..., "whatnot_auctions_live.json")
live_data = json.load(open(live_file))
existing_ids = {c.get("comp_id") for c in cards}
for e in live_data:
    if e.get("comp_id") in existing_ids: continue
    if e.get("seller","").lower() in BANNED_SELLERS: continue
    if not e.get("sold_price"): continue
    # pick display image: card_ first, proof_ fallback, never cdn_
    front = next((img for img in e.get("card_images",[])
                  if _valid_image(img) and not os.path.basename(img).lower()
                  .startswith(("proof_","cdn_"))), "")
    if not front:
        front = next((img for img in e.get("proof_images",[]) if _valid_image(img)), "")
    ...
    live_title = build_title_ebay_style(live_player, year, brand, card_set,
                                        insert_type, parallel, card_number,
                                        rookie, auto, graded, grading_company,
                                        grade, numbered)
    cards.append({...})
```

- Reads: `whatnot_auctions_live.json` (note: this file is synced from Mini by `feed_refresh.sh`; the M3 worktree doesn't generate it locally — see flow gap in `architecture-notes.md`).
- Transformation: card_ocr/api_scan → eBay-style title via `build_title_ebay_style` ([generate_feed.py:119](generate_feed.py:119)).

### 3.4 Load eBay comps for matching

[generate_feed.py:733-829](generate_feed.py:733) `load_ebay_comps()`:

```python
with open(EBAY_FILE) as f: data = json.load(f)
# Dedup by /itm/{id}
seen = set(); deduped = []
for a in data:
    m = re.search(r'/itm/(\d+)', a.get("url",""))
    if m and m.group(1) in seen: continue
    if m: seen.add(m.group(1))
    deduped.append(a)
cards = []
for a in deduped:
    parsed = _parse_title_fields(title)            # year, brand, set, parallel, grade, serial
    cards.append({"title": title, "player": parsed.get("player") or title,
                  "price": price, "seller": "eBay", "source": "ebay",
                  "comp_id": comp_id, "url": url,
                  "year": ..., "brand": ..., "card_set": ..., "parallel": ...,
                  "grade": ..., "serial": ...,
                  "best_offer": a.get("best_offer", False)})        # CLAUDE.md rule
```

- Reads: `ebay_comps.json` (804 MB, 864 K rows).
- Transformation: 864 K title strings parsed into structured fields by [generate_feed.py:1143-1209](generate_feed.py:1143) `_parse_title_fields`.

### 3.5 Merge generic comps (goldin / fanatics / heritage)

[generate_feed.py:668-732](generate_feed.py:668) `load_generic_comps()` — same shape as eBay loader but with a source-prefix badge.

### 3.6 Build player-comp index for ID-to-comp join

[generate_feed.py:1228-1336](generate_feed.py:1228) `load_player_comp_index()`:

- Reads: `player_comps.json` + `raw_player_comps.json` (296 MB + 517 MB derived files).
- Transformation: keyed map `(player, year, brand)` → list of comps, used to attach an eBay comp panel to each WN card in the rendered HTML.

### 3.7 Render HTML

[generate_feed.py:1337-3545](generate_feed.py:1337) `generate_html(cards, extra_cards, ...)`. ~2200 lines of inline HTML + JS + CSS in a single Python f-string.

- Reads: all in-memory `cards` (WN + live + eBay + goldin + fanatics + heritage).
- Writes: `sold_comps_feed.html` (static file).
- Transformation: filter bar (category/sport/seller/grade), sort selector, comp-match panel per card via the player index, OBO orange badge per CLAUDE.md "Verified Sale Prices" rule.

### 3.8 Optional: `feed_server.py` mutates JSON on click

[feed_server.py:56-87](feed_server.py:56) — `POST /approve`:

```python
data = _load()    # full read of whatnot_auctions.json
for e in data:
    if e.get("comp_id") == comp_id:
        e["_approved"] = True; found = True; break
if found: _save(data)    # full rewrite of whatnot_auctions.json
```

`POST /delete`:

```python
data = _load()
data = [e for e in data if e.get("comp_id") != comp_id]
_save(data)
```

- Reads + Writes: full `whatnot_auctions.json` per button click.
- Failure mode this feeds the Postgres plan ([POSTGRES_MIGRATION_PLAN.md:64](POSTGRES_MIGRATION_PLAN.md:64) row #2).

### 3.9 Parallel: FastAPI serves the same data to a mobile UI

[mazidex/backend/app/cache.py:37-62](mazidex/backend/app/cache.py:37):

```python
def reload_now():
    s = Snapshot()
    s.ebay = load_json_safe(config.EBAY_COMPS) or []
    s.goldin = ...; s.fanatics = ...; s.heritage = ...
    s.whatnot = load_json_safe(config.WHATNOT_AUCTIONS) or []
    s.whatnot_live = load_json_safe(config.WHATNOT_LIVE) or []
    pc = load_json_safe(config.PLAYER_COMPS) or []
    raw_pc = load_json_safe(config.RAW_PLAYER_COMPS) or []
    s.player_comps = dedup_by_ebay_item_id(pc + raw_pc)
    sellers_raw = load_json_safe(config.SELLERS) or {}
    s.sellers = {x.get("username","").lower(): x for x in seller_list if x.get("username")}
    s.schedule = load_json_safe(config.DAILY_SCHEDULE) or []
    s.loaded_at = time.time()
    _snapshot = s
```

[mazidex/backend/app/main.py:34-46](mazidex/backend/app/main.py:34) serves images via a guarded `StaticFiles`:

```python
class SafeImages(StaticFiles):
    async def get_response(self, path, scope):
        base = os.path.basename(path).lower()
        if base.startswith(("cdn_","product_")):
            return Response(status_code=404)
        return await super().get_response(path, scope)
app.mount("/images", SafeImages(directory=str(config.IMAGES_ROOT)))
```

- Reads: same JSON files as `generate_feed.py`, fully into memory; daemon thread re-reads every 300 s.
- Writes: nothing — read-only API.
- Endpoints: `GET /api/stats` ([mazidex/backend/app/routers/stats.py:17](mazidex/backend/app/routers/stats.py:17)) returns totals + 2026 sales + daily high; `GET /api/health`; `GET /images/<path>` (with CDN guard).

**Pipeline endpoint**: a static `sold_comps_feed.html` regenerated every 5 minutes + a stateless FastAPI mirroring the same data with a 5-minute refresh window. Display priority `card_` > `proof_` > skip is enforced in *three* places ([generate_feed.py:3580](generate_feed.py:3580), [mazidex/backend/app/main.py:36-39](mazidex/backend/app/main.py:36), [mazidex/backend/app/services/card_loader.py:49-60](mazidex/backend/app/services/card_loader.py:49)) — defence-in-depth on the CLAUDE.md image rule.

---

## Open questions / gaps

1. **`whatnot_auctions_live.json` writer is invisible from this worktree.** `generate_feed.py:3558` reads it, `refresh_feed.sh` rsyncs it from Mini, but no script in this checkout writes it. Likely a Mini-side wrapper around `run_bot.py` writes `live` then renames after audit. Worth confirming before flipping reads to Postgres.
2. **Two different dedup keys** for the same merge step: `merge_captures.py:170-174` uses `(auction_number, seller, sold_date)`; the inline python in `feed_refresh.sh` uses `(seller, auction_number, timestamp[:16], price)`. Drift risk.
3. **WebSocket buffer is captured but unused.** `whatnot_browser.py:141-160` hooks Whatnot's WS frames into `self._ws_messages` (`:925`), but no caller consumes it in this worktree. Either dead code or a future feature lever.
4. **`feed_server.py` is single-threaded + rewrites 2.7 GB JSON per click.** Each approve/delete blocks the server for multiple seconds and races with `merge_captures.py` and any active scrub. The Postgres plan replaces this with `UPDATE auctions SET approved=true WHERE comp_id=$1` — Phase 5/6.
