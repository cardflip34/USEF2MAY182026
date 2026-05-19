# Raw notes — dependency audit

Worktree: `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65`
Date: 2026-05-18

## Discovery

### File search

```
find . -name "requirements*.txt" -not -path '*/venv/*' -not -path '*/.git/*'
  -> ONLY /mazidex/backend/requirements.txt

find . -name "pyproject.toml" -not -path '*/venv/*'
  -> (nothing)

find . -name "Pipfile*" -not -path '*/venv/*'
  -> (nothing)

find . -name "package.json" -not -path '*/node_modules/*' -not -path '*/.claude/*'
  -> (nothing)

find . -maxdepth 3 -name "setup.py" / "*.cfg" / "*.toml"
  -> (nothing)

find . -maxdepth 3 -name "venv" -type d
  -> (none INSIDE this worktree; PARENT repo at ~/whatnot-sniper/venv DOES have one — Python 3.9 streamlit/psycopg env)
```

So the repo is effectively **un-pinned at the top level**.

### Python files
- 85 `.py` files at top level (`ls *.py | wc -l = 85`).
- Plus `mazidex/backend/app/**/*.py` (10 files) and `ops/scheduled_show_planner.py`.

### Unique top-level external modules imported (after stripping stdlib/local)
PIL, Quartz, cv2, fastapi, google (both genai + generativeai), numpy, playwright, pydantic, pyautogui, pytesseract, requests, selenium, supabase, webdriver_manager, bs4 (lazy import inside functions).

## Manifest 1: `/mazidex/backend/requirements.txt` (the only checked-in manifest)

5 lines, all pinned with `==`. Contents verbatim:

```
fastapi==0.115.5
uvicorn[standard]==0.32.1
pydantic==2.10.2
httpx==0.28.0
apscheduler==3.11.0
```

Release dates (from pypi):
- fastapi 0.115.5 — 2024-11-12 (~18 months old as of 2026-05-18)
- uvicorn 0.32.1 — 2024-11-20
- pydantic 2.10.2 — 2024-11-26
- httpx 0.28.0 — late 2024 (0.28.1 was 2024-12-06; 0.28.0 a few days earlier)
- apscheduler 3.11.0 — 2024-11-24

