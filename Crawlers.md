<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Crawlers</h1>
<p>This page documents the crawler architecture, the abstract base class, and all operator-specific implementations. Reflects the repository state as of July 2026.</p>
<hr>
<h2>Architecture</h2>
<p>All crawlers follow the same inheritance pattern. Shared logic — HTTP requests, retry handling, validation, database writes, and logging — lives in <code>BaseCrawler</code> exactly once. Each operator subclass implements what is specific to that operator; two subclasses (<code>TrenitaliaCrawler</code>, <code>CeskeDrahyCrawler</code>) override <code>run()</code> as well, because pagination and session handling don't fit the standard <code>fetch()</code>/<code>parse()</code> split.</p>
<pre><code>BaseCrawler (abstract)
│
├── FlixtrainCrawler       production
├── FlixbusCrawler         production
├── TrenitaliaCrawler      production
├── ItaloCrawler           production — local only (WAF-blocked on VM)
├── OuigoEsCrawler         production
├── OuigoFrCrawler         production
├── RegioJetCrawler        production
├── CeskeDrahyCrawler      production
├── DBCrawler              production — VM only (via local Node.js microservice)
├── DBParseBotCrawler      production — secondary DB source (Parse.bot)
├── SNCFCrawler            planned — folder exists (crawlers/sncf/), no code yet
└── OEBBCrawler            not implemented (oebb_id field reserved in Station)
</code></pre>
<hr>
<h2>Data Flow</h2>
<pre><code>config/routes.py
defines 179 routes and 14 booking horizons
        |
        v
scheduler/start_crawlers.py
APScheduler, daily at 10:00 UTC, runs in tmux session "scheduler"
        |
        v
scheduler/run_crawlers.py
run_all_crawlers() instantiates and runs each crawler in sequence
        |
        v
&lt;OperatorCrawler&gt;.run()
iterates all routes × horizons (skips routes not served by this operator)
        |
        |-- get_params()   builds API query from route + date
        |-- fetch()        HTTP GET/POST with retry logic
        |-- parse()        extracts records from response
        |-- validate()     checks required fields and price plausibility
        └-- save()         INSERT into price_observations, ON CONFLICT DO NOTHING
</code></pre>
<p>Two crawlers deviate from this exact flow:</p>
<ul>
<li><strong>Trenitalia</strong> pages through all result pages for a day (<code>_fetch_all_solutions()</code>) before validating/saving, since the API returns 10 solutions per request.</li>
<li><strong>České dráhy</strong> manages a 3-step session (<code>CreateSession</code> → <code>SearchConnectionInfo1</code> → <code>GetConnectionsPrice</code>) per route × horizon inside its own <code>run()</code> override.</li>
</ul>
<p><code>db_crawler.py</code> is commented out in <code>run_crawlers.py</code> and run separately on the VM, since it depends on a local Node.js microservice. <code>DBParseBotCrawler</code> runs twice per day in <code>run_all_crawlers()</code>: once with the full <code>BOOKING_HORIZONS</code> alongside the other crawlers, and once more explicitly with the trimmed <code>DB_PARSEBOT_HORIZONS</code> to stay within its API credit budget.</p>
<hr>
<h2>BaseCrawler</h2>
<p><strong>File:</strong> <code>crawlers/base/base_crawler.py</code></p>

Method | Description
-- | --
fetch(url, params, headers) | HTTP GET with automatic retry (3 attempts, 5 s delay). Raises immediately on HTTP 400/402/404; retries on timeout, connection error, other HTTP errors
validate(records) | Checks required fields (operator, origin, destination, departure_time, price_eur), price is numeric and 0 < price_eur ≤ 2000
save(records) | Inserts validated records into price_observations via ON CONFLICT DO NOTHING
log_run(status, records_written, error_msg) | Writes one row to crawler_logs
run(routes, horizons) | Orchestrates the full cycle for every route × horizon combination, then writes a single log_run() for the whole run


