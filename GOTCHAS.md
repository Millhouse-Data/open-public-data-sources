# Open Public Data Field Gotchas

[← Back to Catalog](README.md) · [Live API Status](https://millhousedata.com/api-status/)

Real-world constraints verified directly against upstream `robots.txt`, HTTP headers, WAFs, and official license terms.

## 1. `robots.txt` Blocks & WAF `403` (Where Official Portals Block Bots)

- **US Weather & Rivers (`api.weather.gov`, `api.waterdata.usgs.gov`):** Both are disallowed in `robots.txt`. Use `mapservices.weather.noaa.gov` (WWA MapServer), `api.water.noaa.gov/nwps/v1/gauges`, and `waterservices.usgs.gov/nwis/iv/`.
- **US FAA (`www.faa.gov`):** Returns HTTP `403` (Akamai). Use `nasstatus.faa.gov/api/airport-events` and `/api/pacing-airports` (`robots.txt` open).
- **US CBP (`www.cbp.gov`) & State Dept HTML:** Return HTTP `403`. Use `bwt.cbp.gov/api/waittimes` and `cadataapi.state.gov/api/TravelAdvisories`.
- **US BLS (`api.bls.gov`) & BART (`/api/`):** Disallowed in `robots.txt`. Fetch BLS `.xlsx` publications directly and use `api.bart.gov/gtfsrt/alerts.aspx`.
- **France Ministries (`data.education.gouv.fr/api/`, `dgal.opendatasoft.com`, `alimconfiance.agriculture.gouv.fr`):** Disallowed in `robots.txt`. Fetch the same official datasets via `tabular-api.data.gouv.fr` / Parquet Hydra.
- **Canada (`api.weather.gc.ca`, `donneesquebec.ca/recherche/api/`, `data.ontario.ca/api/`):** Disallowed in `robots.txt`. Use anonymous AMQPS `dd.weather.gc.ca:5671`, `open.canada.ca` (`Crawl-delay: 20`), and direct XLSX links from `data.ontario.ca` (`Crawl-Delay: 10`).
- **Germany DWD (`www.dwd.de`) & UK FSA (`alerts.food.gov.uk`):** Blocked by `robots.txt` / `403`. Use `opendata.dwd.de` and `data.food.gov.uk/food-alerts/id.json`.
- **Italy (`dati.arpae.it`, `elezionistorico` Live API):** `dati.arpae.it` is disallowed in `robots.txt` (use `apps.arpae.it/REST/qa_limitazioni_traffico`); Eligendo Live is behind Akamai `403` (use static historical ZIPs + `maggiororgano.csv`).

## 2. Rate Limits & Required Headers

- **Istat SDMX (`esploradati.istat.it/SDMXWS/rest/`):** Hard limit of `5 req/min` per IP; exceeding it triggers a 24–48 hour IP block.
- **Fintraffic Digitraffic (`rata.digitraffic.fi`, `tie.digitraffic.fi`):** Requires both `Accept-Encoding: gzip` and a descriptive `Digitraffic-User` header.
- **MET Norway (`api.met.no`):** Requires an identifying `User-Agent` and off-the-hour cron scheduling (avoid `:00`).
- **Entur Norway (`api.entur.io`):** Requires `ET-Client-Name` header and `<= 4 req/min`.
- **NASA/JPL CNEOS (`ssd-api.jpl.nasa.gov`):** Queries must run strictly sequentially (1 at a time).
- **Launch Library 2 (`ll.thespacedevs.com/2.2.0/`):** Unauthenticated tier is capped at `15 req/hour`.

## 3. Broken/Deprecated Endpoints & Format Quirks

- **UK Food Alerts (`data.food.gov.uk`):** `since=` returns HTTP `400`; use `mineq-created=` or `mineq-modified=`.
- **Transport Canada VRDB (`data.tc.gc.ca`):** Legacy API returns HTTP `500`; use `opendatatc.tc.canada.ca/vrdb_full_monthly.csv` + `vrdb_60days_daily.csv`.
- **California Caltrans (`cwwp2.dot.ca.gov`):** `rwisStatusD10.json` is malformed JSON — parse `.csv` instead.
- **UK DfE & DVSA MOT:** DfE Statistics API CSV endpoints return gzip streams (`\x1f\x8b` magic bytes) without `.gz` extension; DVSA MOT CSVs use backslash escaping (`escapechar='\\'`).
- **EMSC SeismicPortal:** Returns HTTP `204` (empty body) when zero earthquakes match; depth is positive in properties and negative in GeoJSON geometry.
- **USNO Sky Calendar (`aa.usno.navy.mil/api/`):** May return sporadic `5xx` errors on future 2027 queries — wrap calls in a circuit breaker.

## 4. Legal, GDPR & Trademark Constraints

- **France Alim'Confiance (`hygiene-alimentaire`):** Mandatory physical purge of inspection records older than **365 days** (French *Code rural* art. D. 231-3-10).
- **Germany BNetzA (`ladesaeulen`) & France PAN (`bornes`):** Strip personal operator contacts (`contact_amenageur`, `contact_operateur`, `telephone_operateur`) and mask sole-proprietor names/house numbers.
- **NYC MTA & UK FCDO & OPSS:** Never use MTA's trademarked circular/diamond subway line bullets; never republish UK FCDO PDF/JPG maps (Royal Arms) or UK OPSS `assets.publishing.service.gov.uk` PDFs (strip Outlook SafeLinks).
- **NOAA NDBC (`latest_obs.txt`) & NIFC WFIGS:** Exclude `International Partners` and `oilrig` buoys from NDBC; filter NIFC strictly to `IncidentTypeCategory = 'WF'`.

## 5. Evaluated & Rejected Sources (Do Not Waste Time Integrating)

- **Non-commercial / Forbidden:** Italy RFI/Trenitalia, Terna, Lombardia InfoAria, Veneto sagre, Spain PVPC (Red Eléctrica), Portugal ERSE (`Todos os direitos reservados`), France `energie-info.fr` (forbids commercial/affiliate use), UK Octopus Energy API (forbids redistribution), Denmark Energinet/Nord Pool spot prices, Austria E-Control (`Preistransparenzgesetz`), Belgium CREG (PDF-only), Australia ACARA My School, Irish Rail / NTA GTFS-R, Germany Autobahn GmbH.
- **Anti-bot / Closed / Dead:** Italy `dati.venezia.it` & `salute.gov.it` (bot challenge), Spain CNMC API (`HTTP 500` without `?fecha=` + `robots.txt` `Disallow: /*?*`), UK CMA Fuel Finder (closed May 2026 / GOV.UK One Login), UK DEFRA UK-AIR & NCR (retired), US `powertochoose.org` & `energizect.com` & `open.alberta.ca` (`403` Cloudflare), Ohio `energychoice.ohio.gov` (F5 WAF), Germany Tankerkönig & Destatis API (token/contract required), US AirNow (signed agreement required), NZ `educationcounts.govt.nz` (Turnstile `403`), Australia `vehiclerecalls.gov.au` & `productsafety.gov.au` (Akamai `403`), CISA `www.cisa.gov` (`403` — use `cisagov/kev-data` mirror instead).
