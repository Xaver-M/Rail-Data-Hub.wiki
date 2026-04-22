<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Crawlers</h1>
<p>This page documents the crawler architecture, the abstract base class, and all operator-specific implementations.</p>
<hr>
<h2>Architecture</h2>
<p>All crawlers follow the same inheritance pattern. Shared logic — HTTP requests, retry handling, validation, database writes, and logging — lives in <code>BaseCrawler</code> exactly once. Each operator subclass only implements what is specific to that operator.</p>
<pre><code>BaseCrawler (abstract)
│
├── FlixtrainCrawler     production
├── TrenitaliaCrawler    production
├── OuigoCrawler         production
├── ItaloGrawler         WIP
├── DBCrawler            WIP – pending partnership
├── SNCFCrawler          planned – open data ingestion
└── OEBBCrawler          deprioritised
</code></pre>
<hr>
<h2>Data Flow</h2>
<pre><code>config/routes.py
defines routes and booking horizons
        |
        v
scheduler/run_crawlers.py
triggers daily at 06:00
        |
        v
&lt;OperatorCrawler&gt;.run()
iterates all routes × 15 horizons
        |
        |-- get_params()   builds API query from route + date
        |-- fetch()        HTTP GET/POST with retry logic
        |-- parse()        extracts records from response
        |-- validate()     checks required fields and price plausibility
        └-- save()         INSERT into price_observations
</code></pre>
<hr>
<h2>BaseCrawler</h2>
<p><strong>File:</strong> <code>crawlers/base/base_crawler.py</code></p>
<p>The abstract base class provides all shared crawler logic. Operator subclasses must implement three abstract methods; everything else is inherited.</p>
<h3>Methods provided by BaseCrawler</h3>

Method | Description
-- | --
fetch(url, params) | Sends HTTP request, retries up to 3 times on failure
validate(records) | Checks required fields, positive prices, valid timestamps
save(records, route, horizon) | Inserts validated records into price_observations
log_run(status, count, error) | Writes one row to crawler_logs
run() | Orchestrates the full cycle: fetch → parse → validate → save → log