<p>Full method-by-method reference: see <a href="https://claude.ai/chat/Code-Reference">Code-Reference</a>.</p>
<hr>
<h2>Flixtrain</h2>
<p><strong>File:</strong> <code>crawlers/flixtrain/flixtrain_crawler.py</code>
<strong>Status:</strong> Production</p>
<h3>Endpoint</h3>
<pre><code>GET https://global.api.flixbus.com/search/service/v4/search
</code></pre>
<p>Unofficial public Flixbus API — no API key required, no known rate limit. City-level IDs (<code>flixtrain_city_id</code>, <code>search_by=cities</code>) are used, not station-level IDs.</p>
<h3>Required headers</h3>
<pre><code>User-Agent: Mozilla/5.0 ...
</code></pre>
<p>The crawler injects a browser <code>User-Agent</code> on every request; without it the API can return unexpected results.</p>
<h3>Response parsing</h3>
<p>The response contains a <code>trips</code> array; each trip has a <code>results</code> dict keyed by trip ID. The crawler keeps only entries where <code>transfer_type_key == "train"</code> <strong>and</strong> every leg has <code>operator_id == "train"</code>, which excludes bus connections and mixed bus/train itineraries running on the same routes. Results are deduplicated by departure time, keeping the earliest arrival.</p>
<h3>What's extracted</h3>
<ul>
<li>Price, departure/arrival timestamps</li>
<li><code>seats_available</code> (<code>available.seats</code>)</li>
<li><code>capacity_level</code> (<code>remaining.capacity</code> — <code>"high"</code>/<code>"medium"</code>/<code>"low"</code>)</li>
</ul>
<hr>
<h2>Flixbus</h2>
<p><strong>File:</strong> <code>crawlers/flixbus/flixbus_crawler.py</code>
<strong>Status:</strong> Production</p>
<h3>Endpoint</h3>
<p>Same endpoint and request shape as Flixtrain — the two crawlers share <code>global.api.flixbus.com/search/service/v4/search</code> and the <code>flixtrain_city_id</code> field on <code>Station</code>.</p>
<h3>Response parsing</h3>
<p>Where Flixtrain keeps only train legs, Flixbus does the opposite: it <strong>excludes</strong> any journey containing a train leg, and keeps only direct connections (<code>transfer_type_key == "direct"</code> or a single leg). Deduplication also differs — Flixbus keeps the <strong>cheapest</strong> price per departure time, not the earliest arrival.</p>
<h3>What's extracted</h3>
<p>Price, departure/arrival, <code>seats_available</code>, <code>capacity_level</code>, plus <code>vehicle_types</code> (comma-joined <code>means_of_transport</code> across legs) and <code>is_direct</code>.</p>
<hr>
<h2>Trenitalia</h2>
<p><strong>File:</strong> <code>crawlers/trenitalia/trenitalia_crawler.py</code>
<strong>Status:</strong> Production</p>
<h3>Endpoint</h3>
<pre><code>POST https://www.lefrecce.it/Channels.Website.BFF.WEB/website/ticket/solutions
</code></pre>
<p>Unofficial BFF (Backend for Frontend) endpoint of the Trenitalia booking website. No API key required, no known rate limit.</p>
<h3>Request body</h3>
<pre><code class="language-json">{
  "departureLocationId": "&lt;trenitalia_id&gt;",
  "arrivalLocationId": "&lt;trenitalia_id&gt;",
  "departureTime": "2026-07-20T05:00:00.000+01:00",
  "adults": 1,
  "children": 0,
  "criteria": {
    "frecceOnly": false,
    "regionalOnly": false,
    "intercityOnly": false,
    "tourismOnly": false,
    "noChanges": true,
    "order": "DEPARTURE_DATE",
    "limit": 10,
    "offset": 0
  },
  "advancedSearchRequest": {"bestFare": false, "bikeFilter": false, "forwardDiscountCodes": []}
}
</code></pre>
<h3>Pagination</h3>
<p>The API returns solutions in pages of 10 (<code>offset</code> increments of 10). <code>_fetch_all_solutions()</code> keeps requesting subsequent pages until a solution departing on the <em>next</em> day appears, or a page comes back empty — this is why <code>TrenitaliaCrawler</code> overrides <code>run()</code> instead of using the base class's single-<code>fetch()</code> flow.</p>
<h3>Response parsing</h3>
<pre><code>solution
└── grids[]
    └── services[]
        └── offers[]       ← price, fare class (offer.name), service name
