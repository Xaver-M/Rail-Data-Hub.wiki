# Architecture
 
Overview of the Rail Data Hub system architecture as of July 2026.
 
---
 
## System Overview
 
```
┌─────────────────────────────────────────────────────────────┐
│                    bwCloud VM (Ubuntu 24)                    │
│                    193.196.37.50                             │
│                                                             │
│  ┌──────────────────┐    ┌──────────────────────────────┐   │
│  │  APScheduler     │───▶│  run_crawlers.py             │   │
│  │  start_crawlers  │    │  Flixtrain, Flixbus,         │   │
│  │  daily 10:00 UTC │    │  Trenitalia, OUIGO ES/FR,    │   │
│  └──────────────────┘    │  RegioJet, České dráhy,      │   │
│                          │  DB ParseBot                 │   │
│                          └──────────────┬───────────────┘   │
│                                         │                   │
│  ┌──────────────────┐                   │                   │
│  │  Node.js         │◀──────────────────┤ DBCrawler         │
│  │  db-vendo-client │  (blocked since   │ (OPS_BLOCKED)     │
│  │  :3123           │   06.07.2026)     │                   │
│  └──────────────────┘                   │                   │
│                                         ▼                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │          Docker: TimescaleDB / PostgreSQL 16          │   │
│  │          database: rail_data                          │   │
│  │          table: price_observations (hypertable)       │   │
│  └──────────────────────────────────────────────────────┘   │
│                                         │                   │
│  ┌──────────────────┐                   │                   │
│  │  Streamlit       │◀──────────────────┘                   │
│  │  Dashboard       │  port 8501                            │
│  └──────────────────┘                                       │
└─────────────────────────────────────────────────────────────┘
 
┌─────────────────────────────────────┐
│       Local Machine (Windows)       │
│                                     │
│  ItaloCrawler (Playwright)          │
│  DBParseBotCrawler                  │
│  DBCrawler (local IP not blocked)   │
│                                     │
│  → manual CSV sync to VM            │
│    (italo, db_parsebot)             │
└─────────────────────────────────────┘
```
 
---
 
## Tech Stack
 
| Layer | Technology | Purpose |
|---|---|---|
| Language | Python 3.13 | All crawler and dashboard code |
| Scheduling | APScheduler | Daily automated crawl runs |
| HTTP | `requests` + `loguru` | API calls with retry and logging |
| Browser automation | Playwright | Italo crawler (local only) |
| Database | TimescaleDB (PostgreSQL 16) | Time-series storage of all price observations |
| Containerisation | Docker | TimescaleDB instance on VM |
| Dashboard | Streamlit + Plotly | Interactive data analysis |
| Version control | GitHub | Branch protection, team collaboration |
| VM | bwCloud (KIT) | 24/7 automated collection |
 
**Note:** DuckDB was considered as an analytics layer but was not used in the final implementation. All dashboard queries run directly against TimescaleDB.
 
---
 
## Data Flow
 
1. `config/routes.py` defines which routes and booking horizons to crawl (~144 routes × 14 horizons)
2. `scheduler/start_crawlers.py` triggers `run_all_crawlers()` daily at 10:00 UTC via APScheduler
3. Each crawler iterates over all routes × horizons and calls the operator API
4. `BaseCrawler.save()` writes validated records to TimescaleDB with `ON CONFLICT DO NOTHING` (deduplication)
5. Streamlit dashboard reads directly from TimescaleDB for all visualisations
---
 
## Crawler Architecture
 
All crawlers inherit from `BaseCrawler` (`crawlers/base/base_crawler.py`) and implement:
 
```python
class MyCrawler(BaseCrawler):
    OPERATOR_NAME = "myoperator"
 
    def fetch_prices(self, route: dict, horizon_days: int) -> list[dict]:
        # fetch and parse prices from operator API
        # return list of price record dicts
        ...
```
 
`BaseCrawler` provides:
- `run(routes, horizons)` — main loop over all routes × horizons
- `save(records)` — deduplicated write to TimescaleDB via `ON CONFLICT DO NOTHING`
- Retry logic (3 attempts with backoff)
- Structured logging (Loguru, daily rotation, 30-day retention)
- Database connection management
---
 
## Deutsche Bahn Microservice
 
The DB crawler uses a local Node.js microservice that wraps the `db-vendo-client` library:
 
```
DBCrawler (Python)
    → HTTP GET http://localhost:3123/journeys?from=...&to=...&date=...
    → Node.js server.mjs (db-vendo-client, profile: dbnav)
    → https://app.services-bahn.de/mob/angebote/fahrplan
```
 
The microservice runs on port 3123. Since the bwCloud IP is blocked by the DB API, this path is currently only functional from local machines with residential IPs.
 
---
 
## Key Design Decisions
 
**`route_id`** is an operator-agnostic route identifier (e.g. `de_ber_muc`). It enables cross-operator price comparison without depending on operator-specific station IDs.
 
**`collected_at` vs `departure_at`** — these two timestamps are conceptually distinct. `collected_at` is when the price was scraped. `departure_at` is when the train departs. The difference between them is `booking_horizon_days`, the core variable for yield management analysis.
 
**Hypertable** — `price_observations` is a TimescaleDB hypertable partitioned by `collected_at`. This keeps time-range queries fast as the dataset grows.
 
**`ON CONFLICT DO NOTHING`** — the UNIQUE constraint on `(operator, origin_id, destination_id, departure_at, fare_class, collected_at)` ensures that duplicate crawl attempts (e.g. manual runs overlapping with the scheduler) never produce duplicate records.
 
**Sequential crawling** — crawlers run sequentially, not in parallel. This avoids rate limiting and RAM exhaustion on the 1 GB VM. Total runtime per full crawl cycle: ~6–8 hours.
 
**Offline fallback** — the dashboard automatically detects if the database is unreachable and falls back to a local CSV snapshot (`data/snapshot.csv`). All analysis modules work in offline mode via Pandas equivalents of the DB queries.