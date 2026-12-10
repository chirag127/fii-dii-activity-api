# FII/DII Activity API

**Daily FII/DII net buy/sell activity for Indian markets — scraped by GitHub Actions, served as static JSON. Zero servers, zero ongoing cost.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/chirag127/fii-dii-activity-api?style=flat)](https://github.com/chirag127/fii-dii-activity-api/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/chirag127/fii-dii-activity-api)](https://github.com/chirag127/fii-dii-activity-api/commits)
[![Python](https://img.shields.io/badge/python-3.11%2B-3776ab)](https://www.python.org/)
[![CI](https://github.com/chirag127/fii-dii-activity-api/actions/workflows/ci.yml/badge.svg)](https://github.com/chirag127/fii-dii-activity-api/actions/workflows/ci.yml)

Daily **FII** (Foreign Institutional Investors) and **DII** (Domestic Institutional
Investors) net buy/sell activity for Indian equity markets — scraped by GitHub Actions
and served as static JSON via GitHub Pages and `raw.githubusercontent.com`. A Python
job runs after NSE close, validates the parse, commits it to the repo (git-as-DB), and
GitHub Pages publishes a self-contained site + the raw JSON API.

- **Live site:** https://chirag127.github.io/fii-dii-activity-api/
- **GH Pages (canonical API/landing):** https://chirag127.github.io/fii-dii-activity-api/
- **Repo:** https://github.com/chirag127/fii-dii-activity-api

⭐ If this is useful, please **star the repo** — it helps others find it.

![FII/DII Activity API — live site](docs/screenshot.png)

<sub>Live site screenshot, auto-captured from the deployed page by `fii-dii` screenshot tooling.</sub>

## Contents

- [Data flow](#data-flow) · [Chart](#chart) · [Endpoints](#endpoints-static-json) · [Response shape](#response-shape-latestjson)
- [How it works](#how-it-works) · [Project layout](#project-layout) · [CLI reference](#cli-reference)
- [Quick start](#quick-start) · [Configuration](#configuration) · [Testing](#testing) · [Schedule](#schedule)

## Data flow

```mermaid
flowchart LR
  subgraph cron["GitHub Actions (weekdays 13:00 UTC)"]
    F["Scrape<br/>NSE → Groww → Moneycontrol → placeholder"] --> V["Validate<br/>6 finite fields · buy−sell≈net · complete FII+DII"]
    V --> W["Write data/&lt;date&gt;.json<br/>+ data/latest.json"]
    W --> C["Regenerate README chart"]
    C --> G["git commit + rebase + push (git-as-DB)"]
  end
  G -->|push to main| B["deploy.yml → scripts/build-site.mjs → _site/"]
  B --> P["GitHub Pages (canonical API)"]
  G -.mirrors.-> M["raw.githubusercontent · jsDelivr · Statically"]
```

## Chart

<!-- CHART:BEGIN -->
**FII vs DII net equity flow (₹ crore, most recent sessions)**

```mermaid
xychart-beta
    title "FII net (line 1) vs DII net (line 2) — INR crore"
    x-axis ["11-02", "11-03", "11-04", "11-05", "11-06", "11-08", "11-09", "11-11", "11-12", "11-13", "11-16", "11-17", "11-18", "11-19", "11-20", "11-23", "11-25", "11-26", "11-27", "11-30"]
    y-axis "Net (INR cr)" -10445 --> 14975
    line [3114.68, 6836.81, 7284.03, 14974.68, 13749.82, -0.25, 7212.22, 12563.33, 7830.6, 5736.55, 4864.68, 4195.38, 5866.78, 7411.41, 10308.42, 5672.99, 4479.08, 5843.33, 1634.33, 6305.37]
    line [-392.2, -3678.85, -3712.23, -10444.54, -5968.7, -700.31, -7172.53, -8434.53, -6331.17, -2253.58, -3519.05, 196.93, -3159.9, -1356.57, -4859.8, -2760.12, 4018.72, 5630.72, -556.42, -2305.55]
```

<sub>FII = first line, DII = second line. Auto-generated from `data/` by `python -m fii_dii.chart` on each scrape. Last 20 session(s).</sub>
<!-- CHART:END -->

## Endpoints (static JSON)

The **canonical** base URL is GitHub Pages — it never expires and has no external DNS
dependency. The raw and CDN URLs are equivalent mirrors of the same committed data.

| URL | Description |
| --- | --- |
| `https://chirag127.github.io/fii-dii-activity-api/data/latest.json` | **Canonical** — most recent scrape |
| `https://chirag127.github.io/fii-dii-activity-api/data/<YYYY-MM-DD>.json` | Canonical — a specific day |
| `https://raw.githubusercontent.com/chirag127/fii-dii-activity-api/main/data/latest.json` | Mirror via raw (no Pages dependency) |
| `https://raw.githubusercontent.com/chirag127/fii-dii-activity-api/main/data/<YYYY-MM-DD>.json` | Mirror via raw — a specific day |
| `https://cdn.jsdelivr.net/gh/chirag127/fii-dii-activity-api@main/data/latest.json` | Mirror via jsDelivr CDN (cached, fast) |
| `https://cdn.statically.io/gh/chirag127/fii-dii-activity-api/main/data/latest.json` | Mirror via Statically CDN |

Machine-readable contract: [`openapi.yaml`](./openapi.yaml) — OpenAPI 3.1, two GET
endpoints, four equivalent servers (import into RapidAPI, Postman, Swagger UI, etc.):

| Method + path | operationId | Purpose |
| --- | --- | --- |
| `GET /latest.json` | `getLatest` | Most recent daily FII/DII payload |
| `GET /{date}.json` | `getByDate` | Payload for a specific `YYYY-MM-DD` trading day (404 if none) |

## Response shape (`latest.json`)

```json
{
  "date": "2026-07-21",
  "source": "nse",
  "equity":     { "fii_buy": 5917.71, "fii_sell": 5004.12, "fii_net": 913.59, "dii_buy": 6440.88, "dii_sell": 5165.66, "dii_net": 1275.22 },
  "derivative": { "fii_buy": 0, "fii_sell": 0, "fii_net": 0, "dii_buy": 0, "dii_sell": 0, "dii_net": 0 }
}
```

`source` is one of `nse`, `groww` (primary working source), `moneycontrol` (fallback),
or `placeholder` (all failed → all zeros). All values are INR crores. `equity` is the
Capital Market (cash) segment; `derivative` is reserved for F&O and is currently always
zero (the upstreams report cash only).

## How it works

1. **Fetch** — `scrape.py` tries NSE's `fiidii` JSON API, then Groww's server-rendered
   cash data (primary working source), then Moneycontrol; if all fail it writes an
   all-zero `placeholder`.
2. **Parse** — `selectolax` reads the server-rendered tables; `toNumber`-style
   normalization handles `1,234.50`, `₹`, and accounting `(913.59)` → `-913.59`.
3. **Validate** — a scrape is accepted **only if it validates and carries complete FII
   _and_ DII equity data** (all six fields finite, `buy − sell ≈ net` within ±1 cr) — a
   partial or all-zero parse is rejected and falls through to the next source, so a bad
   upstream can never overwrite good data with zeros.
4. **Write** — the accepted payload is written to `data/<date>.json` + `data/latest.json`
   (git-as-DB: committed back with a rebase-before-push guard).
5. **Publish** — the chart is regenerated, the commit is pushed, and `deploy.yml`
   rebuilds the self-contained static site to GitHub Pages; mirrors follow automatically.

## Project layout

| Path | Purpose |
| --- | --- |
| `src/fii_dii/__main__.py` | Scrape entry point (CLI `fii-dii-scrape`) — NSE → Groww → Moneycontrol → placeholder, validates, writes `data/`. |
| `src/fii_dii/scrape.py` | Per-source fetchers: `try_nse`, `try_groww`, `try_moneycontrol`. |
| `src/fii_dii/schema.py` | Pure, tested core: `build_payload`, `validate_payload`, `has_complete_equity`. |
| `src/fii_dii/chart.py` | Regenerates the Mermaid chart between the `<!-- CHART -->` markers (CLI `fii-dii-chart`). |
| `scripts/build-site.mjs` | Builds the static site GitHub Pages serves (`_site/`): `index.html` with inline SVG charts, plus `data/`, `api/`, `schemas/` and `openapi.yaml`. Used by `deploy.yml`. |
| `scripts/build-readme.mjs` | Regenerates the data block and SVG charts in this README (run by `scrape.yml`). |
| `src/fii_dii/build_site.py` | Alternative static build into `dist/` with a client-side chart (CLI `fii-dii-build`). Not used by `deploy.yml`. |
| `src/fii_dii/manifest.py` | Builds a data manifest (CLI `fii-dii-manifest`). |
| `src/fii_dii/screenshot.py` | Captures `docs/screenshot.png` from the live/local site via Playwright. |
| `src/fii_dii/backfill.py` | One-off historical backfill of `data/`. |
| `data/*.json` | The API payloads — one file per trading day plus `latest.json`. |
| `openapi.yaml` | OpenAPI 3.1 contract. |
| `.github/workflows/` | `scrape.yml` (cron), `ci.yml` (tests), `deploy.yml` (Pages), `megalinter.yml`. |

## CLI reference

Installed as console scripts (see `pyproject.toml`):

| Command | Purpose |
| --- | --- |
| `fii-dii-scrape` | Fetch today's data → `data/<today>.json` + `data/latest.json` |
| `fii-dii-chart` | Regenerate the README Mermaid chart from `data/` |
| `fii-dii-manifest` | Build the data manifest |
| `fii-dii-build` | Build the static site (`dist/`) — what GitHub Pages serves |

## Quick start

```bash
pip install -e ".[dev]"
python -m pytest -q               # offline test suite (deterministic)

fii-dii-scrape                    # real scrape (NSE may 404 from non-browser IPs — expected, falls back)
fii-dii-chart                     # refresh the README chart
node scripts/build-site.mjs       # build the Pages site into _site/
```

## Configuration

Env vars only — never hardcoded. Names + purpose:

| Variable | Purpose |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Telegram bot token for daily notify (optional) |
| `TELEGRAM_CHAT_ID` | Target Telegram chat id (optional) |
| `SITE` | Base URL for the screenshot tool (defaults to the live site) |

## Testing

`python -m pytest -q`. The suite covers `toNumber`/parse edge cases, payload
validation and `has_complete_equity`, every committed `data/*.json` being schema-valid,
the README chart block being present, and `openapi.yaml` being a valid 3.1 spec that
documents both endpoints and all servers. CI (`ci.yml`) runs the offline suite on every
push and PR; `deploy.yml` builds the site on every push to `main`.

## Schedule

Weekdays 13:00 UTC (`0 13 * * 1-5`, ~18:30 IST, after NSE close), with a fallback run at
16:17 UTC because GitHub sometimes drops scheduled runs. Each run also backfills the last
~20 sessions from Groww, so a missed day heals on the next run. Manually re-runnable via
the **scrape** workflow (`workflow_dispatch`).

## Part of the broader fleet

One of ~80 solo-run sites in a family of finance tools, blogs, and utilities. This
one is **hosted free on GitHub Pages + GitHub Actions** (no Cloudflare, no backend,
no ongoing cost) — the scrape runs on free Actions minutes and the data is served
as static files.

## Contributing

Issues and PRs welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md) and
[SECURITY.md](./SECURITY.md). Conventional commits — they **are** the changelog.

## License

MIT © Chirag Singhal

## Status / roadmap

Stable, running daily. Roadmap: derivatives (F&O) block once a keyless source exposes
it, longer historical backfill.

---

**Disclaimer:** General information, not investment advice. Institutional-flow data is
descriptive, not a trade signal — do your own research.

<!-- DATA:BEGIN -->
## Latest reading

**2026-11-30** — FII +6,305 cr · DII −2,306 cr · combined +4,000 cr

| Metric | Value |
| :--- | ---: |
| Sessions archived | 92 |
| FII cumulative (30d) | +1,30,007 cr |
| DII cumulative (30d) | −33,666 cr |
| Latest session | 2026-11-30 |

![FII vs DII daily net flows](docs/assets/daily-flows.svg)

![Cumulative institutional flow](docs/assets/cumulative-flows.svg)

## Recent sessions

| Date | FII net (₹ cr) | DII net (₹ cr) | Combined |
| :--- | ---: | ---: | ---: |
| 2026-11-30 | +6,305 | −2,306 | +4,000 |
| 2026-11-27 | +1,634 | −556 | +1,078 |
| 2026-11-26 | +5,843 | +5,631 | +11,474 |
| 2026-11-25 | +4,479 | +4,019 | +8,498 |
| 2026-11-23 | +5,673 | −2,760 | +2,913 |
| 2026-11-20 | +10,308 | −4,860 | +5,449 |
| 2026-11-19 | +7,411 | −1,357 | +6,055 |
| 2026-11-18 | +5,867 | −3,160 | +2,707 |
| 2026-11-17 | +4,195 | +197 | +4,392 |
| 2026-11-16 | +4,865 | −3,519 | +1,346 |
| 2026-11-13 | +5,737 | −2,254 | +3,483 |
| 2026-11-12 | +7,831 | −6,331 | +1,499 |

## Live URLs

| Host | URL | Role |
| :--- | :--- | :--- |
| GitHub Pages | https://chirag127.github.io/fii-dii-activity-api/ | canonical (domain-independent) |

## API

| Endpoint | Payload |
| :--- | :--- |
| `api/v1/data.json` | every session |
| `api/v1/index.json` | date index |
| `data/latest.json` | latest session only |
| `data/<YYYY-MM-DD>.json` | one session |

<!-- DATA:END -->
