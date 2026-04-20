# Routes and Stations

All routes and station definitions used by Rail Data Hub crawlers.

---

## Overview

Rail Data Hub only tracks competition routes — routes served by at least 2 operators. This enables direct price comparison between operators on the same route.

| Metric | Value |
|---|---|
| Total routes | 13 |
| Flixtrain routes | 7 |
| Trenitalia routes | 5 |
| DB routes | 8 |
| ÖBB routes | 1 |
| Booking horizons per route per day | 15 |
| API calls per day (Flixtrain) | 105 |

---

## German Routes — DB vs. Flixtrain

| route_id | Origin | Destination | Flixtrain Line |
|---|---|---|---|
| `hamburg-berlin` | Hamburg Hbf | Berlin Hbf | FLX 35 |
| `hamburg-koeln` | Hamburg Hbf | Köln Hbf | FLX 20 |
| `hamburg-leipzig` | Hamburg Hbf | Leipzig Hbf | FLX 35 |
| `koeln-berlin` | Köln Hbf | Berlin Hbf | FLX 30 |
| `frankfurt-berlin` | Frankfurt(Main)Hbf | Berlin Hbf | FLX 10 |
| `stuttgart-berlin` | Stuttgart Hbf | Berlin Hbf | FLX 10 |
| `basel-berlin` | Basel Bad Bf | Berlin Hbf | FLX 10 |

---

## International Routes — DB vs. ÖBB

| route_id | Origin | Destination |
|---|---|---|
| `muenchen-wien` | München Hbf | Wien Hbf |

---

## Italian Routes — Trenitalia vs. Italo

| route_id | Origin | Destination |
|---|---|---|
| `milano-roma` | Milano Centrale | Roma Termini |
| `milano-napoli` | Milano Centrale | Napoli Centrale |
| `milano-venezia` | Milano Centrale | Venezia Santa Lucia |
| `roma-napoli` | Roma Termini | Napoli Centrale |
| `torino-roma` | Torino Porta Nuova | Roma Termini |

---

## Station IDs

Each station has operator-specific IDs. The `flixtrain_city_id` is currently used for API queries (`search_by=cities`). The `flixtrain_id` is the station-level UUID reserved for future station-based queries.

### German Stations

| Station | flixtrain_city_id | flixtrain_id | db_id |
|---|---|---|---|
| Berlin Hbf | 40d8f682-8646-11e6-9066-549f350fcb0c | 394a5408-d778-4959-a63e-973253443ed2 | 8011160 |
| Hamburg Hbf | 40d91e53-8646-11e6-9066-549f350fcb0c | 38c4c04e-e957-4115-ac23-6fa87012bde4 | 8002549 |
| München Hbf | 40d901a5-8646-11e6-9066-549f350fcb0c | dcbabbfa-9603-11e6-9066-549f350fcb0c | 8000261 |
| Frankfurt(Main)Hbf | 40d90407-8646-11e6-9066-549f350fcb0c | 344886ff-4616-48b4-b476-98f0adcb907a | 8000105 |
| Köln Hbf | 40d91025-8646-11e6-9066-549f350fcb0c | 5e24b585-a2eb-42ea-acf5-b1063555f002 | 8000207 |
| Stuttgart Hbf | 40d90995-8646-11e6-9066-549f350fcb0c | f6d07c4e-fa7e-4ab6-86bc-71b34ffb8cca | 8000096 |
| Leipzig Hbf | 40d917f9-8646-11e6-9066-549f350fcb0c | 206a3e42-ff08-4902-b26c-fb192c94048e | 8010205 |
| Hannover Hbf | 40da4ac8-8646-11e6-9066-549f350fcb0c | b3c64a07-e6ae-4e39-9e36-d6e3a739f083 | 8000152 |
| Karlsruhe Hbf | 40d912c2-8646-11e6-9066-549f350fcb0c | a661a63c-ac57-45c8-a3f4-141478a0b99c | 8000191 |
| Basel Bad Bf | 40de3026-8646-11e6-9066-549f350fcb0c | 086064da-8914-415f-83cc-8d6a087f5ed2 | 8000026 |

### International Stations

| Station | db_id | oebb_id |
|---|---|---|
| Wien Hbf | 8100003 | 1190100 |

### Italian Stations

| Station | trenitalia_id |
|---|---|
| Milano Centrale | 830001700 |
| Roma Termini | 830008409 |
| Napoli Centrale | 830000219 |
| Torino Porta Nuova | 830001098 |
| Venezia Santa Lucia | 830001217 |
| Bologna Centrale | 830000351 |
| Firenze SMN | 830000451 |

---

## Booking Horizons

Every route is queried at 15 booking horizons per day. This captures the full price development curve from early booking to last minute.

| Group | Horizons | Purpose |
|---|---|---|
| Daily next week | +1d +2d +3d +4d +5d +6d +7d | Short-term price dynamics |
| Weekly up to 30 days | +10d +14d +21d +30d | Medium-term pricing |
| Monthly up to 3 months | +45d +60d +90d | Early booking prices |

---

## Adding a New Route

To add a new route:

1. Add the station definitions to `config/routes.py` with all relevant operator IDs
2. Add the route to the `ROUTES` list with a unique `route_id`
3. Add the route to the `routes` table in TimescaleDB:

```sql
INSERT INTO routes VALUES ('new-route-id', 'Origin Station', 'Destination Station');
```

4. Verify with `py config/routes.py` — the new route should appear in the output

---

## Adding a New Station

To find Flixtrain IDs for a new station, run the autocomplete lookup:

```python
import requests

headers = {'User-Agent': 'Mozilla/5.0'}
r = requests.get(
    'https://flixbus2.p.rapidapi.com/autocomplete',
    params={'query': 'CITY_NAME', 'locale': 'en'},
    headers=headers
)
for s in r.json():
    print(s['id'], '|', s['name'], '|', s['city']['id'], '|', s['city']['name'])
```

Use the `city.id` field as `flixtrain_city_id` and the `id` field as `flixtrain_id`.