</code></pre>
<p>The cheapest offer is selected by iterating all <code>grids → services → offers</code>, skipping any offer where <code>availableAmount</code> is <code>None</code> or <code>32767</code> (the API's sentinel for "not applicable"). If no offer qualifies, the crawler falls back to <code>solution.price.amount</code>. Solutions with <code>status == "SOLD_OUT"</code> are dropped entirely before offer extraction.</p>
<p>Key fields extracted:</p>
<ul>
<li>Cheapest <code>price</code> across all grids</li>
<li><code>departureTime</code> / <code>arrivalTime</code> from the solution</li>
<li>Fare class from <code>offer.name</code> (e.g. <code>BASE</code>, <code>FLEX</code>)</li>
<li>Offer type from <code>offer.serviceName</code> (e.g. <code>STANDARD</code>, <code>COMFORT</code>)</li>
<li><code>train_number</code> — category + name from <code>nodes[0].train</code></li>
</ul>
<h3>Station IDs</h3>
<p>Numeric Trenitalia station IDs (e.g. Milano Centrale) are defined on <code>Station.trenitalia_id</code> in <code>config/routes.py</code>.</p>
<hr>
<h2>Italo</h2>
<p><strong>Files:</strong> <code>crawlers/italo/italo_crawler.py</code>, <code>crawlers/italo/italo_session.py</code>
<strong>Status:</strong> Production — <strong>local only</strong></p>
<h3>Session bootstrap</h3>
<p>Italo's booking API (<code>api-biglietti.italotreno.com</code>) sits behind Akamai and requires a <code>BIGSessionToken</code> obtained from a real browser session. <code>ItaloSessionManager.bootstrap()</code> launches a non-headless Chromium via Playwright, visits <code>biglietti.italotreno.com/en</code>, waits 10 seconds, then extracts the token from cookies. This token is then used as a bearer token for all subsequent API calls.</p>
<h3>Request flow</h3>
<p>Every search request is a two-step process:</p>
<ol>
<li>A fresh <code>x-big-working-session-id</code> (UUID) is registered via <code>POST /working-sessions</code>.</li>
<li>The booking search is <code>POST</code>ed to <code>{API_BASE}/booking</code>. If the response includes an <code>operationId</code>, the crawler polls <code>GET /booking/status/{operationId}</code> (up to 15 attempts, HTTP 202 = not ready, sleeps the server-supplied <code>retryAfter</code> in ms) until it gets a 200.</li>
</ol>
<p>A new working-session ID is created per request specifically because reusing one across requests causes the server to invalidate operation IDs cross-session.</p>
<h3>Response parsing</h3>
<p>Iterates <code>trips[].travelSolutions[].journeys[].segments[]</code>; for each segment, the cheapest fare is picked via <code>min()</code> on <code>paxFares[0].singlePaxFarePrice</code>. Extracted fields include <code>travel_class</code> (<code>productClass</code>) and <code>is_direct</code> (<code>solution.numberOfChanges == 0</code>).</p>
<h3>Known limitation</h3>
<p>Akamai's WAF blocks headless Playwright sessions launched from datacenter IPs — this is why Italo only runs on the local Windows machine, never on the VM (<code>ERR_HTTP2_PROTOCOL_ERROR</code> on init when attempted there).</p>
<hr>
<h2>OUIGO España / OUIGO France</h2>
<p><strong>Files:</strong> <code>crawlers/ouigo_es/ougio_es_crawler.py</code>, <code>crawlers/ouigo_fr/ouigo_fr_crawler.py</code>
<strong>Status:</strong> Production</p>
<h3>Endpoint</h3>
<pre><code>POST https://mdw02.api-es.ouigo.com/api/Sale/journeysearch   (ES)
POST https://mdw.api-fr.ouigo.com/api/Sale/journeysearch     (FR)
</code></pre>
<p>Both crawlers use the <strong>authenticated <code>journeysearch</code> endpoint</strong>, not the daily-minimum <code>Calendar/prices</code> endpoint used in earlier project iterations. This means individual train departures are captured — each with its own timestamp, price, and seat count — rather than one daily minimum price per route.</p>
<h3>Authentication</h3>
<p>Username/password (<code>OUIGO_ES_USERNAME</code>/<code>PASSWORD</code> or <code>OUIGO_FR_USERNAME</code>/<code>PASSWORD</code> in <code>.env</code>) are exchanged for a bearer token via <code>POST .../api/Token/login</code>. The token is cached with a 5-minute expiry buffer; on HTTP 401 the cached token is discarded so the next attempt re-authenticates.</p>
<h3>Request body</h3>
<pre><code class="language-json">{
  "origin": "&lt;ouigo_id&gt;",
  "destination": "&lt;ouigo_id&gt;",
  "outbound_date": "2026-07-20",
  "passengers": [{"discount_cards": [], "disability_type": "NH", "type": "A"}],
  "with_ttt": false
}
</code></pre>
<h3>Required headers</h3>
<pre><code>Origin:  https://ventas.ouigo.com
Referer: https://ventas.ouigo.com/
</code></pre>
<h3>Response parsing</h3>
<p>Iterates the <code>outbound[]</code> array. Entries with <code>full: true</code> (sold out) are dropped. <code>fare_class</code> is derived from the <code>is_promo</code> flag (<code>"OUIGO_FULL"</code> vs <code>"OUIGO_BASE"</code>); <code>train_number</code> comes from <code>service_name</code>.</p>
<hr>
<h2>RegioJet</h2>
<p><strong>File:</strong> <code>crawlers/regiojet/regiojet_crawler.py</code>
<strong>Status:</strong> Production</p>
<h3>Endpoint</h3>
<pre><code>GET https://brn-ybus-pubapi.sa.cz/restapi/routes/search/simple
</code></pre>
<p>Public REST API, no API key required.</p>
<h3>Station resolution</h3>
<p>Each station can carry both a <code>regiojet_city_id</code> and a <code>regiojet_station_id</code>. The crawler prefers the city-level ID (<code>fromLocationType="CITY"</code>) if present, falling back to the station-level ID (<code>"STATION"</code>) otherwise.</p>
<h3>Response parsing</h3>
<p>Iterates the <code>routes[]</code> array. Entries with <code>bookable: false</code> or a missing <code>priceFrom</code> are dropped. <code>capacity_level</code> is derived from <code>freeSeatsCount</code>: <code>0</code> → <code>sold_out</code>, <code>≤5</code> → <code>low</code>, <code>≤20</code> → <code>medium</code>, else <code>high</code>.</p>
<h3>What's extracted</h3>
<p><code>price_eur</code> (from <code>priceFrom</code>) and <code>price_eur_max</code> (from <code>priceTo</code>), <code>seats_available</code>, <code>travel_class</code> (<code>vehicleStandardKey</code>, e.g. <code>"YELLOW"</code>, <code>"RED"</code>), <code>is_direct</code> and <code>transfers_count</code>, <code>vehicle_types</code>, <code>action_price</code>.</p>
<hr>
<h2>České dráhy</h2>
<p><strong>File:</strong> <code>crawlers/ceske_drahy/ceske_drahy_crawler.py</code>
<strong>Status:</strong> Production</p>
<h3>Endpoint</h3>
<pre><code>POST https://ipws.cdis.cz/IP.svc/{CreateSession | SearchConnectionInfo1 | GetConnectionsPrice}
</code></pre>
<p>Internal CDIS mobile API — the same one used by the official ČD app. No API key required, but every search needs a fresh anonymous session.</p>
<h3>Request flow</h3>
<ol>
<li><code>CreateSession</code> → session ID</li>
<li><code>SearchConnectionInfo1</code> → connection list + <code>iHandle</code></li>
<li><code>GetConnectionsPrice</code> → prices (in hundredths of CZK) keyed to connection IDs from step 2</li>
</ol>
<p>Because this session lifecycle doesn't map onto the base class's single-request <code>fetch()</code>/<code>parse()</code> split, <code>CeskeDrahyCrawler</code> overrides <code>run()</code> entirely and calls the three endpoints inline for every route × horizon.</p>
<h3>Currency conversion</h3>
<p>Prices arrive in hundredths of CZK (e.g. <code>30500</code> → 305.00 CZK) and are converted to EUR with a fixed rate <code>CZK_TO_EUR = 1/25.0</code>, since the Czech Republic is outside the Eurozone.</p>
<h3>Known limitation</h3>
<p>Departure time is fixed to 06:00 UTC for every horizon (same pattern as the DB crawlers' fixed 10:00 window) — see the Known Limitations page for why this isn't being changed before the deadline.</p>
<h3>What's extracted</h3>
<p><code>price_eur</code> and <code>price_czk</code>, <code>train_type</code> (<code>sType</code>, e.g. <code>"EC"</code>, <code>"RJ"</code>), <code>train_number</code>, <code>is_direct</code> and <code>transfers_count</code>.</p>
<hr>
<h2>Deutsche Bahn — <code>db</code></h2>
<p><strong>Files:</strong> <code>crawlers/db/db_crawler.py</code>, <code>crawlers/db/microservice/server.mjs</code>
<strong>Status:</strong> Production — <strong>VM only</strong></p>
<h3>Architecture</h3>
<p>Rather than calling a DB API directly, <code>DBCrawler</code> talks to a <strong>local Node.js microservice</strong> (<code>server.mjs</code>) running on port 3123. The microservice wraps <code>db-vendo-client</code> (<code>dbnav</code> — DB Navigator — profile) with throttling (2 req/s) and automatic retry, exposed as a REST API via <code>hafas-rest-api</code>.</p>
<pre><code class="language-bash">cd crawlers/db/microservice
node server.mjs
</code></pre>
<h3>Endpoint</h3>
<pre><code>GET http://localhost:3123/journeys
</code></pre>
<p>Departure is fixed to <code>10:00</code> local time. Only <code>nationalExpress</code>/<code>national</code> (ICE/IC) products are requested; regional, bus, ferry, tram, subway, and taxi modes are all explicitly excluded.</p>
<h3>Response parsing</h3>
<p>Iterates <code>journeys[]</code>. For each journey, <code>_extract_prices()</code> reads <code>journey.tickets[]</code> if present — each ticket has its own <code>priceObj.amount</code> in cents — and emits <strong>one record per price tier</strong> (e.g. separate 1st/2nd class records) rather than a single cheapest price. If no <code>tickets</code> array is present, it falls back to the aggregate <code>journey.price.amount</code>. Travel class is inferred heuristically from the ticket name (<code>_infer_class()</code>).</p>
<h3>Known limitation — WAF blocking</h3>
<p>DB's <code>dbnav</code>/vendo API began blocking datacenter and certain residential IPs categorically with HTTP 403 (edge-level, ~40 ms response) around May 2026, documented upstream in <code>public-transport/db-vendo-client</code> Issue #78. The local Windows machine's IP returns HTTP 500 on every request as a result. The VM's bwCloud IP still works but is treated as fragile — this is why <code>db_crawler.py</code> is commented out of the shared <code>run_crawlers.py</code> loop and run separately on the VM, and why <code>db_parsebot</code> (below) exists as a secondary source.</p>
<hr>
<h2>Deutsche Bahn — <code>db_parsebot</code></h2>
<p><strong>Files:</strong> <code>crawlers/db_parsebot/db_parsebot_crawler.py</code>, <code>crawlers/db_parsebot/cache.py</code>
<strong>Status:</strong> Production — secondary/robust DB source</p>
<h3>Endpoint</h3>
<pre><code>POST https://api.parse.bot/scraper/49ba8b8c-c4c8-4861-a1e8-3e46e71c6656/search_connections
</code></pre>
<p>A Parse.bot-hosted scraper of <code>bahn.de</code>, authenticated via <code>X-API-Key</code>. Serves as a fallback DB price source that is not affected by the WAF block hitting <code>db_crawler.py</code>, at the cost of a tight API credit budget.</p>
<h3>Rate limiting and horizons</h3>
<p>Capped at 4 requests/minute (<code>_rate_limit_wait()</code>, sliding 60 s window) and ~5,000 credits/month (~167/day). Rather than running the full 14-value <code>BOOKING_HORIZONS</code>, this crawler uses the trimmed <code>DB_PARSEBOT_HORIZONS = [1, 2, 3, 7, 14, 21]</code> — 18 routes × 6 horizons stays comfortably under the daily cap.</p>
<h3>Time-of-day distribution</h3>
<p>Requests are spread across 9 time slots (<code>06:00</code> through <code>22:00</code>) with 2 routes assigned per slot, so all traffic for a given day isn't bunched into one instant.</p>
<h3>Caching</h3>
<p><code>FileCache</code> stores raw JSON responses keyed on a SHA-256 hash of endpoint + params, avoiding repeat spend on identical queries within the TTL window. TTL scales with how far out the query is: 2 hours for departures ≤2 days out (volatile pricing), 24 hours for 3–14 days, 48 hours beyond that (stable pricing).</p>
<h3>Known limitation</h3>
<p>Had a partial outage on 30.06.2026 (Parse.bot 503 errors), reducing that day's yield to ~186 records across 12 routes instead of the usual ~540 across 18 — documented as a data-completeness caveat for the final report rather than something to retroactively fix.</p>
<hr>
<h2>SNCF</h2>
<p><strong>Folder:</strong> <code>crawlers/sncf/</code> (contains only <code>.gitkeep</code>)
<strong>Status:</strong> Planned — not implemented</p>
<p>The SNCF Navitia/Hove dynamic pricing API is not freely available. The SNCF Open Data portal (<code>data.sncf.com</code>) publishes a static <code>tarifs-tgv-inoui-ouigo</code> dataset (ODbL licence) with price corridors by OD pair and fare class for TGV INOUI and OUIGO France, accessible via API without scraping — this remains the intended approach for static fare structure analysis, but no code has been written against it.</p>
<hr>
<h2>ÖBB</h2>
<p><strong>Status:</strong> Not implemented</p>
<p>No crawler file exists. <code>Station.oebb_id</code> is reserved in <code>config/routes.py</code> for when/if this is picked up; the ÖBB HAFAS mgate endpoint returns journey data but pricing is handled by a separate backend that only returns deep links rather than structured price data, which was the original blocker.</p>
<hr>
<h2>Adding a New Crawler</h2>
<ol>
<li>Create <code>crawlers/&lt;operator&gt;/__init__.py</code> and <code>crawlers/&lt;operator&gt;/&lt;operator&gt;_crawler.py</code></li>
<li>Subclass <code>BaseCrawler</code> and implement <code>get_url()</code>, <code>get_params()</code>, and <code>parse()</code> (or override <code>run()</code> directly if the operator's flow doesn't fit the standard fetch/parse split — see Trenitalia or České dráhy for examples)</li>
<li>Add station definitions and routes to <code>config/routes.py</code></li>
<li>Register the crawler in <code>scheduler/run_crawlers.py</code></li>
<li>Use the <code>if __name__ == "__main__":</code> block at the bottom of the new file to test against a couple of routes/horizons directly, without going through the scheduler or writing to the database — every existing crawler follows this pattern</li>
</ol></body></html><!--EndFragment-->
</body>
</html># Crawlers

This page documents the crawler architecture, the abstract base class, and all operator-specific implementations. Reflects the repository state as of July 2026.

---

## Architecture

All crawlers follow the same inheritance pattern. Shared logic — HTTP requests, retry handling, validation, database writes, and logging — lives in `BaseCrawler` exactly once. Each operator subclass implements what is specific to that operator; two subclasses (`TrenitaliaCrawler`, `CeskeDrahyCrawler`) override `run()` as well, because pagination and session handling don't fit the standard `fetch()`/`parse()` split.

```
BaseCrawler (abstract)
│
├── FlixtrainCrawler       production
├── FlixbusCrawler         production
├── TrenitaliaCrawler      production
├── ItaloCrawler           production — local only (WAF-blocked on VM)
├── OuigoEsCrawler         production
├── OuigoFrCrawler         production
├── RegioJetCrawler        production
├── CeskeDrahyCrawler      production
├── DBCrawler              production — VM only (via local Node.js microservice)
├── DBParseBotCrawler      production — secondary DB source (Parse.bot)
├── SNCFCrawler            planned — folder exists (crawlers/sncf/), no code yet
└── OEBBCrawler            not implemented (oebb_id field reserved in Station)
```

---

## Data Flow

```
config/routes.py
defines 179 routes and 14 booking horizons
        |
        v
scheduler/start_crawlers.py
APScheduler, daily at 10:00 UTC, runs in tmux session "scheduler"
        |
        v
scheduler/run_crawlers.py
run_all_crawlers() instantiates and runs each crawler in sequence
        |
        v
<OperatorCrawler>.run()
iterates all routes × horizons (skips routes not served by this operator)
        |
        |-- get_params()   builds API query from route + date
        |-- fetch()        HTTP GET/POST with retry logic
        |-- parse()        extracts records from response
        |-- validate()     checks required fields and price plausibility
        └-- save()         INSERT into price_observations, ON CONFLICT DO NOTHING
```

Two crawlers deviate from this exact flow:
- **Trenitalia** pages through all result pages for a day (`_fetch_all_solutions()`) before validating/saving, since the API returns 10 solutions per request.
- **České dráhy** manages a 3-step session (`CreateSession` → `SearchConnectionInfo1` → `GetConnectionsPrice`) per route × horizon inside its own `run()` override.

`db_crawler.py` is commented out in `run_crawlers.py` and run separately on the VM, since it depends on a local Node.js microservice. `DBParseBotCrawler` runs twice per day in `run_all_crawlers()`: once with the full `BOOKING_HORIZONS` alongside the other crawlers, and once more explicitly with the trimmed `DB_PARSEBOT_HORIZONS` to stay within its API credit budget.

---

## BaseCrawler

**File:** `crawlers/base/base_crawler.py`

| Method | Description |
|---|---|
| `fetch(url, params, headers)` | HTTP GET with automatic retry (3 attempts, 5 s delay). Raises immediately on HTTP 400/402/404; retries on timeout, connection error, other HTTP errors |
| `validate(records)` | Checks required fields (`operator`, `origin`, `destination`, `departure_time`, `price_eur`), price is numeric and `0 < price_eur ≤ 2000` |
| `save(records)` | Inserts validated records into `price_observations` via `ON CONFLICT DO NOTHING` |
| `log_run(status, records_written, error_msg)` | Writes one row to `crawler_logs` |
| `run(routes, horizons)` | Orchestrates the full cycle for every route × horizon combination, then writes a single `log_run()` for the whole run |

Full method-by-method reference: see [[Code-Reference](https://claude.ai/chat/Code-Reference)](Code-Reference).

---

## Flixtrain

**File:** `crawlers/flixtrain/flixtrain_crawler.py`
**Status:** Production

### Endpoint
```
GET https://global.api.flixbus.com/search/service/v4/search
```
Unofficial public Flixbus API — no API key required, no known rate limit. City-level IDs (`flixtrain_city_id`, `search_by=cities`) are used, not station-level IDs.

### Required headers
```
User-Agent: Mozilla/5.0 ...
```
The crawler injects a browser `User-Agent` on every request; without it the API can return unexpected results.

### Response parsing
The response contains a `trips` array; each trip has a `results` dict keyed by trip ID. The crawler keeps only entries where `transfer_type_key == "train"` **and** every leg has `operator_id == "train"`, which excludes bus connections and mixed bus/train itineraries running on the same routes. Results are deduplicated by departure time, keeping the earliest arrival.

### What's extracted
- Price, departure/arrival timestamps
- `seats_available` (`available.seats`)
- `capacity_level` (`remaining.capacity` — `"high"`/`"medium"`/`"low"`)

---

## Flixbus

**File:** `crawlers/flixbus/flixbus_crawler.py`
**Status:** Production

### Endpoint
Same endpoint and request shape as Flixtrain — the two crawlers share `global.api.flixbus.com/search/service/v4/search` and the `flixtrain_city_id` field on `Station`.

### Response parsing
Where Flixtrain keeps only train legs, Flixbus does the opposite: it **excludes** any journey containing a train leg, and keeps only direct connections (`transfer_type_key == "direct"` or a single leg). Deduplication also differs — Flixbus keeps the **cheapest** price per departure time, not the earliest arrival.

### What's extracted
Price, departure/arrival, `seats_available`, `capacity_level`, plus `vehicle_types` (comma-joined `means_of_transport` across legs) and `is_direct`.

---

## Trenitalia

**File:** `crawlers/trenitalia/trenitalia_crawler.py`
**Status:** Production

### Endpoint
```
POST https://www.lefrecce.it/Channels.Website.BFF.WEB/website/ticket/solutions
```
Unofficial BFF (Backend for Frontend) endpoint of the Trenitalia booking website. No API key required, no known rate limit.

### Request body
```json
{
  "departureLocationId": "<trenitalia_id>",
  "arrivalLocationId": "<trenitalia_id>",
  "departureTime": "2026-07-20T05:00:00.000+01:00",
  "adults": 1,
  "children": 0,
  "criteria": {
    "frecceOnly": false,
    "regionalOnly": false,
    "intercityOnly": false,
    "tourismOnly": false,
    "noChanges": true,
    "order": "DEPARTURE_DATE",
    "limit": 10,
    "offset": 0
  },
  "advancedSearchRequest": {"bestFare": false, "bikeFilter": false, "forwardDiscountCodes": []}
}
```

### Pagination
The API returns solutions in pages of 10 (`offset` increments of 10). `_fetch_all_solutions()` keeps requesting subsequent pages until a solution departing on the *next* day appears, or a page comes back empty — this is why `TrenitaliaCrawler` overrides `run()` instead of using the base class's single-`fetch()` flow.

### Response parsing
```
solution
└── grids[]
    └── services[]
        └── offers[]       ← price, fare class (offer.name), service name
```
The cheapest offer is selected by iterating all `grids → services → offers`, skipping any offer where `availableAmount` is `None` or `32767` (the API's sentinel for "not applicable"). If no offer qualifies, the crawler falls back to `solution.price.amount`. Solutions with `status == "SOLD_OUT"` are dropped entirely before offer extraction.

Key fields extracted:
- Cheapest `price` across all grids
- `departureTime` / `arrivalTime` from the solution
- Fare class from `offer.name` (e.g. `BASE`, `FLEX`)
- Offer type from `offer.serviceName` (e.g. `STANDARD`, `COMFORT`)
- `train_number` — category + name from `nodes[0].train`

### Station IDs
Numeric Trenitalia station IDs (e.g. Milano Centrale) are defined on `Station.trenitalia_id` in `config/routes.py`.

---

## Italo

**Files:** `crawlers/italo/italo_crawler.py`, `crawlers/italo/italo_session.py`
**Status:** Production — **local only**

### Session bootstrap
Italo's booking API (`api-biglietti.italotreno.com`) sits behind Akamai and requires a `BIGSessionToken` obtained from a real browser session. `ItaloSessionManager.bootstrap()` launches a non-headless Chromium via Playwright, visits `biglietti.italotreno.com/en`, waits 10 seconds, then extracts the token from cookies. This token is then used as a bearer token for all subsequent API calls.

### Request flow
Every search request is a two-step process:
1. A fresh `x-big-working-session-id` (UUID) is registered via `POST /working-sessions`.
2. The booking search is `POST`ed to `{API_BASE}/booking`. If the response includes an `operationId`, the crawler polls `GET /booking/status/{operationId}` (up to 15 attempts, HTTP 202 = not ready, sleeps the server-supplied `retryAfter` in ms) until it gets a 200.

A new working-session ID is created per request specifically because reusing one across requests causes the server to invalidate operation IDs cross-session.

### Response parsing
Iterates `trips[].travelSolutions[].journeys[].segments[]`; for each segment, the cheapest fare is picked via `min()` on `paxFares[0].singlePaxFarePrice`. Extracted fields include `travel_class` (`productClass`) and `is_direct` (`solution.numberOfChanges == 0`).

### Known limitation
Akamai's WAF blocks headless Playwright sessions launched from datacenter IPs — this is why Italo only runs on the local Windows machine, never on the VM (`ERR_HTTP2_PROTOCOL_ERROR` on init when attempted there).

---

## OUIGO España / OUIGO France

**Files:** `crawlers/ouigo_es/ougio_es_crawler.py`, `crawlers/ouigo_fr/ouigo_fr_crawler.py`
**Status:** Production

### Endpoint
```
POST https://mdw02.api-es.ouigo.com/api/Sale/journeysearch   (ES)
POST https://mdw.api-fr.ouigo.com/api/Sale/journeysearch     (FR)
```
Both crawlers use the **authenticated `journeysearch` endpoint**, not the daily-minimum `Calendar/prices` endpoint used in earlier project iterations. This means individual train departures are captured — each with its own timestamp, price, and seat count — rather than one daily minimum price per route.

### Authentication
Username/password (`OUIGO_ES_USERNAME`/`PASSWORD` or `OUIGO_FR_USERNAME`/`PASSWORD` in `.env`) are exchanged for a bearer token via `POST .../api/Token/login`. The token is cached with a 5-minute expiry buffer; on HTTP 401 the cached token is discarded so the next attempt re-authenticates.

### Request body
```json
{
  "origin": "<ouigo_id>",
  "destination": "<ouigo_id>",
  "outbound_date": "2026-07-20",
  "passengers": [{"discount_cards": [], "disability_type": "NH", "type": "A"}],
  "with_ttt": false
}
```

### Required headers
```
Origin:  https://ventas.ouigo.com
Referer: https://ventas.ouigo.com/
```

### Response parsing
Iterates the `outbound[]` array. Entries with `full: true` (sold out) are dropped. `fare_class` is derived from the `is_promo` flag (`"OUIGO_FULL"` vs `"OUIGO_BASE"`); `train_number` comes from `service_name`.

---

## RegioJet

**File:** `crawlers/regiojet/regiojet_crawler.py`
**Status:** Production

### Endpoint
```
GET https://brn-ybus-pubapi.sa.cz/restapi/routes/search/simple
```
Public REST API, no API key required.

### Station resolution
Each station can carry both a `regiojet_city_id` and a `regiojet_station_id`. The crawler prefers the city-level ID (`fromLocationType="CITY"`) if present, falling back to the station-level ID (`"STATION"`) otherwise.

### Response parsing
Iterates the `routes[]` array. Entries with `bookable: false` or a missing `priceFrom` are dropped. `capacity_level` is derived from `freeSeatsCount`: `0` → `sold_out`, `≤5` → `low`, `≤20` → `medium`, else `high`.

### What's extracted
`price_eur` (from `priceFrom`) and `price_eur_max` (from `priceTo`), `seats_available`, `travel_class` (`vehicleStandardKey`, e.g. `"YELLOW"`, `"RED"`), `is_direct` and `transfers_count`, `vehicle_types`, `action_price`.

---

## České dráhy

**File:** `crawlers/ceske_drahy/ceske_drahy_crawler.py`
**Status:** Production

### Endpoint
```
POST https://ipws.cdis.cz/IP.svc/{CreateSession | SearchConnectionInfo1 | GetConnectionsPrice}
```
Internal CDIS mobile API — the same one used by the official ČD app. No API key required, but every search needs a fresh anonymous session.

### Request flow
1. `CreateSession` → session ID
2. `SearchConnectionInfo1` → connection list + `iHandle`
3. `GetConnectionsPrice` → prices (in hundredths of CZK) keyed to connection IDs from step 2

Because this session lifecycle doesn't map onto the base class's single-request `fetch()`/`parse()` split, `CeskeDrahyCrawler` overrides `run()` entirely and calls the three endpoints inline for every route × horizon.

### Currency conversion
Prices arrive in hundredths of CZK (e.g. `30500` → 305.00 CZK) and are converted to EUR with a fixed rate `CZK_TO_EUR = 1/25.0`, since the Czech Republic is outside the Eurozone.

### Known limitation
Departure time is fixed to 06:00 UTC for every horizon (same pattern as the DB crawlers' fixed 10:00 window) — see the Known Limitations page for why this isn't being changed before the deadline.

### What's extracted
`price_eur` and `price_czk`, `train_type` (`sType`, e.g. `"EC"`, `"RJ"`), `train_number`, `is_direct` and `transfers_count`.

---

## Deutsche Bahn — `db`

**Files:** `crawlers/db/db_crawler.py`, `crawlers/db/microservice/server.mjs`
**Status:** Production — **VM only**

### Architecture
Rather than calling a DB API directly, `DBCrawler` talks to a **local Node.js microservice** (`server.mjs`) running on port 3123. The microservice wraps `db-vendo-client` (`dbnav` — DB Navigator — profile) with throttling (2 req/s) and automatic retry, exposed as a REST API via `hafas-rest-api`.

```bash
cd crawlers/db/microservice
node server.mjs
```

### Endpoint
```
GET http://localhost:3123/journeys
```
Departure is fixed to `10:00` local time. Only `nationalExpress`/`national` (ICE/IC) products are requested; regional, bus, ferry, tram, subway, and taxi modes are all explicitly excluded.

### Response parsing
Iterates `journeys[]`. For each journey, `_extract_prices()` reads `journey.tickets[]` if present — each ticket has its own `priceObj.amount` in cents — and emits **one record per price tier** (e.g. separate 1st/2nd class records) rather than a single cheapest price. If no `tickets` array is present, it falls back to the aggregate `journey.price.amount`. Travel class is inferred heuristically from the ticket name (`_infer_class()`).

### Known limitation — WAF blocking
DB's `dbnav`/vendo API began blocking datacenter and certain residential IPs categorically with HTTP 403 (edge-level, ~40 ms response) around May 2026, documented upstream in `public-transport/db-vendo-client` Issue #78. The local Windows machine's IP returns HTTP 500 on every request as a result. The VM's bwCloud IP still works but is treated as fragile — this is why `db_crawler.py` is commented out of the shared `run_crawlers.py` loop and run separately on the VM, and why `db_parsebot` (below) exists as a secondary source.

---

## Deutsche Bahn — `db_parsebot`

**Files:** `crawlers/db_parsebot/db_parsebot_crawler.py`, `crawlers/db_parsebot/cache.py`
**Status:** Production — secondary/robust DB source

### Endpoint
```
POST https://api.parse.bot/scraper/49ba8b8c-c4c8-4861-a1e8-3e46e71c6656/search_connections
```
A Parse.bot-hosted scraper of `bahn.de`, authenticated via `X-API-Key`. Serves as a fallback DB price source that is not affected by the WAF block hitting `db_crawler.py`, at the cost of a tight API credit budget.

### Rate limiting and horizons
Capped at 4 requests/minute (`_rate_limit_wait()`, sliding 60 s window) and ~5,000 credits/month (~167/day). Rather than running the full 14-value `BOOKING_HORIZONS`, this crawler uses the trimmed `DB_PARSEBOT_HORIZONS = [1, 2, 3, 7, 14, 21]` — 18 routes × 6 horizons stays comfortably under the daily cap.

### Time-of-day distribution
Requests are spread across 9 time slots (`06:00` through `22:00`) with 2 routes assigned per slot, so all traffic for a given day isn't bunched into one instant.

### Caching
`FileCache` stores raw JSON responses keyed on a SHA-256 hash of endpoint + params, avoiding repeat spend on identical queries within the TTL window. TTL scales with how far out the query is: 2 hours for departures ≤2 days out (volatile pricing), 24 hours for 3–14 days, 48 hours beyond that (stable pricing).

### Known limitation
Had a partial outage on 30.06.2026 (Parse.bot 503 errors), reducing that day's yield to ~186 records across 12 routes instead of the usual ~540 across 18 — documented as a data-completeness caveat for the final report rather than something to retroactively fix.

---

## SNCF

**Folder:** `crawlers/sncf/` (contains only `.gitkeep`)
**Status:** Planned — not implemented

The SNCF Navitia/Hove dynamic pricing API is not freely available. The SNCF Open Data portal (`data.sncf.com`) publishes a static `tarifs-tgv-inoui-ouigo` dataset (ODbL licence) with price corridors by OD pair and fare class for TGV INOUI and OUIGO France, accessible via API without scraping — this remains the intended approach for static fare structure analysis, but no code has been written against it.

---

## ÖBB

**Status:** Not implemented

No crawler file exists. `Station.oebb_id` is reserved in `config/routes.py` for when/if this is picked up; the ÖBB HAFAS mgate endpoint returns journey data but pricing is handled by a separate backend that only returns deep links rather than structured price data, which was the original blocker.

---

## Adding a New Crawler

1. Create `crawlers/<operator>/__init__.py` and `crawlers/<operator>/<operator>_crawler.py`
2. Subclass `BaseCrawler` and implement `get_url()`, `get_params()`, and `parse()` (or override `run()` directly if the operator's flow doesn't fit the standard fetch/parse split — see Trenitalia or České dráhy for examples)
3. Add station definitions and routes to `config/routes.py`
4. Register the crawler in `scheduler/run_crawlers.py`
5. Use the `if __name__ == "__main__":` block at the bottom of the new file to test against a couple of routes/horizons directly, without going through the scheduler or writing to the database — every existing crawler follows this pattern