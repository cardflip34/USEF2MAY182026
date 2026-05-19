# 19 — M4 prod drift update (2026-05-19)

Live-fleet handoff from Codex / Orchestrator after the audit was already written. **Materially changes parts of the audit.** Snapshot the audit reads = commit `f7174b7` (2026-05-11). M4 prod = commit `08ae6c4` ("Add fleet policy control for bot manager") with **353 tracked file changes** on top.

Read this file alongside any of `02–18`. Where this file disagrees with an earlier audit file, **this file is current truth.**

---

## TL;DR — what changed since the snapshot

1. **`mazidex/backend/` is DELETED on M4 prod.** Not "orphaned." Removed. There is no FastAPI router on M4 anymore. The audit of `04-backend.md` Part A, `07-api-surface.md`, and parts of `08-frontend-backend-contract.md` document code that no longer exists in prod.
2. **`mazi_db/` exists and is partially live on Neon.** The Postgres migration is no longer "plan only" — it's a partial production cutover.
3. **kkconsignment** is **not** globally banned. Per-show qualification is canonical. The snapshot-era files that ban it are stale; `run_bot.py` and `bot_manager.py` are correct.
4. **`whatnot_auctions_from_m3.json` is 2.7 GB on M4** — the bombshell. The live `whatnot_auctions.json` is only 144 MB / 31,368 rows. The 2.7 GB file is the M3→M4 rsync archive.
5. **None of the 4 leaked credentials have been rotated** per repo evidence. Operator-blocked.

---

## 1. M4 drift vs the audit snapshot

| Metric | Value |
|---|---|
| M4 repo | `/Users/stavrosaim4/whatnot-sniper-m4` |
| M4 HEAD | `08ae6c4` ("Add fleet policy control for bot manager") |
| Snapshot commit | `f7174b7` (2026-05-11, still local on M4) |
| Tracked file diff | 353 changes: 166 added · 174 deleted · 10 modified · 3 renamed |

### Live dirty files on M4 (worth knowing for cross-reference)

- `account_manager.py`, `bot_manager.py`, `fleet_policy.json`, `run_bot.py`, `smart_capture.py`, `whatnot_browser.py`
- `mazi_db/scripts/import_9009_feed.py`, `mazi_db/sync/review_state.py`
- `merge_captures.py`, `merge_captures_v2.py`
- `ops/bot_team_orchestrator.py`, `ops/scheduled_show_planner.py`
- `sellers.json`, `transcript_extractor.py`

### Net-new on M4 (not in the snapshot)

- `mazi_db/` package + `mazi_db/admin/app.py` + `mazi_db/admin/neon_ops_app.py`
- `mazi_db/scripts/import_9009_feed.py`, `import_ebay.py`, `import_whatnot.py`, `upload_feed_images.py`
- `account_manager.py`, `fleet_policy.json`
- `ops/live_discovery.py`, `ops/hunter_loop.py`, `ops/hunter_rank.py`, `ops/fleet_health_manager.py`

---

## 2. `mazidex/backend/` status — DELETED

Codex confirmed by grep: **no active `APIRouter`, `FastAPI`, `@app`, or `@router` route exists under `mazi_db/` or `mazidex/` on M4.** The whole sub-app from this snapshot is gone.

This invalidates the following audit claims in earlier files:

- `04-backend.md` Part A (FastAPI backend at `mazidex/backend/`) — accurate for the snapshot, **not for prod**
- `07-api-surface.md` (`/api/stats`, `/api/health`, `/images/*`) — endpoints don't exist on M4
- `08-frontend-backend-contract.md` (Pydantic-as-contract) — no API contract is live
- `02-architecture.md` mermaid diagram — drop the `mazidex/backend` node for current-state
- `18-recommendations.md` Direction C ("backend-first rebuild around `mazidex/backend/`") — **target is gone**; see Direction-C revision in §6 below

### What replaces it

Nothing on the API side, at least not as a "single backend." The two FE consumers each carry their own server logic (see §3).

---

## 3. FE consumers — confirmed wiring

### `~/mazidex-dashboard/` on M4 port 8765

- **Framework**: FastAPI / Uvicorn, server-rendered HTML+JS via `main.py`
- **Routes the dashboard exposes**: `/sales.json`, `/audio-evidence-summary.json`, `/fleet-live.json`, `/gauges.json`, `/numbers.json`, plus the HTML routes `/gauges`, `/capture-summary.json`
- **What the FE actually fetches**: `/gauges`, `/capture-summary.json?range=...&chart=...`
- **No references** to `CardSummary`, `CardsPage`, `services/dedup.py`, or `services/category.py`

