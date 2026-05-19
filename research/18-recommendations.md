# 18 — Recommendations (options)

Three viable refactor directions, the first-2-weeks-of-work that applies to all of them, and the questions to answer before picking one.

This is **options, not a verdict.** Each direction is real, each has tradeoffs, and the right pick depends on your runway, risk tolerance, and what you most want unblocked.

---

## Direction A — Execute POSTGRES_MIGRATION_PLAN.md as-written

**What it is.** Take the 705-line plan at [POSTGRES_MIGRATION_PLAN.md](../POSTGRES_MIGRATION_PLAN.md) and run it end-to-end: Neon Launch ($19/mo) + Cloudflare R2 ($2/mo), 9 tables, dual-write window, reversible read flag, 8 phases over ~3 weeks of focused work.

**What it costs.**
- ~3 weeks of focused work if you do it yourself; double that if part-time.
- ~$21/mo recurring ($19 Neon + $2 R2). Per CLAUDE.md "Cost Preferences" you wanted prompting before paid services.
- Risk of breakage during Phase 5 (dual-write reconciliation) — bots write to two systems, drift is possible.
- Phase 3 backfill (auctions on Mini) is OOM-sensitive on 2.7 GB JSON parse.
- The 24+ scripts that touch master JSON each need migration → real surface area to test.

**What it buys.**
- Death of `merge_captures.py` and the 2-min full-rewrite cycle (the 2.7 GB read-modify-write goes away).
- Death of bidirectional rsync between M3 and Mini for capture data (`refresh_feed.sh` simplifies massively).
- Real referential integrity for the first time (seller FKs, comp FKs, image roles).
- Partial indexes enforce the CDN-image and OBO rules at the schema layer — no more code-level drift between 6 files.
- Real text search via `tsvector` for the 864 K comp rows (vs the in-memory Python title regex today).
- Phases 5-6 are reversible — you can flip `MAZI_READ_FROM_DB=0` if anything breaks.

**What it blocks.**
- 3 weeks where you're not adding bot capture coverage, not building the mobile app, not improving the feed.
- Storage migration locks in design choices (the 9-table schema) before you've validated the mobile-app data contract — if the mobile app needs a denormalized "cards" view, you may have to re-shape.

**What it unblocks.**
- Mobile app: real backend, real DB, no more "read 800 MB JSON into Python memory" pattern.
- Concurrent writers without race risk.
- Scaling beyond one Mac (since the DB is the source of truth).
- Real backup story (Neon point-in-time recovery + R2 object versioning).

---

## Direction B — Stabilize the monolith, defer the DB

**What it is.** Don't migrate storage yet. Spend 2-4 weeks fixing the critical security + observability + data-hygiene problems on top of the existing JSON storage. Postgres becomes a Phase-2 in calendar Q3.

**What it costs.**
- 2-4 weeks of work, but spread out — many items are small.
- $0 recurring cost.
- You keep paying the 2.7 GB rewrite cost on every `merge_captures.py` cron and every `feed_server.py` click.
- You'll do this work AGAIN if you migrate later (atomic-write helper, logging, tests are reusable; the JSON-locking is not).

**What it buys.**
- All 4 leaked creds rotated (1 day of work).
- XSS patched in `generate_feed.py` (1 day).
- Structured logging across the bot fleet (3-5 days).
- ~30-test pytest harness (2-3 days).
- One `atomic_json_write` helper applied to the 68 sites (1-2 days).
- One `BANNED_SELLERS` source of truth (half day).
- Top-level `requirements.txt` with proper pins (half day).
- `.env.example` + dropping the 4 leaked-cred literals (half day).
- Backup-to-R2 nightly script (1 day) — gets you off the single-disk backup risk for $2/mo.

**What it blocks.**
- The mobile-app build is still gated on solving the read path (FastAPI cache → DB).
- Concurrent writes still race; OBO and exclusion drift across scrapers still leaks dirty rows into `ebay_comps.json`.
- Storage cost stays at 96 GB images on local disk (no offloading).

**What it unblocks.**
- A Phase-1 Postgres migration later, but starting from a much cleaner monolith with tests + logging + atomic writes already in place. The migration will go faster because you have a regression net.
- All the "small win" capabilities (better incident response, safer rollbacks, cleaner credentials) without committing to a 3-week DB project.

---

## Direction C — Backend-first rebuild around `mazidex/backend/`

