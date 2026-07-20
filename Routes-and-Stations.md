<html><head></head><body><h1>Routes and Stations</h1>
<p>All route and station definitions used by Rail Data Hub crawlers, as configured in <code>config/routes.py</code>.</p>
<hr>
<h2>Overview</h2>

Metric | Value
-- | --
Total routes | 179
Routes with competition (≥2 operators) | 55
Routes with single operator | 124
Operators | 9 (flixtrain/ -bus and Ouigo FR and ES seperated)
Booking horizons per route per day | 14
Estimated API calls per day | ~2,500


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
| Routes with competition (≥2 operators) | 55 |
| Routes with single operator | 124 |
| Operators | 14 |
| Booking horizons per route per day | 14 |
| Estimated API calls per day | ~2,500 |

Routes are not limited to competition routes. Single-operator routes are included where they extend coverage of an operator's network (e.g. regional Italian or French routes) or provide baseline data for routes where a second operator is expected to enter.

---

## Booking Horizons

Every route is queried at 14 booking horizons per crawl cycle. This captures the full price development curve from early booking to last minute.

| Group | Horizons | Purpose |
|---|---|---|
| Daily next week | +1d +2d +3d +4d +5d +6d +7d | Short-term price dynamics |
| Weekly up to 30 days | +10d +14d +21d +30d | Medium-term pricing |
| Monthly up to 3 months | +45d +60d +90d | Early booking prices |

**DB ParseBot exception:** Due to credit budget constraints (~167 credits/day on the Developer plan), `db_parsebot` uses a trimmed set of 6 horizons: `[1, 2, 3, 7, 14, 21]`. See [[Known-Limitations](https://claude.ai/chat/Known-Limitations)](Known-Limitations) for details.

---

## Routes by Region

### Germany — DB / DB ParseBot / Flixtrain / Flixbus

14 routes. The core competition routes between DB and Flixtrain/Flixbus are the primary focus of the German market analysis.

**DB + DB ParseBot + Flixtrain + Flixbus (12 routes):**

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

**DB + DB ParseBot (4 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `berlin-munich` | Berlin Hbf | München Hbf |
| `munich-berlin` | München Hbf | Berlin Hbf |
| `hamburg-munich` | Hamburg Hbf | München Hbf |
| `munich-hamburg` | München Hbf | Hamburg Hbf |

**DB + DB ParseBot + Flixtrain (2 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `basel-berlin` | Basel Bad Bf | Berlin Hbf |
| `berlin-basel` | Berlin Hbf | Basel Bad Bf |

In addition to the competition routes above, DB is configured on a further 67 single-operator routes covering the broader German long-distance network.

---

### Italy — Trenitalia / Italo

36 routes total. 10 competition routes between Trenitalia and Italo, plus single-operator routes extending coverage.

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

Italo operates a further 15 single-operator routes (e.g. Torino Porta Susa services); Trenitalia covers 9 additional single-operator routes.

---

### Spain — OUIGO ES / Renfe / Iryo

13 routes total.

**Iryo + OUIGO ES + Renfe (2 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `madrid-barcelona` | Madrid - Todas las estaciones | Barcelona - Sants |
| `barcelona-madrid` | Barcelona - Sants | Madrid - Todas las estaciones |

**OUIGO ES + Renfe (9 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `madrid-valencia` | Madrid - Todas las estaciones | Valencia - Joaquín Sorolla |
| `valencia-madrid` | Valencia - Joaquín Sorolla | Madrid - Todas las estaciones |
| `madrid-seville` | Madrid - Todas las estaciones | Sevilla - Santa Justa |
| `seville-madrid` | Sevilla - Santa Justa | Madrid - Todas las estaciones |
| `madrid-zaragoza` | Madrid - Todas las estaciones | Zaragoza - Delicias |
| `zaragoza-madrid` | Zaragoza - Delicias | Madrid - Todas las estaciones |
| `barcelona-zaragoza` | Barcelona - Sants | Zaragoza - Delicias |
| `zaragoza-barcelona` | Zaragoza - Delicias | Barcelona - Sants |
| `seville-barcelona` | Sevilla - Santa Justa | Barcelona - Sants |

OUIGO ES covers 2 further single-operator routes.

---

### France — OUIGO FR / SNCF

15 routes total.

**SNCF + OUIGO FR + Trenitalia (2 routes):**

| route_id | Origin | Destination |
|---|---|---|
| `paris-lyon` | Paris - Toutes les gares | Lyon toutes gares |
| `paris-marseille` | Paris - Toutes les gares | Marseille St Charles |

**SNCF + OUIGO FR (1 route):**

| route_id | Origin | Destination |
|---|---|---|
| `paris-nantes` | Paris - Toutes les gares | Nantes |

OUIGO FR covers 12 further single-operator routes (e.g. Paris–Montpellier, Paris–Nice, Paris–Toulouse).

**Note:** SNCF crawler is not yet implemented (stub only). SNCF appears as an operator in the route configuration but no SNCF data is collected. See [[Known-Limitations](https://claude.ai/chat/Known-Limitations)](Known-Limitations).

---

### Czech Republic & Central Europe — České dráhy / RegioJet

32 routes total.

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

### International — DB / ÖBB

**DB + ÖBB (1 route):**

| route_id | Origin | Destination |
|---|---|---|
| `munich-vienna` | München Hbf | Wien Hbf |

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