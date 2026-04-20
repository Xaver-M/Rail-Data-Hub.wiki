# Architecture

Overview of the Rail Data Hub system architecture.

---

## System Overview

The scheduler triggers all crawlers daily. Each crawler fetches data from its operator API, validates it, and writes it to TimescaleDB. DuckDB reads from TimescaleDB for analytics and feeds the dashboard.

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Language | Python 3.13 | All crawler and analysis code |
| Scheduling | APScheduler | Daily automated crawl runs |
| HTTP | requests + loguru | API calls with retry and logging |
| Database (write) | TimescaleDB (PostgreSQL) | Time-series storage of all price snapshots |
| Database (analytics) | DuckDB | Fast analytical queries for dashboard and analysis |
| Containerization | Docker Compose | Local TimescaleDB instance |
| Version control | GitHub | Branch protection, team collaboration |
| IDE | VSCode | Development environment |

---

## Data Flow

1. `config/routes.py` defines which routes and booking horizons to crawl
2. `scheduler/run_crawlers.py` triggers daily at 06:00
3. `FlixtrainCrawler.run()` iterates 7 routes x 15 horizons = 105 API calls per day
4. For each combination: `get_params()` builds the query, `fetch()` sends the HTTP request, `parse()` extracts records, `validate()` checks plausibility, `save()` writes to TimescaleDB

---

## Crawler Architecture

All crawlers inherit from `BaseCrawler` and must implement three methods:

- `get_url()` — which endpoint to call
- `get_params(route, date)` — how to build the query
- `parse(response, route)` — how to extract records from the response

Everything else (retry logic, validation, database writes, logging) is handled by `BaseCrawler`.

| Crawler | Status |
|---|---|
| FlixtrainCrawler | Production |
| TrenitaliaCrawler | In progress |
| DBCrawler | Pending partnership |
| OEBBCrawler | Deprioritized |
| SNCFCrawler | Open data planned |

---

## Database Architecture

Two-layer approach:

**TimescaleDB** is the source of truth for all raw data. Optimized for time-series writes. Runs in Docker locally, planned migration to Hetzner cloud server for 24/7 automated collection.

**DuckDB** is the analytics layer. Reads from TimescaleDB exports (Parquet). Optimized for aggregations and comparisons across operators and time ranges.

### Key design decisions

**route_id** is an operator-agnostic route identifier (e.g. `hamburg-berlin`). It enables cross-operator price comparison without depending on operator-specific station IDs. Stored in both the `routes` reference table and as a foreign key in `price_observations`.

**collected_at vs departure_at** — these two timestamps are conceptually distinct. `collected_at` is when the price was scraped. `departure_at` is when the train departs. The difference between them is `booking_horizon_days`, which is the core variable for yield management analysis.

**Hypertable** — `price_observations` is a TimescaleDB hypertable partitioned by `collected_at`. This keeps time-range queries fast even as the dataset grows to millions of rows.

---

## Booking Horizons

Each route is queried at 15 booking horizons per day. This produces a price curve showing how fares change as the departure date approaches, which is the core data for yield management analysis.

| Group | Horizons |
|---|---|
| Daily next week | +1d +2d +3d +4d +5d +6d +7d |
| Weekly up to 30 days | +10d +14d +21d +30d |
| Monthly up to 3 months | +45d +60d +90d |

---

## API Sources

| Operator | Endpoint | Type | Limit |
|---|---|---|---|
| Flixtrain | global.api.flixbus.com | Unofficial public API | None |
| Trenitalia | lefrecce.it BFF | Unofficial public API | None |
| DB | Pending partnership | Official API | TBD |
| SNCF | data.sncf.com | Open Data (ODbL) | None |
| OBB | HAFAS mgate | Semi-public | Pricing unavailable |

---

## Infrastructure

**Local development:** Docker Compose runs TimescaleDB on port 5432. APScheduler runs in a foreground terminal. Data is stored in a Docker volume that persists across container restarts.

**Planned production:** Hetzner CX22 at approximately 4 EUR per month. Docker Compose and a cron job replace the local setup. Always-on, no dependency on team member PCs.