**What it is.** Move the center of gravity from the 88-script monolith to the FastAPI backend. Add real endpoints (`/api/cards`, `/api/seller/{username}`, `/api/comp/{id}`) that the consumer apps (`mazidex-dashboard`, `mazi-ui-prototype`) already need. Extract shared modules out of `generate_feed.py` (3,970 LOC) into proper Python packages: `mazi.io` (data access), `mazi.normalize` (the 9 `_norm_*` helpers), `mazi.match` (eBay matching), `mazi.categorize` (category detection). Kill dead code as you go.

**What it costs.**
- 4-6 weeks (the dependency-extraction passes can cascade).
- Risk of breaking the feed mid-refactor — `generate_feed.py` is the de-facto data dictionary; until extracted, every change risks regressing the HTML.
- You still own the JSON storage problem at the end.

**What it buys.**
- Shrink `generate_feed.py` from 3,970 LOC to ~400 LOC of orchestration.
- Delete the 2 fossil reference files (8,587 LOC), `master_bot.py` (2,740 LOC), and several dead utility files (~12 K LOC dead code total — see [01-inventory.md §2](01-inventory.md)).
- The FastAPI backend becomes the real product surface. `CardSummary`/`CardsPage` schemas finally have a home.
- The consumer M4 apps stop reading raw JSON; everything goes through the API. Cache invalidation becomes one place.
- Postgres migration later becomes a swap of `mazi.io` internals without touching call sites — exactly the `legacy/json_shim.py` pattern the plan describes.

**What it blocks.**
- Postgres migration delays by ~6 weeks.
- Doesn't directly solve the security findings (XSS, leaked creds) — those need explicit work.

**What it unblocks.**
- Mobile app development can start on top of `/api/cards` immediately, without waiting for storage migration.
- Future refactors get cheaper as the monolith shrinks.

---

## Direction-agnostic first 2 weeks of work

Sequenced. Do these regardless of which direction you pick. Each item is small enough to land in a day or less unless noted.

### Week 1

1. **Rotate the 4 leaked creds** (R-01..R-04 + R-05): Heritage password, Gemini key, eBay PRD- creds. Update `.env` on all 3 Macs. Replace literals with `os.environ.get(...)` + fail-fast. Decide on `git filter-repo` history rewrite separately (rotation is what actually mitigates). [09-auth-and-security.md §3.1](09-auth-and-security.md). **~1 day.**

2. **Create `.env.example`** documenting `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `HA_EMAIL`, `HA_PASSWORD`, `SUPABASE_URL`, `SUPABASE_SECRET`, `MAZI_INLINE_GEMINI`, `MAZIDEX_PORT`, `MAZIDEX_DATA_ROOT`. [11-config-and-env.md §1c](11-config-and-env.md). **~1 hour.**

3. **Reconcile `BANNED_SELLERS` to one source of truth.** Move the canonical list into a new `mazi_constants.py` (or `mazidex/backend/app/config.py` — pick one). Update the 6 call sites to import it. Resolve the kkconsignment ambiguity ([17-open-questions.md §2](17-open-questions.md)). [05-data-model.md §7.5](05-data-model.md). **~half day.**

4. **Promote `m4_mini_bootstrap.sh` into a top-level `requirements.txt`** with `==` pins. Drop the 5 declared-never-imported deps (`apscheduler`, `httpx`, `lxml`, `python-dotenv`, `postgrest`). Add the 5 imported-never-declared (`pytesseract`, `pyautogui`, `pyobjc-framework-Quartz`, `pyobjc-framework-Cocoa`, `supabase`). [10-dependencies.md §6](10-dependencies.md). **~half day.**

5. **Delete confirmed-dead files** after a final grep confirms zero imports: `chrome_optic_parallel_reference.py`, `prizm_parallel_reference.py` (8,587 LOC). Confirm `master_bot.py` is unused before deleting (2,740 LOC). Confirm `auto_bidder.py`, `alert_logic.py`, `price_memory.py` are dead. [01-inventory.md §2](01-inventory.md). **~half day.**

6. **Add atomic-write helper.** New `mazi_io.atomic_json_write(path, obj)` based on [merge_captures.py:59](../merge_captures.py). Switch the 5 highest-risk sites first: `feed_server.py:27,70,81`, `batch_identify.py:189`, `scrub_data.py:375`. [14-tech-debt.md §3](14-tech-debt.md). **~1 day.**

### Week 2

7. **Patch the XSS** in `generate_feed.py`. `html.escape` user-content fields before they enter `slim_cards`; script-safe JSON serializer for the `CARDS` blob; validate `href` against `^https?://`. [09-auth-and-security.md §5.4](09-auth-and-security.md). **~1 day.**

8. **Lock down `review_server.py`** — bind to `127.0.0.1` OR add a shared-secret header check. Restrict CORS to known consumer origins. [09-auth-and-security.md §5.5](09-auth-and-security.md). **~half day.**

