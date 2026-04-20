# Code Reference

Overview of all methods across the codebase.

---

## config/routes.py

| Name | Type | Description |
|---|---|---|
| `Station` | Dataclass | Represents a train station with all operator-specific IDs |
| `Route` | Dataclass | Represents a route between two stations with operators and route_id |
| `get_routes_for_operator(operator)` | Function | Returns all routes served by a given operator (e.g. "flixtrain") |
| `get_routes_with_competition()` | Function | Returns all routes with at least 2 competing operators |
| `ROUTES` | Constant | List of all 13 defined competition routes |
| `BOOKING_HORIZONS` | Constant | List of 15 booking horizons in days: [1,2,3,4,5,6,7,10,14,21,30,45,60,90] |

---

## crawlers/base/base_crawler.py

Abstract base class — cannot be used directly. All operator crawlers inherit from this.

| Method | Description |
|---|---|
| `__init__()` | Sets up logging, HTTP session and database connection placeholder |
| `_setup_logging()` | Configures loguru logger with daily rotation, 30-day retention |
| `_create_session()` | Creates a reusable requests.Session with standard headers |
| `_connect_db()` | Opens psycopg2 connection to TimescaleDB using .env credentials |
| `_close_db()` | Closes database connection cleanly |
| `fetch(url, params, headers)` | Sends HTTP GET with automatic retry (3 attempts, 5s delay). Raises exception if all fail |
| `validate(records)` | Filters records — checks required fields, price > 0, price < 2000€ |
| `_is_valid(record)` | Validates a single record. Required fields: operator, origin, destination, departure_time, price_eur |
| `save(records)` | Writes validated records to price_observations table via parameterized INSERT |
| `log_run(status, records_written, error_msg)` | Writes crawl run metadata to crawler_logs table |
| `run(routes, horizons)` | Main loop — iterates all routes × horizons, calls fetch/parse/validate/save for each |
| `get_url()` | **Abstract** — must be implemented by subclass. Returns API URL |
| `get_params(route, date)` | **Abstract** — must be implemented by subclass. Returns query parameters dict |
| `parse(response, route)` | **Abstract** — must be implemented by subclass. Returns list of record dicts |

---

## crawlers/flixtrain/flixtrain_crawler.py

Inherits from `BaseCrawler`. Uses the unofficial Flixbus public API — no API key required, no request limit.

| Method | Description |
|---|---|
| `__init__()` | Initializes crawler, logs startup message |
| `get_url()` | Returns `https://global.api.flixbus.com/search/service/v4/search` |
| `get_params(route, date)` | Builds query params from route's flixtrain_city_id and date (DD.MM.YYYY format) |
| `parse(response, route)` | Parses API response, filters direct Flixtrain trains only, deduplicates by departure time |
| `_parse_journey(journey, route)` | Parses a single journey object. Returns None if not a direct Flixtrain train |
| `fetch(url, params, headers)` | Overrides base fetch to add browser User-Agent header |

**Filter logic in `_parse_journey()`:**
- `transfer_type_key == "train"` → direct train connection only
- `operator_id == "train"` in all legs → Flixtrain-operated, not a partner

**Fields returned per record:**

| Field | Source |
|---|---|
| `operator` | Always `"flixtrain"` |
| `origin` | `route.origin.name` |
| `destination` | `route.destination.name` |
| `origin_id` | `route.origin.flixtrain_city_id` |
| `destination_id` | `route.destination.flixtrain_city_id` |
| `departure_time` | `journey.departure.date` |
| `arrival_time` | `journey.arrival.date` |
| `price_eur` | `journey.price.total` |
| `seats_available` | `journey.available.seats` |
| `capacity_level` | `journey.remaining.capacity` ("high"/"medium"/"low") |

---

## scheduler/run_crawlers.py

| Component | Description |
|---|---|
| `run_all_crawlers()` | Instantiates all active crawlers and calls `crawler.run(ROUTES, BOOKING_HORIZONS)` for each |
| `BlockingScheduler` | APScheduler scheduler that runs `run_all_crawlers()` daily at 06:00 |
| `misfire_grace_time=3600` | If PC was off at 06:00, runs the missed job up to 1 hour late |

**To start the scheduler:**
```bash
set PYTHONPATH=.
py scheduler/run_crawlers.py
```

---

## database/timescaledb/01_schema.sql

| Object | Type | Description |
|---|---|---|
| `price_observations` | Hypertable | Main time-series table — one row per price snapshot |
| `routes` | Table | Reference table — 13 competition routes with route_id |
| `crawler_logs` | Table | One row per crawler run — status, records written, errors |
| `create_hypertable(...)` | TimescaleDB | Partitions price_observations by collected_at for fast time-range queries |
| `idx_operator` | Index | Fast filtering by operator + time |
| `idx_route` | Index | Fast filtering by origin/destination + time |