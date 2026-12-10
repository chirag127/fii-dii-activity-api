---
type: Playbook
description: Setup, test, build, lint and manual scrape commands for this repo.
tags: [commands, testing]
generated: { by: claude-code, at: 2026-12-10 }
---

# Commands

- Setup: `pip install -e ".[dev]"` (Python 3.11 or newer).
- Test: `python -m pytest -q`. Healthy: `37 passed, 6 skipped`.
- Live tests: `LIVE=1 python -m pytest tests/test_live.py`.
- Build the Pages site: `node scripts/build-site.mjs` (writes `_site/`).
- Lint: `ruff check --select E4,E7,E9,F src tests`. Healthy: `All checks passed!`
- Manual scrape: `gh workflow run scrape.yml -R chirag127/fii-dii-activity-api`.