9. **Drop `--reload` from `mazidex/backend/run.sh`.** Keep a separate `run-dev.sh` if needed. [09-auth-and-security.md §9](09-auth-and-security.md). **~15 min.**

10. **Migrate `rescan_unscanned.py` to `google-genai`** and drop the deprecated `google-generativeai` SDK from `requirements.txt`. [10-dependencies.md §10](10-dependencies.md). **~2 hours.**

11. **Add minimal pytest harness** around the 3 flows in [06-data-flows.md](06-data-flows.md). 10 tests for `merge_captures` dedup; 10 for `generate_feed.load_cards` projection; 10 for `cross_verify._score_match`. Wire a `.github/workflows/test.yml` even though there's no GitHub Actions budget concern at solo-founder scale. [13-tests-and-quality.md](13-tests-and-quality.md). **~2 days.**

12. **Nightly off-machine backup** of `whatnot_auctions.json` + sellers.json to R2 (or S3 / a second disk). Cheapest viable: $0.05/mo on R2 with no egress. Document a restore-from-JSONL runbook even briefly. [12-infrastructure.md §8](12-infrastructure.md). **~1 day.**

13. **Reconcile the dedup-key drift** between `merge_captures.py:170` (`auction_number, seller, sold_date`) and `feed_refresh.sh` inline python (`seller, auction_number, timestamp[:16], price`). Pick one tuple. [06-data-flows.md "Open questions"](06-data-flows.md). **~half day.**

14. **Install SIGTERM handler in `bot_manager.py`** so `launchctl unload` doesn't orphan half the children. [15-gaps.md §12](15-gaps.md). **~half day.**

Total: ~10 days of focused work for the full 14 items, more like 14-18 calendar days at a sustainable pace. Every one of these survives whichever direction you pick.

---

## Before deciding direction — answer these first

These are the questions that will swing the right direction. Each one is concretely actionable; none requires more code reading.

1. **What's actually running on M4 vs this snapshot?** SSH to M4, `git log -5 ~/whatnot-sniper-m4/` and `ls -la whatnot_auctions.json`. If M4 has drifted significantly past `f7174b7`, the migration starts there, not here. [17-open-questions.md §1](17-open-questions.md).

2. **What do the M4 consumer apps actually call?** `grep -rn "/api/" ~/mazidex-dashboard/ ~/mazi-ui-prototype/`. If they read JSON directly, the FastAPI work in Direction C is wasted. If they hit endpoints that don't exist (404), that's a smoking gun for Direction C. [08-frontend-backend-contract.md "Open question"](08-frontend-backend-contract.md).

3. **What does Neon Launch actually cost at your data volume?** $19/mo is the headline, but their pricing scales with compute hours + storage. Sign up for a free trial, load `whatnot_auctions.json` via `ijson` + COPY ([POSTGRES_MIGRATION_PLAN.md:443](../POSTGRES_MIGRATION_PLAN.md)), and check the actual cost projection.

4. **Is the mobile app blocked on backend, or storage, or both?** If the mobile app team (you) needs `/api/cards` + `/api/seller/{username}` next month, Direction C is forced. If the mobile app is 6 months out, Direction A is feasible.

5. **What's your bot capture trajectory?** If you're at 6 bots and stable, JSON storage holds. If you want to 10× the fleet (eBay Live + Fanatics + Pokemon-only Mini + watches/sneakers), Direction A becomes urgent because the JSON master rewrite will start blocking captures.

---

## Tradeoff matrix

| | A — Postgres now | B — Stabilize monolith | C — Backend-first rebuild |
|---|---|---|---|
| Effort | ~3 weeks focused | ~2-4 weeks spread | ~4-6 weeks |
| Security (leaked creds, XSS) improved? | only via direction-agnostic Week 1-2 | YES directly | only via direction-agnostic Week 1-2 |
| Data-loss risk reduced? | YES — referential integrity, point-in-time recovery | partial — atomic writes + R2 backup | partial — same as B |
| Performance / scale ceiling raised? | YES — drops 2.7 GB rewrite cycle | NO | partial — caching layer in API |
| Unblocks mobile app? | YES — real backend | NO directly | YES — `/api/cards` ships |
| Reversible? | YES — Phase 5/6 dual-write + read flag | YES — incremental | partial — extracted modules are net-positive |
| Recurring $ cost | ~$21/mo (Neon + R2) | $0 (or $2/mo R2 backup) | $0 |
| Risk during refactor | MED — dual-write window | LOW — incremental | MED — `generate_feed.py` extraction |
| Aligns with existing plan doc? | YES — execute as-written | partial — fixes prep work | partial — uses same `json_shim` pattern |