### `~/mazi-ui-prototype/` on M4 port 9009

- **Framework**: static HTML/CSS/JS, no backend co-located
- **What the FE actually fetches**:
  - `data/whatnot_trusted_live.json`
  - `data/whatnot_pending_live.json`
  - `data/external_comps_index.json`
  - `data/ebay_comps_index.json`
  - `data/goldin_comps.json`, `data/fanatics_comps.json`, `data/pwcc_comps.json`
  - `data/ebay_comps/{shardKey}.json`
  - `http://127.0.0.1:9019/api/decision` ← only live HTTP endpoint, runs on port **9019** (new — wasn't in the snapshot)

**Implication**: the orphaned `services/dedup.py`, `services/category.py`, `CardSummary`, `CardsPage` from the snapshot were **never wired into either consumer**. They were aspirational code that didn't ship.

---

## 4. Production JSON sizes on M4 — sustainability flag

From `du -sh` on `/Users/stavrosaim4/whatnot-sniper-m4/`:

| File | Size | Notes |
|---|---|---|
| `whatnot_auctions.json` | **144 MB** | live working file, 3,911,861 lines, 31,368 rows |
| `whatnot_auctions_from_m3.json` | **2.7 GB** | M3→M4 rsync archive |
| `whatnot_auctions_m4_snapshot.json` | 6.2 MB | snapshot |
| `whatnot_auctions_m4_snapshot2.json` | 7.2 MB | second snapshot |
| `whatnot_auctions_pokemon.json` | 4.1 MB | |
| `whatnot_auctions_pokemon_from_m3.json` | 5.2 MB | |
| `sellers.json` | 196 KB | |
| `sellers_quarantine.json` | 224 KB | |
| `ebay_comps.json` | **missing on M4 root** | |

**Cache.py risk re-evaluated**: the snapshot's `mazidex/backend/app/cache.py` reloads all JSON every 300s. On M4 prod, **`whatnot_auctions_from_m3.json` alone is 2.7 GB**. Any loader that does `glob("*.json")` and reads them all into memory will OOM on a 16 GB Mini.

But: `mazidex/backend/` is gone (§2), so cache.py is not actively running. The risk now applies to whoever's reading the same files (e.g. the dashboard at 8765 if it does similar). Codex did not confirm whether the dashboard reloads everything; **add to open questions.**

Also: `ebay_comps.json` is missing on M4 root. That's a real find — the snapshot assumed it existed there. Either it lives at a different path on M4 or the comps live somewhere else now (Neon? `data/ebay_comps_index.json`?).

---

## 5. Postgres migration — partially LIVE on Neon

The audit treated the migration as "plan only." That's wrong. Concrete state on M4:

### Migration tables present on Neon

Original 9-table plan:
- `auctions`, `auction_identifications`, `auction_images`, `cross_verifications`, `price_history`, `comps`, `sellers`, `active_bots`, `deleted_archive`, `scrape_progress`, `image_assets`

External Comps lane (Phase 1 applied):
- `comp_sources`, `comp_import_runs`, `comp_scrub_targets`, `comp_scrub_jobs`, `comp_scrub_runs`
- `legacy_external_transactions_staging`, `external_transactions`, `external_transaction_items`, `comp_match_candidates`

### Owner lanes (per Codex)

- **Primary**: `9009 TO NEON` lane
- **Shared**: `EXTERNAL COMPS` for comp tables; `CAPTURE ARCHITECTURE` for capture/image contract fields

### Current cutover surface

**Not `mazidex/backend/`.** That's gone. The actual cutover surface is:
- `mazi_db/` models + scripts
- Neon views + tables
- `mazi_db/admin/neon_ops_app.py` (the live admin tool)
- 9009 feed import/export bridge

### Immediate unfinished work (per Codex)

- `trusted_sales_current` view/table
- `operational_pending_sales` view/table
- External comp Phase 1 tables (in progress)
- "publish-ready / image-state" gate
- 9009 compatibility bridge

### Implication for audit `18-recommendations.md` Direction A

Direction A as written ("execute the 705-line plan as-written, ~3 weeks") is wrong because the plan is partially executed. **Revised Direction A in §6 below.**

---

## 6. Revised audit guidance

### `00-overview.md` Top 5 risks

R-01 → R-04 (leaked creds) and R-05 (XSS in `generate_feed.py`) **stand**. Codex confirmed no rotation per repo evidence; the operator owns this.

The "JSON-corruption / no-atomic-write" risk **stands** but the blast radius is even larger than the audit said — the 2.7 GB `whatnot_auctions_from_m3.json` lives on M4 disk.

### `17-open-questions.md` — what's now answered

See updated `17-open-questions.md` for the marked-resolved list. High-impact resolutions:

- §1 — M4 drift quantified (353 files), prod JSON sizes documented
- §2 — kkconsignment canonical rule clarified (per-show qualified, not banned)
- §3 — `CardSummary`/`CardsPage`/`dedup.py`/`category.py` confirmed never-wired (orphans, safe to drop)
- §4 — credential rotation status: **none rotated** per repo evidence
- §5 — FE consumer wiring documented (see §3 here)
- §6 — Postgres migration: in flight, not plan-only; owner lanes named

### `18-recommendations.md` — direction revisions

**Direction A — REVISED**: "Complete the in-flight Postgres cutover." Scope reduced from "execute 705-line plan from scratch" to "finish `trusted_sales_current`, `operational_pending_sales`, comp Phase 1 tables, publish-ready/image-state gate, 9009 compatibility bridge." Effort estimate drops from ~3 weeks to ~1-2 weeks since most of the table DDL is already applied. Cost stays $19+/mo Neon (already running) + R2 if not yet wired.

**Direction B — UNCHANGED**: stabilize-the-monolith still applies; the security and observability gaps don't go away just because Postgres is partially live. Caveat: "defer DB" is no longer accurate — DB is partly here; the choice now is whether to **invest more in the in-flight migration vs. pause it.**

**Direction C — OBSOLETE**: "backend-first rebuild around `mazidex/backend/`" cannot happen because `mazidex/backend/` was deleted. The natural replacement question is: **should the 9019 service (`/api/decision`) or `mazidex-dashboard`'s FastAPI server (port 8765) become the canonical API surface?** That's a different design call than Direction C was.

### Direction-agnostic Week 1-2

All 14 items in [18-recommendations.md "Direction-agnostic first 2 weeks"](18-recommendations.md) **still apply.** The credential rotation is now even more urgent (M4 has had a week to be exploited and isn't rotated). The atomic-write helper applies to the M4 `merge_captures_v2.py` (the new file) as well as the snapshot's `merge_captures.py`.

---

## 7. New open questions surfaced by this handoff

Things Codex's report opened up that need a second pass:

1. **What's on port 9019?** New service `/api/decision` — file path? framework? auth?
2. **`merge_captures.py` vs `merge_captures_v2.py`** — both present on M4 dirty list. Which is canonical? Is `_v2` the Neon-aware version?
3. **`mazidex-dashboard` data source** — does its FastAPI server read JSON files, query Neon directly, or both?
4. **Why is `ebay_comps.json` missing from M4 root?** Migrated to Neon (`external_transactions`/`comps`)? Lives at another path? Is `mazi-ui-prototype`'s `data/ebay_comps_index.json` the index for shards that live elsewhere?
5. **`whatnot_auctions_from_m3.json` at 2.7 GB** — is this still being ingested, or is it a one-time archive? Can it be retired post-Neon backfill?
6. **`fleet_policy.json` + `account_manager.py`** — new files in M4 dirty list. What's the fleet policy schema? Does it replace the hardcoded bot caps in `bot_manager.py`?
7. **Lane mapping** — what lanes are active right now beyond `9009 TO NEON`, `EXTERNAL COMPS`, `CAPTURE ARCHITECTURE`? Where does `FLEET OPS` fit?

These belong in a follow-up handoff back to Codex / the lane owners.

---

## 8. What this means for the audit's usefulness

The audit is still useful as **archaeology of the May-11 snapshot.** Sections 03 (frontend god-file analysis of `generate_feed.py`), 05 (data-model rules), 09 (security findings — every leaked cred), 10 (dep audit), 13/14/15 (quality, debt, gaps) — these are mostly file-local and remain valid because the same files exist on M4 with small drift.

Sections **02, 04, 07, 08** are outdated for prod and should be read with this file's §2-3 in mind.

Section **18** Direction A and Direction C need the revisions in §6 above.

**Bottom line**: the audit's *findings* mostly hold; the audit's *architectural diagrams* (snapshot has `mazidex/backend/`; prod does not) are stale.
