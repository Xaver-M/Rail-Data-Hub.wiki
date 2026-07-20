<html><head></head><body><h1>Data Schema</h1>
<p>Database schema for Rail Data Hub. All crawlers write data in this format. Source of truth: <code>database/timescaledb/01_schema.sql</code>.</p>
<hr>
<h2>Tables Overview</h2>

Table | Type | Purpose
-- | -- | --
price_observations | Hypertable (TimescaleDB) | One row per price snapshot — core data
crawler_logs | Log table | One row per crawler run — status and error tracking

</body></html>