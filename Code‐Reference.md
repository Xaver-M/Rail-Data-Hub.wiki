# Code Reference
 
Overview of all methods across the codebase. Reflects the repository state as of July 2026 (9 crawlers in production, 1 planned).
 
---
 
## config/routes.py
 
| Name | Type | Description |
|---|---|---|
| `Station` | Dataclass | Represents a train station with all operator-specific IDs |
| `Route` | Dataclass | Represents a route between two stations with operators and route_id |
| `get_routes_for_operator(operator)` | Function | Returns all routes served by a given operator (e.g. `"flixtrain"`, `"db_parsebot"`) |
| `get_routes_with_competition()` | Function | Returns all routes with at least 2 competing operators |
| `ROUTES` | Constant | List of all 179 defined routes |
| `BOOKING_HORIZONS` | Constant | List of 14 booking horizons in days: `[1,2,3,4,5,6,7,10,14,21,30,45,60,90]` |
| `DB_PARSEBOT_HORIZONS` | Constant | Trimmed horizon list `[1,2,3,7,14,21]` for the credit-limited db_parsebot crawler |
 
### Station fields
 
| Field | Type | Used by |
|---|---|---|
| `name` | str | All crawlers (display / logging) |
| `flixtrain_id` | str \| None | Flixtrain — reserved, not currently used |
| `flixtrain_city_id` | str \| None | Flixtrain / Flixbus — `search_by=cities` query parameter (shared across the Flix platform) |
| `flixbus_id` | str \| None | Flixbus — reserved, not currently used |
| `trenitalia_id` | int \| None | Trenitalia — `departureLocationId` / `arrivalLocationId` |
| `italo_id` | str \| None | Italo — `departureStation` / `arrivalStation` |
| `db_id` | str \| None | Deutsche Bahn (`db` and `db_parsebot`) — HAFAS/station ID |
| `oebb_id` | str \| None | ÖBB — HAFAS station ID (crawler not implemented) |
| `ouigo_es_id` | str \| None | OUIGO España — station code used in `journeysearch` body |
| `ouigo_fr_id` | str \| None | OUIGO France — station code used in `journeysearch` body |
| `renfe_id` | str \| None | Renfe — reserved, not currently used |
| `iryo_id` | str \| None | Iryo — reserved, not currently used |
| `regiojet_station_id` | str \| None | RegioJet — `fromLocationId`/`toLocationId` when `fromLocationType="STATION"` |
| `regiojet_city_id` | str \| None | RegioJet — `fromLocationId`/`toLocationId` when `fromLocationType="CITY"` (preferred if set) |
| `cd_station_name` | str \| None | České dráhy — Czech station name for the CDIS mobile API |
 
---
 
## crawlers/base/base_crawler.py
 
Abstract base class — cannot be used directly. Most operator crawlers inherit from this; `TrenitaliaCrawler` and `CeskeDrahyCrawler` override `run()` for pagination/session handling respectively (see below).
 
