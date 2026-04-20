# Data Schema

This document defines the database schema for Rail Data Hub. All crawlers must write data in this format.

---

## Tables Overview

| Table | Type | Purpose |
|---|---|---|
| `price_observations` | Hypertable (TimescaleDB) | One row per price snapshot — core data |
| `routes` | Reference table | 13 competition routes with operator-agnostic route_id |
| `crawler_logs` | Log table | One row per crawler run — status and error tracking |

---

## price_observations

The central table. Every time a crawler fetches a price, one row is inserted.

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | BIGSERIAL | Auto | Primary key, assigned automatically |
| `collected_at` | TIMESTAMPTZ | Yes | When the price was scraped (UTC) |
| `departure_at` | TIMESTAMPTZ | Yes | Scheduled departure time of the train (UTC) |
| `arrival_at` | TIMESTAMPTZ | Yes | Scheduled arrival time of the train (UTC) |
| `operator` | TEXT | Yes | Operator code — see Operator Codes below |
| `origin_id` | TEXT | No | Operator-specific station ID |
| `destination_id` | TEXT | No | Operator-specific station ID |
| `origin_name` | TEXT | No | Human-readable station name e.g. Berlin Hbf |
| `destination_name` | TEXT | No | Human-readable station name e.g. Hamburg Hbf |
| `route_id` | TEXT | No | Foreign key to routes table e.g. hamburg-berlin |
| `train_number` | TEXT | No | Train number e.g. FLX10, EC115 |
| `fare_class` | TEXT | No | Fare class e.g. economy, business, first |
| `price_eur` | NUMERIC(8,2) | Yes | Price in EUR (converted if necessary) |
| `seats_available` | INTEGER | No | Available seats — NULL if unknown |
| `currency_raw` | TEXT | No | Original currency before conversion e.g. EUR, CHF |
| `booking_horizon_days` | INTEGER | No | Days between collected_at and departure_at |
| `source_url` | TEXT | No | API endpoint used |
| `raw_response` | JSONB | No | Raw API response for future reanalysis |

### Important distinctions

`collected_at` and `departure_at` are conceptually different. `collected_at` is when the crawler ran. `departure_at` is when the train actually departs. The difference between them is `booking_horizon_days`, which is the key variable for yield management analysis.

Prices are always stored in EUR as NUMERIC(8,2). Never use floating point types — they introduce rounding errors. If the original currency is not EUR, store it in `currency_raw` before conversion.

---

## routes

Reference table for all competition routes. Enables operator-agnostic filtering in the dashboard and analysis layer.

| Field | Type | Description |
|---|---|---|
| `route_id` | TEXT (PK) | Unique identifier e.g. hamburg-berlin |
| `origin` | TEXT | Origin station name |
| `destination` | TEXT | Destination station name |

### All defined routes

| route_id | Origin | Destination |
|---|---|---|
| `stuttgart-berlin` | Stuttgart Hbf | Berlin Hbf |
| `frankfurt-berlin` | Frankfurt(Main)Hbf | Berlin Hbf |
| `basel-berlin` | Basel Bad Bf | Berlin Hbf |
| `hamburg-koeln` | Hamburg Hbf | Köln Hbf |
| `koeln-berlin` | Köln Hbf | Berlin Hbf |
| `hamburg-berlin` | Hamburg Hbf | Berlin Hbf |
| `hamburg-leipzig` | Hamburg Hbf | Leipzig Hbf |
| `milano-roma` | Milano Centrale | Roma Termini |
| `milano-napoli` | Milano Centrale | Napoli Centrale |
| `roma-napoli` | Roma Termini | Napoli Centrale |
| `torino-roma` | Torino Porta Nuova | Roma Termini |
| `milano-venezia` | Milano Centrale | Venezia Santa Lucia |
| `muenchen-wien` | München Hbf | Wien Hbf |

---

## crawler_logs

One row is inserted after every crawler run.

| Field | Type | Description |
|---|---|---|
| `id` | BIGSERIAL | Primary key |
| `run_at` | TIMESTAMPTZ | When the run started |
| `operator` | TEXT | Which crawler ran |
| `status` | TEXT | success, partial_error, or error |
| `records_written` | INTEGER | How many records were saved |
| `error_msg` | TEXT | Error message if status is not success |

---

## Operator Codes

The `operator` field must always contain one of these exact values (lowercase, no spaces):

| Code | Operator | Status |
|---|---|---|
| `flixtrain` | Flixtrain | Production |
| `trenitalia` | Trenitalia | In progress |
| `db` | Deutsche Bahn | Pending partnership |
| `oebb` | OBB | Deprioritized |
| `sncf` | SNCF | Open data planned |
| `italo` | Italo (NTV) | In research |

---

## Naming Conventions

- All field names use snake_case
- All field names are in English
- Timestamps always include timezone (TIMESTAMPTZ) and are stored in UTC
- Prices always in EUR as NUMERIC(8,2)
- Operator codes always lowercase

---

## Export Formats

| Format | When to use | Tool |
|---|---|---|
| TimescaleDB | Primary storage of all raw data | psycopg2 |
| Parquet | Analytical pipelines, DuckDB analysis | pandas, DuckDB |
| CSV | Reports, documentation, manual inspection | pandas |

---

## Schema Changelog

| Version | Date | Change | Author |
|---|---|---|---|
| 1.0 | April 2026 | Initial schema | Rail Data Hub Team |
| 1.1 | April 2026 | Added route_id as foreign key to price_observations | Rail Data Hub Team |