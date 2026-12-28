# World & Global — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Actively Exploited Vulnerabilities (CISA KEV)](#cyber-alerts) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/cyber-alerts.json)](https://millhousedata.com/cyber-alerts/) | [Live](https://millhousedata.com/cyber-alerts/) |
| [Asteroids & Fireballs](#asteroids) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/asteroids.json)](https://millhousedata.com/asteroids/) | [Live](https://millhousedata.com/asteroids/) |
| [Aurora & Northern Lights Forecast](#aurora) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/aurora.json)](https://millhousedata.com/aurora/) | [Live](https://millhousedata.com/aurora/) |
| [Cruise Ship Sanitation Scores & Outbreaks](#cruise-sanitation) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/cruise-sanitation.json)](https://millhousedata.com/cruise-sanitation/) | [Live](https://millhousedata.com/cruise-sanitation/) |
| [Earthquakes Worldwide](#earthquakes) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/earthquakes.json)](https://millhousedata.com/earthquakes/) | [Live](https://millhousedata.com/earthquakes/) |
| [EU Label Decoder: E-Numbers, INCI & Oval CE Mark](#eu-label-decoder) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/eu-label-decoder.json)](https://millhousedata.com/eu-label-decoder/) | [Live](https://millhousedata.com/eu-label-decoder/) |
| [Global Travel Advisories](#travel-advisories) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/travel-advisories.json)](https://millhousedata.com/travel-advisories/) | [Live](https://millhousedata.com/travel-advisories/) |
| [Hurricane & Tsunami Tracker](#hurricanes-tsunamis) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/hurricanes-tsunamis.json)](https://millhousedata.com/hurricanes-tsunamis/) | [Live](https://millhousedata.com/hurricanes-tsunamis/) |
| [Local Browser File Tools: GPX/FIT Inspector & EXIF Metadata Cleaner](#file-tools) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/file-tools.json)](https://millhousedata.com/file-tools/) | [Live](https://millhousedata.com/file-tools/) |
| [Rocket Launches Today & Schedule](#rocket-launches) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/rocket-launches.json)](https://millhousedata.com/rocket-launches/) | [Live](https://millhousedata.com/rocket-launches/) |
| [Sky Calendar](#sky-calendar) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/sky-calendar.json)](https://millhousedata.com/sky-calendar/) | [Live](https://millhousedata.com/sky-calendar/) |
| [Subscription Finder: Recurring Charges and Price Rises](#subscription-finder) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/subscription-finder.json)](https://millhousedata.com/subscription-finder/) | [Live](https://millhousedata.com/subscription-finder/) |

---

### <a id="cyber-alerts"></a>Actively Exploited Vulnerabilities (CISA KEV)

[![Actively Exploited Vulnerabilities (CISA KEV)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/cyber-alerts.json)](https://millhousedata.com/cyber-alerts/)

- **Live Tracker:** https://millhousedata.com/cyber-alerts/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Cybersecurity and Infrastructure Security Agency (CISA)** — [CISA Known Exploited Vulnerabilities Catalog (cisagov/kev-data)](https://github.com/cisagov/kev-data) (`https://creativecommons.org/publicdomain/zero/1.0/`)

**Keyless Endpoints / Feeds:**
- `https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json`

### <a id="asteroids"></a>Asteroids & Fireballs

[![Asteroids & Fireballs](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/asteroids.json)](https://millhousedata.com/asteroids/)

- **Live Tracker:** https://millhousedata.com/asteroids/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **NASA / Jet Propulsion Laboratory (JPL) / Caltech** — [NASA/JPL CNEOS APIs (CAD, Fireball, Sentry)](https://ssd-api.jpl.nasa.gov/) (`https://api.nasa.gov/`)

**Keyless Endpoints / Feeds:**
- `https://ssd-api.jpl.nasa.gov/cad.api`
- `https://ssd-api.jpl.nasa.gov/fireball.api`
- `https://ssd-api.jpl.nasa.gov/sentry.api`

**Field Gotcha:** NASA/JPL CNEOS (`ssd-api.jpl.nasa.gov`) must be queried strictly sequentially (one request at a time).

### <a id="aurora"></a>Aurora & Northern Lights Forecast

[![Aurora & Northern Lights Forecast](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/aurora.json)](https://millhousedata.com/aurora/)

- **Live Tracker:** https://millhousedata.com/aurora/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **National Oceanic and Atmospheric Administration (NOAA)** — [NOAA Space Weather Prediction Center (SWPC) Products](https://services.swpc.noaa.gov/) (`https://www.weather.gov/disclaimer`)

**Keyless Endpoints / Feeds:**
- `https://services.swpc.noaa.gov/products/noaa-planetary-k-index.json`
- `https://services.swpc.noaa.gov/products/noaa-planetary-k-index-forecast.json`
- `https://services.swpc.noaa.gov/products/noaa-scales.json`
- `https://services.swpc.noaa.gov/products/alerts.json`
- `https://services.swpc.noaa.gov/json/ovation_aurora_latest.json`

**Field Gotcha:** NOAA SWPC `services.swpc.noaa.gov` JSON feeds require no key; avoid scraping HTML dashboards.

### <a id="cruise-sanitation"></a>Cruise Ship Sanitation Scores & Outbreaks

[![Cruise Ship Sanitation Scores & Outbreaks](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/cruise-sanitation.json)](https://millhousedata.com/cruise-sanitation/)

- **Live Tracker:** https://millhousedata.com/cruise-sanitation/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Centers for Disease Control and Prevention (CDC), Vessel Sanitation Program (VSP)** — [Vessel Sanitation Program — Green Sheet, inspection scores and cruise ship outbreaks](https://www.cdc.gov/vessel-sanitation/) (`https://www.cdc.gov/other/agencymaterials.html`)

**Keyless Endpoints / Feeds:**
- Derived from primary source catalog above

### <a id="earthquakes"></a>Earthquakes Worldwide

[![Earthquakes Worldwide](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/earthquakes.json)](https://millhousedata.com/earthquakes/)

- **Live Tracker:** https://millhousedata.com/earthquakes/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Euro-Mediterranean Seismological Centre (EMSC-CSEM)** — [FDSN Earthquake Parameters](https://www.seismicportal.eu/fdsn-wsevent.html) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- `https://www.seismicportal.eu/fdsnws/event/1/query`
- `https://www.seismicportal.eu/eventdetails.html?unid={unid}`
- `https://www.emsc-csem.org/Earthquake_information/earthquake.php?id={source_id}`
- `https://www.seismicportal.eu`
- `https://www.seismicportal.eu/fdsn-wsevent.html`
- `https://www.seismicportal.eu/terms.html`

**Field Gotcha:** EMSC FDSN `fdsnws/event/1/query` returns HTTP `204` (empty body) when zero events match; depth is positive in properties and negative in GeoJSON geometry; Terms prohibit full-archive mirroring (keep rolling 365 days, M4.5+).

### <a id="eu-label-decoder"></a>EU Label Decoder: E-Numbers, INCI & Oval CE Mark

[![EU Label Decoder: E-Numbers, INCI & Oval CE Mark](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/eu-label-decoder.json)](https://millhousedata.com/eu-label-decoder/)

- **Live Tracker:** https://millhousedata.com/eu-label-decoder/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **European Union** — [EUR-Lex EU Food & Cosmetics Regulations](https://eur-lex.europa.eu/) (`https://eur-lex.europa.eu/content/legal-notice/legal-notice.html`)

**Keyless Endpoints / Feeds:**
- Derived from primary source catalog above

### <a id="travel-advisories"></a>Global Travel Advisories

[![Global Travel Advisories](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/travel-advisories.json)](https://millhousedata.com/travel-advisories/)

- **Live Tracker:** https://millhousedata.com/travel-advisories/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **U.S. Department of State — Bureau of Consular Affairs** — [U.S. Department of State Travel Advisories API](https://cadataapi.state.gov/api/TravelAdvisories) (`https://www.usa.gov/government-copyright`)
- **Foreign, Commonwealth & Development Office (UK)** — [UK FCDO Foreign Travel Advice (GOV.UK Content API)](https://www.gov.uk/api/content/foreign-travel-advice) (`https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/`)

**Keyless Endpoints / Feeds:**
- `https://cadataapi.state.gov/api/TravelAdvisories`
- `https://travel.state.gov/_res/rss/TAsTWs.xml`
- `https://www.gov.uk/api/content/foreign-travel-advice`
- `https://www.gov.uk/api/content/foreign-travel-advice/{slug}`

**Field Gotcha:** State Dept HTML pages return `403` Cloudflare (use `cadataapi.state.gov`); exclude UK FCDO PDF/JPG maps containing Royal Arms.

### <a id="hurricanes-tsunamis"></a>Hurricane & Tsunami Tracker

[![Hurricane & Tsunami Tracker](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/hurricanes-tsunamis.json)](https://millhousedata.com/hurricanes-tsunamis/)

- **Live Tracker:** https://millhousedata.com/hurricanes-tsunamis/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **National Oceanic and Atmospheric Administration (NOAA)** — [NOAA National Hurricane Center (NHC)](https://www.nhc.noaa.gov/) (`https://www.weather.gov/disclaimer`)
- **National Oceanic and Atmospheric Administration (NOAA)** — [U.S. Tsunami Warning System (NTWC / PTWC)](https://www.tsunami.gov/) (`https://www.weather.gov/disclaimer`)

**Keyless Endpoints / Feeds:**
- `https://www.nhc.noaa.gov/CurrentStorms.json`
- `https://www.nhc.noaa.gov/gtwo.xml`
- `https://www.nhc.noaa.gov/index-at.xml`
- `https://www.nhc.noaa.gov/index-ep.xml`
- `https://www.nhc.noaa.gov/index-cp.xml`
- `https://www.nhc.noaa.gov/archive/2026/`
- `https://www.tsunami.gov/events/xml/PAAQCAP.xml`
- `https://www.tsunami.gov/events/xml/PHEBCAP.xml`

**Field Gotcha:** Avoid `/archive/`, `/data/`, and `.pdf` paths on `tsunami.gov` (disallowed in `robots.txt`); use `/events/xml/{PAAQ,PHEB}{Atom,CAP}.xml`.

### <a id="file-tools"></a>Local Browser File Tools: GPX/FIT Inspector & EXIF Metadata Cleaner

[![Local Browser File Tools: GPX/FIT Inspector & EXIF Metadata Cleaner](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/file-tools.json)](https://millhousedata.com/file-tools/)

- **Live Tracker:** https://millhousedata.com/file-tools/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [recalls-safety](../topics/recalls-safety.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Topografix / CIPA** — [GPX 1.1 Schema & JPEG/Exif Standard](https://www.topografix.com/gpx.asp) (`https://creativecommons.org/licenses/by/4.0/`)

**Keyless Endpoints / Feeds:**
- Derived from primary source catalog above

### <a id="rocket-launches"></a>Rocket Launches Today & Schedule

[![Rocket Launches Today & Schedule](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/rocket-launches.json)](https://millhousedata.com/rocket-launches/)

- **Live Tracker:** https://millhousedata.com/rocket-launches/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `en` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **The Space Devs** — [The Space Devs — Launch Library 2 API](https://thespacedevs.com/llapi) (`https://thespacedevs.com/llapi`)

**Keyless Endpoints / Feeds:**
- `https://ll.thespacedevs.com/2.2.0/launch/upcoming/?limit=100`
- `https://ll.thespacedevs.com/2.2.0/launch/previous/?limit=50`

**Field Gotcha:** Launch Library 2 free tier is capped at `15 req/hour`; never republish third-party mission patches or infographics.

### <a id="sky-calendar"></a>Sky Calendar

[![Sky Calendar](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/sky-calendar.json)](https://millhousedata.com/sky-calendar/)

- **Live Tracker:** https://millhousedata.com/sky-calendar/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **United States Naval Observatory (USNO)** — [U.S. Naval Observatory Astronomical Applications API](https://aa.usno.navy.mil/data/api) (`https://www.usa.gov/government-copyright`)
- **Fred Espenak / NASA Goddard Space Flight Center** — [Five Millennium Canon of Solar and Lunar Eclipses](https://eclipse.gsfc.nasa.gov/) (`https://www.nasa.gov/nasa-brand-center/images-and-media/`)
- **International Astronomical Union (IAU) / Astronomical Institute SAS** — [IAU Meteor Data Center — Established Meteor Showers](https://www.ta3.sk/IAUC22DB/MDC2022/) (`https://www.ta3.sk/IAUC22DB/MDC2022/`)

**Keyless Endpoints / Feeds:**
- `https://aa.usno.navy.mil/api`
- `https://eclipse.gsfc.nasa.gov/SEcat5/SE2001-2100.html`
- `https://eclipse.gsfc.nasa.gov/LEcat5/LE2001-2100.html`
- `https://www.ta3.sk/IAUC22DB/MDC2022/Etc/streamestablisheddata{anno}.txt`

**Field Gotcha:** USNO API v4.0.1 (`aa.usno.navy.mil/api/`) may return `5xx` on some future 2027 queries — use a circuit breaker.

### <a id="subscription-finder"></a>Subscription Finder: Recurring Charges and Price Rises

[![Subscription Finder: Recurring Charges and Price Rises](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/subscription-finder.json)](https://millhousedata.com/subscription-finder/)

- **Live Tracker:** https://millhousedata.com/subscription-finder/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `en` · **Topic Hub:** [housing-money](../topics/housing-money.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Citizens Advice** — [Cancelling a phone, TV, internet or mobile contract](https://www.citizensadvice.org.uk/consumer/phone-internet-downloads-or-tv/cancelling-a-phone-tv-internet-or-mobile-contract/)

**Keyless Endpoints / Feeds:**
- Derived from primary source catalog above