| Method | Description |
|---|---|
| `__init__()` | Sets up logging, creates HTTP session, initialises `db_conn = None` |
| `_setup_logging()` | Configures loguru: colorised console handler + per-operator file handler in `logs/`, daily rotation, 30-day retention |
| `_create_session()` | Creates a `requests.Session` with standard headers; mounts an `HTTPAdapter(max_retries=0)` to force HTTP/1.1 and disable urllib3's own retry logic (retries are handled in `fetch()` instead) |
| `_connect_db()` | Opens a psycopg2 connection to TimescaleDB using `.env` credentials (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`) |
| `_close_db()` | Closes the database connection if open |
| `fetch(url, params, headers)` | Sends HTTP GET with automatic retry (3 attempts, 5 s delay). Raises immediately on HTTP 400/402/404 (non-retryable); retries on timeout, connection error, and other HTTP errors |
| `validate(records)` | Filters records via `_is_valid()`, logs how many passed |
| `_is_valid(record)` | Checks required fields (`operator`, `origin`, `destination`, `departure_time`, `price_eur`), price is numeric and `0 < price_eur ≤ 2000` |
| `save(records)` | Writes validated records to `price_observations` via parameterised `INSERT ... ON CONFLICT DO NOTHING`. Defaults missing `travel_class`, `train_number`, `is_direct` to `None` |
| `log_run(status, records_written, error_msg)` | Writes one row to `crawler_logs` |
| `run(routes, horizons)` | Main loop — iterates all routes × horizons (skipping routes where `OPERATOR_NAME` is not in `route.operators`), calls `get_url()` → `get_params()` → `fetch()` → `parse()` → `validate()` → `save()` for each combination, then writes one `log_run()` entry for the whole run |
 
### Abstract methods — must be implemented by each subclass
 
| Method | Description |
|---|---|
| `get_url()` | Returns the API endpoint URL |
| `get_params(route, date)` | Returns query parameters dict for a given route and date |
| `parse(response, route)` | Returns list of record dicts |
 
### Standard output record format
 
Every `parse()` implementation returns records with (at minimum) these fields; `run()` adds `booking_horizon_days` and `route_id` afterward:
 
| Field | Type | Description |
|---|---|---|
| `operator` | str | Operator identifier, e.g. `"flixtrain"`, `"db_parsebot"` |
| `origin` / `destination` | str | Station names |
| `origin_id` / `destination_id` | str \| None | Operator-specific station IDs |
| `departure_time` / `arrival_time` | datetime | Scheduled times |
| `price_eur` | float | Cheapest available price in EUR |
| `seats_available` | int \| None | Remaining seats, if exposed by the API |
| `train_number` | str \| None | Train or service identifier |
| `fare_class` / `travel_class` | str \| None | Fare category — heterogeneous across operators, see Known Limitations |
| `is_direct` | bool \| None | Whether the connection has zero transfers |
| `booking_horizon_days` | int | Added by `run()`; days between `collected_at` and `departure_time` |
| `route_id` | str | Added by `run()` from `route.route_id` |
 
---
 
## Crawlers overview
 
| Operator | File | Status | Method | Auth |
|---|---|---|---|---|
| Flixtrain | `crawlers/flixtrain/flixtrain_crawler.py` | production | direct API | none |
| Flixbus | `crawlers/flixbus/flixbus_crawler.py` | production | direct API | none |
| Trenitalia | `crawlers/trenitalia/trenitalia_crawler.py` | production | direct API | none |
| Italo | `crawlers/italo/italo_crawler.py` | production (local only) | Playwright session bootstrap + polling API | session token via headless browser |
| OUIGO España | `crawlers/ouigo_es/ougio_es_crawler.py` | production | direct API | username/password → bearer token |
| OUIGO France | `crawlers/ouigo_fr/ouigo_fr_crawler.py` | production | direct API | username/password → bearer token |
| RegioJet | `crawlers/regiojet/regiojet_crawler.py` | production | direct API | none |
| České dráhy | `crawlers/ceske_drahy/ceske_drahy_crawler.py` | production | CDIS mobile API (3-step session flow) | none (anonymous session) |
| Deutsche Bahn (`db`) | `crawlers/db/db_crawler.py` | production (VM only) | Node.js `db-vendo-client` microservice | none |
| Deutsche Bahn (`db_parsebot`) | `crawlers/db_parsebot/db_parsebot_crawler.py` | production | Parse.bot scraper API | `X-API-Key` |
| SNCF | `crawlers/sncf/` | planned — folder exists, no code yet | — | — |
| ÖBB | — | not implemented (`oebb_id` field reserved in `Station`) | — | — |
 
---
 
## crawlers/flixtrain/flixtrain_crawler.py
 
Inherits from `BaseCrawler`. Uses the unofficial Flixbus public API — no API key required, no known request limit.
 
| Method | Description |
|---|---|
| `__init__()` | Initialises crawler, logs startup message |
| `get_url()` | Returns `https://global.api.flixbus.com/search/service/v4/search` |
| `get_params(route, date)` | Builds query params from `route.origin.flixtrain_city_id` and date formatted as `DD.MM.YYYY` |
| `parse(response, route)` | Iterates `trips[].results{}`, calls `_parse_journey()` per journey, deduplicates by departure time (keeps earliest arrival) |
| `_parse_journey(journey, route)` | Returns `None` unless `transfer_type_key == "train"` and every leg has `operator_id == "train"` |
| `fetch(url, params, headers)` | Overrides base `fetch()` to inject a browser `User-Agent` header |
 
Fields specific to this crawler's records: `seats_available` (from `available.seats`), `capacity_level` (from `remaining.capacity`, e.g. `"high"`/`"medium"`/`"low"`), `transfer_type`.
 
---
 
## crawlers/flixbus/flixbus_crawler.py
 
Inherits from `BaseCrawler`. Same endpoint and request shape as the Flixtrain crawler — bus connections are identified by excluding any journey containing a train leg.
 
| Method | Description |
|---|---|
| `get_url()` / `get_params()` | Identical to `FlixtrainCrawler`, also keyed on `flixtrain_city_id` |
| `parse(response, route)` | Iterates `trips[].results{}`, calls `_parse_journey()`, deduplicates by departure time keeping the **cheapest** price (not earliest arrival, unlike Flixtrain) |
| `_parse_journey(journey, route)` | Returns `None` if any leg has `operator_id == "train"`, or if the journey is not direct (`transfer_type_key != "direct"` and more than one leg) |
| `fetch(url, params, headers)` | Same browser `User-Agent` override as Flixtrain |
 
Fields specific to this crawler's records: `vehicle_types` (comma-joined `means_of_transport` across legs), `is_direct`, `transfer_type`, `capacity_level`.
 
---
 
## crawlers/trenitalia/trenitalia_crawler.py
 
Inherits from `BaseCrawler` but **overrides `run()`** to page through all solutions for a given day before saving (the API returns solutions in pages of 10, so a single `parse()` call is insufficient).
 
| Method | Description |
|---|---|
| `get_url()` | Returns `https://www.lefrecce.it/Channels.Website.BFF.WEB/website/ticket/solutions` |
| `get_params(route, date, offset=0)` | Builds POST body with `departureLocationId`, `arrivalLocationId`, `departureTime` fixed to 05:00 local, and pagination `offset` |
| `fetch(url, params, headers)` | Overrides base `fetch()` to send HTTP POST with fixed `HEADERS` (no retry-on-4xx exceptions beyond 400/404) |
| `_fetch_all_solutions(url, route, date)` | Loops `get_params()` → `fetch()` with increasing `offset` until a solution from the next day appears or the page is empty; returns all raw solutions for the target date |
| `_parse_solutions(solutions, route)` | Maps `_parse_solution()` over the list, logs count |
| `parse(response, route)` | Single-page convenience wrapper around `_parse_solutions()` (used only by the manual test block, not by `run()`) |
| `_parse_solution(item, route)` | Extracts the cheapest offer across `grids[].services[].offers[]`, skipping offers with `availableAmount in (None, 32767)` (32767 = sentinel for "not applicable"). Falls back to `sol.price.amount` if no offer qualifies. Returns `None` for `status == "SOLD_OUT"` |
| `run(routes, horizons)` | Overridden: for each route × horizon calls `_fetch_all_solutions()` instead of a single `fetch()`, then validates and saves |
 
Nested response structure used by `_parse_solution()`:
 
```
solution
└── grids[]
    └── services[]
        └── offers[]       ← price, fare class (offer.name), service name
```
 
Fields specific to this crawler's records: `fare_class` (offer name, e.g. `"BASE"`, `"FLEX"`), `offer_type` (service name, e.g. `"STANDARD"`), `train_number` (category + name, e.g. `"FR 9601"`).
 
---
 
## crawlers/italo/italo_crawler.py + italo_session.py
 
Inherits from `BaseCrawler`. Uses the `api-biglietti.italotreno.com` booking API, which requires a session token obtained via a headless-browser bootstrap (Akamai-protected). **Runs locally only** — the VM's datacenter IP is blocked by Italo's WAF (`ERR_HTTP2_PROTOCOL_ERROR`).
 
### `ItaloSessionManager` (`italo_session.py`)
 
| Method | Description |
|---|---|
| `__init__()` | Sets up Playwright/browser/session placeholders |
| `bootstrap()` | Launches a non-headless Chromium via Playwright, visits `biglietti.italotreno.com/en`, waits 10 s for cookies to settle, extracts `BIGSessionToken` cookie, builds the `Authorization: Bearer <token>` header set |
| `close()` | Closes the browser and stops the Playwright instance |
 
### `ItaloCrawler`
 
| Method | Description |
|---|---|
| `__init__()` | Instantiates and bootstraps `ItaloSessionManager`, reuses its `session` and `headers` |
| `get_url()` | Returns `{API_BASE}/booking` |
| `get_params(route, date)` | Builds the booking search body from `route.origin.italo_id` / `route.destination.italo_id` |
| `fetch(url, params, headers)` | For every request: creates a fresh `x-big-working-session-id` UUID, registers it via `POST /working-sessions`, then POSTs the booking request. If the response contains an `operationId`, hands off to `_poll()` |
| `_poll(operation_id, headers)` | Polls `GET /booking/status/{operation_id}` up to 15 times; HTTP 202 means "not ready yet" (sleeps `retryAfter` ms from the response body), HTTP 200 returns the final result |
| `parse(response, route)` | Iterates `trips[].travelSolutions[].journeys[].segments[]`, picks the cheapest fare per segment via `min()` on `paxFares[0].singlePaxFarePrice` |
| `close()` | Delegates to `session_manager.close()` |
 
Fields specific to this crawler's records: `travel_class` (`productClass`), `is_direct` (from `solution.numberOfChanges == 0`).
 
---
 
## crawlers/ouigo_es/ougio_es_crawler.py & crawlers/ouigo_fr/ouigo_fr_crawler.py
 
Two near-identical crawlers (one per country) inheriting from `BaseCrawler`. Both use the authenticated `journeysearch` endpoint — **not** the earlier `Calendar/prices` endpoint — so individual train departures (not just daily minimum price) are captured, each with its own `seats_available` and `fare_class`.
 
| Method | Description |
|---|---|
| `__init__()` | Reads `OUIGO_ES_USERNAME`/`OUIGO_ES_PASSWORD` (or `_FR_` equivalents) from `.env`; raises if missing |
| `_get_token()` | Returns the cached bearer token if still valid (5-minute expiry buffer), otherwise POSTs to `TOKEN_URL` with username/password and caches the new token + expiry |
| `get_url()` | Returns `.../api/Sale/journeysearch` (ES: `mdw02.api-es.ouigo.com`, FR: `mdw.api-fr.ouigo.com`) |
| `get_params(route, date)` | Builds POST body with `origin`, `destination`, `outbound_date`, one adult passenger, `with_ttt: False` |
| `fetch(url, params, headers)` | Fetches/refreshes the bearer token, POSTs with `Authorization: Bearer`. On HTTP 401 resets the cached token so the next attempt re-authenticates |
| `parse(response, route)` | Iterates `outbound[]`, maps `_parse_journey()` |
| `_parse_journey(j, route)` | Returns `None` if `j["full"]` is true (sold out). Extracts departure/arrival timestamps, price, `remaining_seats`, and derives `fare_class` (`"OUIGO_FULL"` vs `"OUIGO_BASE"`) from the `is_promo` flag |
 
Fields specific to these crawlers' records: `fare_class`, `offer_type` (`"promo"`/`"standard"`), `train_number` (`service_name`).
 
---
 
## crawlers/regiojet/regiojet_crawler.py
 
Inherits from `BaseCrawler`. Uses the public RegioJet REST API — no API key required.
 
| Method | Description |
|---|---|
| `get_url()` | Returns `https://brn-ybus-pubapi.sa.cz/restapi/routes/search/simple` |
| `get_params(route, date)` | Prefers `regiojet_city_id`/`fromLocationType="CITY"` if set on the station, otherwise falls back to `regiojet_station_id`/`"STATION"` |
| `parse(response, route)` | Iterates `routes[]`, maps `_parse_route()` |
| `_parse_route(entry, route)` | Returns `None` if `bookable` is false or `priceFrom` is missing. Derives `capacity_level` from `freeSeatsCount` (`sold_out` / `low` ≤5 / `medium` ≤20 / `high`) |
| `fetch(url, params, headers)` | Overrides base `fetch()` to inject browser `User-Agent` + `Accept: application/json` |
 
Fields specific to this crawler's records: `price_eur_max` (from `priceTo`), `travel_class` (`vehicleStandardKey`, e.g. `"YELLOW"`, `"RED"`), `is_direct`, `vehicle_types`, `action_price`, `transfers_count`.
 
---
 
## crawlers/ceske_drahy/ceske_drahy_crawler.py
 
Inherits from `BaseCrawler` but **overrides `run()` entirely** — the abstract `get_url()`/`get_params()`/`parse()` are unused stubs. Uses the internal CDIS mobile API (same backend as the official ČD app), which requires a fresh anonymous session per search.
 
| Method | Description |
|---|---|
| `_post(endpoint, body)` | Generic POST helper against `{BASE_URL}/{endpoint}`, with retry; raises on the API's own "Unautorisierter" auth-error message; unwraps the `d` field |
| `_new_cd_session()` | Calls `CreateSession`, returns the resulting session ID |
| `_search_connections(session_id, from_name, to_name, dep_dt)` | Calls `SearchConnectionInfo1`, returns raw connection list + `iHandle` |
| `_get_prices(session_id, handle, conn_ids)` | Calls `GetConnectionsPrice` for the given connection IDs; returns `[]` on failure rather than raising |
| `_parse_cd_date(raw)` | Converts the API's `/Date(ms)/` wire format to a UTC `datetime` |
| `_parse_connections(result, prices, route)` | Builds records from `oConnInfo.aoConnections`, converting price from hundredths-of-CZK to EUR via a fixed `CZK_TO_EUR = 1/25.0` rate |
| `run(routes, horizons)` | Overridden: per route × horizon, creates a new session, searches, fetches prices, parses, validates, saves — mirrors `BaseCrawler.run()`'s structure but inline (session lifecycle doesn't fit the `fetch()`/`parse()` split) |
 
