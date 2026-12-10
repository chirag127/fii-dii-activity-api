---
type: Architecture
description: How FII/DII data is scraped, stored in git and served from GitHub Pages.
tags: [architecture, scraper, github-pages]
generated: { by: claude-code, at: 2026-12-10 }
---

# Architecture

- `scrape.yml` runs on weekdays. It runs `fii-dii-scrape` (NSE, then Groww,
  then Moneycontrol, else an all-zero placeholder), then `fii-dii-backfill`
  (all ~20 dated rows Groww serves), `fii-dii-manifest`, `fii-dii-chart` and
  `scripts/build-readme.mjs`. It commits `data/`, `README.md` and `docs/`.
- A payload is accepted only if it validates and has complete FII and DII
  equity data (buy minus sell equals net within 1 crore).
- Groww is the working source from CI. NSE blocks bots; Moneycontrol renders
  with JavaScript.
- `deploy.yml` runs `scripts/build-site.mjs` on every push to `main` and
  deploys `_site/` to GitHub Pages at
  <https://chirag127.github.io/fii-dii-activity-api/>. There is no custom domain.
- `ci.yml` runs the offline pytest suite. `megalinter.yml` reports only.
