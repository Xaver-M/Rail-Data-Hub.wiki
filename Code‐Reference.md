# Code Reference

Overview of all methods across the codebase.

---

## config/routes.py

| Name | Type | Description |
|---|---|---|
| `Station` | Dataclass | Represents a train station with all operator-specific IDs |
| `Route` | Dataclass | Represents a route between two stations with operators and route_id |
| `get_routes_for_operator(operator)` | Function | Returns all routes served by a given operator (e.g. `"flixtrain"`, `"ouigo"`) |
| `get_routes_with_competition()` | Function | Returns all routes with at least 2 competing operators |
| `ROUTES` | Constant | List of all 16 defined competition routes |
| `BOOKING_HORIZONS` | Constant | List of 15 booking horizons in days: [1,2,3,4,5,6,7,10,14,21,30,45,60,90] |

**Station fields:**

| Field | Type | Used by |
|---|---|---|
| `name` | str | All crawlers (display / logging) |
| `flixtrain_city_id` | str \| None | Flixtrain — `search_by=cities` query parameter |
| `flixtrain_id` | str \| None | Flixtrain — reserved for future `search_by=stations` queries |
| `trenitalia_id` | int \| None | Trenitalia — `departureLocationId` / `arrivalLocationId` |
| `italo_id` | int \| None | Italo — reserved, not yet used |
| `db_id` | str \| None | Deutsche Bahn — HAFAS station ID |
| `oebb_id` | str \| None | ÖBB — HAFAS station ID |
| `ouigo_id` | str \| None | OUIGO España — short alphanumeric code used in `Calendar/prices` body |

---

## crawlers/base/base_crawler.py

Abstract base class — cannot be used directly. All operator crawlers inherit from this.

| Method | Description |
|---|---|
| `__init__()` | Sets up logging, HTTP session and database connection placeholder |
| `_setup_logging()` | Configures loguru logger with daily rotation, 30-day retention |
| `_create_session()` | Creates a reusable `requests.Session` with standard headers |
| `_connect_db()` | Opens psycopg2 connection to TimescaleDB using `.env` credentials |
| `_close_db()` | Closes database connection cleanly |
| `fetch(url, params, headers)` | Sends HTTP GET with automatic retry (3 attempts, 5s delay). Raises exception if all attempts fail |
| `validate(records)` | Filters records — checks required fields, price > 0, price < 2000 EUR |
| `_is_valid(record)` | Validates a single record. Required fields: `operator`, `origin`, `destination`, `departure_time`, `price_eur` |
| `save(records)` | Writes validated records to `price_observations` table via parameterised INSERT |
| `log_run(status, records_written, error_msg)` | Writes crawl run metadata to `crawler_logs` table |
| `run(routes, horizons)` | Main loop — iterates all routes × horizons, calls fetch / parse / validate / save for each |
| `get_url()` | **Abstract** — must be implemented by subclass. Returns API endpoint URL |
| `get_params(route, date)` | **Abstract** — must be implemented by subclass. Returns query parameters dict |
| `parse(response, route)` | **Abstract** — must be implemented by subclass. Returns list of record dicts |

**Standard output record format** — all `parse()` implementations must return records with these fields:

| Field | Type | Description |
|---|---|---|
| `operator` | str | Operator identifier, e.g. `"flixtrain"`, `"trenitalia"`, `"ouigo"` |
| `route_id` | str | Operator-agnostic route identifier, e.g. `"hamburg-berlin"` |
| `origin` | str | Origin station name |
| `destination` | str | Destination station name |
| `departure_time` | datetime | Scheduled departure (local time) |
| `arrival_time` | datetime | Scheduled arrival (local time) |
| `price_eur` | float | Cheapest available price in EUR |
| `seats_available` | int \| None | Remaining seats, if exposed by the API |
| `train_number` | str \| None | Train or service identifier |
| `fare_class` | str \| None | Fare category name, e.g. `"BASE"`, `"FLEX"` |
| `booking_horizon_days` | int | Days between `collected_at` and `departure_time` |
| `collected_at` | datetime | UTC timestamp of the crawl |

---

## crawlers/flixtrain/flixtrain_crawler.py

Inherits from `BaseCrawler`. Uses the unofficial Flixbus public API — no API key required, no known request limit.

| Method | Description |
|---|---|
| `__init__()` | Initialises crawler, logs startup message |
| `get_url()` | Returns `https://global.api.flixbus.com/search/service/v4/search` |
| `get_params(route, date)` | Builds query params from `route.origin.flixtrain_city_id` and date formatted as DD.MM.YYYY |
| `fetch(url, params, headers)` | Overrides base fetch to inject required browser `User-Agent`, `x-currency`, and `x-locale` headers |
| `parse(response, route)` | Parses API response, filters for direct Flixtrain trains, deduplicates by departure time |
| `_parse_journey(journey, route)` | Parses a single journey object. Returns `None` if not a direct Flixtrain-operated train |

**Filter logic in `_parse_journey()`:**
- `transfer_type_key == "train"` — direct train connection, not bus
- `operator_id == "train"` on all legs — Flixtrain-operated, not a coach partner

**Fields returned per record:**

| Field | Source in API response |
|---|---|
| `departure_time` | `journey.departure.date` |
| `arrival_time` | `journey.arrival.date` |
| `price_eur` | `journey.price.total` |
| `seats_available` | `journey.available.seats` |
| `capacity_level` | `journey.remaining.capacity` — `"high"` / `"medium"` / `"low"` |

---

