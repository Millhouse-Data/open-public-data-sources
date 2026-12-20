# Ireland — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Ireland Baby Names: Official CSO Rankings & History](#ireland-baby-names) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/ireland-baby-names.json)](https://millhousedata.com/ireland-baby-names/) | [Live](https://millhousedata.com/ireland-baby-names/) |
| [Ireland Weather Warnings](#ireland-weather-warnings) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/ireland-weather-warnings.json)](https://millhousedata.com/ireland-weather-warnings/) | [Live](https://millhousedata.com/ireland-weather-warnings/) |

---

### <a id="ireland-baby-names"></a>Ireland Baby Names: Official CSO Rankings & History

[![Ireland Baby Names: Official CSO Rankings & History](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/ireland-baby-names.json)](https://millhousedata.com/ireland-baby-names/)

- **Live Tracker:** https://millhousedata.com/ireland-baby-names/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Central Statistics Office (CSO)** — [Boys Names in Ireland with 3 or More Occurrences (VSA50)](https://ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/VSA50/CSV/1.0/en) (`https://creativecommons.org/licenses/by/4.0/`)
- **Central Statistics Office (CSO)** — [Girls Names in Ireland with 3 or More Occurrences (VSA60)](https://ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/VSA60/CSV/1.0/en) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://ws.cso.ie/public/api.restful/PxStat.Data.Cube_API`

### <a id="ireland-weather-warnings"></a>Ireland Weather Warnings

[![Ireland Weather Warnings](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/ireland-weather-warnings.json)](https://millhousedata.com/ireland-weather-warnings/)

- **Live Tracker:** https://millhousedata.com/ireland-weather-warnings/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Met Éireann** — [Met Éireann Open Data — Weather Warnings & Forecasts](https://www.met.ie/about-us/specialised-services/open-data) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://www.met.ie/Open_Data/json/warning_ALL.json`
- `https://www.met.ie/Open_Data/json/`
- `https://www.met.ie/Open_Data/json/coastal.json`

**Field Gotcha:** Met Éireann Custom/CC BY 4.0 license mandates keeping the 7 core fields unaltered and removing expired warnings immediately.