Note: departure time is fixed to 06:00 UTC for all horizons (`dep_dt = ... .replace(hour=6, ...)`), similar to the DB crawlers' fixed 10:00 window — see Known Limitations.
 
Fields specific to this crawler's records: `price_czk` (alongside `price_eur`), `train_type` (`sType`, e.g. `"EC"`, `"RJ"`), `transfers_count`.
 
---
 
## crawlers/db/db_crawler.py + crawlers/db/microservice/server.mjs
 
`DBCrawler` inherits from `BaseCrawler` and talks to a **local Node.js microservice** (not the DB API directly) running `db-vendo-client` with the `dbnav` (DB Navigator) profile. **VM-only in production** — the local Windows machine's IP is blocked (HTTP 500) by DB's edge WAF; the VM's IP still works as of the last check but is documented as fragile.
 
### `server.mjs` (Node.js, `crawlers/db/microservice/`)
 
Wraps `db-vendo-client` (`dbnav` profile) with `withThrottling` (2 req/s) and `withRetrying`, exposed via `hafas-rest-api` on port 3123 (`PORT` env var). Started with `node server.mjs`; the Python crawler assumes it is already running.
 
### `DBCrawler` (Python)
 
| Method | Description |
|---|---|
| `get_url()` | Returns `{MICROSERVICE_URL}/journeys` where `MICROSERVICE_URL = "http://localhost:3123"` |
| `get_params(route, date)` | Builds query params from `route.origin.db_id`/`route.destination.db_id`; departure fixed to `10:00` local time; restricts `nationalExpress`/`national` true, all other transport modes (regional, bus, ferry, tram, etc.) false |
| `parse(response, route)` | Iterates `journeys[]`, extracts legs, calls `_extract_train_name()` and `_extract_prices()` per journey; emits one record **per price tier** (e.g. 1st/2nd class) if multiple are returned |
| `_extract_train_name(legs)` | Joins each leg's `line.name` with `" + "` |
| `_extract_prices(journey)` | Reads `journey.tickets[]` if present (each with its own `priceObj.amount` in cents), else falls back to the aggregate `journey.price.amount`. Converts cents→EUR only when the raw value looks like cents (`isinstance(int) and > 500`) |
| `_infer_class(name)` | Heuristic: ticket name containing "1st"/"first"/"klasse 1"/etc. → travel class `"1"`, else `"2"` |
| `fetch(url, params, headers)` | Overrides base `fetch()` to add an `Origin` header pointing at the microservice URL |
 
