# AGENTS.md

## What this repo is

`fii-dii-activity-api` publishes daily FII and DII net buy and sell figures for
Indian equities as static JSON. A Python job in GitHub Actions scrapes the data,
commits it to `data/` (git as the database), and GitHub Pages serves the site
and the JSON API.

- Live site and API: <https://chirag127.github.io/fii-dii-activity-api/>
- Mirrors: raw.githubusercontent.com, jsDelivr and Statically (see `openapi.yaml`).
- Consumers depend on the repo name and the `data/` paths. Do not rename, move
  or archive the repo, and do not change file paths under `data/`.

## Layout

- `src/fii_dii/`: scraper (NSE, then Groww, then Moneycontrol), schema,
  backfill, manifest and chart code.
- `data/`: one JSON file per trading day, plus `latest.json` and `index.json`.
- `scripts/build-site.mjs`: builds `_site/` for GitHub Pages.
- `scripts/build-readme.mjs`: regenerates the README data block and SVG charts.
- `.github/workflows/`: `scrape.yml` (weekday cron), `ci.yml` (tests),
  `deploy.yml` (Pages), `megalinter.yml` (lint, never blocks).
- `okf/`: OKF v0.3 knowledge bundle. Start at `okf/index.md`.

## Commands

Set up (Python 3.11 or newer):

```sh
pip install -e ".[dev]"
```

Test:

```sh
python -m pytest -q
```

Healthy output ends with `37 passed, 6 skipped` (live tests skip unless `LIVE=1`).

Build the site:

```sh
node scripts/build-site.mjs
```

Healthy output: `built _site/index.html from <n> sessions (latest <date>)`.

Lint (no repo config; CI runs MegaLinter in report-only mode):

```sh
ruff check --select E4,E7,E9,F src tests
```

Healthy output: `All checks passed!`

## Constraints

- The repo is public. Keep private details, local paths, work emails and
  secrets out of every commit. Telegram secrets live only in GitHub secrets.
- Work on `main`. Commit with the GitHub noreply address.
- Fetch the real upstream page before changing a scraper. Never guess selectors.
- The scrape workflow must commit `data/` back with a rebase before push.
- Keep knowledge in `okf/`. Do not create `CLAUDE.md` or `log.md`.

## Knowledge

Read `okf/index.md` first.
