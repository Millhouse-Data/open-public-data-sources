# Netherlands — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Energiekosten Nederland](#energiekosten-nederland) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/energiekosten-nederland.json)](https://millhousedata.com/energiekosten-nederland/) | [Live](https://millhousedata.com/energiekosten-nederland/) |
| [OV-storingen & treinen in Nederland](#ov-storingen) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/ov-storingen.json)](https://millhousedata.com/ov-storingen/) | [Live](https://millhousedata.com/ov-storingen/) |

---

### <a id="energiekosten-nederland"></a>Energiekosten Nederland

[![Energiekosten Nederland](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/energiekosten-nederland.json)](https://millhousedata.com/energiekosten-nederland/)

- **Live Tracker:** https://millhousedata.com/energiekosten-nederland/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `nl` · **Topic Hub:** [energy-fuel](../topics/energy-fuel.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Centraal Bureau voor de Statistiek (CBS)** — [Gemiddelde energietarieven voor consumenten (85592NED)](https://dataportal.cbs.nl/detail/CBS/85592NED) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://datasets.cbs.nl/odata/v1/CBS/85592NED`

**Field Gotcha:** Use `datasets.cbs.nl/odata/v1/CBS/85592NED`, never `opendata.cbs.nl` (`robots.txt` Disallow); CBS publishes one average for fixed and variable contracts together.

### <a id="ov-storingen"></a>OV-storingen & treinen in Nederland

[![OV-storingen & treinen in Nederland](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/ov-storingen.json)](https://millhousedata.com/ov-storingen/)

- **Live Tracker:** https://millhousedata.com/ov-storingen/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `nl` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Stichting OpenGeo / OVapi op basis van NDOV (Nationale Databank Openbaar Vervoer)** — [OVapi GTFS-Realtime (alerts.pb en trainUpdates.pb) & GTFS-NL](https://gtfs.ovapi.nl/nl/) (`https://creativecommons.org/publicdomain/zero/1.0/`)

**Keyless Endpoints / Feeds:**
- `https://gtfs.ovapi.nl/nl/alerts.pb`
- `https://gtfs.ovapi.nl/nl/trainUpdates.pb`
- `https://gtfs.ovapi.nl/nl/gtfs-nl.zip`
- `https://gtfs.ovapi.nl/nl/`
