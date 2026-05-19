# 10 — Dependencies Audit

Audit of dependency manifests, pins, drift, and reproducibility risk for the Mazi / whatnot-sniper codebase.

Worktree audited: `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`
Date: 2026-05-18.
Read-only. No edits made.

## TL;DR — the headline findings

1. **There is no top-level manifest.** 85 Python files at the repo root with no `requirements.txt`, no `pyproject.toml`, no `Pipfile`, no `setup.py`. The "manifest" that defines the production bot/scraper environment is a shell installer (`m4_mini_bootstrap.sh`) — not a file pip can read. Fresh-clone reproducibility is impossible without that script.
2. **The one real manifest covers ~5% of the codebase.** `mazidex/backend/requirements.txt` has exactly 5 pinned lines for the FastAPI sub-app at `/mazidex/backend/`. Everything else (the bots, scrapers, Gemini pipeline) is unmanaged.
3. **Both Gemini SDKs are installed and used simultaneously.** `google-generativeai` (the deprecated old SDK, final release Dec 2025) and `google-genai` (the new official SDK). Only one stale file uses the old one. Easy cleanup.
4. **Drift exists on the one real manifest.** Manifest pins `pydantic==2.10.2` and `httpx==0.28.0`; user-site has `pydantic==2.12.5` and `httpx==0.28.1`.
5. **One script is broken on the default env.** `ebay_completed_scraper.py` imports `selenium` and `webdriver_manager`; neither is declared anywhere or installed in user-site.
6. **System Python is 3.9.6 (EOL October 2025).** Bootstrap script does install Python 3.11 on fresh Minis but the dev MacBook is presumably on system Python.
7. **Five declared deps are never imported:** `apscheduler`, `httpx`, `lxml`, `python-dotenv`, `postgrest`.
8. **Five imported deps are never declared:** `pytesseract`, `pyautogui`, `Quartz` (pyobjc), `supabase`, `beautifulsoup4` (only in shell installer, unpinned).

## 1. Manifest inventory

| Path | Format | Status |
| --- | --- | --- |
| `mazidex/backend/requirements.txt` | pip `requirements.txt`, all `==` | The only checked-in Python manifest. Covers the FastAPI sub-app only. |
| `m4_mini_bootstrap.sh` | bash script with `pip install` calls | The DE-FACTO manifest for bots/scrapers. Not a file pip can read; only re-runnable by hand. |
| `mazidex/backend/run.sh` | bash launcher | Only invokes `python3 -m uvicorn app.main:app ...` — not a manifest, but reveals the deployment model. |

Files explicitly NOT FOUND (searched, none):
- `pyproject.toml`
- `Pipfile` / `Pipfile.lock`
- `setup.py`, `setup.cfg`
- `package.json` (outside `.claude/`)
- `poetry.lock`, `requirements.lock`

`venv/` exists in the PARENT repo at `~/whatnot-sniper/venv/` (Python 3.9, streamlit/psycopg/pandas/boto3) — appears to be a separate tooling venv, not the bot venv. Not inside this worktree (correctly gitignored).

## 2. Per-manifest dep table

### 2a. `mazidex/backend/requirements.txt` (the only checked-in manifest)

```
fastapi==0.115.5
uvicorn[standard]==0.32.1
pydantic==2.10.2
httpx==0.28.0
apscheduler==3.11.0
```

| Package | Pinned | Released | Latest | Status |
| --- | --- | --- | --- | --- |
| fastapi | 0.115.5 | 2024-11-12 | 0.136.1 | ~18 months old, 21 minor versions behind. No known CVE. |
| uvicorn | 0.32.1 | 2024-11-20 | 0.47.0 | ~18 months old. No known CVE in line. |
| pydantic | 2.10.2 | 2024-11-26 | 2.13.4 | Fine for pydantic v2. **Installed copy is 2.12.5 — pin drift.** |
| httpx | 0.28.0 | early Dec 2024 | 0.28.1 | One patch behind, but **also never imported in Python code** (see §6). |
| apscheduler | 3.11.0 | 2024-11-24 | 3.11.2 | Patch behind, but **also never imported** (see §6). |