<p>Note: the API requires city-level UUIDs (<code>search_by=cities</code>), not station-level UUIDs. Station IDs are defined in <code>config/routes.py</code> but are not used for API queries.</p>
<h3>Required headers</h3>
<pre><code>User-Agent: Mozilla/5.0 ...
x-currency: EUR
x-locale: de_DE
</code></pre>
<p>Without these headers the API returns 403.</p>
<h3>Response parsing</h3>
<p>The response contains a <code>trips</code> array. Each trip has a <code>results</code> dict keyed by trip ID. The crawler filters for entries where <code>product_type == "train"</code> to exclude bus connections on the same routes.</p>
<h3>What the API returns</h3>
<ul>
<li>Price per connection</li>
<li>Departure and arrival timestamps</li>
<li>Available seats</li>
<li>Train number</li>
</ul>
<hr>
<h2>Trenitalia</h2>
<p><strong>File:</strong> <code>crawlers/trenitalia/trenitalia_crawler.py</code><br>
<strong>Status:</strong> Production<br>
<strong>Routes:</strong> 5 Italian routes (Trenitalia vs. Italo competition corridors)</p>
<h3>Endpoint</h3>
<pre><code>POST https://www.lefrecce.it/Channels.Website.BFF.WEB/website/ticket/solutions
</code></pre>
<p>Unofficial BFF (Backend for Frontend) endpoint of the Trenitalia booking website. No API key required. No known rate limit.</p>
<h3>Request body</h3>
<pre><code class="language-json">{
  "departureLocationId": "&lt;trenitalia_station_id&gt;",
  "arrivalLocationId": "&lt;trenitalia_station_id&gt;",
  "departureTime": "2026-05-20T00:00:00.000+02:00",
  "adults": 1,
  "children": 0,
  "criteria": {},
  "advancedSearchRequest": {}
}
</code></pre>
<h3>Response parsing</h3>
<p>The response contains a <code>solutions</code> array. Each solution has a nested structure: <code>solution → grids → services → offers</code>. The crawler extracts the cheapest offer per solution.</p>
<p>Key fields extracted:</p>
<ul>
<li><code>price</code> from the cheapest offer</li>
<li><code>departureTime</code> / <code>arrivalTime</code> from the solution</li>
<li><code>minSeats</code> — remaining tickets in the cheapest fare class. Note: <code>minSeats = 0</code> does not mean sold out; it means the cheapest fare class is exhausted while more expensive classes remain available. The <code>status</code> field (<code>SALEABLE</code> / <code>SOLD_OUT</code>) reflects overall availability.</li>
<li><code>trainNumber</code> from the service</li>
<li>Fare class from <code>offer.name</code> (e.g. <code>BASE</code>, <code>FLEX</code>)</li>
<li>Offer type from <code>offer.serviceName</code> (e.g. <code>STANDARD</code>, <code>COMFORT</code>)</li>
</ul>
<h3>Station IDs</h3>
<p>Trenitalia uses numeric station IDs (e.g. Milano Centrale = <code>830001700</code>). All IDs are defined in <code>config/routes.py</code>.</p>
<hr>
<h2>OUIGO</h2>
<p><strong>File:</strong> <code>crawlers/ouigo/ouigo_crawler.py</code><br>
<strong>Status:</strong> Production<br>
<strong>Routes:</strong> Spanish high-speed routes (OUIGO España)</p>
<h3>Endpoint</h3>
<pre><code>POST https://mdw02.api-es.ouigo.com/api/Calendar/prices
</code></pre>
<p>Unofficial API of the OUIGO España booking platform. No API key required. Returns the cheapest available price per day for a given origin-destination pair.</p>
<p>Note: the <code>journeysearch</code> endpoint requires an authenticated user token. The <code>Calendar/prices</code> endpoint works without authentication and returns daily minimum prices, which is sufficient for booking-horizon analysis.</p>
<h3>Request body</h3>
<pre><code class="language-json">{
  "direction": "outbound",
  "begin": "2026-05-20",
  "end": "2026-05-20",
  "origin": "&lt;ouigo_station_id&gt;",
  "destination": "&lt;ouigo_station_id&gt;",
  "passengers": [
    {"discount_cards": [], "disability_type": "NH", "type": "A"}
  ]
}
</code></pre>
<h3>Required headers</h3>
<pre><code>Origin: https://ventas.ouigo.com
Referer: https://ventas.ouigo.com/
Content-Type: application/json
</code></pre>
<h3>Response parsing</h3>
<p>The response is an array of day objects. The crawler filters for entries where <code>price</code> is not null and extracts:</p>
<ul>
<li><code>date</code> — the departure date</li>
<li><code>price</code> — cheapest price for that day in EUR</li>
<li><code>is_promo</code> — whether a promotional fare is active</li>
<li><code>is_best_price</code> — whether this is the lowest price in the queried window</li>
</ul>
<h3>Limitation</h3>
<p>Because this endpoint returns daily minimum prices rather than individual train departures, <code>train_number</code>, <code>departure_time</code>, and <code>arrival_time</code> are not available. <code>price_eur</code> reflects the cheapest fare for the entire day.</p>
<hr>
<h2>Deutsche Bahn</h2>
<p><strong>File:</strong> <code>crawlers/db/db_crawler.py</code><br>
<strong>Status:</strong> WIP — partnership request in progress</p>
<p>DB Fernverkehr does not publish a public pricing API. A formal research partnership request has been submitted to DB Fernverkehr AG. Until access is granted, DB routes are defined in <code>config/routes.py</code> but no data is collected.</p>
<hr>
<h2>Italo</h2>
<p><strong>File:</strong> <code>crawlers/italo/italo_crawler.py</code><br>
<strong>Status:</strong> WIP</p>
<p>Italo (NTV) operates on the same Italian high-speed routes as Trenitalia. Implementation is in progress.</p>
<hr>
<h2>SNCF</h2>
<p><strong>File:</strong> <code>crawlers/sncf/sncf_crawler.py</code><br>
<strong>Status:</strong> Planned — open data ingestion</p>
<p>The SNCF Navitia/Hove dynamic pricing API is not freely available. However, the SNCF Open Data portal (<code>data.sncf.com</code>) publishes the static <code>tarifs-tgv-inoui-ouigo</code> dataset (ODbL licence, 36,000+ entries) with price corridors by OD pair and fare class for TGV INOUI and OUIGO France. This dataset is accessible via API without scraping and will be used for static fare structure analysis.</p>
<hr>
<h2>OBB</h2>
<p><strong>File:</strong> <code>crawlers/oebb/oebb_crawler.py</code><br>
<strong>Status:</strong> Deprioritised</p>
<p>The OBB HAFAS mgate endpoint returns journey data, but pricing is handled by a separate backend that only returns deep links rather than structured price data. Deprioritised until a viable pricing endpoint is identified.</p>
<hr>
<h2>Adding a New Crawler</h2>
<ol>
<li>Create <code>crawlers/&lt;operator&gt;/__init__.py</code> and <code>crawlers/&lt;operator&gt;/&lt;operator&gt;_crawler.py</code></li>
<li>Subclass <code>BaseCrawler</code> and implement <code>get_url()</code>, <code>get_params()</code>, and <code>parse()</code></li>
<li>Add station definitions and routes to <code>config/routes.py</code></li>
<li>Register the crawler in <code>scheduler/run_crawlers.py</code></li>
<li>Create a test script <code>crawlers/&lt;operator&gt;/test_&lt;operator&gt;.py</code> to validate the endpoint before wiring up the database</li>
</ol>
<p>The test script pattern (calling <code>get_url()</code>, <code>get_params()</code>, <code>fetch()</code>, <code>parse()</code>, <code>validate()</code> without a database connection) is the standard way to verify a new crawler works end-to-end before running it in production.</p></body></html><!--EndFragment-->
</body>
</html>