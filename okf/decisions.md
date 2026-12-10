---
type: Reference
description: Dated decisions and gotchas for the FII/DII activity API.
tags: [decisions, operations]
generated: { by: claude-code, at: 2026-12-10 }
---

# Decisions

- 2026-12-10: The repo homepage points at the GitHub Pages URL. The old custom
  subdomain did not resolve, so the `CNAME` write in `build_site.py` and the
  alias row in the README were removed.
- 2026-12-10: Removed `update.yml`. It ran a Node scraper that no longer
  exists and failed every quarter.
- 2026-12-10: Dependabot tracks `pip` and GitHub Actions. The npm entry
  failed because the repo has no `package.json`.
- 2026-12-10: The scrape job did not fail after 2026-12-01. GitHub skipped
  the scheduled runs from 2026-12-02 to 2026-12-09, and earlier runs started
  hours late. A second weekday cron was added as a fallback. The backfill step
  heals missed days from Groww's last ~20 sessions.
- 2026-12-10: `deploy.yml` also runs after each successful `scrape` run
  (`workflow_run`). Scrape commits are pushed with `GITHUB_TOKEN`, which does
  not start push workflows, so Pages had served stale data after scrapes.
- 2026-12-10: The repo stays standalone. Its URLs are a public API, so it is
  not merged into the `data` umbrella repo.
- `CLAUDE.md` is not used. `AGENTS.md` is the only agent instruction file.