## crawlers/trenitalia/trenitalia_crawler.py

Inherits from `BaseCrawler`. Uses the unofficial `lefrecce.it` BFF endpoint — no API key required, no known request limit.

| Method | Description |
|---|---|
| `__init__()` | Initialises crawler, logs startup message |
| `get_url()` | Returns `https://www.lefrecce.it/Channels.Website.BFF.WEB/website/ticket/solutions` |
| `get_params(route, date)` | Builds POST body with `departureLocationId`, `arrivalLocationId`, and ISO 8601 `departureTime` |
| `fetch(url, params, headers)` | Overrides base fetch to send HTTP POST instead of GET |
| `parse(response, route)` | Iterates `solutions` array, calls `_parse_solution()` for each, collects valid records |
| `_parse_solution(item, route)` | Extracts cheapest offer from nested `grids → services → offers` structure. Returns `None` if no offers found |

**Nested response structure:**

```
solution
└── grids[]
    └── services[]
        └── offers[]       ← price, fare class, offer type
```

**Fields returned per record:**

| Field | Source in API response |
|---|---|
| `departure_time` | `solution.departureTime` |
| `arrival_time` | `solution.arrivalTime` |
| `price_eur` | Cheapest `offer.price` across all grids |
| `seats_available` | `solution.minSeats` — remaining tickets in cheapest fare class. `0` means cheapest class exhausted, not sold out |
| `train_number` | `service.trainNumber` |
| `fare_class` | `offer.name` — e.g. `"BASE"`, `"FLEX"` |
| `offer_type` | `offer.serviceName` — e.g. `"STANDARD"`, `"COMFORT"` |

**Status values:** `SALEABLE` / `SOLD_OUT` / `INHIBITED`. Records with `SOLD_OUT` or `INHIBITED` status are excluded by `validate()`.

---

## crawlers/ouigo/ouigo_crawler.py

Inherits from `BaseCrawler`. Uses the unofficial OUIGO España `Calendar/prices` endpoint — no API key required, no known request limit.

| Method | Description |
|---|---|
| `__init__()` | Initialises crawler, logs startup message |
| `get_url()` | Returns `https://mdw02.api-es.ouigo.com/api/Calendar/prices` |
| `get_params(route, date)` | Builds POST body with `origin`, `destination`, `begin`, `end` (both set to the target date), and standard passenger definition |
| `fetch(url, params, headers)` | Overrides base fetch to send HTTP POST and inject required `Origin` and `Referer` headers pointing to `ventas.ouigo.com` |
| `parse(response, route)` | Iterates response array, filters entries where `price` is not null, returns one record per date |

**Note on data granularity:** The `Calendar/prices` endpoint returns the cheapest available price per calendar day, not per individual train departure. As a result, `train_number`, `departure_time`, and `arrival_time` are not available for OUIGO records. `price_eur` represents the daily minimum fare.

**Fields returned per record:**

| Field | Source in API response |
|---|---|
| `price_eur` | `item.price` |
| `is_promo` | `item.is_promo` — whether a promotional fare is active |
| `is_best_price` | `item.is_best_price` — whether this is the lowest price in the queried window |

**Required headers:**

```
Origin:       https://ventas.ouigo.com
Referer:      https://ventas.ouigo.com/
Content-Type: application/json
```

Without the `Origin` and `Referer` headers the endpoint returns 401.

---

## scheduler/run_crawlers.py

| Component | Description |
|---|---|
| `run_all_crawlers()` | Instantiates all active crawlers and calls `crawler.run(ROUTES, BOOKING_HORIZONS)` for each |
| `BlockingScheduler` | APScheduler scheduler that runs `run_all_crawlers()` daily at 06:00 |
| `misfire_grace_time=3600` | If the machine was off at 06:00, the missed job runs up to 1 hour late |

**To start the scheduler:**

```cmd
set PYTHONPATH=.
py scheduler/run_crawlers.py
```

---

## database/timescaledb/01_schema.sql

| Object | Type | Description |
|---|---|---|
| `price_observations` | Hypertable | Main time-series table — one row per price snapshot |
| `routes` | Table | Reference table — 16 competition routes with `route_id` |
| `crawler_logs` | Table | One row per crawler run — status, records written, errors |
| `create_hypertable(...)` | TimescaleDB function | Partitions `price_observations` by `collected_at` for fast time-range queries |
| `idx_operator` | Index | Fast filtering by operator + time |
| `idx_route` | Index | Fast filtering by origin / destination + time |

**`price_observations` columns:**

| Column | Type | Description |
|---|---|---|
| `collected_at` | timestamptz | Partition key — UTC timestamp of the crawl |
| `route_id` | text | Foreign key to `routes.route_id` |
| `operator` | text | Operator identifier |
| `departure_time` | timestamptz | Scheduled departure |
| `arrival_time` | timestamptz | Scheduled arrival |
| `price_eur` | numeric | Cheapest available price at collection time |
| `seats_available` | integer | Remaining seats (nullable) |
| `train_number` | text | Train identifier (nullable) |
| `fare_class` | text | Fare category (nullable) |
| `booking_horizon_days` | integer | Days between `collected_at` and `departure_time` |

**`crawler_logs` columns:**

| Column | Type | Description |
|---|---|---|
| `run_at` | timestamptz | When the crawl ran |
| `operator` | text | Which crawler ran |
| `status` | text | `"success"` or `"error"` |
| `records_written` | integer | Number of rows inserted |
| `error_msg` | text | Error message if status is `"error"` (nullable) |
