# Canada — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Canada Baby Names: Official Rankings & History (StatCan)](#canada-baby-names) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-baby-names.json)](https://millhousedata.com/canada-baby-names/) | [Live](https://millhousedata.com/canada-baby-names/) |
| [Canada Car & Vehicle Recalls](#canada-car-recalls) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-car-recalls.json)](https://millhousedata.com/canada-car-recalls/) | [Live](https://millhousedata.com/canada-car-recalls/) |
| [Canada Energy Bills by Province](#canada-energy-bills) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-energy-bills.json)](https://millhousedata.com/canada-energy-bills/) | [Live](https://millhousedata.com/canada-energy-bills/) |
| [Canada Food & Product Recalls](#canada-recalls) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-recalls.json)](https://millhousedata.com/canada-recalls/) | [Live](https://millhousedata.com/canada-recalls/) |
| [Canada Transit & Subway Alerts](#canada-transit-alerts) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-transit-alerts.json)](https://millhousedata.com/canada-transit-alerts/) | [Live](https://millhousedata.com/canada-transit-alerts/) |
| [Canada Weather Alerts & Air Quality](#canada-weather-alerts) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-weather-alerts.json)](https://millhousedata.com/canada-weather-alerts/) | [Live](https://millhousedata.com/canada-weather-alerts/) |
| [Grèves & arrêts de travail au Canada](#greves-canada) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/greves-canada.json)](https://millhousedata.com/greves-canada/) | [Live](https://millhousedata.com/greves-canada/) |
| [Ontario Schools & EQAO](#ontario-schools) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/ontario-schools.json)](https://millhousedata.com/ontario-schools/) | [Live](https://millhousedata.com/ontario-schools/) |

---

### <a id="canada-baby-names"></a>Canada Baby Names: Official Rankings & History (StatCan)

[![Canada Baby Names: Official Rankings & History (StatCan)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-baby-names.json)](https://millhousedata.com/canada-baby-names/)

- **Live Tracker:** https://millhousedata.com/canada-baby-names/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Statistics Canada** — [Table 17-10-0147-01: First names at birth by sex at birth](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1710014701) (`https://www.statcan.gc.ca/en/reference/licence`)

**Keyless Endpoints / Feeds:**
- `https://www150.statcan.gc.ca/n1/tbl/csv/17100147-eng.zip`

### <a id="canada-car-recalls"></a>Canada Car & Vehicle Recalls

[![Canada Car & Vehicle Recalls](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-car-recalls.json)](https://millhousedata.com/canada-car-recalls/)

- **Live Tracker:** https://millhousedata.com/canada-car-recalls/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Transport Canada** — [Motor Vehicle Safety Recalls Database (VRDB)](https://open.canada.ca/data/en/dataset/1ec92326-47ef-4110-b7ca-959fab03f96d) (`https://open.canada.ca/en/open-government-licence-canada`)

**Keyless Endpoints / Feeds:**
- `https://opendatatc.tc.canada.ca/vrdb_full_monthly.csv`
- `https://opendatatc.tc.canada.ca/vrdb_60days_daily.csv`
- `https://wwwapps.tc.gc.ca/Saf-Sec-Sur/7/VRDB-BDRV/search-recherche/menu.aspx?lang=eng`

**Field Gotcha:** Legacy `data.tc.gc.ca` API returns HTTP `500`; use `opendatatc.tc.canada.ca/vrdb_full_monthly.csv` + `vrdb_60days_daily.csv`.

### <a id="canada-energy-bills"></a>Canada Energy Bills by Province

[![Canada Energy Bills by Province](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-energy-bills.json)](https://millhousedata.com/canada-energy-bills/)

- **Live Tracker:** https://millhousedata.com/canada-energy-bills/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [energy-fuel](../topics/energy-fuel.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Statistics Canada** — [Table 25-10-0021-01: Electric power, electric utilities and industry, annual supply and disposition](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=2510002101) (`https://www.statcan.gc.ca/en/terms-conditions/open-licence`)
- **Statistics Canada** — [Table 25-10-0086-01: Natural gas supply and disposition, monthly](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=2510008601) (`https://www.statcan.gc.ca/en/terms-conditions/open-licence`)
- **Statistics Canada** — [Table 18-10-0001-01: Monthly average retail prices for gasoline and fuel oil, by geography](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810000101) (`https://www.statcan.gc.ca/en/terms-conditions/open-licence`)
- **Statistics Canada** — [Table 18-10-0004-01: Consumer Price Index, monthly, not seasonally adjusted](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810000401) (`https://www.statcan.gc.ca/en/terms-conditions/open-licence`)
- **Statistics Canada** — [Table 18-10-0204-01: Electric power selling price index, monthly](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810020401) (`https://www.statcan.gc.ca/en/terms-conditions/open-licence`)

**Keyless Endpoints / Feeds:**
- `https://www150.statcan.gc.ca/n1/tbl/csv/{tabella}-eng.zip`

**Field Gotcha:** Use the static ZIPs on `www150.statcan.gc.ca/n1/tbl/csv/` with `If-Modified-Since` and a 2 s `Crawl-delay` (loose `.csv` files are disallowed); `18-10-0204` covers business customers, not households.

### <a id="canada-recalls"></a>Canada Food & Product Recalls

[![Canada Food & Product Recalls](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-recalls.json)](https://millhousedata.com/canada-recalls/)

- **Live Tracker:** https://millhousedata.com/canada-recalls/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Health Canada & Canadian Food Inspection Agency (CFIA)** — [Recalls and Safety Alerts Open Data](https://open.canada.ca/data/en/dataset/d38de914-c94c-429b-8ab1-8776c31643e3) (`https://open.canada.ca/en/open-government-licence-canada`)

**Keyless Endpoints / Feeds:**
- `https://recalls-rappels.canada.ca/sites/default/files/opendata-donneesouvertes/HCRSAMOpenData.json`

**Field Gotcha:** Filter `HCRSAMOpenData.json` strictly to `CFIA` and `Consumer product safety` (exclude medical devices/drugs and cannabis), and scrub emails/phones.

### <a id="canada-transit-alerts"></a>Canada Transit & Subway Alerts

[![Canada Transit & Subway Alerts](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-transit-alerts.json)](https://millhousedata.com/canada-transit-alerts/)

- **Live Tracker:** https://millhousedata.com/canada-transit-alerts/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Toronto Transit Commission / City of Toronto Open Data** — [TTC GTFS-Realtime Service Alerts](https://www.toronto.ca/city-government/data-research-maps/open-data/open-data-licence/) (`https://www.toronto.ca/city-government/data-research-maps/open-data/open-data-licence/`)
- **City of Calgary / Calgary Transit** — [Calgary Transit GTFS-RT Service Alerts](https://data.calgary.ca/stories/s/u45n-7awa) (`https://data.calgary.ca/stories/s/u45n-7awa`)
- **City of Edmonton / Edmonton Transit Service** — [Edmonton Transit Service (ETS) GTFS-RT Service Alerts](https://data.edmonton.ca/stories/s/Open-Data-Terms-of-Use/msh8-2v7z) (`https://data.edmonton.ca/stories/s/Open-Data-Terms-of-Use/msh8-2v7z`)
- **Halifax Regional Municipality / Halifax Transit** — [Halifax Transit GTFS-RT Service Alerts](https://data-hrm.hub.arcgis.com/pages/open-data-licence) (`https://data-hrm.hub.arcgis.com/pages/open-data-licence`)
- **City of Guelph / Guelph Transit** — [Guelph Transit GTFS-RT Service Alerts](https://explore.guelph.ca/pages/open-data-license) (`https://explore.guelph.ca/pages/open-data-license`)

**Keyless Endpoints / Feeds:**
- `https://gtfsrt.ttc.ca/alerts/all?format=binary`
- `https://alerts.ttc.ca/api/alerts/live-alerts`
- `https://data.calgary.ca/download/jhgn-ynqj/application%2Foctet-stream`
- `https://gtfs.edmonton.ca/TMGTFSRealTimeWebService/Alert/Alerts.pb`
- `https://gtfs.edmonton.ca/TMGTFSRealTimeWebService/GTFS/gtfs.zip`
- `https://gtfs.halifax.ca/realtime/Alert/Alerts.pb`
- `https://gtfs.halifax.ca/static/google_transit.zip`
- `https://glphprdtmgtfs.glphtrpcloud.com/tmgtfsrealtimewebservice/alert/alerts.pb`

### <a id="canada-weather-alerts"></a>Canada Weather Alerts & Air Quality

[![Canada Weather Alerts & Air Quality](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/canada-weather-alerts.json)](https://millhousedata.com/canada-weather-alerts/)

- **Live Tracker:** https://millhousedata.com/canada-weather-alerts/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Environment and Climate Change Canada (ECCC)** — [ECCC MSC Datamart — Weather Alerts (CAP) & AQHI](https://eccc-msc.github.io/open-data/msc-data/alerts/readme_alerts-datamart_en/) (`https://eccc-msc.github.io/open-data/licence/readme_en/`)

**Keyless Endpoints / Feeds:**
- `https://dd.weather.gc.ca/today/air_quality/doc/AQHI_XML_File_List.xml`
- `https://dd.weather.gc.ca/today/air_quality/aqhi/{zone}/observation/realtime/xml/AQ_OBS_{cgndb}_CURRENT.xml`
- `https://dd.weather.gc.ca/today/air_quality/aqhi/{zone}/forecast/realtime/xml/AQ_FCST_{cgndb}_CURRENT.xml`

**Field Gotcha:** `api.weather.gc.ca` disallows `/collections/*/items`; use anonymous AMQPS `dd.weather.gc.ca:5671` for CAP XML and `AQHI_XML_File_List.xml`.

### <a id="greves-canada"></a>Grèves & arrêts de travail au Canada

[![Grèves & arrêts de travail au Canada](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/greves-canada.json)](https://millhousedata.com/greves-canada/)

- **Live Tracker:** https://millhousedata.com/greves-canada/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `fr` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Ministère du Travail du Québec (Données Québec)** — [Liste non regroupée et liste regroupée des arrêts de travail au Québec](https://www.donneesquebec.ca/recherche/dataset/liste-non-regroupee-des-arrets-de-travail-au-quebec) (`https://creativecommons.org/licenses/by/4.0/`)
- **Statistique Canada et Emploi et Développement social Canada (EDSC – Programme du travail)** — [Arrêts de travail au Canada, selon la sphère de compétence et l'industrie (tableau 14-10-0350-01)](https://www150.statcan.gc.ca/n1/tbl/csv/14100350-fra.zip) (`https://open.canada.ca/en/open-government-licence-canada`)

**Keyless Endpoints / Feeds:**
- `https://open.canada.ca/data/api/3/action/package_show`
- `https://www150.statcan.gc.ca/n1/tbl/csv/14100350-fra.zip`

**Field Gotcha:** `donneesquebec.ca/recherche/api/` is disallowed in `robots.txt`; resolve via `open.canada.ca` `package_show` (`Crawl-delay: 20`) and strip street/ZIP from `Adresse_employeur`.

### <a id="ontario-schools"></a>Ontario Schools & EQAO

[![Ontario Schools & EQAO](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/ontario-schools.json)](https://millhousedata.com/ontario-schools/)

- **Live Tracker:** https://millhousedata.com/ontario-schools/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [schools-colleges](../topics/schools-colleges.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Ministry of Education of Ontario** — [School Information and Student Demographics (Ontario Open Data)](https://data.ontario.ca/dataset/school-information-and-student-demographics) (`https://www.ontario.ca/page/open-government-licence-ontario`)

**Keyless Endpoints / Feeds:**
- `https://data.ontario.ca/dataset/school-information-and-student-demographics`

**Field Gotcha:** `data.ontario.ca/api/` is disallowed in `robots.txt` with `Crawl-Delay: 10`; fetch the XLSX URL from the dataset HTML page.