Current latest on pypi (2026-05-18):
- fastapi 0.136.1 (we're ~21 minor versions behind)
- uvicorn 0.47.0 (~15 behind)
- pydantic 2.13.4 (3 minor behind)
- httpx 0.28.1 (tiny patch — fine)
- apscheduler 3.11.2 (patch — fine)

**No lockfile** — `requirements.txt` IS the lock (every entry is `==`). That's acceptable but transitive deps are not pinned.

## Manifest 2 (de-facto, NOT a real manifest): `m4_mini_bootstrap.sh`

This is a one-shot install shell script for fresh Mac Minis. It contains the actual blessed pin set used for production bots/scrapers. Quoting lines 24-43:

```
$PY -m pip install \
  playwright==1.58.0 \
  google-generativeai==0.8.6 \
  google-genai==1.47.0 \
  opencv-python==4.13.0.92 \
  numpy==2.0.2 \
  pillow==11.3.0 \
  httpx==0.28.1 \
  requests \                # FLOATING
  beautifulsoup4 \          # FLOATING
  lxml \                    # FLOATING
  python-dotenv \           # FLOATING
  postgrest
[...]
$PY -m pip install fastapi==0.115.5 uvicorn==0.32.1 pydantic==2.10.2 apscheduler==3.11.0
```

Pinned (==): playwright, google-generativeai, google-genai, opencv-python, numpy, pillow, httpx, fastapi, uvicorn, pydantic, apscheduler.
Floating (no version): requests, beautifulsoup4, lxml, python-dotenv, postgrest.

Release dates of pinned:
- playwright 1.58.0 — 2026-01-30 (~3.5 months old, fine)
- google-generativeai 0.8.6 — 2025-12-16 (last release of that SDK!)
- google-genai 1.47.0 — 2025-10-29 (current line is 2.x as of May 2026)
- opencv-python 4.13.0.92 — 2026-02-05 (current)
- numpy 2.0.2 — 2024-08-26 (very old; numpy is at 2.4.6 now)
- pillow 11.3.0 — 2025-07-01 (current line is 12.2.0)

**This file is NOT a manifest** — it's a shell installer. If the team thinks of it as their "real" manifest, that's a process problem. It is also tied to one Python version (3.11 via Homebrew) — explicitly so per line 17 and 19-20.

## Lockfile state

- No `poetry.lock`, no `Pipfile.lock`, no `requirements*.lock`.
- `mazidex/backend/requirements.txt` is fully `==`-pinned (5 lines) — counts as a partial lock for the FastAPI app only.
- Top-level bots/scrapers have NO lockfile.

## Python interpreter situation

- System python is `/usr/bin/python3` → 3.9.6 (Apple-shipped CommandLineTools, 2021 vintage).
- `python3.10`, `python3.11`, `python3.12`, `python3.13` NOT in PATH.
- `m4_mini_bootstrap.sh` explicitly installs `python@3.11` and symlinks `~/bin/python3 -> 3.11` (lines 17, 52-56).
- `~/whatnot-sniper/venv/` (in PARENT repo, NOT this worktree) is Python 3.9 — `home = /Library/Developer/CommandLineTools/usr/bin`, `version = 3.9.6`. Contents: streamlit, psycopg3, pandas, boto3 — looks like a separate tooling venv (data-export / streamlit-dashboard maybe), NOT the bot venv.

**Python 3.9 is end-of-life Oct 2025.** If bots actually run under system 3.9, they're on EOL Python. Bootstrap script does install 3.11, so production may be fine; dev box may not be.

## Installed packages (user-site `~/Library/Python/3.9/lib/python/site-packages/`)

Sampled via `python3 -m pip list`. Highlights:
- google-generativeai 0.8.6 ✓
- google-genai 1.47.0 ✓
- playwright 1.58.0 ✓
- pydantic 2.12.5 (manifest pins 2.10.2 — DRIFT)
- httpx 0.28.1 (manifest pins 0.28.0 — DRIFT)
- opencv-python 4.13.0.92 ✓
- numpy 2.0.2 ✓
- pillow 11.3.0 ✓
- requests 2.32.5
- beautifulsoup4 4.14.3
- supabase 2.28.3, postgrest 2.28.3
- pyautogui 0.9.54
- pyobjc-framework-Quartz 11.1, pyobjc-framework-Cocoa 11.1
- pytesseract 0.3.13
- urllib3 2.6.3

**NOT installed but referenced in code:**
- fastapi — used in mazidex but not in user-site at all
- uvicorn — same
- apscheduler — same (and not imported anywhere)
- selenium — referenced by `ebay_completed_scraper.py`
- webdriver_manager — referenced by `ebay_completed_scraper.py`
- lxml — declared in bootstrap.sh, never imported
- python-dotenv — declared in bootstrap.sh, never imported (the project rolls its own `.env` parser in `sync_to_supabase.py` lines 23-33)

## Imported but undeclared (no manifest at all)

| Import | Used in | Installed? | In which manifest? |
| --- | --- | --- | --- |
| `pytesseract` | card_reader.py | yes (0.3.13) | NEITHER |
| `pyautogui` | auto_bidder.py, master_bot.py, whatnot_screengrabber.py | yes (0.9.54) | NEITHER |
| `Quartz` (pyobjc-framework-Quartz) | whatnot_screengrabber.py | yes (11.1) | NEITHER |
| `supabase` | sync_to_supabase.py | yes (2.28.3) | NEITHER (only `postgrest` is in bootstrap.sh, and unpinned) |
| `cv2` (opencv-python) | run_bot.py + 13 others | yes (4.13.0.92) | bootstrap.sh only |
| `PIL` (Pillow) | whatnot_screengrabber.py, card_reader.py, rescan_unscanned.py | yes (11.3.0) | bootstrap.sh only |
| `numpy` | 12 files | yes (2.0.2) | bootstrap.sh only |
| `requests` | 9 files | yes (2.32.5) | bootstrap.sh only, UNPINNED |
| `beautifulsoup4` | run_bot.py:1307, ebay_scraper.py:28 | yes (4.14.3) | bootstrap.sh only, UNPINNED |
| `selenium` | ebay_completed_scraper.py | **NO** | NEITHER — script is broken on default env |
| `webdriver_manager` | ebay_completed_scraper.py | **NO** | NEITHER — script is broken on default env |

## Declared but unused

| Declared | Where | Imported? |
| --- | --- | --- |
| `apscheduler==3.11.0` | mazidex/backend/requirements.txt | NO — backend uses `threading` for cache reload (cache.py) |
| `httpx==0.28.0` | mazidex/backend/requirements.txt | NO Python file imports `httpx` anywhere |
| `lxml` (unpinned) | m4_mini_bootstrap.sh:34 | NO `from lxml` / `import lxml` anywhere |
| `python-dotenv` (unpinned) | m4_mini_bootstrap.sh:35 | NO `from dotenv` / `import dotenv` anywhere; project parses `.env` manually |
| `postgrest` (unpinned) | m4_mini_bootstrap.sh:36 | NO direct import; only used transitively by `supabase` |

## Duplicated-purpose deps

1. **OLD vs NEW Gemini SDK both installed AND both declared**:
   - `google-generativeai==0.8.6` — legacy SDK, used in 1 file (`rescan_unscanned.py`).
   - `google-genai==1.47.0` — new official SDK, used in 16 files (run_bot.py, scrub_data.py, batch_identify.py, etc).
   - These are DIFFERENT packages; running both is wasteful. The 1 stale user of the old SDK should be migrated.
   - **`google-genai` is at 2.4.0 latest** (May 2026) — the project is on the 1.x line which is ~7 months behind. Worth a check whether 2.x is breaking-change.
   - **`google-generativeai` had its FINAL release 0.8.6 on 2025-12-16** — it's a dead SDK. Pinning it is fine but anything depending on it should be migrated.

2. **`requests` AND `httpx`** — `requests` is actively used in 9 files; `httpx` is declared but never imported. Easy cleanup.

3. **`selenium` AND `playwright`** — playwright is the production tool (37 files). Selenium is only in `ebay_completed_scraper.py`, isn't installed, and isn't declared. Either drop the file or convert it to playwright.

4. **`beautifulsoup4` AND `lxml`** — lxml is declared in bootstrap.sh but never imported. bs4 can parse with the stdlib `html.parser`; lxml as a backend is faster but optional. Looks like dead dep.

5. **`supabase` AND `postgrest`** — `supabase` re-exports postgrest functionality. Declaring `postgrest` separately and unpinned is redundant.

## macOS-specific / unusual deps

- `pyobjc-framework-Quartz==11.1` (installed, not declared) — used in `whatnot_screengrabber.py` for native macOS screen capture.
- `pyobjc-framework-Cocoa==11.1` — transitive dep of pyautogui/Quartz.
- `pyautogui==0.9.54` — auto_bidder, master_bot, screengrabber. Cross-platform but typical macOS use.
- `pytesseract==0.3.13` — depends on system `tesseract` binary (must be `brew install tesseract`).
- `opencv-python==4.13.0.92` — wheel includes native libs; pinned.

Note: `pyobjc-framework-Quartz` is at 12.0 upstream; on 11.1.

## Bot/scraper browser binding

- **Playwright 1.58.0** is the production browser binding (37 files import `playwright.sync_api`).
- Bootstrap installs `chromium` via `playwright install chromium` (line 39).
- Chromium binary is NOT pinned independently — Playwright bundles a known-good version per Playwright release. Upgrading Playwright cleanly will upgrade Chromium.
- `selenium` + `webdriver_manager` referenced by one script (`ebay_completed_scraper.py`), but **neither is installed nor declared** — that scraper currently fails on import. ChromeDriverManager() would also need a Chrome install on the box.
- No `undetected-chromedriver`. No `pyppeteer`. No `requests-html`.

## Gemini SDK detail

CLAUDE.md says `GEMINI_API_KEY` env var. The project uses BOTH SDKs simultaneously:

- **OLD: `google-generativeai==0.8.6`** — `rescan_unscanned.py:` `import google.generativeai as genai`. Final release was 2025-12-16; deprecated.
- **NEW: `google-genai==1.47.0`** — `from google import genai` in 16 files including run_bot.py, scrub_data.py, batch_identify.py, recrop_cards.py, smart_capture.py.

`google-genai` is the actively-developed SDK. Latest on pypi 2026-05-18: **2.4.0** (the project is on 1.47.0, ~7 months behind, and a major-version boundary has passed).

The CLAUDE.md note "4.7 cutoff is January 2026" suggests Anthropic 4.7 cutoff would be aware of `google-genai` 1.x; **2.x came AFTER cutoff so we can't speak to its breaking changes from memory**. Verify any migration path against changelogs before bumping.

## `pip list --outdated` output (against user-site Python 3.9.6)

Run successfully read-only. Notable lag:

- altgraph 0.17.2 → 0.17.5
- cryptography 46.0.6 → 48.0.0
- google-ai-generativelanguage 0.6.15 → 0.11.0
- packaging 26.0 → 26.2
- playwright 1.58.0 → 1.60.0
- postgrest 2.28.3 → 2.30.0
- protobuf 5.29.6 → 6.33.6 (major!)
- pydantic 2.12.5 → 2.13.4 (yes, the installed copy is newer than the declared 2.10.2)
- pydantic_core 2.41.5 → 2.46.4
- pyobjc-framework-Quartz 11.1 → 12.0
- supabase 2.28.3 → 2.30.0
- setuptools 58.0.4 → 82.0.1 (very old; setuptools 58 is from 2021)
- six 1.15.0 → 1.17.0
- wheel 0.37.0 → 0.47.0

setuptools 58.0.4 and wheel 0.37.0 are 4+ year-old; that's the user-site never having been refreshed.

## Other shell scripts that mention pip

```
ebay_scraper.py:31              print("  pip3 install requests beautifulsoup4 --break-system-packages")
prototype_video_bot.py:38       print("ERROR: pip install google-genai", file=sys.stderr)
prototype_video_bot.py:44       print("ERROR: pip install playwright && playwright install chromium", file=sys.stderr)
ops/scheduled_show_planner.py:770   "`pip install playwright && playwright install chromium`."
```

These are user-facing error hints, not actual installers — but they confirm the "no real manifest" status; instructions live inside the very scripts that fail.

## Gitignore relevant lines

```
.env
.env.*
.env.save
venv/
.venv/
env/
```

So venv directories are correctly excluded. No `requirements.lock` or `pip-tools` artifact mentioned.

## CVE / EOL flags (without pip-audit)

- **Python 3.9 itself** — system python is 3.9.6; 3.9 hit EOL on 2025-10-31. Anything still on it is unsupported.
- **setuptools 58.0.4** in user-site — well-known prior vulns; the venv is just very stale.
- **fastapi 0.115.5** is fine (no known CVEs in that line as of my knowledge).
- **pydantic 2.10.2** is fine.
- **playwright 1.58.0** is fine.
- **numpy 2.0.2** is from Aug 2024; numpy moved on to 2.4 since; no CVE I'm aware of.
- **pillow 11.3.0** — note Pillow has had several CVEs historically; 12.2.0 is current. Probably fine but worth a `pip-audit` pass.
- **google-generativeai 0.8.6** — abandoned SDK; not a security risk on its own, but transitive deps (e.g. google-ai-generativelanguage 0.6.15) lag behind 0.11.0 — possible CVE surface.
- **selenium / webdriver_manager not installed** — script that uses them is dead code that errors at import. Not a security issue, but a reproducibility one.

No `pip-audit` available locally to confirm CVEs; the user should run `pip-audit -r mazidex/backend/requirements.txt` and `pip-audit` against the production Mini's actual env.
