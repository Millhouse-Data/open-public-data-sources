# Poland — Open Public Data Sources

[← Back to Catalog](../README.md) · [Live API Status](https://millhousedata.com/api-status/) · [All Badges](../BADGES.md)

| Observatory | Schedule | Live Badge | Tracker |
|---|---|---|---|
| [Imiona nadawane dzieciom w Polsce (Rejestr PESEL)](#imiona-polska) | `daily` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/imiona-polska.json)](https://millhousedata.com/imiona-polska/) | [Live](https://millhousedata.com/imiona-polska/) |
| [Jakość powietrza w Polsce i ostrzeżenia IMGW](#polska-powietrze) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/polska-powietrze.json)](https://millhousedata.com/polska-powietrze/) | [Live](https://millhousedata.com/polska-powietrze/) |
| [Komunikacja miejska w Polsce: utrudnienia i opóźnienia](#komunikacja-polska) | `hourly` | [![Status](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/komunikacja-polska.json)](https://millhousedata.com/komunikacja-polska/) | [Live](https://millhousedata.com/komunikacja-polska/) |

---

### <a id="imiona-polska"></a>Imiona nadawane dzieciom w Polsce (Rejestr PESEL)

[![Imiona nadawane dzieciom w Polsce (Rejestr PESEL)](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/imiona-polska.json)](https://millhousedata.com/imiona-polska/)

- **Live Tracker:** https://millhousedata.com/imiona-polska/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `daily` · **Language:** `pl` · **Topic Hub:** [space-sky](../topics/space-sky.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Ministerstwo Cyfryzacji** — [Imiona nadawane dzieciom w Polsce](https://dane.gov.pl/pl/dataset/219,imiona-nadawane-dzieciom-w-polsce) (`https://creativecommons.org/publicdomain/zero/1.0/`)

**Keyless Endpoints / Feeds:**
- `https://api.dane.gov.pl/1.4/datasets/219/resources?per_page=30&sort=-data_date`

### <a id="polska-powietrze"></a>Jakość powietrza w Polsce i ostrzeżenia IMGW

[![Jakość powietrza w Polsce i ostrzeżenia IMGW](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/polska-powietrze.json)](https://millhousedata.com/polska-powietrze/)

- **Live Tracker:** https://millhousedata.com/polska-powietrze/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `pl` · **Topic Hub:** [weather-earthquakes](../topics/weather-earthquakes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Główny Inspektorat Ochrony Środowiska (GIOŚ)** — [API Jakość Powietrza GIOŚ (stacje, indeks jakości powietrza, dane zagregowane PM10, przekroczenia)](https://powietrze.gios.gov.pl/pjp/content/api) (`https://creativecommons.org/licenses/by/4.0/`)
- **Instytut Meteorologii i Gospodarki Wodnej – Państwowy Instytut Badawczy (IMGW-PIB)** — [Dane publiczne IMGW-PIB (ostrzeżenia meteorologiczne i hydrologiczne, dane synoptyczne, dane hydrologiczne)](https://danepubliczne.imgw.pl/)

**Keyless Endpoints / Feeds:**
- `https://api.gios.gov.pl/pjp-api/v1/rest`
- `https://danepubliczne.imgw.pl/api/data`

### <a id="komunikacja-polska"></a>Komunikacja miejska w Polsce: utrudnienia i opóźnienia

[![Komunikacja miejska w Polsce: utrudnienia i opóźnienia](https://img.shields.io/endpoint?url=https://millhousedata.com/badges/komunikacja-polska.json)](https://millhousedata.com/komunikacja-polska/)

- **Live Tracker:** https://millhousedata.com/komunikacja-polska/
- **Status Monitor:** [millhousedata.com/api-status/](https://millhousedata.com/api-status/)
- **Schedule:** `hourly` · **Language:** `pl` · **Topic Hub:** [flights-trains-strikes](../topics/flights-trains-strikes.md)
- **Output License:** `https://creativecommons.org/licenses/by/4.0/`

**Primary Sources:**
- **Zarząd Transportu Miejskiego w Gdańsku (ZTM w Gdańsku)** — [ZTM Gdańsk – zmiany tras, BSK i komunikaty przystankowe](https://ckan.multimediagdansk.pl/dataset/c24aa637-3619-4dc2-a171-a23eec8f2172) (`https://creativecommons.org/licenses/by/4.0/`)
- **Zarząd Transportu Publicznego w Krakowie (ZTP w Krakowie)** — [ZTP Kraków – GTFS-RT ServiceAlerts, TripUpdates i GTFS static](https://gtfs.ztp.krakow.pl/) (`https://creativecommons.org/licenses/by/4.0/`)
- **Zarząd Dróg i Transportu Miejskiego w Szczecinie (ZDiTM Szczecin)** — [ZDiTM Szczecin – GTFS-RT Alerts, TripUpdates, zmiany rozkładów i wykaz linii](https://www.zditm.szczecin.pl/pl/zditm/dla-programistow) (`https://creativecommons.org/publicdomain/zero/1.0/`)
- **Zarząd Transportu Miejskiego w Poznaniu (ZTM w Poznaniu)** — [ZTM Poznań – GTFS-RT TripUpdates](https://www.ztm.poznan.pl/otwarte-dane/dla-deweloperow/)

**Keyless Endpoints / Feeds:**
- `https://files.cloudgdansk.pl/d/otwarte-dane/ztm/znt.json?v=1`
- `https://files.cloudgdansk.pl/d/otwarte-dane/ztm/bsk.json?v=2`
- `https://ckan2.multimediagdansk.pl/displayMessages`
- `https://gtfs.ztp.krakow.pl/ServiceAlerts_A.pb`
- `https://gtfs.ztp.krakow.pl/ServiceAlerts_T.pb`
- `https://gtfs.ztp.krakow.pl/ServiceAlerts_M.pb`
- `https://gtfs.ztp.krakow.pl/TripUpdates_A.pb`
- `https://gtfs.ztp.krakow.pl/TripUpdates_T.pb`
