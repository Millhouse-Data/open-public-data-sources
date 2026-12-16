# New Zealand — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [NZ Earthquakes & Volcanoes (GeoNet)](#nz-volcanoes-quakes) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/nz-volcanoes-quakes.json)](https://millhousedata.com/nz-volcanoes-quakes/) | [Live](https://millhousedata.com/nz-volcanoes-quakes/) |

---

### <a id="nz-volcanoes-quakes"></a>NZ Earthquakes & Volcanoes (GeoNet)

[![NZ Earthquakes & Volcanoes (GeoNet)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/nz-volcanoes-quakes.json)](https://millhousedata.com/nz-volcanoes-quakes/)

- **Live Tracker:** https://millhousedata.com/nz-volcanoes-quakes/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Earth Sciences New Zealand (GeoNet)** — [GeoNet API v2 (Volcano VAL, Quake Catalogue, CAP Alerts, Felt Intensity)](https://api.geonet.org.nz/) (`https://creativecommons.org/licenses/by/3.0/nz/`)

**Keyless Endpoints / Feeds:**
- `https://api.geonet.org.nz/volcano/val`
- `https://api.geonet.org.nz/volcano/quake/{volcano_id}`
- `https://api.geonet.org.nz/quake?MMI=3`
- `https://api.geonet.org.nz/quake/stats`
- `https://api.geonet.org.nz/cap/1.2/GPA1.0/feed/atom1.0/quake`
- `https://api.geonet.org.nz/intensity?type=reported&publicID={public_id}`
