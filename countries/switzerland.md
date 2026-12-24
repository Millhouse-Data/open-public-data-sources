# Switzerland — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Swiss Avalanches & Natural Hazards](#swiss-avalanches) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/swiss-avalanches.json)](https://millhousedata.com/swiss-avalanches/) | [Live](https://millhousedata.com/swiss-avalanches/) |
| [Vornamen in der Schweiz: Rangliste & Kantone (BFS)](#vornamen-schweiz) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/vornamen-schweiz.json)](https://millhousedata.com/vornamen-schweiz/) | [Live](https://millhousedata.com/vornamen-schweiz/) |

---

### <a id="swiss-avalanches"></a>Swiss Avalanches & Natural Hazards

[![Swiss Avalanches & Natural Hazards](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/swiss-avalanches.json)](https://millhousedata.com/swiss-avalanches/)

- **Live Tracker:** https://millhousedata.com/swiss-avalanches/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **WSL Institute for Snow and Avalanche Research SLF** — [WSL/SLF Avalanche Bulletin (CAAML v6 JSON)](https://aws.slf.ch/api/bulletin/caaml/en/json) (`https://creativecommons.org/licenses/by/4.0/`)
- **Federal Office for the Environment (FOEN / BAFU) / swisstopo** — [BAFU Forest Fire Danger Warning (ch.bafu.gefahren-waldbrand_warnung)](https://data.geo.admin.ch/api/stac/v1/collections/ch.bafu.gefahren-waldbrand_warnung) (`https://www.geo.admin.ch/en/general-terms-of-use-fsdi`)
- **Federal Office for the Environment (FOEN / BAFU) / swisstopo** — [BAFU Drought Warning Map (ch.bafu.trockenheitswarnkarte)](https://data.geo.admin.ch/api/stac/v1/collections/ch.bafu.trockenheitswarnkarte) (`https://www.geo.admin.ch/en/general-terms-of-use-fsdi`)

**Keyless Endpoints / Feeds:**
- `https://aws.slf.ch/api/bulletin/caaml/en/json`
- `https://data.geo.admin.ch/ch.bafu.gefahren-waldbrand_warnung/gefahren-waldbrand_warnung/gefahren-waldbrand_warnung_2056.geojson`
- `https://data.geo.admin.ch/ch.bafu.trockenheitswarnkarte/trockenheitswarnkarte/trockenheitswarnkarte_2056.json`

### <a id="vornamen-schweiz"></a>Vornamen in der Schweiz: Rangliste & Kantone (BFS)

[![Vornamen in der Schweiz: Rangliste & Kantone (BFS)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/vornamen-schweiz.json)](https://millhousedata.com/vornamen-schweiz/)

- **Live Tracker:** https://millhousedata.com/vornamen-schweiz/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `de` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Bundesamt für Statistik (BFS)** — [Männliche Vornamen der Neugeborenen (DF_BEVNAT_PRENOMS_1)](https://disseminate.stats.swiss/rest/data/CH1.BEVNAT,DF_BEVNAT_PRENOMS_1,1.0.0/) (`https://opendata.swiss/en/terms-of-use`)
- **Bundesamt für Statistik (BFS)** — [Weibliche Vornamen der Neugeborenen (DF_BEVNAT_PRENOMS_2)](https://disseminate.stats.swiss/rest/data/CH1.BEVNAT,DF_BEVNAT_PRENOMS_2,1.0.0/) (`https://opendata.swiss/en/terms-of-use`)

**Keyless Endpoints / Feeds:**
- `https://disseminate.stats.swiss/rest/data`
