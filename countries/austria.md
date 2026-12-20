# Austria — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Vornamen in Österreich: Statistik Austria Rangliste](#vornamen-oesterreich) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/vornamen-oesterreich.json)](https://millhousedata.com/vornamen-oesterreich/) | [Live](https://millhousedata.com/vornamen-oesterreich/) |
| [Öffi-Störungen & Baustellen Wien](#wien-verkehr) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/wien-verkehr.json)](https://millhousedata.com/wien-verkehr/) | [Live](https://millhousedata.com/wien-verkehr/) |

---

### <a id="vornamen-oesterreich"></a>Vornamen in Österreich: Statistik Austria Rangliste

[![Vornamen in Österreich: Statistik Austria Rangliste](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/vornamen-oesterreich.json)](https://millhousedata.com/vornamen-oesterreich/)

- **Live Tracker:** https://millhousedata.com/vornamen-oesterreich/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `de` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Statistik Austria** — [OGDEXT_VORNAMEN_1 — Vornamen Neugeborener ab 1984](https://data.statistik.gv.at/web/meta.jsp?dataset=OGDEXT_VORNAMEN_1) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://data.statistik.gv.at/data/OGDEXT_VORNAMEN_1.csv`

### <a id="wien-verkehr"></a>Öffi-Störungen & Baustellen Wien

[![Öffi-Störungen & Baustellen Wien](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/wien-verkehr.json)](https://millhousedata.com/wien-verkehr/)

- **Live Tracker:** https://millhousedata.com/wien-verkehr/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `de` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Stadt Wien / Wiener Linien** — [Wiener Linien Echtzeitdaten via Datendrehscheibe Wien](https://www.data.gv.at/api/hub/repo/datasets/cfba4373-a654-3e0b-80f8-348738169f95) (`https://creativecommons.org/licenses/by/4.0/deed.de`)
- **Stadt Wien** — [Open Data Portal Stadt Wien](https://digitales.wien.gv.at/open-data/) (`https://creativecommons.org/licenses/by/4.0/deed.de`)

**Keyless Endpoints / Feeds:**
- `https://www.wienerlinien.at/ogd_realtime/trafficInfoList?name=stoerunglang&name=stoerungkurz&name=aufzugsinfo&name=fahrtreppeninfo`
- `https://www.wienerlinien.at/ogd_realtime/newsList`
- `https://data.wien.gv.at/csv/wienerlinien-ogd-linien.csv`
- `https://data.wien.gv.at/csv/wienerlinien-ogd-haltestellen.csv`
- `https://data.wien.gv.at/csv/wienerlinien-ogd-steige.csv`
- `https://digitales.wien.gv.at/open-data/`
- `https://www.data.gv.at/api/hub/repo/datasets/cfba4373-a654-3e0b-80f8-348738169f95`