### 2b. `m4_mini_bootstrap.sh` lines 24-43 (the de-facto manifest for bots/scrapers)

```
playwright==1.58.0          # released 2026-01-30
google-generativeai==0.8.6  # released 2025-12-16 (final release; SDK deprecated)
google-genai==1.47.0        # released 2025-10-29 (current line is 2.x)
opencv-python==4.13.0.92    # released 2026-02-05
numpy==2.0.2                # released 2024-08-26 (numpy is now at 2.4.6)
pillow==11.3.0              # released 2025-07-01 (pillow is now at 12.2.0)
httpx==0.28.1               # same as backend; one patch ahead of backend's pin
requests                    # FLOATING
beautifulsoup4              # FLOATING
lxml                        # FLOATING — and never imported
python-dotenv               # FLOATING — and never imported
postgrest                   # FLOATING — supabase already re-exports this
fastapi==0.115.5            # duplicate of mazidex pin
uvicorn==0.32.1             # NOTE: bootstrap drops the [standard] extras
pydantic==2.10.2            # duplicate of mazidex pin
apscheduler==3.11.0         # duplicate of mazidex pin
```

CVE status without `pip-audit`: unknown. None of these pinned majors are notoriously vulnerable, but stale Pillow lines and the abandoned `google-generativeai` SDK pulling stale transitive deps (`google-ai-generativelanguage 0.6.15` — current 0.11.0) are surfaces worth scanning.

## 3. Floating versions (reproducibility risk)

Inside `m4_mini_bootstrap.sh`:

- `requests` — used in 9 files. Floating. Currently 2.32.5 in user-site; pypi latest 2.34.2. Floating across machines means two boxes could have different majors. Pin to `requests==2.32.5` or to a known-tested range.
- `beautifulsoup4` — lazy-imported in `run_bot.py:1307` and `ebay_scraper.py:28`. Floating.
- `lxml` — declared, never imported anywhere. Drop it.
- `python-dotenv` — declared, never imported. Project parses `.env` files by hand in `sync_to_supabase.py:23-33`. Drop it.
- `postgrest` — declared, never imported directly. Brought in transitively by `supabase`. Drop it.

`mazidex/backend/requirements.txt` has NO floating versions — all `==`.

## 4. Outdated / EOL flags

- **Python 3.9.6 (system)** — hit EOL 2025-10-31. The bootstrap script installs 3.11 explicitly (`brew install python@3.11`, lines 17 and 19-20) and symlinks `~/bin/python3` to it (lines 52-56). So **production Minis should be 3.11**; the dev MacBook is likely still on 3.9 unless that bootstrap was re-run.
- **fastapi 0.115.5** — fine, no EOL concerns; just very behind (current 0.136.1).
- **pydantic 2.10.2** — fine; the major v2 line is current. Anything on `pydantic<2` would be a real flag.
- **selenium** — referenced but **not installed**; can't EOL-flag what's missing. If reinstalled it should be selenium 4.x; selenium 3 is fully EOL.
- **`google-generativeai 0.8.6`** — last release was 2025-12-16 (SDK is officially deprecated by Google in favor of `google-genai`). Anything still using it is on a dead-end SDK. Only 1 file (`rescan_unscanned.py`) imports it.
- **`google-genai 1.47.0`** — current latest on pypi is `2.4.0` (May 2026). The 1.x line is ~7 months behind, and the 2.x boundary may carry breaking changes — assistant cutoff is Jan 2026 so 2.x is beyond direct knowledge.
- **`numpy 2.0.2`** — Aug 2024 release. numpy moved to 2.1, 2.2, 2.3, 2.4 since. No CVE flag I know of but stale.
- **`pillow 11.3.0`** — Jul 2025. Pillow line is now 12.2.0. Pillow has historically had CVEs; recommend running `pip-audit`.
- **`setuptools 58.0.4` and `wheel 0.37.0`** in the user-site — both from 2021. Very stale base tooling.

