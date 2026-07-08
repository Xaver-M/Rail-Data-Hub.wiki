# Rail Data Hub — Wiki
 
Automated collection and analysis of long-distance train ticket prices across European rail operators. Research foundation for studying yield management and dynamic pricing strategies in passenger rail.
 
**Team:** KIT – Karlsruher Institut für Technologie, Institut für Wirtschaftswissenschaften, SS 2026  
**GitHub:** https://github.com/Xaver-M/Rail-Data-Hub  
**Dashboard:** http://193.196.37.50:8501
 
---
 
## Project Status
 
| Component | Status | Notes |
|---|---|---|
| Flixtrain Crawler | ✅ Running (VM) | |
| Flixbus Crawler | ✅ Running (VM) | |
| Trenitalia Crawler | ✅ Running (VM) | |
| Italo Crawler | ✅ Running (local only) | Akamai WAF blocks datacenter IPs |
| OUIGO España Crawler | ✅ Running (VM) | |
| OUIGO France Crawler | ✅ Running (VM) | |
| RegioJet Crawler | ✅ Running (VM) | |
| České dráhy Crawler | ✅ Running (VM) | |
| DB Crawler | ⚠️ Blocked (VM) | OPS_BLOCKED since 06.07.2026 |
| DB ParseBot Crawler | ⚠️ Running (VM) | ~50% error rate (Parse.bot 503s) |
| TimescaleDB | ✅ Running | Docker, bwCloud VM |
| APScheduler | ✅ Running | Daily 10:00 UTC, tmux session |
| Streamlit Dashboard | ✅ Running | Port 8501 |
| Analysis / Econometrics | 🔄 In progress | |
 
---
 
## Pages
 
| Page | Description |
|---|---|
| [[Architecture]] | System overview, data flow, tech stack |
| [[Data-Schema]] | Database tables, fields, data types, constraints |
| [[Crawlers]] | How each crawler works, API sources, known limitations |
| [[Routes-and-Stations]] | All routes, station pairs, booking horizons |
| [[Dashboard]] | Dashboard modules, features, usage |
| [[Known-Limitations]] | DB API block, Italo WAF, db_parsebot instability |
| [[Operations]] | VM management, scheduler, logs, backup |
| [[Legal]] | Terms of service, legal considerations, data publication |
 
---
 
## Key Numbers (July 2026)
 
| Metric | Value |
|---|---|
| Total price observations | ~1,000,000+ |
| Operators | 10 |
| Routes | ~144 |
| Booking horizons | 14 (1–90 days) |
| Collection frequency | Daily, 10:00 UTC |
| Collection period | March – July 2026 |
| VM | bwCloud, 193.196.37.50 |