# Norway — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Norway Weather & Marine Alerts](#norway-weather-alerts) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/norway-weather-alerts.json)](https://millhousedata.com/norway-weather-alerts/) | [Live](https://millhousedata.com/norway-weather-alerts/) |
| [Trafikkmeldinger og avvik i Norge](#trafikk) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trafikk.json)](https://millhousedata.com/trafikk/) | [Live](https://millhousedata.com/trafikk/) |

---

### <a id="norway-weather-alerts"></a>Norway Weather & Marine Alerts

[![Norway Weather & Marine Alerts](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/norway-weather-alerts.json)](https://millhousedata.com/norway-weather-alerts/)

- **Live Tracker:** https://millhousedata.com/norway-weather-alerts/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Norwegian Meteorological Institute (MET Norway)** — [MET Norway MetAlerts 2.0 API](https://api.met.no/weatherapi/metalerts/2.0/documentation) (`https://api.met.no/doc/License`)

**Keyless Endpoints / Feeds:**
- `https://api.met.no/weatherapi/metalerts/2.0/current.json?lang=en`

**Field Gotcha:** MET Norway requires an identifying `User-Agent` and off-the-hour cron scheduling (never `:00`).

### <a id="trafikk"></a>Trafikkmeldinger og avvik i Norge

[![Trafikkmeldinger og avvik i Norge](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trafikk.json)](https://millhousedata.com/trafikk/)

- **Live Tracker:** https://millhousedata.com/trafikk/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `no` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Entur AS** — [Entur SIRI-SX Sanntidsavvik og JourneyPlanner v3 GraphQL](https://developer.entur.org/) (`https://data.norge.no/nlod/en/2.0`)

**Keyless Endpoints / Feeds:**
- `https://api.entur.io/realtime/v1/rest/sx`
- `https://api.entur.io/journey-planner/v3/graphql`
- `https://developer.entur.org/`

**Field Gotcha:** Entur SIRI-SX requires `ET-Client-Name` header and `<= 4 req/min`; strip support phone/email strings from alert descriptions.