## 5. Lockfile state

| Manifest | Lockfile? | Notes |
| --- | --- | --- |
| `mazidex/backend/requirements.txt` | Self-locking — all `==` | But transitive deps are not locked. A clean install today vs three months ago could resolve different starlette / anyio / sniffio. |
| `m4_mini_bootstrap.sh` | None | Five deps float; transitive deps also unlocked. |

There is no `poetry.lock`, no `Pipfile.lock`, no `pip-tools`-generated `requirements.txt` (with hash pins). **Two-machine drift is a real risk** because the same `bash m4_mini_bootstrap.sh` run today vs. last month installs different transitive deps for the floating packages, and there's no record of what's installed on each Mini.

## 6. Unused vs missing deps

### Declared but never imported (5)

| Dep | Declared in | Imported? |
| --- | --- | --- |
| `apscheduler` | `mazidex/backend/requirements.txt:5` + bootstrap.sh:43 | NO. Backend `cache.py` uses `threading` for its reloader, not apscheduler. |
| `httpx` | `mazidex/backend/requirements.txt:4` + bootstrap.sh:31 | NO. Zero `import httpx` anywhere in the repo. |
| `lxml` | bootstrap.sh:34 | NO. |
| `python-dotenv` | bootstrap.sh:35 | NO. `sync_to_supabase.py:23-33` rolls its own env parser. |
| `postgrest` | bootstrap.sh:36 | NO direct import. Transitively used by `supabase`. |

### Imported but never declared in any manifest (5+)

| Import | Used in | Installed in user-site? |
| --- | --- | --- |
| `pytesseract` | `card_reader.py` | yes (0.3.13) |
| `pyautogui` | `auto_bidder.py`, `master_bot.py`, `whatnot_screengrabber.py` | yes (0.9.54) |
| `Quartz` (pyobjc-framework-Quartz) | `whatnot_screengrabber.py` | yes (11.1) |
| `supabase` | `sync_to_supabase.py` | yes (2.28.3) |
| `selenium` + `webdriver_manager` | `ebay_completed_scraper.py` | **NO** — script will error at import |
| `cv2`, `PIL`, `numpy`, `requests`, `beautifulsoup4` | many files | yes — declared ONLY in `m4_mini_bootstrap.sh`, not in any pip-readable manifest |

### Spot-check verifications

Five random manifest entries → imported:
1. `playwright==1.58.0` → 37 files. Heavy use.
2. `google-generativeai==0.8.6` → 1 file (`rescan_unscanned.py`). Stale.
3. `google-genai==1.47.0` → 16 files. Current production SDK.
4. `opencv-python==4.13.0.92` → 14 files via `import cv2`. Used.
5. `apscheduler==3.11.0` → 0 files. UNUSED.

Five random imports → declared:
1. `pytesseract` (`card_reader.py`) → undeclared everywhere.
2. `pyautogui` (`auto_bidder.py` and 2 others) → undeclared.
3. `Quartz` (`whatnot_screengrabber.py`) → undeclared.
4. `supabase` (`sync_to_supabase.py`) → undeclared at the top level (only `postgrest` floats in bootstrap.sh).
5. `selenium` (`ebay_completed_scraper.py`) → undeclared AND uninstalled.

## 7. Duplicated-purpose deps

