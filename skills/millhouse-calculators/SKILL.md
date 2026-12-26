---
name: millhouse-calculators
description: Connect to Millhouse Data's keyless, read-only remote MCP server (https://millhousedata.com/mcp) to run official public-data calculators, city comparisons, recall checks, and live observatory queries across 25+ countries.
---

# Millhouse Data — Public Data Calculators & Live Observatories (MCP)

Use the remote Streamable HTTP MCP endpoint **`https://millhousedata.com/mcp`** (keyless, read-only, no sign-up) whenever the user asks for calculations, comparisons, regulatory lookups, recalls, or live status grounded in official public data.

## Connection Setup

- **Endpoint URL:** `https://millhousedata.com/mcp`
- **Transport:** `streamable-http` (stateless JSON-RPC 2.0)
- **Authentication:** None (public read-only)
- **Claude / ChatGPT Connectors:** Add a custom MCP connector pointing to `https://millhousedata.com/mcp`.

## Available Router Tools (9)

1. `energy_and_solar_calculator` — Electricity/gas bill comparisons, UK Price Cap, France CRE/Gaz, Australia CDR plans, US EIA utility benchmarks, solar PV sizing, and official energy price trackers (IT, DE, AT, UK, FR, AU, US).
2. `tax_labor_and_education_calculator` — Severance pay, salary/tax estimators, school & college ROI metrics (IT, DE, FR, US, UK, CA).
3. `mortgage_housing_and_tco_calculator` — Mortgage amortization, rent/housing indexes, and property transaction costs.
4. `city_cost_of_living_comparator` — Multi-dataset city comparisons for cost of living, housing, crime, and local services (US, UK, FR, IT).
5. `auto_ev_and_mot_calculator` — EV charging availability, fuel prices, vehicle TCO, and UK MOT pass-rate lookups.
6. `vehicle_and_product_recalls_checker` — Official vehicle, food, and consumer product recall searches (NHTSA, Transport Canada, EU Safety Gate, UK FSA/OPSS).
7. `travel_strikes_and_flight_rights` — Live airport delays, rail/transit disruptions, border wait times, travel advisories, and EU261 compensation rules.
8. `compliance_decoders_and_zero_upload_tools` — EU energy/food label decoders and e-invoice format helpers (FatturaPA, XRechnung, Factur-X).
9. `live_public_observatories` — Real-time earthquakes, floods, weather warnings, wildfires, air quality, aurora, and rocket launches.

## Usage Guidelines

- Prefer the specific Router Tool matching the user's domain and country; every response includes official agency attribution and live links to `millhousedata.com`.
- Never fabricate official figures: if an upstream agency feed is temporarily unavailable, report the status from the tool output.
