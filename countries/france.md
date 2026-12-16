# France — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Alertes et avis de cybersécurité (CERT-FR)](#alertes-cyber) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/alertes-cyber.json)](https://millhousedata.com/alertes-cyber/) | [Live](https://millhousedata.com/alertes-cyber/) |
| [Bornes de recharge en France](#bornes) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/bornes.json)](https://millhousedata.com/bornes/) | [Live](https://millhousedata.com/bornes/) |
| [Hygiène Alimentaire France](#hygiene-alimentaire) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/hygiene-alimentaire.json)](https://millhousedata.com/hygiene-alimentaire/) | [Live](https://millhousedata.com/hygiene-alimentaire/) |
| [Info trafic & perturbations SNCF](#trafic) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trafic.json)](https://millhousedata.com/trafic/) | [Live](https://millhousedata.com/trafic/) |
| [Loyers moyens en France par commune](#loyers) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/loyers.json)](https://millhousedata.com/loyers/) | [Live](https://millhousedata.com/loyers/) |
| [Lycées et collèges en France](#lycees-colleges) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/lycees-colleges.json)](https://millhousedata.com/lycees-colleges/) | [Live](https://millhousedata.com/lycees-colleges/) |
| [Perturbations & grèves transports urbains](#transports-urbains) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/transports-urbains.json)](https://millhousedata.com/transports-urbains/) | [Live](https://millhousedata.com/transports-urbains/) |
| [Prix des carburants en France](#carburants) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/carburants.json)](https://millhousedata.com/carburants/) | [Live](https://millhousedata.com/carburants/) |
| [Qualité de l'eau du robinet en France](#eau) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/eau.json)](https://millhousedata.com/eau/) | [Live](https://millhousedata.com/eau/) |
| [Rappels de produits (RappelConso)](#rappels) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/rappels.json)](https://millhousedata.com/rappels/) | [Live](https://millhousedata.com/rappels/) |
| [Vigilance Météo-France & qualité de l'air](#vigilance) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/vigilance.json)](https://millhousedata.com/vigilance/) | [Live](https://millhousedata.com/vigilance/) |

---

### <a id="alertes-cyber"></a>Alertes et avis de cybersécurité (CERT-FR)

[![Alertes et avis de cybersécurité (CERT-FR)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/alertes-cyber.json)](https://millhousedata.com/alertes-cyber/)

- **Live Tracker:** https://millhousedata.com/alertes-cyber/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `fr` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Agence nationale de la sécurité des systèmes d'information (ANSSI) — CERT-FR** — [CERT-FR — API JSON des alertes et avis de sécurité](https://www.cert.cyber.gouv.fr/openapi.json) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- Derived from primary source catalog above

### <a id="bornes"></a>Bornes de recharge en France

[![Bornes de recharge en France](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/bornes.json)](https://millhousedata.com/bornes/)

- **Live Tracker:** https://millhousedata.com/bornes/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `fr` · **Topic Hub:** [energy-fuel](../topics/energy-fuel.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Point d'Accès National transport.data.gouv.fr (Ministère chargé des Transports)** — [Base nationale des points de recharge pour véhicules électriques en France (IRVE)](https://www.data.gouv.fr/datasets/base-nationale-des-points-de-recharge-pour-vehicules-electriques-en-france-irve/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- `https://proxy.transport.data.gouv.fr/resource/consolidation-transport-irve-statique`
- `https://www.data.gouv.fr/datasets/base-nationale-des-points-de-recharge-pour-vehicules-electriques-en-france-irve/`
- `https://transport.data.gouv.fr/datasets/base-nationale-des-points-de-recharge-pour-vehicules-electriques-en-france-irve`

**Field Gotcha:** Use the consolidated PAN dataset on `proxy.transport.data.gouv.fr` and strip GDPR contact columns (`contact_amenageur`, `contact_operateur`, `telephone_operateur`).

### <a id="hygiene-alimentaire"></a>Hygiène Alimentaire France

[![Hygiène Alimentaire France](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/hygiene-alimentaire.json)](https://millhousedata.com/hygiene-alimentaire/)

- **Live Tracker:** https://millhousedata.com/hygiene-alimentaire/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `fr` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Ministère de l'Agriculture et de la Souveraineté alimentaire** — [Résultats des contrôles officiels sanitaires (data.gouv.fr)](https://www.data.gouv.fr/datasets/resultats-des-controles-officiels-sanitaires-dispositif-dinformation-alimconfiance/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- `https://www.data.gouv.fr/api/1/datasets/5593aab9c751df35d8a453ba/`

**Field Gotcha:** `dgal.opendatasoft.com` and `alimconfiance.agriculture.gouv.fr` are disallowed in `robots.txt`; download Hydra Parquet via `tabular-api.data.gouv.fr` and purge records older than 365 days.

### <a id="trafic"></a>Info trafic & perturbations SNCF

[![Info trafic & perturbations SNCF](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/trafic.json)](https://millhousedata.com/trafic/)

- **Live Tracker:** https://millhousedata.com/trafic/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `fr` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://opendatacommons.org/licenses/odbl/1-0/`

**Primary Sources:**
- **SNCF Voyageurs via transport.data.gouv.fr** — [Horaires SNCF — SIRI Lite Situation Exchange et GTFS statique](https://transport.data.gouv.fr/datasets/horaires-sncf) (`https://opendatacommons.org/licenses/odbl/1-0/`)

**Keyless Endpoints / Feeds:**
- `https://proxy.transport.data.gouv.fr/resource/sncf-siri-lite-situation-exchange`
- `https://eu.ftp.opendatasoft.com/sncf/plandata/Export_OpenData_SNCF_GTFS_NewTripId.zip`
- `https://transport.data.gouv.fr/datasets/horaires-sncf`

### <a id="loyers"></a>Loyers moyens en France par commune

[![Loyers moyens en France par commune](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/loyers.json)](https://millhousedata.com/loyers/)

- **Live Tracker:** https://millhousedata.com/loyers/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `fr` · **Topic Hub:** [housing-money](../topics/housing-money.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Ministère de la Transition écologique (DHUP)** — [Carte des loyers : indicateurs de loyers d'annonce par commune](https://www.data.gouv.fr/datasets/carte-des-loyers-indicateurs-de-loyers-dannonce-par-commune-en-2025/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)
- **Direction interministérielle du numérique (DINUM) / INSEE** — [API Découpage administratif (communes, départements, régions, population)](https://geo.api.gouv.fr/decoupage-administratif) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- `https://www.data.gouv.fr/api/1/datasets/?q=carte+des+loyers+indicateurs+de+loyers+par+commune&page_size=20`
- `https://geo.api.gouv.fr`

### <a id="lycees-colleges"></a>Lycées et collèges en France

[![Lycées et collèges en France](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/lycees-colleges.json)](https://millhousedata.com/lycees-colleges/)

- **Live Tracker:** https://millhousedata.com/lycees-colleges/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `fr` · **Topic Hub:** [schools-colleges](../topics/schools-colleges.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Ministère de l'Éducation nationale (DEPP)** — [Indicateurs de valeur ajoutée des lycées (IVAL) et des collèges (IVAC)](https://www.data.gouv.fr/fr/datasets/indicateurs-de-valeur-ajoutee-des-lycees-denseignement-general-et-technologique-2/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)
- **Ministère de l'Éducation nationale (DEPP)** — [Annuaire de l'éducation et Indices de position sociale (IPS 2022-2023)](https://www.data.gouv.fr/fr/datasets/annuaire-de-leducation/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- `https://hydra.s3.rbx.io.cloud.ovh.net/parquet/b22f04bf-64a8-495d-b8bb-d84dbc4c7983.parquet`
- `https://hydra.s3.rbx.io.cloud.ovh.net/parquet/a230247a-8aea-4112-be41-bc008c0d6966.parquet`
- `https://hydra.s3.rbx.io.cloud.ovh.net/parquet/f760ea3061a9d0d19abc215554cbedd8.parquet`
- `https://hydra.s3.rbx.io.cloud.ovh.net/parquet/5a3569bae1b5fee28785444083ae24d6.parquet`
- `https://tabular-api.data.gouv.fr/api/resources/4204242b-1812-4609-a2f0-f8d720f5b060/data/`

**Field Gotcha:** `data.education.gouv.fr/api/` is disallowed in `robots.txt`; use `tabular-api.data.gouv.fr` / Parquet Hydra and exclude `Telephone`/`Mail`.

### <a id="transports-urbains"></a>Perturbations & grèves transports urbains

[![Perturbations & grèves transports urbains](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/transports-urbains.json)](https://millhousedata.com/transports-urbains/)

- **Live Tracker:** https://millhousedata.com/transports-urbains/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `fr` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://opendatacommons.org/licenses/odbl/1-0/`

**Primary Sources:**
- **Autorités organisatrices de mobilité et opérateurs via transport.data.gouv.fr** — [Catalogue national GTFS-RT (service_alerts) et archives GTFS — Point d'Accès National](https://transport.data.gouv.fr/) (`https://opendatacommons.org/licenses/odbl/1-0/`)

**Keyless Endpoints / Feeds:**
- `https://transport.data.gouv.fr/api/datasets`
- `https://transport.data.gouv.fr/`

### <a id="carburants"></a>Prix des carburants en France

[![Prix des carburants en France](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/carburants.json)](https://millhousedata.com/carburants/)

- **Live Tracker:** https://millhousedata.com/carburants/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `fr` · **Topic Hub:** [energy-fuel](../topics/energy-fuel.md)
- **Output License:** `https://opendatacommons.org/licenses/odbl/1-0/`

**Primary Sources:**
- **Ministère de l'Économie, des Finances et de la Souveraineté industrielle et numérique** — [Prix des carburants en France – Flux instantané](https://www.data.gouv.fr/datasets/prix-des-carburants-en-france-flux-instantane-v2-amelioree/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)
- **Contributeurs d'OpenStreetMap** — [OpenStreetMap](https://www.openstreetmap.org/copyright) (`https://opendatacommons.org/licenses/odbl/1-0/`)
- **INSEE, La Poste, DINUM** — [Découpage administratif (Code officiel géographique, codes postaux)](https://geo.api.gouv.fr/decoupage-administratif) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- `https://donnees.roulez-eco.fr/opendata/instantane_ruptures`
- `https://overpass-api.de/api/interpreter`
- `https://www.openstreetmap.org/edit`
- `https://wiki.openstreetmap.org/wiki/FR:Tag:amenity%3Dfuel`

### <a id="eau"></a>Qualité de l'eau du robinet en France

[![Qualité de l'eau du robinet en France](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/eau.json)](https://millhousedata.com/eau/)

- **Live Tracker:** https://millhousedata.com/eau/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `fr` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Ministère chargé de la Santé / Agences Régionales de Santé (ARS)** — [Résultats du contrôle sanitaire de l'eau distribuée commune par commune (SISE-Eaux)](https://www.data.gouv.fr/fr/datasets/resultats-du-controle-sanitaire-de-leau-distribuee-commune-par-commune/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)
- **Ministère de la Transition écologique (DGALN)** — [Données sécheresse — VigiEau](https://www.data.gouv.fr/fr/datasets/donnee-secheresse-vigieau/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- `https://www.data.gouv.fr/api/1/datasets/resultats-du-controle-sanitaire-de-leau-distribuee-commune-par-commune/`
- `https://api.vigieau.gouv.fr/api/departements`
- `https://api.vigieau.gouv.fr/api/arretes_restrictions`

**Field Gotcha:** Use `static.data.gouv.fr` SISE-Eaux `dis-YYYY.zip` archives per Hub'Eau CGU art. 5.2.2.

### <a id="rappels"></a>Rappels de produits (RappelConso)

[![Rappels de produits (RappelConso)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/rappels.json)](https://millhousedata.com/rappels/)

- **Live Tracker:** https://millhousedata.com/rappels/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `fr` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **DGCCRF, DGAL, DGEC, DGPR** — [RappelConso V2 - Rappels de produits](https://www.data.gouv.fr/datasets/rappelconso-v2-rappels-de-produits) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- `https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/rappelconso-v2-gtin-espaces`
- `https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/rappelconso-v2-gtin-espaces/exports/json`
- `https://rappel.conso.gouv.fr/`
- `https://www.data.gouv.fr/datasets/rappelconso-v2-rappels-de-produits`

### <a id="vigilance"></a>Vigilance Météo-France & qualité de l'air

[![Vigilance Météo-France & qualité de l'air](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/vigilance.json)](https://millhousedata.com/vigilance/)

- **Live Tracker:** https://millhousedata.com/vigilance/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `fr` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Météo-France** — [Vigilance météorologique](https://www.data.gouv.fr/datasets/vigilance-meteorologique/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)
- **LCSQA / Ineris et les 18 AASQA** — [Données temps réel de mesure des concentrations de polluants atmosphériques réglementés](https://www.data.gouv.fr/datasets/donnees-temps-reel-de-mesure-des-concentrations-de-polluants-atmospheriques-reglementes-1/) (`https://www.etalab.gouv.fr/licence-ouverte-open-licence/`)

**Keyless Endpoints / Feeds:**
- `https://files.data.gouv.fr/meteofrance/data/vigilance/vigilance-hexagone-tree.json`
- `https://files.data.gouv.fr/meteofrance/data/vigilance/metropole/`
- `https://www.data.gouv.fr/datasets/vigilance-meteorologique/`
- `https://files.data.gouv.fr/ineris/lcsqa/concentrations-de-polluants-atmospheriques-reglementes/temps-reel/{anno}/FR_E2_{data}.csv`
- `https://www.data.gouv.fr/api/1/datasets/donnees-temps-reel-de-mesure-des-concentrations-de-polluants-atmospheriques-reglementes-1/`
- `https://www.data.gouv.fr/datasets/donnees-temps-reel-de-mesure-des-concentrations-de-polluants-atmospheriques-reglementes-1/`
