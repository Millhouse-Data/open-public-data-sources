# Australia — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Australia Bushfires Tracker](#bushfires) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/bushfires.json)](https://millhousedata.com/bushfires/) | [Live](https://millhousedata.com/bushfires/) |
| [Australia Strikes & Industrial Disputes](#australia-strikes) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-strikes.json)](https://millhousedata.com/australia-strikes/) | [Live](https://millhousedata.com/australia-strikes/) |
| [Australia Transit & Rail Alerts](#australia-transit-alerts) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-transit-alerts.json)](https://millhousedata.com/australia-transit-alerts/) | [Live](https://millhousedata.com/australia-transit-alerts/) |

---

### <a id="bushfires"></a>Australia Bushfires Tracker

[![Australia Bushfires Tracker](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/bushfires.json)](https://millhousedata.com/bushfires/)

- **Live Tracker:** https://millhousedata.com/bushfires/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Emergency Management Victoria (State Government of Victoria)** — [VicEmergency Events & OSOM GeoJSON Feeds](https://emergency.vic.gov.au/public/events-geojson.json) (`https://creativecommons.org/licenses/by/4.0/`)
- **Queensland Fire Department (State of Queensland)** — [Queensland Fire Department Current Bushfire Incidents Feed](https://www.data.qld.gov.au/) (`https://creativecommons.org/licenses/by/4.0/`)
- **NSW Rural Fire Service (State of New South Wales)** — [NSW Rural Fire Service Current Incidents & Fire Danger Ratings Feeds](https://www.rfs.nsw.gov.au/feeds/majorIncidents.json) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://emergency.vic.gov.au/public/events-geojson.json`
- `https://emergency.vic.gov.au/public/osom-geojson.json`
- `https://publiccontent-gis-psba-qld-gov-au.s3.amazonaws.com/content/Feeds/BushfireCurrentIncidents/bushfireAlert.json`
- `https://www.rfs.nsw.gov.au/feeds/majorIncidents.json`
- `https://www.rfs.nsw.gov.au/feeds/fdrToban.xml`

**Field Gotcha:** Filter out `cap.contact` staff emails and structural fires (`Building`/`STRUCTURE`); Queensland `www.fire.qld.gov.au` is behind Incapsula (use the S3 `bushfireAlert.json` feed).

### <a id="australia-strikes"></a>Australia Strikes & Industrial Disputes

[![Australia Strikes & Industrial Disputes](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-strikes.json)](https://millhousedata.com/australia-strikes/)

- **Live Tracker:** https://millhousedata.com/australia-strikes/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Australian Bureau of Statistics (ABS)** — [ABS Industrial Disputes, Australia (cat. 6321.0.55.001)](https://www.abs.gov.au/statistics/labour/earnings-and-working-conditions/industrial-disputes-australia/latest-release) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://www.abs.gov.au/statistics/labour/earnings-and-working-conditions/industrial-disputes-australia/latest-release`
- `https://www.abs.gov.au/statistics/labour/earnings-and-working-conditions/industrial-disputes-australia/sep-2026/All-time-series-spreadsheets.zip`

### <a id="australia-transit-alerts"></a>Australia Transit & Rail Alerts

[![Australia Transit & Rail Alerts](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-transit-alerts.json)](https://millhousedata.com/australia-transit-alerts/)

- **Live Tracker:** https://millhousedata.com/australia-transit-alerts/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **State of Queensland (Department of Transport and Main Roads / Translink)** — [Translink Queensland GTFS-Realtime Service Alerts (SEQ & Cairns)](https://translink.com.au/about-translink/open-data) (`https://creativecommons.org/licenses/by/4.0/`)
- **Government of South Australia (Department for Infrastructure and Transport / Adelaide Metro)** — [Adelaide Metro GTFS-Realtime Service Alerts](https://data.sa.gov.au/data/dataset/https-gtfs-adelaidemetro-com-au) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://gtfsrt.api.translink.com.au/api/realtime/SEQ/alerts`
- `https://gtfsrt.api.translink.com.au/api/realtime/CNS/alerts`
- `https://gtfsrt.api.translink.com.au/GTFS/SEQ_GTFS.zip`
- `https://gtfsrt.api.translink.com.au/GTFS/CNS_GTFS.zip`
- `https://gtfs.adelaidemetro.com.au/v1/realtime/service_alerts`
- `https://gtfs.adelaidemetro.com.au/v1/static/latest/google_transit.zip`