Fields specific to this crawler's records: `travel_class` (`"1"`/`"2"`), `is_direct` (`len(legs) == 1`), one record per ticket/price tier returned by the API.
 
---
 
## crawlers/db_parsebot/db_parsebot_crawler.py + cache.py
 
`DBParseBotCrawler` inherits from `BaseCrawler` and calls a Parse.bot-hosted `bahn.de` scraper (scraper ID `49ba8b8c-c4c8-4861-a1e8-3e46e71c6656`) as a robust secondary DB source, independent of the WAF issues affecting `db_crawler.py`. Rate- and credit-limited, so it uses its own smaller horizon list (`DB_PARSEBOT_HORIZONS`) and a file-based response cache.
 
### `FileCache` (`cache.py`)
 
| Method | Description |
|---|---|
| `make_key(endpoint, params)` | SHA-256 hash of endpoint + sorted JSON params |
| `get(key)` | Returns cached data if present and not expired (else `None`, deleting expired entries) |
| `set(key, data)` | Writes `{expires_at, data}` envelope to `cache/<key>.json` |
| `clear()` | Deletes all cached `.json` files, returns count removed |
 
Cache TTL scales with booking horizon: `_TTL_SHORT = 120 min` (≤2 days out, volatile prices), `_TTL_MEDIUM = 1440 min` (3–14 days), `_TTL_LONG = 2880 min` (>14 days, stable).
 
