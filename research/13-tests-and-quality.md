# 13 — Tests and code quality

## 1. Test inventory

`find . -name "test_*.py" -o -name "*_test.py" -o -name "tests" -type d` (excluding `venv`/`.git`):

| Path | Kind |
|------|------|
| `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/test_public_access.py` | Exploratory Playwright recon script |
| `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/test_fanatics_rapid.py` | Exploratory Playwright recon script |

- **No `tests/` directories anywhere.**
- **No `pytest.ini`, `tox.ini`, `conftest.py`.**
- The two `test_*.py` files are not unit tests — they have no assertions, no `pytest.fixture`, no `unittest.TestCase`. They use `print()` for output and call live Whatnot/Fanatics URLs. They're throwaway DOM-probing scripts.

### Representative "test"
`/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/test_public_access.py:17-31`:

```python
def test_public():
    pw = sync_playwright().start()
    browser = pw.chromium.launch(
        headless=True,
        args=['--disable-blink-features=AutomationControlled']
    )
    ctx = browser.new_context(
        viewport={'width': 1440, 'height': 900},
        user_agent='Mozilla/5.0 ...'
    )
    page = ctx.new_page()
    print("[TEST] Loading whatnot.com (no login)...")
    page.goto("https://www.whatnot.com", ...)
    ...
```

It's a `print()`-based recon, not an assertion-based test.

**Test framework: none.** No pytest, no unittest, no nose.

## 2. Coverage

- No `coverage.py`, no `pytest-cov`, no `.coveragerc`.
- Not in `mazidex/backend/requirements.txt` (only deps: fastapi, uvicorn, pydantic, httpx, apscheduler).
- No root `requirements.txt` exists — bot/scraper dependencies are not pinned.

## 3. Linters / formatters

`find` for `ruff.toml`, `pyproject.toml`, `setup.cfg`, `.flake8`, `.pylintrc`, `mypy.ini`, `pyrightconfig.json`, `.pre-commit-config.yaml`:

**Zero results.** No linter or formatter is configured.

No `black`, `ruff`, `flake8`, `pylint`, `mypy`, or `pyright` config exists. No `.editorconfig` either.

## 4. Type safety

- `from __future__ import annotations` appears in **one file**: `/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/ops/scheduled_show_planner.py:21`.
- No `mypy.ini`, `pyrightconfig.json`, or `[tool.mypy]` section anywhere.
- Return-type annotation count by file:

| File | `-> ` arrows | Total `def`s |
|------|-------------|--------------|
| `ops/scheduled_show_planner.py` | 16 | (heavily typed, recently written) |
| `generate_feed.py` | 6 | 26 |
| `bot_manager.py` | 3 | 23 |
| `run_bot.py` | 0 | 40 |

### Sample signatures from the three target files

`/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/generate_feed.py`:

```python
def _valid_image(path):                                                  # L33
def detect_category(title="", search_query="", sport=""):                # L42
def generate_html(cards, extra_cards=None, full_db_count=0,
                  full_db_stats=None, full_source_counts=None,
                  player_comp_index=None):                                # L1337
```

`/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/run_bot.py`:

```python
def _read_active_bots():                                                 # L348
def _register_bot(pid, seller, status="active", auction_count=0,
                  last_sale_price=None, stream_url=None, category=None): # L367
class DOMBot:
    def __init__(self):                                                  # L490
    def log_auction(self, auction_num, sold_price, buyer, seller):       # L755
```

`/Users/stavrosai/whatnot-sniper/.claude/worktrees/sweet-chaum-4bfc65/bot_manager.py`:

```python
def score_stream(title, viewers=0, seller="",
                 known_sellers=None, category_hint=None,
                 source_weight=0):                                       # L181
def launch_bot(url, category=None, log_name=None, max_bots=None):        # L608
def check_health(bots):                                                  # L749
```

**Result: legacy code (`run_bot.py`, `generate_feed.py`, `bot_manager.py`, `master_bot.py`) has essentially zero type annotations.** The newer `ops/scheduled_show_planner.py` and `mazidex/backend/app/*` are exceptions — both annotate parameters and returns and import from `typing`/use PEP 604 unions like `list | dict | None`.

The backend uses Pydantic models (`mazidex/backend/app/schemas/responses.py`) for response envelopes, so the FastAPI layer is typed in that narrow sense.

## 5. CI

- `ls .github` → `No such file or directory`.
- **No `.github/workflows/`.**
- **No commit-time test runner of any kind.**

Tests, coverage, lint, type-check, and CI are all absent from this project.
