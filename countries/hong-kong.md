# Hong Kong — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Hong Kong Transit Alerts & MTR Live Status](#hong-kong-transit-alerts) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/hong-kong-transit-alerts.json)](https://millhousedata.com/hong-kong-transit-alerts/) | [Live](https://millhousedata.com/hong-kong-transit-alerts/) |
| [Hong Kong Typhoon Signal & Rainstorm Warning](#hong-kong-typhoon) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/hong-kong-typhoon.json)](https://millhousedata.com/hong-kong-typhoon/) | [Live](https://millhousedata.com/hong-kong-typhoon/) |

---

### <a id="hong-kong-transit-alerts"></a>Hong Kong Transit Alerts & MTR Live Status

[![Hong Kong Transit Alerts & MTR Live Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/hong-kong-transit-alerts.json)](https://millhousedata.com/hong-kong-transit-alerts/)

- **Live Tracker:** https://millhousedata.com/hong-kong-transit-alerts/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Transport Department, HKSAR Government** — [TD Special Traffic News (v1 & v2)](https://resource.data.one.gov.hk/td/en/specialtrafficnews.xml) (`https://data.gov.hk/en/terms-and-conditions`)
- **MTR Corporation Limited** — [MTR Real-time Train Status / Next Train](https://rt.data.gov.hk/v1/transport/mtr/getSchedule.php) (`https://data.gov.hk/en/terms-and-conditions`)
- **Transport Department, HKSAR Government** — [TD Traffic Notices XML](https://www.td.gov.hk/datagovhk_tis/traffic-notices/Notices_on_Public_Transports.xml) (`https://data.gov.hk/en/terms-and-conditions`)

**Keyless Endpoints / Feeds:**
- `https://resource.data.one.gov.hk/td/en/specialtrafficnews.xml`
- `https://www.td.gov.hk/en/special_news/trafficnews.xml`
- `https://rt.data.gov.hk/v1/transport/mtr/getSchedule.php`
- `https://www.td.gov.hk/datagovhk_tis/traffic-notices/Notices_on_Public_Transports.xml`
- `https://www.td.gov.hk/datagovhk_tis/traffic-notices/Special_Traffic_and_Transport_Arrangement.xml`
- `https://www.td.gov.hk/datagovhk_tis/traffic-notices/Notices_on_Temporary_Road_Closure.xml`

### <a id="hong-kong-typhoon"></a>Hong Kong Typhoon Signal & Rainstorm Warning

[![Hong Kong Typhoon Signal & Rainstorm Warning](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/hong-kong-typhoon.json)](https://millhousedata.com/hong-kong-typhoon/)

- **Live Tracker:** https://millhousedata.com/hong-kong-typhoon/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **The Government of the Hong Kong Special Administrative Region, Hong Kong Observatory** — [Hong Kong Observatory RSS feeds (weather warnings, current weather, forecasts)](https://data.gov.hk/en-data/dataset/hk-hko-rss-weather-warning-summary) (`https://data.gov.hk/en/terms-and-conditions`)

**Keyless Endpoints / Feeds:**
- `https://rss.weather.gov.hk/rss/`
