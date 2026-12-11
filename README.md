# OVH Catalog Archive

Un-official archives of OVH catalog data made by GitHub Actions
every hour using [public OVH APIs](https://eu.api.ovh.com/console/?section=%2Forder&branch=v1#get-/order/catalog/public/eco)

## Current Versions

[![Last Update](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fapi.github.com%2Frepos%2Fy8%2Fovh-catalog-archive%2Factions%2Fworkflows%2F161782612%2Fruns%3Fstatus%3Dcompleted%26per_page%3D1&search=%22run_started_at%22%5Cs*%3A%5Cs*%22(%5Cd%7B4%7D)-(%5Cd%7B2%7D)-(%5Cd%7B2%7D)T(%5Cd%7B2%7D)%3A(%5Cd%7B2%7D)(%3F%3A%3A(%5Cd%7B2%7D))%3F(%3F%3A%5C.%5Cd%2B)%3FZ%3F%22&replace=%241-%242-%243%20%40%20%244%3A%245&style=for-the-badge&label=last%20update&labelColor=%23000e9c&color=%23fff)](https://github.com/y8/ovh-catalog-archive/actions/workflows/archive.yml)

<!-- Do not change part below, it will be automatically replaced by GHA -->

<!-- Start status -->
<!-- generated at Fri Dec 11 00:41:46 UTC 2026 -->
| Region | Subsidiary | Dedicated | Eco |
|--------|------------ | --- | --- |
| EUROPE | CZ | [`9992`](metal/CZ.json) (2026-12-09 02:55) | [`9992`](eco/CZ.json) (2026-12-09 02:55) |
| | DE | [`9992`](metal/DE.json) (2026-12-09 02:55) | [`9992`](eco/DE.json) (2026-12-11 00:41) |
| | ES | [`9992`](metal/ES.json) (2026-12-09 02:55) | [`9992`](eco/ES.json) (2026-12-11 00:41) |
| | FI | [`9992`](metal/FI.json) (2026-12-09 02:55) | [`9992`](eco/FI.json) (2026-12-09 02:55) |
| | FR | [`9992`](metal/FR.json) (2026-12-09 02:55) | [`9992`](eco/FR.json) (2026-12-11 00:41) |
| | GB | [`9992`](metal/GB.json) (2026-12-09 02:55) | [`9992`](eco/GB.json) (2026-12-11 00:41) |
| | IE | [`9992`](metal/IE.json) (2026-12-09 02:55) | [`9992`](eco/IE.json) (2026-12-11 00:41) |
| | IT | [`9992`](metal/IT.json) (2026-12-09 02:55) | [`9992`](eco/IT.json) (2026-12-11 00:41) |
| | LT | [`9992`](metal/LT.json) (2026-12-09 02:55) | [`9992`](eco/LT.json) (2026-12-09 02:55) |
| | MA | [`9992`](metal/MA.json) (2026-12-09 02:55) | [`9992`](eco/MA.json) (2026-12-11 00:41) |
| | NL | [`9992`](metal/NL.json) (2026-12-09 02:55) | [`9992`](eco/NL.json) (2026-12-11 00:41) |
| | PL | [`9992`](metal/PL.json) (2026-12-09 02:55) | [`9992`](eco/PL.json) (2026-12-11 00:41) |
| | PT | [`9992`](metal/PT.json) (2026-12-09 02:55) | [`9992`](eco/PT.json) (2026-12-11 00:41) |
| | SN | [`9992`](metal/SN.json) (2026-12-09 02:55) | [`9992`](eco/SN.json) (2026-12-11 00:41) |
| | TN | [`9992`](metal/TN.json) (2026-12-09 02:55) | [`9992`](eco/TN.json) (2026-12-11 00:41) |
| NORTH AMERICA | ASIA | [`9992`](metal/ASIA.json) (2026-12-09 02:55) | [`9992`](eco/ASIA.json) (2026-12-11 00:41) |
| | AU | [`9992`](metal/AU.json) (2026-12-09 02:55) | [`9992`](eco/AU.json) (2026-12-11 00:41) |
| | CA | [`9992`](metal/CA.json) (2026-12-09 02:55) | [`9992`](eco/CA.json) (2026-12-11 00:41) |
| | IN | [`9992`](metal/IN.json) (2026-12-09 02:55) | [`9992`](eco/IN.json) (2026-12-11 00:41) |
| | QC | [`9992`](metal/QC.json) (2026-12-09 02:55) | [`9992`](eco/QC.json) (2026-12-11 00:41) |
| | SG | [`9992`](metal/SG.json) (2026-12-09 02:55) | [`9992`](eco/SG.json) (2026-12-11 00:41) |
| | WE | [`9992`](metal/WE.json) (2026-12-09 02:55) | [`9992`](eco/WE.json) (2026-12-11 00:41) |
| | WS | [`9992`](metal/WS.json) (2026-12-09 02:55) | [`9992`](eco/WS.json) (2026-12-11 00:41) |
| USA | US | [`9992`](metal/US.json) (2026-12-09 02:55) | [`9992`](eco/US.json) (2026-12-09 02:55) |
<!-- End status -->

## Regions

| Region        | API                           | Subsidiaries                                   |
| ------------- | ----------------------------- | ---------------------------------------------- |
| Europe        | <https://eu.api.ovh.com>      | `CZ DE ES FI FR GB IE IT LT MA NL PL PT SN TN` |
| North America | <https://ca.api.ovh.com>      | `ASIA AU CA IN QC SG WE WS`                    |
| US            | <https://api.us.ovhcloud.com> | `US`                                           |

## Catalogs

| Catalog | URL |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Eco (Kimsufi, So you Start, Rise) | [`/order/catalog/public/eco?ovhSubsidiary=`](https://eu.api.ovh.com/console/?section=%2Forder&branch=v1#get-/order/catalog/public/eco)                            |
| Dedicated Servers                 | [`/order/catalog/public/baremetalServers?ovhSubsidiary=`](https://eu.api.ovh.com/console/?section=%2Forder&branch=v1#get-/order/catalog/public/baremetalServers)  |

## License

MIT License

See: [LICENSE](LICENSE.md)