**One honest read:** If you have 3 uninterrupted weeks, Direction A is the highest-leverage. If you have 2 weeks but they're interrupted, Direction B. If the mobile app is on a deadline that beats the DB migration, Direction C.

**The direction-agnostic Week 1-2 work is non-negotiable in all three cases** — that's the floor.

---

## Post-handoff revision (2026-05-19)

Codex's M4 fleet handoff ([see 19-m4-prod-drift-update.md](19-m4-prod-drift-update.md)) materially changes two of the three directions. Read this section as the canonical updated guidance.

### Direction A — REVISED: "Finish the in-flight Postgres cutover"

Direction A as originally written assumed Phase 0 had just landed. Reality on 2026-05-19: **the plan is partially executed.** 19+ tables are already applied to Neon (`auctions`, `auction_identifications`, `auction_images`, `cross_verifications`, `price_history`, `comps`, `sellers`, `active_bots`, `deleted_archive`, `scrape_progress`, `image_assets` + the External Comps Phase 1 tables). The cutover surface is **`mazi_db/` + Neon + the 9009 bridge**, not `mazidex/backend/`.

**Revised scope:**
- Finish `trusted_sales_current` view
- Finish `operational_pending_sales` view
- Complete External Comps Phase 1 tables
- Wire the "publish-ready / image-state" gate
- Build the 9009 compatibility bridge so `mazi-ui-prototype` can read from Neon shards or JSON indistinguishably

**Revised effort:** ~1-2 weeks of focused work (down from ~3) since most DDL is applied.

**Revised cost:** Neon is already running — whatever tier you picked. R2 still needs decision/wiring if not done.

**Revised risk surface:** lower than the original "dual-write window" risk because data is already flowing; the riskier work is the consumer cutover (mazi-ui-prototype reading from Neon-backed APIs vs flat JSON).

### Direction B — Mostly unchanged, with one nuance

The "stabilize-the-monolith" path still applies. The 14-item direction-agnostic Week 1-2 list is unchanged. **But the framing shifts** — "defer the DB" is no longer accurate because the DB is partly live. Read Direction B today as: **invest in security + observability + atomic-write hygiene while the migration lane runs in parallel.** That parallel-work pattern is exactly what's already happening.

### Direction C — OBSOLETE

`mazidex/backend/` is deleted on M4 prod. There is no "backend-first rebuild around mazidex/backend" because the target no longer exists.

**Natural successor question** (not yet a direction — needs your decision): Should the canonical API surface be:

- **C-alt-1**: The 9019 service (`/api/decision` is already its only live route) — extend it into the full read API
- **C-alt-2**: `mazidex-dashboard`'s FastAPI server on port 8765 — already has `/sales.json`, `/gauges.json`, `/fleet-live.json` etc.; expand it
- **C-alt-3**: A new clean FastAPI server backed by `mazi_db/` — minimal carry-over from the deleted `mazidex/backend/`

This is now a design call to put back on the table once the migration cutover lands.

### Updated tradeoff matrix

| | A — Finish Postgres cutover | B — Stabilize monolith | C-alt (TBD) |
|---|---|---|---|
| Effort | ~1-2 weeks focused | ~2-4 weeks spread | ~2-4 weeks once decided |
| Security (leaked creds, XSS) improved? | only via Week 1-2 | YES directly | only via Week 1-2 |
| Data-loss risk reduced? | YES — referential integrity at the DB layer | partial — atomic writes + R2 backup | depends on C-alt choice |
| Performance / scale ceiling raised? | YES — 2.7 GB rewrite goes away once `mazi_db/` reads dominate | NO | YES if C-alt-3 |
| Unblocks mobile app? | YES — Neon-backed API can land in 1-2 wks | NO directly | YES |
| Reversible? | YES — dual-write still in place per plan | YES — incremental | depends |
| Recurring $ cost | Neon tier already paid; +$2/mo if R2 added | $0 (or $2/mo R2) | depends |
| Aligns with current lane work? | YES — that's `9009 TO NEON`'s active path | YES — parallel-safe | TBD |

### Critical operator-blocked items (independent of direction)

- **Rotate the 4 leaked credentials.** Codex confirmed none are rotated. This is gating any external publication of this audit.
- **kkconsignment reconciliation.** Pick the canonical rule (per-show qualified, per [19 §1](19-m4-prod-drift-update.md)), reconcile the 4 stale ban sites.
- **`whatnot_auctions_from_m3.json` (2.7 GB) retirement plan.** Either backfill into Neon and delete, or document it as a permanent archive.
