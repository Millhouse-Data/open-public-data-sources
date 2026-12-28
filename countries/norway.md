# Norway — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Navn i Norge: Offisiell navnestatistikk (SSB 1880–2025)](#navn-norge) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/navn-norge.json)](https://millhousedata.com/navn-norge/) | [Live](https://millhousedata.com/navn-norge/) |
| [Norway Weather & Marine Alerts](#norway-weather-alerts) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/norway-weather-alerts.json)](https://millhousedata.com/norway-weather-alerts/) | [Live](https://millhousedata.com/norway-weather-alerts/) |
| [Strømpris Norge](#strompris-norge) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/strompris-norge.json)](https://millhousedata.com/strompris-norge/) | [Live](https://millhousedata.com/strompris-norge/) |
| [Trafikkmeldinger og avvik i Norge](#trafikk) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trafikk.json)](https://millhousedata.com/trafikk/) | [Live](https://millhousedata.com/trafikk/) |

---

### <a id="navn-norge"></a>Navn i Norge: Offisiell navnestatistikk (SSB 1880–2025)

[![Navn i Norge: Offisiell navnestatistikk (SSB 1880–2025)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/navn-norge.json)](https://millhousedata.com/navn-norge/)

- **Live Tracker:** https://millhousedata.com/navn-norge/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `no` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Statistisk sentralbyrå (SSB)** — [Tabell 10467: Fødte, etter jente- eller guttenavn](https://data.ssb.no/api/v0/no/table/10467) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://data.ssb.no/api/v0/no/table/10467`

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

### <a id="strompris-norge"></a>Strømpris Norge

[![Strømpris Norge](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/strompris-norge.json)](https://millhousedata.com/strompris-norge/)

- **Live Tracker:** https://millhousedata.com/strompris-norge/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `no` · **Topic Hub:** [energy-fuel](../topics/energy-fuel.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Statistisk sentralbyrå (SSB)** — [Tabell 14491: Kraftpriser i sluttbrukermarkedet, etter kontraktstype](https://www.ssb.no/statbank/table/14491) (`https://creativecommons.org/licenses/by/4.0/`)
- **Statistisk sentralbyrå (SSB)** — [Tabell 09387: Kraftpris, nettleie og avgifter for husholdninger](https://www.ssb.no/statbank/table/09387) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://data.ssb.no/api/v0/no/table`

**Field Gotcha:** SSB PxWeb allows 30 requests per minute; in table `09387` the `NorgesPris` series is the average support, not the price.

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