### `DBParseBotCrawler`
 
| Method | Description |
|---|---|
| `__init__()` | Reads `PARSE_API_KEY` from `.env` (raises if missing); precomputes one departure time slot per route from `_TIME_SLOTS` (9 slots spread across the day, 2 routes per slot) so requests are distributed over 24 h |
| `get_url()` | Returns `{BASE_URL}/search_connections` |
| `get_params(route, date)` | Builds params with `origin`/`destination` as **names** (not IDs), `date`, the route's precomputed `time` slot, fixed `class="2"` |
| `fetch(url, params, headers)` | Checks `FileCache` first (keyed by URL+params, TTL from `_ttl_for()`); on a cache miss, applies the 4 req/min rate limiter (`_rate_limit_wait()`), injects `X-API-Key`, calls `super().fetch()`, then writes the result to cache |
| `_rate_limit_wait()` | Sliding 60 s window; sleeps just long enough to stay at or under `_RATE_LIMIT = 4` requests/minute |
| `parse(response, route)` | Iterates `data["connections"]` (unwrapping a possible `"data"` envelope), maps `_parse_connection()` |
| `_parse_connection(item, route)` | Extracts price (handles both `{"amount": ...}` and plain numeric shapes), departure/arrival, and derives `train_number` by joining each leg's train/category/name |
| `_days_ahead(date_str)` / `_ttl_for(days_ahead)` | Convert a date string to a day-count and map it to one of the three TTL tiers |
| `_make_response(data)` | Wraps cached JSON back into a `requests.Response`-like object so `fetch()`'s return type stays consistent whether served from cache or from the live API |
 
