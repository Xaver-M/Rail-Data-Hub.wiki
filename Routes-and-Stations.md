<html><head></head><body><h1>Routes and Stations</h1>
<p>All route and station definitions used by Rail Data Hub crawlers, as configured in <code>config/routes.py</code>.</p>
<hr>
<h2>Overview</h2>

Metric | Value
-- | --
Total routes | 179
Routes with competition (≥2 operators) | 38
Routes with single operator | 141
Operators | 10
Booking horizons per route per day | 14


<p>České dráhy covers 14 further single-operator routes (cross-border routes to Germany and Austria); RegioJet covers 6 further single-operator routes (e.g. Prague–Kraków, Prague–Wrocław).</p>
<hr>
<h2>Route ID Convention</h2>
<p><code>route_id</code> is an operator-agnostic route identifier using the pattern <code>origin-destination</code> in lowercase English (e.g. <code>hamburg-berlin</code>, <code>milan-rome</code>). It enables cross-operator price comparison without depending on operator-specific station IDs. Route IDs are unique within the dataset and stable across crawl cycles.</p>
<hr>
<h2>Adding a New Route</h2>
<ol>
<li>Add the station definition to <code>config/routes.py</code> with all relevant operator IDs (see the <code>Station</code> dataclass)</li>
<li>Add the <code>Route</code> object to the <code>ROUTES</code> list with a unique <code>route_id</code> and the list of operators</li>
<li>Verify with <code>python config/routes.py</code> — the new route should appear in the output</li>
</ol>
<p>To look up Flixtrain city IDs for a new station:</p>
<pre><code class="language-python">import requests

r = requests.get(
    "https://global.api.flixbus.com/search/autocomplete/cities",
    params={"q": "CITY_NAME", "lang": "en", "country": "DE"},
)
for city in r.json():
    print(city["id"], "|", city["name"])
</code></pre>
<p>Use the returned <code>id</code> as <code>flixtrain_city_id</code>.</p></body></html># Routes and Stations

All route and station definitions used by Rail Data Hub crawlers, as configured in `config/routes.py`.

---

## Overview

| Metric | Value |
|---|---|
| Total routes | 179 |
| Routes with competition (≥2 operators) | 38 |
| Routes with single operator | 141 |
| Operators | 10 |
| Booking horizons per route per day | 14 |

Routes are not limited to competition routes. Single-operator routes are included where they extend coverage of an operator's network or provide baseline data for routes where a second operator is expected to enter.

### Operators

| Operator | Crawler | Routes |
|---|---|---|
| Deutsche Bahn | `db` + `db_parsebot` (see note below) | 85 |
| Italo | `italo` | 25 |
| České dráhy | `ceske-drahy` | 26 |
| RegioJet | `regiojet` | 18 |
| OUIGO France | `ouigo_fr` | 15 |
| Flixtrain | `flixtrain` | 14 |
| OUIGO España | `ouigo_es` | 13 |
| Flixbus | `flixbus` | 12 |
| Trenitalia | `trenitalia` | 21 |

