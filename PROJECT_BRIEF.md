# SoCal Live Music Market Intelligence — Project Brief

## 1. Stakeholder & Problem

**Client:** An independent promoter / talent buyer booking 300–1,500 capacity
rooms across Greater Los Angeles, Orange County, and the Inland Empire.

**Their problem:** Booking decisions are made on instinct. They have no view of
where the market is saturated, whether their ticket pricing is competitive, how
far ahead comparable shows announce, or which touring artists are routing
through neighboring markets without stopping in LA.

**What success looks like:** A refreshed dashboard plus a short written memo
that changes at least one booking decision.

## 2. Objectives

Each objective must be answerable by a documented SQL query against the marts
layer.

| # | Objective | Question |
|---|-----------|----------|
| O1 | Supply mapping | Event volume by submarket × genre × month. Where is the glut? Where is the gap? |
| O2 | Price positioning | How do price bands compare across genre, venue capacity tier, and announcement lead time? |
| O3 | On-sale timing | How far in advance do comparable shows go on sale, and what is the seasonal shape of on-sale volume? |
| O4 | Routing gaps | Which artists played San Diego, Las Vegas, Phoenix, or the Bay Area in the window but skipped Greater LA? |

O4 is the headline deliverable — it converts directly into a booking target list.

## 3. Data Sources

### Ticketmaster Discovery API v2 (primary)
- Base: `https://app.ticketmaster.com/discovery/v2/`
- Auth: `apikey` query parameter, from `TICKETMASTER_API_KEY`
- Quota: 5,000 calls/day, 5 requests/second
- **Hard constraint:** deep paging is limited such that `size * page < 1000`.
  `size` maxes at 200. Any slice matching >1,000 events cannot be fully
  retrieved and MUST be subdivided.
- Endpoints used: `/events`, `/venues`, `/attractions`, `/classifications`
- Useful fields: event id, name, dates (`start.dateTime`, `sales.public.startDateTime`),
  `priceRanges[].min/max/currency`, `_embedded.venues[]` (incl. lat/long,
  capacity where present), `_embedded.attractions[]`, `classifications[]`

### US Census ACS 5-Year (secondary, week 2)
- Population and median household income by county / ZCTA
- Used to normalize event supply against market size (events per 100k residents)
- Free API key required for sustained use

### Explicitly NOT used
- **Spotify audio-features / audio-analysis.** Deprecated 2024-11-27; new apps
  receive 403. Do not add it, do not suggest it, do not scaffold around it.

## 4. Ingestion Design

### Partition strategy — adaptive recursive splitting
1. Define a slice as (geo scope × classification × date window).
2. Request page 0 with `size=200`. Read `page.totalElements`.
3. If `totalElements > 1000`, bisect the date window and recurse on both halves.
4. If `totalElements <= 1000`, page through fully and emit.
5. Guard: stop recursion at a 1-day window; log a warning if a single day still
   exceeds 1,000 and fall back to splitting by classification.

Market and classification IDs are discovered from `/classifications` and cached
as a seed file. Do not hardcode IDs found in documentation or blog posts.

### Landing
- Path: `data/raw/{source}/{ingest_date}/{slice_id}.json.gz`
- Raw responses are written **unmodified** — no parsing, no filtering, no
  flattening at ingest time.
- Raw files are committed to git. This is the immutable, versioned raw layer.
- Every run appends one row to a run log: ingest_date, slices, API calls made,
  events retrieved, duration, errors.

### Reliability
- Exponential backoff on 429 and 5xx; respect `Rate-Limit-Reset` header.
- Client-side throttle to stay under 5 req/s.
- A failed slice must not abort the run — log it and continue.
- The run is idempotent: re-running for the same ingest_date overwrites that
  date's partition cleanly.

## 5. Warehouse & Modeling

**Engine:** DuckDB, file at `data/warehouse.duckdb`. **Never committed** —
rebuilt from raw on every run. Raw is the source of truth.

**Transform:** dbt-core with dbt-duckdb.

### Layers
- `staging/` — one model per raw source. Typed, renamed to snake_case, deduped.
  No business logic.
- `marts/` — dimensional model.

### Grain (this is the important part)
| Model | Grain |
|-------|-------|
| `fct_event` | one row per event |
| `fct_event_price_snapshot` | one row per event × ingest_date |
| `dim_venue` | one row per venue (incl. lat/long, capacity tier) |
| `dim_attraction` | one row per artist/attraction |
| `dim_classification` | one row per genre/subgenre |
| `dim_date` | one row per calendar date |

`fct_event_price_snapshot` is what makes the daily schedule meaningful — it
turns a static scrape into a time series and enables price-movement analysis.

### Tests (minimum)
- `unique` + `not_null` on all surrogate keys
- `relationships` from each fact FK to its dim
- `accepted_values` on classification segment
- Custom: `price_min <= price_max`
- Custom: no event has a snapshot dated before its own creation

## 6. Orchestration

GitHub Actions, daily cron, with `workflow_dispatch` enabled for manual runs.

Steps: checkout → install deps → run ingest → commit raw partitions → build
DuckDB → run dbt → run dbt tests → export marts to CSV/Parquet for BI → commit.

A failing dbt test fails the workflow. The badge in the README must reflect
real status.

## 7. Presentation Layer

- **Tableau Public** — the live, linkable dashboard. Primary public artifact.
- **Power BI Desktop** — `.pbix` committed, plus screenshots and a short
  walkthrough video. (Power BI free tier does not publish publicly in a way
  that's reliable to share.)
- **Analysis notebook** — seasonality decomposition, price-band comparison, and
  the routing-gap scoring logic.
- **Insight memo (2 pages, PDF)** — addressed to the promoter. Findings and
  three concrete recommendations. Includes an explicit limitations section.

## 8. Known Limitations (must appear in the memo and README)

- Ticketmaster `priceRanges` are **listed face-value ranges**, not transacted
  prices and not sales volume. No inventory or sell-through data is available.
- Coverage is limited to Ticketmaster-family platforms. Independent venues
  selling through other ticketing systems are invisible to this dataset.
- Venue capacity is sparsely populated; capacity tiers are partly inferred.
- Routing-gap analysis can only see scheduled events, not cancelled or
  unannounced ones.

## 9. Publishing Constraints

- Review Ticketmaster's API terms before republishing data. Publish **aggregates
  and code**, not bulk raw dumps, if terms are ambiguous.
- API keys live in GitHub Secrets and `.env` only. Never in code, never in
  notebooks, never in committed JSON.

## 10. Build Order

1. Ticketmaster API key acquired
2. Repo created public; brief and CLAUDE.md committed
3. Extractor + partition logic, tested locally on one slice
4. GitHub Action green via manual dispatch
5. **Daily cron enabled** ← data accumulation starts; everything after this is
   parallelizable
6. DuckDB load + dbt staging models
7. dbt marts + tests
8. Analysis SQL for O1–O4, numbers validated
9. Tableau Public dashboard, then Power BI version
10. README, insight memo, architecture diagram, demo video