Fields specific to this crawler's records: `is_direct` (`transfers == 0`), `train_number`.
 
---
 
## scheduler/run_crawlers.py
 
| Component | Description |
|---|---|
| `run_all_crawlers()` | Instantiates every production crawler except `DBCrawler` (commented out — VM-only, run separately) and calls `.run(ROUTES, BOOKING_HORIZONS)` for each in sequence; catches and logs per-crawler exceptions so one failing crawler doesn't stop the rest; calls `.close()` if the crawler defines one (currently only `ItaloCrawler`) |
| — | `DBParseBotCrawler` is run a second time at the end with the trimmed `DB_PARSEBOT_HORIZONS` instead of the full `BOOKING_HORIZONS`, to stay within its API credit budget |
 
## scheduler/start_crawlers.py
 
| Component | Description |
|---|---|
| `BlockingScheduler(timezone="UTC")` | APScheduler scheduler |
| Daily job | Runs `run_all_crawlers()` once immediately on start, then via `CronTrigger(hour=10, minute=0, timezone="UTC")` — 10:00 UTC = 12:00 CEST / 11:00 CET |
| `misfire_grace_time=3600` | If the VM was unreachable at 10:00 UTC, a missed run still fires up to 1 hour late |
| `coalesce=True` | Multiple missed runs collapse into a single catch-up run |
 
