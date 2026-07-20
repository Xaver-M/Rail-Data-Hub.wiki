# Data Schema
 
Database schema for Rail Data Hub. All crawlers write data in this format. Source of truth: `database/timescaledb/01_schema.sql`.
 
---
 
## Tables Overview
 
| Table | Type | Purpose |
|---|---|---|
| `price_observations` | Hypertable (TimescaleDB) | One row per price snapshot — core data |
| `crawler_logs` | Log table | One row per crawler run — status and error tracking |
 
---
 
## price_observations
 
The central table. Every time a crawler fetches a price, one row is inserted.
 
| Field | Type | NOT NULL | Description |
|---|---|---|---|
| `id` | BIGSERIAL | Auto | Primary key, assigned automatically |
| `collected_at` | TIMESTAMPTZ | ✅ | When the price was scraped (UTC) — hypertable partition key |
| `departure_at` | TIMESTAMPTZ | ✅ | Scheduled departure time of the train (UTC) |
| `arrival_at` | TIMESTAMPTZ | ✅ | Scheduled arrival time of the train (UTC) |
| `operator` | TEXT | ✅ | Operator code — see Operator Codes below |
| `origin_id` | TEXT | ✅ | Operator-specific station ID |
| `destination_id` | TEXT | ✅ | Operator-specific station ID |
| `origin_name` | TEXT | | Human-readable station name e.g. `Berlin Hbf` |
| `destination_name` | TEXT | | Human-readable station name e.g. `Hamburg Hbf` |
| `route_id` | TEXT | | Operator-agnostic route identifier e.g. `hamburg-berlin` |
| `train_number` | TEXT | | Train number e.g. `FLX10`, `ICE 691` |
| `fare_class` | TEXT | | Operator-specific fare class — not comparable across operators |
| `price_eur` | NUMERIC(8,2) | ✅ | Price in EUR |
| `seats_available` | INTEGER | | Available seats — NULL if not provided by operator |
| `is_direct` | BOOLEAN | | Whether the connection is direct (no transfer) |
| `currency_raw` | TEXT | | Reserved for original currency before conversion — not currently populated |
| `booking_horizon_days` | INTEGER | | Days between `collected_at` and `departure_at` |
| `source_url` | TEXT | | Reserved for API endpoint used — not currently populated |
| `raw_response` | JSONB | | Reserved for raw API response — not currently populated |
 
### Key distinctions
 
**`collected_at` vs. `departure_at`:** These two timestamps are conceptually distinct. `collected_at` is when the crawler ran. `departure_at` is when the train departs. The difference between them is `booking_horizon_days`, which is the core variable for yield management analysis.
 
**`is_direct`:** Indicates whether the connection involves a transfer. Connecting services store the full train sequence in `train_number` using `+` as separator (e.g. `ICE 144 + ICE 2311`). Not all operators populate this field.
 
**Unpopulated fields:** `currency_raw`, `source_url`, and `raw_response` are defined in the schema for future use but are not written by any current crawler. All three will be `NULL` for all records in the current dataset.
 
### Indexes
 
| Index | Fields | Purpose |
|---|---|---|
| `uq_price_observation` (UNIQUE) | `operator, origin_id, destination_id, departure_at, fare_class, collected_at` | Deduplication — enables `ON CONFLICT DO NOTHING` |
| `idx_operator` | `operator, collected_at DESC` | Fast per-operator time-range queries |
| `idx_route` | `origin_id, destination_id, collected_at DESC` | Fast route-level queries |
 
The unique constraint is the deduplication mechanism. If a crawler runs twice for the same route and horizon, the second run produces no duplicate records.
 
---
 
## crawler_logs
 
One row is inserted after every crawler run via `BaseCrawler.log_run()`.
 
| Field | Type | Description |
|---|---|---|
| `id` | BIGSERIAL | Primary key |
| `run_at` | TIMESTAMPTZ | When the run completed (default: `NOW()`) |
| `operator` | TEXT | Operator code of the crawler that ran |
| `status` | TEXT | `success`, `partial_error`, or `error` |
| `records_written` | INTEGER | How many records were saved in this run |
| `error_msg` | TEXT | Error message if status is not `success` |
 
---
 
## Operator Codes
 
The `operator` field always contains one of these exact values:
 
| Code | Operator | Country |
|---|---|---|
| `db` | Deutsche Bahn (direct API via db-vendo-client) | DE |
| `db_parsebot` | Deutsche Bahn (via Parse.bot scraping API) | DE |
| `flixtrain` | Flixtrain | DE |
| `flixbus` | Flixbus | DE |
| `italo` | Italo (NTV) | IT |
| `trenitalia` | Trenitalia | IT |
| `ouigo_es` | OUIGO España | ES |
| `ouigo_fr` | OUIGO France | FR |
| `regiojet` | RegioJet | CZ |
| `ceske-drahy` | České dráhy | CZ |
 
`db` and `db_parsebot` both represent Deutsche Bahn but use different data sources and booking horizon sets. Dashboard queries that aggregate DB data should include both operator codes.
 
---
 
## Naming Conventions
 
- All field names use `snake_case`
- All field names are in English
- Timestamps always include timezone (`TIMESTAMPTZ`) and are stored in UTC
- Prices always in EUR as `NUMERIC(8,2)` — never floating point
- Operator codes always lowercase
---
 
## Schema Changelog
 
| Version | Date | Change |
|---|---|---|
| 1.0 | April 2026 | Initial schema |
| 1.1 | April 2026 | Added `route_id` to `price_observations` |
 