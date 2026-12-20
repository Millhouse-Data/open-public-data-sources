# Sweden — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Trafikstörningar Stockholm (SL)](#stockholm-trafik) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/stockholm-trafik.json)](https://millhousedata.com/stockholm-trafik/) | [Live](https://millhousedata.com/stockholm-trafik/) |

---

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
