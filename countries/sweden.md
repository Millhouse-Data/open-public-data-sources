# Sweden — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Namn på nyfödda i Sverige: Skatteverkets statistik](#namn-sverige) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/namn-sverige.json)](https://millhousedata.com/namn-sverige/) | [Live](https://millhousedata.com/namn-sverige/) |
| [Trafikstörningar Stockholm (SL)](#stockholm-trafik) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/stockholm-trafik.json)](https://millhousedata.com/stockholm-trafik/) | [Live](https://millhousedata.com/stockholm-trafik/) |

---

### <a id="namn-sverige"></a>Namn på nyfödda i Sverige: Skatteverkets statistik

[![Namn på nyfödda i Sverige: Skatteverkets statistik](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/namn-sverige.json)](https://millhousedata.com/namn-sverige/)

- **Live Tracker:** https://millhousedata.com/namn-sverige/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `sv` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Skatteverket** — [Namn på nyfödda (Skatteverkets öppna API)](https://skatteverket.entryscape.net/rowstore/dataset/da2556d0-c717-45e8-a1d8-3320161d3a7d) (`https://www.skatteverket.se/omoss/varverksamhet/statistikportalen/hamtastatistikmedapi.4.262c54c219391f2e96320e6.html`)

**Keyless Endpoints / Feeds:**
- `https://skatteverket.entryscape.net/rowstore/dataset/da2556d0-c717-45e8-a1d8-3320161d3a7d`

### <a id="stockholm-trafik"></a>Trafikstörningar Stockholm (SL)

[![Trafikstörningar Stockholm (SL)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/stockholm-trafik.json)](https://millhousedata.com/stockholm-trafik/)

- **Live Tracker:** https://millhousedata.com/stockholm-trafik/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `sv` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://www.trafiklab.se/api/other-apis/sl/licence/`

**Primary Sources:**
- **AB Storstockholms Lokaltrafik (SL) via Trafiklab.se** — [SL Deviations API v1](https://www.trafiklab.se/api/other-apis/sl/deviations/) (`https://www.trafiklab.se/api/other-apis/sl/licence/`)
- **AB Storstockholms Lokaltrafik (SL) via Trafiklab.se** — [SL Transport API v1 (linjer)](https://www.trafiklab.se/api/other-apis/sl/transport/) (`https://www.trafiklab.se/api/other-apis/sl/licence/`)

**Keyless Endpoints / Feeds:**
- `https://deviations.integration.sl.se/v1/messages?future=true`
- `https://transport.integration.sl.se/v1/lines?transport_authority_id=1`
- `https://transport.integration.sl.se/v1/lines?transport_authority_id=8`
