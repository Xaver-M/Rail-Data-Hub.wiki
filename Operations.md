<html><head></head><body><h1>Operations</h1>
<p>Runbook for the Rail Data Hub production environment: VM management, scheduler, logging, database, and local crawler execution as of July 2026.</p>
<hr>
<h2>Infrastructure Overview</h2>

Component | Details
-- | --
VM | bwCloud (KIT), Ubuntu 24.04, 1 GB RAM
IP | 193.196.37.50
Database | TimescaleDB (PostgreSQL 16), Docker container rail_data_hub_db
Scheduler | APScheduler, Python process inside tmux session
Dashboard | Streamlit, port 8501
DB port | 5432 (Docker, mapped to host)
Node.js microservice | port 3123 (DB crawler only, local machines)


<h3>View the latest scheduler log</h3>
<pre><code class="language-bash">tail -f ~/Rail-Data-Hub/logs/scheduler.log
</code></pre>
<h3>View a specific crawler's log</h3>
<pre><code class="language-bash">tail -f ~/Rail-Data-Hub/logs/flixtrain_crawler.log
</code></pre>
<h3>Check for errors across all logs</h3>
<pre><code class="language-bash">grep -i "error\|critical" ~/Rail-Data-Hub/logs/*.log | tail -50
</code></pre>
<h3>Database-side log</h3>
<p>Crawler runs are also recorded in the <code>crawler_logs</code> table (see above). This provides a persistent audit trail independent of the file system.</p>
<hr>
<h2>Streamlit Dashboard</h2>
<p>The dashboard is started manually or via a separate tmux window:</p>
<pre><code class="language-bash">tmux new-window -t crawler
tmux send-keys -t crawler "cd ~/Rail-Data-Hub &amp;&amp; streamlit run dashboard/app.py --server.port 8501 --server.address 0.0.0.0" Enter
</code></pre>
<p>The dashboard is accessible at <code>http://193.196.37.50:8501</code>.</p>
<p>If the database is unreachable, the dashboard automatically falls back to the local CSV snapshot at <code>data/snapshot.csv</code>. The sidebar will display <code>⚠ Offline · local snapshot</code> in this case.</p>
<h3>Refreshing the snapshot</h3>
<p>The snapshot is not updated automatically. To create a new snapshot from the live database, save the following as <code>tools/export_snapshot.py</code> and run it from the repository root:</p>
<pre><code class="language-python"># tools/export_snapshot.py
import os
import psycopg2
import pandas as pd
from dotenv import load_dotenv

load_dotenv()

conn = psycopg2.connect(
    host=os.getenv("DB_HOST"),
    port=os.getenv("DB_PORT"),
    dbname=os.getenv("DB_NAME"),
    user=os.getenv("DB_USER"),
    password=os.getenv("DB_PASSWORD"),
)
df = pd.read_sql("SELECT * FROM price_observations", conn)
df.to_csv("data/snapshot.csv", index=False)
print(f"{len(df):,} records written to data/snapshot.csv")
conn.close()
</code></pre>
<pre><code class="language-bash">cd ~/Rail-Data-Hub
python tools/export_snapshot.py
</code></pre>
<hr>
<h2>Environment Configuration</h2>
<p>All credentials are managed via a <code>.env</code> file in the repository root. The <code>.env.example</code> file lists all required variables:</p>
<pre><code>DB_HOST=localhost
DB_PORT=5432
DB_NAME=rail_data
DB_USER=rail_user
DB_PASSWORD=&lt;password&gt;

PARSE_API_KEY=&lt;parse.bot developer key&gt;
</code></pre>
<p>The <code>.env</code> file is excluded from version control via <code>.gitignore</code>. Never commit credentials to the repository.</p>
<hr>
<h2>Local Crawler Execution (Italo and DB)</h2>
<p>Two crawlers cannot run on the VM due to IP restrictions (see <a href="https://claude.ai/chat/Known-Limitations">Known-Limitations</a>) and must be executed locally:</p>
<h3>Italo (Playwright, residential IP required)</h3>
<pre><code class="language-bash"># Requires Playwright with Chromium installed
pip install playwright
playwright install chromium

cd Rail-Data-Hub
python crawlers/italo/italo_crawler.py
</code></pre>
<p>The crawler opens a non-headless Chromium window for session bootstrapping. Do not close the browser window during the crawl.</p>
<h3>DB (via Node.js microservice, residential IP required)</h3>
<pre><code class="language-bash"># Start the microservice first
cd crawlers/db/microservice
node server.mjs
# Microservice now listening on http://localhost:3123

# In a separate terminal
cd Rail-Data-Hub
python crawlers/db/db_crawler.py
</code></pre>
<h3>Syncing local CSV output to the VM</h3>
<p>After a local crawl, results can be imported directly into the VM database using <code>psql \copy</code> or a script. The recommended approach is to export the validated records to CSV and import via:</p>
<pre><code class="language-bash">scp local_output.csv &lt;username&gt;@193.196.37.50:~/Rail-Data-Hub/data/
</code></pre>
<p>Then on the VM:</p>
<pre><code class="language-bash">docker exec -i rail_data_hub_db psql -U rail_user -d rail_data \
  -c "\copy price_observations (collected_at, operator, ...) FROM '/path/to/local_output.csv' CSV HEADER"
</code></pre>
<p>The <code>ON CONFLICT DO NOTHING</code> constraint on <code>(operator, origin_id, destination_id, departure_at, fare_class, collected_at)</code> ensures no duplicate records are inserted during repeated imports.</p>
<hr>
<h2>After a VM Reboot</h2>
<p>After an unplanned or planned reboot, the following services must be restarted manually:</p>
<ol>
<li><strong>TimescaleDB</strong>: <code>docker compose up -d timescaledb</code> — wait for <code>(healthy)</code></li>
<li><strong>Scheduler</strong>: start a new tmux session (see above)</li>
<li><strong>Dashboard</strong>: start in a separate tmux window if needed</li>
</ol>
<p>The APScheduler <code>misfire_grace_time</code> of 3600 seconds means that if the scheduler is restarted within one hour of the scheduled 10:00 UTC crawl, it will still execute the missed job. Outside this window, the crawl for that day is skipped entirely and must be triggered manually via <code>run_crawlers.py</code>.</p></body></html># Operations

Runbook for the Rail Data Hub production environment: VM management, scheduler, logging, database, and local crawler execution as of July 2026.

---

## Infrastructure Overview

| Component | Details |
|---|---|
| **VM** | bwCloud (KIT), Ubuntu 24.04, 1 GB RAM |
| **IP** | `193.196.37.50` |
| **Database** | TimescaleDB (PostgreSQL 16), Docker container `rail_data_hub_db` |
| **Scheduler** | APScheduler, Python process inside tmux session |
| **Dashboard** | Streamlit, port 8501 |
| **DB port** | 5432 (Docker, mapped to host) |
| **Node.js microservice** | port 3123 (DB crawler only, local machines) |

---

## Connecting to the VM

```bash
ssh <username>@193.196.37.50
```

KIT bwCloud credentials are required. Contact the project team for access.

---

## Scheduler

The scheduler is kept alive in a `tmux` session so it survives SSH disconnects.

### Check if the scheduler is running

```bash
tmux ls
```

Expected output:

```
crawler: 1 windows (created ...)
```

### Attach to the session

```bash
tmux attach -t crawler
```

Detach without stopping: `Ctrl+B`, then `D`.

### Start the scheduler (if not running)

```bash
tmux new-session -d -s crawler
tmux send-keys -t crawler "cd ~/Rail-Data-Hub && python scheduler/start_crawlers.py" Enter
```

The scheduler runs an immediate crawl on startup, then repeats daily at **10:00 UTC** (12:00 CEST / 11:00 CET). The `misfire_grace_time` is set to 3600 seconds, so a missed trigger (e.g. after a VM reboot) will execute as soon as the scheduler is restarted within one hour of the scheduled time.

### Stop the scheduler

```bash
tmux attach -t crawler
# then Ctrl+C to stop the Python process
```

### Trigger a manual crawl (without the scheduler)

```bash
cd ~/Rail-Data-Hub
python scheduler/run_crawlers.py
```

This executes `run_all_crawlers()` once immediately and exits. Useful for testing or backfilling after an outage.

---

## Docker (TimescaleDB)

### Check container status

```bash
docker ps
```

The container `rail_data_hub_db` should show as `Up` with `(healthy)`.

### Start the database

```bash
cd ~/Rail-Data-Hub
docker compose up -d timescaledb
```

### Stop the database

```bash
docker compose stop timescaledb
```

### Connect to the database (psql)

```bash
docker exec -it rail_data_hub_db psql -U rail_user -d rail_data
```

Useful queries:

```sql
-- Total record count
SELECT COUNT(*) FROM price_observations;

-- Records per operator
SELECT operator, COUNT(*) FROM price_observations GROUP BY operator ORDER BY COUNT(*) DESC;

-- Last crawl per operator
SELECT operator, MAX(collected_at) AS last_collected
FROM price_observations
GROUP BY operator
ORDER BY last_collected DESC;

-- Crawler run log
SELECT * FROM crawler_logs ORDER BY run_at DESC LIMIT 20;
```

---

## Logs

All crawlers write structured logs via Loguru.

### Log file locations

| Log | Location | Rotation | Retention |
|---|---|---|---|
| Per-operator crawler log | `logs/<operator>_crawler.log` | Daily | 30 days |
| Scheduler log | `logs/scheduler.log` | Daily | 30 days |

### View the latest scheduler log

```bash
tail -f ~/Rail-Data-Hub/logs/scheduler.log
```

### View a specific crawler's log

```bash
tail -f ~/Rail-Data-Hub/logs/flixtrain_crawler.log
```

### Check for errors across all logs

```bash
grep -i "error\|critical" ~/Rail-Data-Hub/logs/*.log | tail -50
```

### Database-side log

Crawler runs are also recorded in the `crawler_logs` table (see above). This provides a persistent audit trail independent of the file system.

---

## Streamlit Dashboard

The dashboard is started manually or via a separate tmux window:

```bash
tmux new-window -t crawler
tmux send-keys -t crawler "cd ~/Rail-Data-Hub && streamlit run dashboard/app.py --server.port 8501 --server.address 0.0.0.0" Enter
```

The dashboard is accessible at `http://193.196.37.50:8501`.

If the database is unreachable, the dashboard automatically falls back to the local CSV snapshot at `data/snapshot.csv`. The sidebar will display `⚠ Offline · local snapshot` in this case.

### Refreshing the snapshot

The snapshot is not updated automatically. To create a new snapshot from the live database, save the following as `tools/export_snapshot.py` and run it from the repository root:

```python
# tools/export_snapshot.py
import os
import psycopg2
import pandas as pd
from dotenv import load_dotenv

load_dotenv()

conn = psycopg2.connect(
    host=os.getenv("DB_HOST"),
    port=os.getenv("DB_PORT"),
    dbname=os.getenv("DB_NAME"),
    user=os.getenv("DB_USER"),
    password=os.getenv("DB_PASSWORD"),
)
df = pd.read_sql("SELECT * FROM price_observations", conn)
df.to_csv("data/snapshot.csv", index=False)
print(f"{len(df):,} records written to data/snapshot.csv")
conn.close()
```

```bash
cd ~/Rail-Data-Hub
python tools/export_snapshot.py
```

---

## Environment Configuration

All credentials are managed via a `.env` file in the repository root. The `.env.example` file lists all required variables:

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=rail_data
DB_USER=rail_user
DB_PASSWORD=<password>

PARSE_API_KEY=<parse.bot developer key>
```

The `.env` file is excluded from version control via `.gitignore`. Never commit credentials to the repository.

---

## Local Crawler Execution (Italo and DB)

Two crawlers cannot run on the VM due to IP restrictions (see [[Known-Limitations](https://claude.ai/chat/Known-Limitations)](Known-Limitations)) and must be executed locally:

### Italo (Playwright, residential IP required)

```bash
# Requires Playwright with Chromium installed
pip install playwright
playwright install chromium

cd Rail-Data-Hub
python crawlers/italo/italo_crawler.py
```

The crawler opens a non-headless Chromium window for session bootstrapping. Do not close the browser window during the crawl.

### DB (via Node.js microservice, residential IP required)

```bash
# Start the microservice first
cd crawlers/db/microservice
node server.mjs
# Microservice now listening on http://localhost:3123

# In a separate terminal
cd Rail-Data-Hub
python crawlers/db/db_crawler.py
```

### Syncing local CSV output to the VM

After a local crawl, results can be imported directly into the VM database using `psql \copy` or a script. The recommended approach is to export the validated records to CSV and import via:

```bash
scp local_output.csv <username>@193.196.37.50:~/Rail-Data-Hub/data/
```

Then on the VM:

```bash
docker exec -i rail_data_hub_db psql -U rail_user -d rail_data \
  -c "\copy price_observations (collected_at, operator, ...) FROM '/path/to/local_output.csv' CSV HEADER"
```

The `ON CONFLICT DO NOTHING` constraint on `(operator, origin_id, destination_id, departure_at, fare_class, collected_at)` ensures no duplicate records are inserted during repeated imports.

---

## After a VM Reboot

After an unplanned or planned reboot, the following services must be restarted manually:

1. **TimescaleDB**: `docker compose up -d timescaledb` — wait for `(healthy)`
2. **Scheduler**: start a new tmux session (see above)
3. **Dashboard**: start in a separate tmux window if needed

The APScheduler `misfire_grace_time` of 3600 seconds means that if the scheduler is restarted within one hour of the scheduled 10:00 UTC crawl, it will still execute the missed job. Outside this window, the crawl for that day is skipped entirely and must be triggered manually via `run_crawlers.py`.