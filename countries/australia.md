# Australia — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Australia Baby Names: Official State Rankings (NSW, QLD & SA)](#australia-baby-names) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-baby-names.json)](https://millhousedata.com/australia-baby-names/) | [Live](https://millhousedata.com/australia-baby-names/) |
| [Australia Bushfires Tracker](#bushfires) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/bushfires.json)](https://millhousedata.com/bushfires/) | [Live](https://millhousedata.com/bushfires/) |
| [Australia Energy Plans & Tariffs](#australia-energy-plans) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-energy-plans.json)](https://millhousedata.com/australia-energy-plans/) | [Live](https://millhousedata.com/australia-energy-plans/) |
| [Australia Strikes & Industrial Disputes](#australia-strikes) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-strikes.json)](https://millhousedata.com/australia-strikes/) | [Live](https://millhousedata.com/australia-strikes/) |
| [Australia Transit & Rail Alerts](#australia-transit-alerts) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-transit-alerts.json)](https://millhousedata.com/australia-transit-alerts/) | [Live](https://millhousedata.com/australia-transit-alerts/) |

---

### <a id="australia-baby-names"></a>Australia Baby Names: Official State Rankings (NSW, QLD & SA)

[![Australia Baby Names: Official State Rankings (NSW, QLD & SA)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-baby-names.json)](https://millhousedata.com/australia-baby-names/)

- **Live Tracker:** https://millhousedata.com/australia-baby-names/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **NSW Registry of Births, Deaths and Marriages** — [Popular Baby Names 1952 to 2025 (NSW)](https://data.nsw.gov.au/data/dataset/popular-baby-names-1952-to-2025) (`https://creativecommons.org/licenses/by/4.0/`)
- **Queensland Registry of Births, Deaths and Marriages** — [Top 100 Baby Names (Queensland)](https://www.data.qld.gov.au/dataset/top-100-baby-names) (`https://creativecommons.org/licenses/by/3.0/au/`)
- **Consumer and Business Services South Australia** — [Popular Baby Names (South Australia)](https://data.sa.gov.au/data/dataset/popular-baby-names) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://data.nsw.gov.au/data/dataset/a677cbe2-91e1-4e45-b771-08830d3d9e41/resource/2adcb228-9101-4c95-a786-b3216539b4a2/download/popular_baby_names_1952_to_2025.csv`
- `https://www.data.qld.gov.au/dataset/top-100-baby-names`
- `https://www.data.qld.gov.au/dataset/2785b0e3-7926-4f23-bd13-7c81b232b744/resource/48619191-15bf-4028-9dbe-f12175810f2b/download/top-100-baby-names-2025.csv`
- `https://data.sa.gov.au/data/dataset/9849aa7f-e316-426e-8ab5-74658a62c7e6/resource/cee2e05d-3547-4c73-8ee0-b2698aa4e732/download/male-top-100-2025.xlsx`
- `https://data.sa.gov.au/data/dataset/9849aa7f-e316-426e-8ab5-74658a62c7e6/resource/4cf818b0-7af2-411d-bec3-ead451c3ce8b/download/female-top-100-2025.xlsx`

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

### <a id="australia-energy-plans"></a>Australia Energy Plans & Tariffs

[![Australia Energy Plans & Tariffs](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-energy-plans.json)](https://millhousedata.com/australia-energy-plans/)

- **Live Tracker:** https://millhousedata.com/australia-energy-plans/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [energy-fuel](../topics/energy-fuel.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Australian Energy Regulator (AER) / Consumer Data Right** — [AER / Consumer Data Right Energy Product Reference Data (Rule 2.3 & 2.6(1))](https://api.cdr.gov.au/cdr-register/v1/energy/data-holders/brands/summary) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://api.cdr.gov.au/cdr-register/v1/energy/data-holders/brands/summary`

**Field Gotcha:** CDR Register `x-v: 2`, plan list `x-v: 1`, plan detail `x-v: 3`; multiply residential rates by `1.10` for 10% GST (solar FiT is GST-exempt); never use CDR trademark/logo or `logoUri`.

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
