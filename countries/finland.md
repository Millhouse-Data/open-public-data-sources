# Finland — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Finland First Names: Official DVV Population Registry](#finland-baby-names) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/finland-baby-names.json)](https://millhousedata.com/finland-baby-names/) | [Live](https://millhousedata.com/finland-baby-names/) |
| [Finland Trains & Roads](#finland-trains) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/finland-trains.json)](https://millhousedata.com/finland-trains/) | [Live](https://millhousedata.com/finland-trains/) |
| [Helsinki Transit Alerts (HSL)](#helsinki-transit) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/helsinki-transit.json)](https://millhousedata.com/helsinki-transit/) | [Live](https://millhousedata.com/helsinki-transit/) |

---

### <a id="finland-baby-names"></a>Finland First Names: Official DVV Population Registry

[![Finland First Names: Official DVV Population Registry](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/finland-baby-names.json)](https://millhousedata.com/finland-baby-names/)

- **Live Tracker:** https://millhousedata.com/finland-baby-names/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Digi- ja väestötietovirasto (DVV)** — [Väestötietojärjestelmän suomalaisten nimiaineistot](https://avoindata.suomi.fi/data/en_GB/dataset/none) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://www.avoindata.fi/data/api/3/action/package_search?q=etunimi`
- `https://avoindata.suomi.fi/data/dataset/57282ad6-3ab1-48fb-983a-8aba5ff8d29a/resource/08c89936-a230-42e9-a9fc-288632e234f5/download/etunimitilasto-2026-08-04-dvv.xlsx`

### <a id="finland-trains"></a>Finland Trains & Roads

[![Finland Trains & Roads](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/finland-trains.json)](https://millhousedata.com/finland-trains/)

- **Live Tracker:** https://millhousedata.com/finland-trains/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Fintraffic** — [Fintraffic Digitraffic Rail & Road APIs v1/v2](https://www.digitraffic.fi/en/) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://rata.digitraffic.fi/api/v1/live-trains`
- `https://rata.digitraffic.fi/api/v1/passenger-information/active`
- `https://rata.digitraffic.fi/api/v1/metadata/stations`
- `https://tie.digitraffic.fi/api/weather/v2/forecast-sections-simple/forecasts`

**Field Gotcha:** Digitraffic requires `Accept-Encoding: gzip` and a custom `Digitraffic-User` header; `tie.digitraffic.fi` v1 road endpoints are deprecated (use `weather/v2/`).

### <a id="helsinki-transit"></a>Helsinki Transit Alerts (HSL)

[![Helsinki Transit Alerts (HSL)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/helsinki-transit.json)](https://millhousedata.com/helsinki-transit/)

- **Live Tracker:** https://millhousedata.com/helsinki-transit/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Helsinki Region Transport (HSL)** — [HSL GTFS-Realtime Service Alerts v2](https://realtime.hsl.fi/realtime/service-alerts/v2/hsl) (`https://creativecommons.org/licenses/by/4.0/`)
- **Helsinki Region Transport (HSL)** — [HSL Static GTFS (routes.txt)](https://infopalvelut.storage.hsldev.com/gtfs/hsl.zip) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://realtime.hsl.fi/realtime/service-alerts/v2/hsl`
- `https://infopalvelut.storage.hsldev.com/gtfs/hsl.zip`