1. **`google-generativeai` + `google-genai`** — both Google Gemini SDKs, both installed, both declared in bootstrap.sh. The first is officially deprecated (final release 2025-12-16) and used by only `rescan_unscanned.py`. Migrate that file to `google-genai` and drop the legacy SDK.
2. **`requests` + `httpx`** — `requests` is the active HTTP client (9 files). `httpx` is declared in two places (`mazidex/backend/requirements.txt`, `m4_mini_bootstrap.sh`) and never imported. Drop httpx or actually use it (FastAPI testclient often pulls it in transitively anyway).
3. **`selenium` + `playwright`** — `playwright` is the production browser binding (37 files import it). `selenium` exists only in `ebay_completed_scraper.py` and isn't even installed. Either delete that file or port it to playwright. The CLAUDE.md says "ALL bots run NON-headless" — that scraper is the only thing still using selenium and `--headless` (line 13-17 in the file).
4. **`beautifulsoup4` + `lxml`** — bs4 is lazily imported in 2 places; lxml is declared but never imported. Drop lxml.
5. **`supabase` + `postgrest`** — supabase re-exports postgrest. Declaring `postgrest` separately (and unpinned) is redundant.

## 8. macOS-specific / unusual deps

- `pyobjc-framework-Quartz==11.1` — native macOS screen capture, used in `whatnot_screengrabber.py`. (latest is 12.0)
- `pyobjc-framework-Cocoa==11.1` — transitive dep.
- `pyautogui==0.9.54` — mouse/keyboard automation; cross-platform but used here on macOS.
- `pytesseract==0.3.13` — depends on the **system `tesseract` binary** (`brew install tesseract`). That binary is not pinned, not detected in bootstrap.sh, and not mentioned in CLAUDE.md. If a fresh Mini runs `card_reader.py` without `tesseract` installed, it fails.
- `opencv-python==4.13.0.92` — wheel includes native libs; pinned.

None of these macOS deps are declared anywhere. A fresh Linux box would not run these scripts at all.

## 9. Bot/scraper browser binding

- **Production: Playwright 1.58.0** (released 2026-01-30, pypi latest 1.60.0).
- 37 Python files import `playwright.sync_api`. The bots in `run_bot.py`, `bot_manager.py`, `bot_manager_ebay_live.py`, `bot_manager_fanatics.py`, and all `*_scraper.py` files use it.
- Chromium binary is installed via `python3 -m playwright install chromium` (bootstrap.sh line 39). Playwright bundles a known-good Chromium per Playwright release — upgrading Playwright moves the Chromium pin too.
- `selenium` is the orphan: only `ebay_completed_scraper.py` uses it, with `webdriver_manager.ChromeDriverManager` (lines 5-6 of that file). The script asks `--headless`, which contradicts the project rule "ALL bots run NON-headless" (CLAUDE.md). It is not installed in user-site, so the script currently errors on import. **It's dead code from the project's pre-playwright era.**
- No `undetected-chromedriver`, no `pyppeteer`, no `requests-html`. Clean on that front.

## 10. Gemini SDK detail

Both SDKs are installed AND declared in `m4_mini_bootstrap.sh:26-27`:

```
google-generativeai==0.8.6   # OLD/deprecated SDK
google-genai==1.47.0          # NEW official SDK
```

Usage breakdown:
- **OLD `google.generativeai`** — 1 file: `rescan_unscanned.py` uses `import google.generativeai as genai`.
- **NEW `google.genai`** — 16 files: `run_bot.py`, `scrub_data.py`, `batch_identify.py`, `card_reader.py`, `verify_backs.py`, `master_bot.py`, `qc_manager.py`, `smart_capture.py`, `recover_database.py`, `batch_reader.py`, `phase_c_part_a.py`, `phase_c_overnight.py`, `rescan_unknowns.py`, `recrop_cards.py`, `reidentify_all.py`, `prototype_video_bot.py`.

Notes:
- `google-generativeai==0.8.6` is the **final release** of that SDK (2025-12-16). It's deprecated upstream.
- `google-genai==1.47.0` is from 2025-10-29. **pypi latest is 2.4.0 today**. The 2.x boundary is past the assistant's January 2026 knowledge cutoff, so check release notes before bumping for any breaking changes (init API, types module, response shape).
- `google-genai` imports look like `from google import genai` (PEP 420 namespace) — a common gotcha when both SDKs are installed is the `google.*` namespace getting half-shadowed. Currently it works because each only ships its sub-package.

