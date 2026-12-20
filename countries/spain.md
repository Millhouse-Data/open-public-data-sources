# Spain — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Avisos AEMET hoy: alertas meteorológicas por provincia](#avisos-meteo) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/avisos-meteo.json)](https://millhousedata.com/avisos-meteo/) | [Live](https://millhousedata.com/avisos-meteo/) |
| [Embalses de España: reserva hídrica semanal](#embalses) | `weekly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/embalses.json)](https://millhousedata.com/embalses/) | [Live](https://millhousedata.com/embalses/) |
| [Nombres de recién nacidos en España: Ranking INE](#nombres-espana) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/nombres-espana.json)](https://millhousedata.com/nombres-espana/) | [Live](https://millhousedata.com/nombres-espana/) |
| [Precio del aceite de oliva en origen](#precio-aceite) | `weekly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/precio-aceite.json)](https://millhousedata.com/precio-aceite/) | [Live](https://millhousedata.com/precio-aceite/) |
| [Trenes en España: incidencias y huelgas](#trenes-espana) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trenes-espana.json)](https://millhousedata.com/trenes-espana/) | [Live](https://millhousedata.com/trenes-espana/) |
| [Tráfico en España: incidencias y carreteras cortadas](#trafico-espana) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trafico-espana.json)](https://millhousedata.com/trafico-espana/) | [Live](https://millhousedata.com/trafico-espana/) |

---

### <a id="avisos-meteo"></a>Avisos AEMET hoy: alertas meteorológicas por provincia

[![Avisos AEMET hoy: alertas meteorológicas por provincia](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/avisos-meteo.json)](https://millhousedata.com/avisos-meteo/)

- **Live Tracker:** https://millhousedata.com/avisos-meteo/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `es` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Agencia Estatal de Meteorología (AEMET)** — [Avisos de fenómenos meteorológicos adversos (Plan Meteoalerta) en formato CAP](https://www.aemet.es/es/eltiempo/prediccion/avisos) (`https://www.aemet.es/es/nota_legal`)

**Keyless Endpoints / Feeds:**
- `https://www.aemet.es/documentos_d/eltiempo/prediccion/avisos/rss/CAP_AFAE_RSS.xml`
- `https://www.aemet.es/es/eltiempo/prediccion/avisos`
- `https://www.aemet.es/es/nota_legal`

### <a id="embalses"></a>Embalses de España: reserva hídrica semanal

[![Embalses de España: reserva hídrica semanal](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/embalses.json)](https://millhousedata.com/embalses/)

- **Live Tracker:** https://millhousedata.com/embalses/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `weekly` · **Language:** `es` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Ministerio para la Transición Ecológica y el Reto Demográfico (MITECO)** — [Boletín Hidrológico semanal — base de datos histórica BD-Embalses (1988 en adelante)](https://www.miteco.gob.es/es/agua/temas/evaluacion-de-los-recursos-hidricos/boletin-hidrologico.html) (`https://www.miteco.gob.es/es/atencion-al-ciudadano/aviso-legal.html`)

**Keyless Endpoints / Feeds:**
- `https://www.miteco.gob.es/content/dam/miteco/es/agua/temas/evaluacion-de-los-recursos-hidricos/boletin-hidrologico/Historico-de-embalses/BD-Embalses.zip`
- `https://www.miteco.gob.es/es/agua/temas/evaluacion-de-los-recursos-hidricos/boletin-hidrologico.html`
- `https://www.miteco.gob.es/content/dam/miteco/es/agua/temas/evaluacion-de-los-recursos-hidricos/modelo-de-datos-bd-embalses-1988-2022_tcm30-538818.pdf`
- `https://www.miteco.gob.es/es/atencion-al-ciudadano/aviso-legal.html`

### <a id="nombres-espana"></a>Nombres de recién nacidos en España: Ranking INE

[![Nombres de recién nacidos en España: Ranking INE](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/nombres-espana.json)](https://millhousedata.com/nombres-espana/)

- **Live Tracker:** https://millhousedata.com/nombres-espana/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `es` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Instituto Nacional de Estadística (INE)** — [Nombres más frecuentes de los recién nacidos](https://www.ine.es/dyngs/INEbase/operacion.htm?c=Estadistica_C&cid=1254736177009&menu=resultados&idp=1254735572981) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://www.ine.es/dyngs/INEbase/operacion.htm?c=Estadistica_C&cid=1254736177009&menu=resultados&idp=1254735572981`
- `https://www.ine.es/daco/daco42/nombyapel/nomnac25.xlsx`

### <a id="precio-aceite"></a>Precio del aceite de oliva en origen

[![Precio del aceite de oliva en origen](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/precio-aceite.json)](https://millhousedata.com/precio-aceite/)

- **Live Tracker:** https://millhousedata.com/precio-aceite/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `weekly` · **Language:** `es` · **Topic Hub:** [housing-money](../topics/housing-money.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Comisión Europea, DG Agricultura y Desarrollo Rural** — [Agri-food data portal — precios del aceite de oliva (API oliveOil/prices)](https://agridata.ec.europa.eu/extensions/DataPortal/olive-oil.html) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://api.tech.ec.europa.eu/agrifood/api/oliveOil/prices`
- `https://agridata.ec.europa.eu/extensions/DataPortal/olive-oil.html`
- `https://agridata.ec.europa.eu/extensions/API_Documentation/oliveoil.html`
- `https://commission.europa.eu/legal-notice_en`
- `https://www.mapa.gob.es/es/agricultura/temas/producciones-agricolas/aceite-oliva-y-aceituna-mesa/evolucion_precios_ao_vegetales`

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