On the VM this runs inside a `tmux` session named `scheduler` so it survives SSH disconnects:
```bash
tmux new -s scheduler
py scheduler/start_crawlers.py
# detach: Ctrl+B, D
```
 
---
 
## database/timescaledb/01_schema.sql
 
| Object | Type | Description |
|---|---|---|
| `price_observations` | Hypertable | Main time-series table — one row per price snapshot, partitioned on `collected_at` |
| `crawler_logs` | Table | One row per crawler run — status, records written, errors |
| `create_hypertable('price_observations', 'collected_at', ...)` | TimescaleDB function | Partitions the table for fast time-range queries as it grows |
| `uq_price_observation` | Unique index | `(operator, origin_id, destination_id, departure_at, fare_class, collected_at)` — the target of every crawler's `ON CONFLICT DO NOTHING` |
| `idx_operator` | Index | `(operator, collected_at DESC)` |
| `idx_route` | Index | `(origin_id, destination_id, collected_at DESC)` |
 
### price_observations columns
 
| Column | Type | Description |
|---|---|---|
| `id` | BIGSERIAL | Surrogate key |
| `collected_at` | TIMESTAMPTZ | Partition key — UTC timestamp of the crawl (`NOW()` at insert) |
| `departure_at` / `arrival_at` | TIMESTAMPTZ | Scheduled times |
| `operator` | TEXT | Operator identifier |
| `origin_id` / `destination_id` | TEXT | Operator-specific station IDs |
| `origin_name` / `destination_name` | TEXT | Station display names |
| `route_id` | TEXT | Operator-agnostic route identifier |
| `train_number` | TEXT | Train/service identifier, nullable |
| `fare_class` | TEXT | Fare category, nullable, heterogeneous across operators — see Known Limitations |
| `price_eur` | NUMERIC(8,2) | Cheapest available price at collection time |
| `seats_available` | INTEGER | Remaining seats, nullable |
| `is_direct` | BOOLEAN | Whether the connection is direct, nullable |
| `currency_raw` | TEXT | Reserved, not currently populated by any crawler |
| `booking_horizon_days` | INTEGER | Days between `collected_at` and `departure_at` |
| `source_url` | TEXT | Reserved, not currently populated |
| `raw_response` | JSONB | Reserved, not currently populated |
 
### crawler_logs columns
 
| Column | Type | Description |
|---|---|---|
| `id` | BIGSERIAL | Surrogate key |
| `run_at` | TIMESTAMPTZ | When the crawl ran (defaults to `NOW()`) |
| `operator` | TEXT | Which crawler ran |
| `status` | TEXT | `"success"`, `"partial_error"`, or `"error"` |
| `records_written` | INTEGER | Number of rows inserted |
| `error_msg` | TEXT | Error message if status is `"error"`, nullable |