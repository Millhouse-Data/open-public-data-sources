# Open Public Data Sources (Keyless & Commercial-Safe)

[![Millhouse Data Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/network.json)](https://millhousedata.com/api-status/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

A verified, field-tested directory of **163 official government, transit, weather, safety, education, and scientific open-data feeds** across **26 countries & global scopes** (231 primary agencies) that work **without API keys** and are verified for **commercial reuse**.

- **Live Feed Health & Freshness Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Live Network Catalog JSON:** [millhousedata.com/network-data.json](https://millhousedata.com/network-data.json)
- **Remote MCP Server (Claude & ChatGPT Connectors):** [`https://millhousedata.com/mcp`](https://millhousedata.com/mcp) · **Agent Skill:** [`skills/millhouse-calculators/SKILL.md`](skills/millhouse-calculators/SKILL.md)
- **Machine-Readable Sources Metadata:** [`data/sources.json`](data/sources.json)
- **Field Gotchas (`robots.txt`, WAF `403`, rate limits, GDPR):** [`GOTCHAS.md`](GOTCHAS.md)
- **Live Shields.io Status Badges for all 163 trackers:** [`BADGES.md`](BADGES.md)

---

## Connect to Claude, ChatGPT & AI Agents (Remote MCP)

Millhouse Data exposes a keyless, read-only Streamable HTTP MCP server at **`https://millhousedata.com/mcp`** with 9 Router Tools covering official public-data calculators, city comparisons, recalls, transit alerts, and live observatories.

- **Claude / ChatGPT Connectors:** Add custom connector URL `https://millhousedata.com/mcp` (no auth required).
- **Agent Skill (`SKILL.md`):** Install [`skills/millhouse-calculators/SKILL.md`](skills/millhouse-calculators/SKILL.md) in your agent workspace for guided tool routing.

---

## Browse by Country

| Country / Scope | Code | Trackers |
|---|---|---:|
| [United States](countries/united-states.md) | `US` | 30 |
| [Italy](countries/italy.md) | `IT` | 23 |
| [France](countries/france.md) | `FR` | 22 |
| [United Kingdom](countries/united-kingdom.md) | `GB` | 16 |
| [World & Global](countries/world.md) | `XX` | 12 |
| [Germany](countries/germany.md) | `DE` | 10 |
| [Canada](countries/canada.md) | `CA` | 8 |
| [Spain](countries/spain.md) | `ES` | 6 |
| [Australia](countries/australia.md) | `AU` | 5 |
| [Norway](countries/norway.md) | `NO` | 4 |
| [Finland](countries/finland.md) | `FI` | 3 |
| [Poland](countries/poland.md) | `PL` | 3 |
| [Sweden](countries/sweden.md) | `SE` | 3 |
| [Austria](countries/austria.md) | `AT` | 2 |
| [Hong Kong](countries/hong-kong.md) | `HK` | 2 |
| [Ireland](countries/ireland.md) | `IE` | 2 |
| [Netherlands](countries/netherlands.md) | `NL` | 2 |
| [Switzerland](countries/switzerland.md) | `CH` | 2 |
| [Belgium](countries/belgium.md) | `BE` | 1 |
| [Czechia](countries/czechia.md) | `CZ` | 1 |
| [Japan](countries/japan.md) | `JP` | 1 |
| [Mexico](countries/mexico.md) | `MX` | 1 |
| [New Zealand](countries/new-zealand.md) | `NZ` | 1 |
| [Portugal](countries/portugal.md) | `PT` | 1 |
| [Singapore](countries/singapore.md) | `SG` | 1 |
| [Slovenia](countries/slovenia.md) | `SI` | 1 |

## Browse by Topic Hub

| Topic | Trackers | Live Hub |
|---|---:|---|
| [Energy & Fuel](topics/energy-fuel.md) | 18 | [Live Fuel Prices, Energy Tariffs & EV Charging Trackers](https://millhousedata.com/energy-fuel/) |
| [Schools & Colleges](topics/schools-colleges.md) | 6 | [Official School Rankings, Exam Scores, Colleges & Salaries](https://millhousedata.com/schools-colleges/) |
| [Flights, Rail & Strikes](topics/flights-trains-strikes.md) | 36 | [Live Flight Delays, Train Status & Strike Trackers](https://millhousedata.com/flights-trains-strikes/) |
| [Weather & Earthquakes](topics/weather-earthquakes.md) | 34 | [Live Earthquakes, Weather Warnings, Floods & Snow Trackers](https://millhousedata.com/weather-earthquakes/) |
| [Recalls & Safety](topics/recalls-safety.md) | 22 | [Product Recalls, Car Safety Defects & Food Hygiene Ratings](https://millhousedata.com/recalls-safety/) |
| [Housing, Money & Crime](topics/housing-money.md) | 25 | [House Prices, Rents, Interest Rates, Bank Complaints & Crime Data](https://millhousedata.com/housing-money/) |
| [Space, Sky & Civic](topics/space-sky.md) | 22 | [Rocket Launches, Aurora Forecast, Asteroids & Civic Calendars](https://millhousedata.com/space-sky/) |

---

## Field Notes Highlights

Many official government portals block automated HTTP clients at the CDN/WAF layer (`403` Akamai/Cloudflare) or disallow `/api/` in `robots.txt` while exposing clean bulk files or alternate APIs elsewhere. Highlights documented in [`GOTCHAS.md`](GOTCHAS.md):

- **US NOAA / NWS / USGS:** `api.weather.gov` and `api.waterdata.usgs.gov` are disallowed in `robots.txt`; use `mapservices.weather.noaa.gov`, `api.water.noaa.gov/nwps/v1/gauges`, and `waterservices.usgs.gov/nwis/iv/`.
- **US FAA & CBP:** `www.faa.gov` and `www.cbp.gov` return `403`; use `nasstatus.faa.gov/api/*` and `bwt.cbp.gov/api/waittimes`.
- **France Ministries:** `data.education.gouv.fr/api/` and `dgal.opendatasoft.com` are disallowed in `robots.txt`; pull the official datasets via `tabular-api.data.gouv.fr` / Parquet Hydra.
- **Canada ECCC & Transport Canada:** `api.weather.gc.ca` disallows `/collections/*/items` (use anonymous AMQPS `dd.weather.gc.ca:5671`); `data.tc.gc.ca` returns `500` (use `opendatatc.tc.canada.ca` CSVs).
- **Rate Limits:** Istat SDMX enforces `5 req/min` per IP; Entur enforces `4 req/min`; Launch Library 2 caps free calls at `15 req/hour`.

---

## Quick-Start Shields.io Badges

All trackers expose a cached Shields.io endpoint (`/badges/<slug>.json`, refreshed every 30 minutes). Full copy-paste gallery in [`BADGES.md`](BADGES.md).

```markdown
[![Millhouse Data Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/network.json)](https://millhousedata.com/api-status/)
```

```markdown
[![Australia Baby Names: Official State Rankings (NSW, QLD & SA)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-baby-names.json)](https://millhousedata.com/australia-baby-names/)
```
```markdown
[![Australia Bushfires Tracker](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/bushfires.json)](https://millhousedata.com/bushfires/)
```
```markdown
[![Australia Energy Plans & Tariffs](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/australia-energy-plans.json)](https://millhousedata.com/australia-energy-plans/)
```

---

Maintained by [Millhouse Data](https://millhousedata.com/) · Contact: `contatti@millhousedata.com` · License: [CC BY 4.0](LICENSE)