**Note on Deutsche Bahn:** DB is covered by two separate crawlers. `db` uses a local Node.js microservice wrapping the `db-vendo-client` library and can only run from residential IPs (currently blocked on the VM). `db_parsebot` uses the third-party Parse.bot scraping API and runs on the VM with a trimmed set of 6 booking horizons due to credit budget constraints. Both crawlers write to the same `operator = 'db'` / `operator = 'db_parsebot'` fields respectively; dashboard queries aggregate them. See [[Known-Limitations](https://claude.ai/chat/Known-Limitations)](Known-Limitations) for details.

---

## Booking Horizons

Every route is queried at 14 booking horizons per crawl cycle, capturing the full price development curve from early booking to last minute.

| Group | Horizons | Purpose |
|---|---|---|
| Daily next week | +1d +2d +3d +4d +5d +6d +7d | Short-term price dynamics |
| Weekly up to 30 days | +10d +14d +21d +30d | Medium-term pricing |
| Monthly up to 3 months | +45d +60d +90d | Early booking prices |

**DB ParseBot exception:** `db_parsebot` uses a trimmed set of 6 horizons only: `[1, 2, 3, 7, 14, 21]`. No observations exist for DB at horizons 4, 5, 6, 10, 30, 45, 60, or 90 days.

---

## Routes by Region

### Germany — DB / Flixtrain / Flixbus

**DB + Flixtrain + Flixbus (12 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `stuttgart-berlin` | Stuttgart Hbf | Berlin Hbf |
| `berlin-stuttgart` | Berlin Hbf | Stuttgart Hbf |
| `frankfurt-berlin` | Frankfurt(Main)Hbf | Berlin Hbf |
| `berlin-frankfurt` | Berlin Hbf | Frankfurt(Main)Hbf |
| `hamburg-cologne` | Hamburg Hbf | Köln Hbf |
| `cologne-hamburg` | Köln Hbf | Hamburg Hbf |
| `cologne-berlin` | Köln Hbf | Berlin Hbf |
| `berlin-cologne` | Berlin Hbf | Köln Hbf |
| `hamburg-berlin` | Hamburg Hbf | Berlin Hbf |
| `berlin-hamburg` | Berlin Hbf | Hamburg Hbf |
| `hamburg-leipzig` | Hamburg Hbf | Leipzig Hbf |
| `leipzig-hamburg` | Leipzig Hbf | Hamburg Hbf |

**DB + Flixtrain (2 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `basel-berlin` | Basel Bad Bf | Berlin Hbf |
| `berlin-basel` | Berlin Hbf | Basel Bad Bf |

DB is additionally configured on 71 single-operator routes covering the broader German and international long-distance network (e.g. Berlin–Düsseldorf, Berlin–Amsterdam, Frankfurt–Paris).

---

### Italy — Trenitalia / Italo

**Italo + Trenitalia (10 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `milan-rome` | Milano Centrale | Roma Termini |
| `milan-naples` | Milano Centrale | Napoli Centrale |
| `rome-naples` | Roma Termini | Napoli Centrale |
| `turin-rome` | Torino Porta Nuova | Roma Termini |
| `milan-venice` | Milano Centrale | Venezia Santa Lucia |
| `trieste-rome` | Trieste Centrale | Roma Termini |
| `venice-salerno` | Venezia Santa Lucia | Salerno |
| `turin-lecce` | Torino Porta Nuova | Lecce |
| `rome-lecce` | Roma Termini | Lecce |
| `milan-genoa` | Milano Centrale | Genova Piazza Principe |

Italo covers a further 15 single-operator routes (Torino Porta Susa services and longer-distance connections); Trenitalia covers 11 additional single-operator routes.

---

### France — OUIGO France / Trenitalia

**OUIGO France + Trenitalia (2 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `paris-lyon` | Paris - Toutes les gares | Lyon toutes gares |
| `paris-marseille` | Paris - Toutes les gares | Marseille St Charles |

OUIGO France covers 13 further single-operator routes (e.g. Paris–Montpellier, Paris–Nice, Paris–Toulouse, Paris–Bordeaux).

---

### Czech Republic & Central Europe — České dráhy / RegioJet

**České dráhy + RegioJet (12 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `prague-vienna` | Praha hlavní nádraží | Wien Hbf |
| `vienna-prague` | Wien Hbf | Praha hlavní nádraží |
| `prague-bratislava` | Praha hlavní nádraží | Bratislava hlavná stanica |
| `bratislava-prague` | Bratislava hlavná stanica | Praha hlavní nádraží |
| `prague-budapest` | Praha hlavní nádraží | Budapest-Keleti |
| `budapest-prague` | Budapest-Keleti | Praha hlavní nádraží |
| `prague-ostrava` | Praha hlavní nádraží | Ostrava hlavní nádraží |
| `ostrava-prague` | Ostrava hlavní nádraží | Praha hlavní nádraží |
| `prague-brno` | Praha hlavní nádraží | Brno hlavní nádraží |
| `brno-prague` | Brno hlavní nádraží | Praha hlavní nádraží |
| `prague-warsaw` | Praha hlavní nádraží | Warszawa Centralna |
| `warsaw-prague` | Warszawa Centralna | Praha hlavní nádraží |

České dráhy covers 14 further single-operator routes (cross-border routes to Germany and Austria); RegioJet covers 6 further single-operator routes (e.g. Prague–Kraków, Prague–Wrocław).

---

## Route ID Convention

`route_id` is an operator-agnostic route identifier using the pattern `origin-destination` in lowercase English (e.g. `hamburg-berlin`, `milan-rome`). It enables cross-operator price comparison without depending on operator-specific station IDs. Route IDs are unique within the dataset and stable across crawl cycles.

---

## Adding a New Route

1. Add the station definition to `config/routes.py` with all relevant operator IDs (see the `Station` dataclass)
2. Add the `Route` object to the `ROUTES` list with a unique `route_id` and the list of operators
3. Verify with `python config/routes.py` — the new route should appear in the output

To look up Flixtrain city IDs for a new station:

```python
import requests

r = requests.get(
    "https://global.api.flixbus.com/search/autocomplete/cities",
    params={"q": "CITY_NAME", "lang": "en", "country": "DE"},
)
for city in r.json():
    print(city["id"], "|", city["name"])
```

Use the returned `id` as `flixtrain_city_id`.