## 11. `pip list --outdated` (ran read-only against system Python user-site)

Successfully executed against `/usr/bin/python3` (3.9.6, user-site `~/Library/Python/3.9/lib/python/site-packages`). This is NOT the production bot env (which is meant to be Python 3.11 per bootstrap), but is what `python3` resolves to on the dev MacBook.

Notable lag:
- `playwright 1.58.0 → 1.60.0`
- `pydantic 2.12.5 → 2.13.4` (and the declared pin in mazidex/backend is even older at 2.10.2 — pin drift)
- `pydantic_core 2.41.5 → 2.46.4`
- `pyobjc-framework-Quartz 11.1 → 12.0`
- `supabase 2.28.3 → 2.30.0`, `postgrest 2.28.3 → 2.30.0`, `realtime 2.28.3 → 2.30.0`, `storage3 2.28.3 → 2.30.0`, `supabase-auth/functions 2.28.3 → 2.30.0` — all supabase-stack at the same minor lag
- `protobuf 5.29.6 → 6.33.6` (MAJOR — proto3 generated code may need regen; relevant to google-* libs)
- `cryptography 46.0.6 → 48.0.0` (MAJOR)
- `setuptools 58.0.4 → 82.0.1` (very stale base)
- `wheel 0.37.0 → 0.47.0` (very stale base)
- `google-ai-generativelanguage 0.6.15 → 0.11.0` (carried by the deprecated old SDK)
- `rich 14.3.3 → 15.0.0` (MAJOR — but `rich` isn't imported by any project Python file; transitively pulled in)
- `idna 3.11 → 3.15`

No pip-audit available locally; recommend running `pip-audit` on the production Mini specifically against the actually-installed env, not against this MacBook's user-site (which has stale tooling from 2021 like setuptools 58).

## Key file paths for follow-up

- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/requirements.txt` — the only checked-in Python manifest (5 lines).
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/m4_mini_bootstrap.sh` — the de-facto bot/scraper installer (lines 24-43). Should be converted to a real `requirements.txt`.
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/ebay_completed_scraper.py` — orphaned selenium-based scraper; deps not declared or installed; currently broken.
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/rescan_unscanned.py` — only consumer of the deprecated `google-generativeai` SDK; migrate to `google-genai`.
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/sync_to_supabase.py:23-33` — hand-rolled `.env` parser (proving `python-dotenv` is dead-declared).
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/mazidex/backend/app/cache.py` — uses `threading` not `apscheduler` (proving apscheduler is dead-declared).
- `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/whatnot_screengrabber.py` — imports `Quartz`, `PIL`, `pyautogui`; macOS-only and undeclared.

## Recommended next steps (out of scope for this read-only audit, but obvious)

1. Promote `m4_mini_bootstrap.sh`'s install list into a real `requirements.txt` at the repo root, with `==` pins for every line.
2. Drop unused declared deps: `apscheduler`, `httpx` (from mazidex), `lxml`, `python-dotenv`, `postgrest`, `google-generativeai`.
3. Add missing declarations: `pytesseract`, `pyautogui`, `pyobjc-framework-Quartz`, `pyobjc-framework-Cocoa`, `supabase`, `requests`, `beautifulsoup4`, `numpy`, `pillow`, `opencv-python`.
4. Decide on `ebay_completed_scraper.py`: port to playwright or delete.
5. Migrate `rescan_unscanned.py` to `google-genai` and drop the legacy SDK.
6. Generate a real lockfile (`pip-tools`-style with `pip-compile --generate-hashes` or `uv lock`).
7. Bump Python to 3.11+ across machines and add a `python_requires` so wrong-version installs fail loudly.
8. Run `pip-audit` against the production Mini's installed env.
