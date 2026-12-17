# Spain — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Trenes en España: incidencias y huelgas](#trenes-espana) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trenes-espana.json)](https://millhousedata.com/trenes-espana/) | [Live](https://millhousedata.com/trenes-espana/) |
| [Tráfico en España: incidencias y carreteras cortadas](#trafico-espana) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trafico-espana.json)](https://millhousedata.com/trafico-espana/) | [Live](https://millhousedata.com/trafico-espana/) |

---

### <a id="trenes-espana"></a>Trenes en España: incidencias y huelgas

[![Trenes en España: incidencias y huelgas](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trenes-espana.json)](https://millhousedata.com/trenes-espana/)

- **Live Tracker:** https://millhousedata.com/trenes-espana/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `es` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Renfe Operadora** — [Incidencias y avisos del servicio ferroviario (GTFS-RT y GTFS estático)](https://data.renfe.com/dataset/incidencias-avisos) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://gtfsrt.renfe.com/alerts.json`
- `https://gtfsrt.renfe.com/trip_updates.json`
- `https://gtfsrt.renfe.com/trip_updates_LD.json`
- `https://ssl.renfe.com/ftransit/Fichero_CER_FOMENTO/fomento_transit.zip`
- `https://ssl.renfe.com/gtransit/Fichero_AV_LD/google_transit.zip`
- `https://data.renfe.com/dataset/incidencias-avisos`

### <a id="trafico-espana"></a>Tráfico en España: incidencias y carreteras cortadas

[![Tráfico en España: incidencias y carreteras cortadas](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trafico-espana.json)](https://millhousedata.com/trafico-espana/)

- **Live Tracker:** https://millhousedata.com/trafico-espana/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `es` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Dirección General de Tráfico (DGT)** — [Incidencias de tráfico (SRTI) en formato DATEX II — Punto de Acceso Nacional de Tráfico y Movilidad](https://nap.dgt.es/) (`http://www.opendefinition.org/licenses/cc-by`)

**Keyless Endpoints / Feeds:**
- `https://nap.dgt.es/datex2/v3/dgt/SituationPublication/datex2_v37.xml`
- `https://nap.dgt.es/`
- `https://datos.gob.es/es/catalogo/e00130502-incidencias-de-trafico-srti-en-formato-lod-datex-ii1`
