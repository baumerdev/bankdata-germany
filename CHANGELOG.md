# Changelog

## Unreleased

* Removed generated API docs website (GitHub Pages); README on GitHub and npm is the documentation
* Upgraded dependencies (security fixes)

## 2026-11-10 [v2.2603.0]

* Additionally includes data valid from 2026-12-07, removes data valid before 2026-09-07
* Upgraded dependencies (npm audit fix)

## 2026-08-08 [v2.2602.0]

* Additionally includes data valid from 2026-09-07, removes data valid before 2026-06-08
* Fix: `bankDataByBIC` is now available in the browser bundle
* Fix: `bankDataByBLZ` no longer throws on `null`/`undefined` input
* Fix: invalid `date` parameters return `null` instead of falling back to current data
* Faster lookups (cached data set and BIC map)

## 2026-05-13 [v2.2601.0]

* License change from AGPL-3.0-only to MIT OR MPL-2.0 (same dual-license as ibantools-germany)
* Dev: Switched from ESLint/Prettier to Biome
* Dev: Updated build and test toolchain

## 2026-02-09 [v1.2600.0]

* Additionally includes data valid from 2026-03-09, removes data valid before 2025-12-08

## 2025-11-11 [v1.2503.0]

* Additionally includes data valid from 2025-12-08, removes data valid before 2025-09-08

## 2025-08-30 [v1.2502.0]

* Additionally includes data valid from 2025-09-08, removes data valid before 2025-06-09
* Upgraded dependencies

## 2025-05-20 [v1.2501.0]

* Additionally includes data valid from 2025-06-09, removes data valid before 2025-03-03

## 2025-02-09 [v1.2500.0]

* Additionally includes data valid from 2025-03-03, removes data valid before 2024-12-09

## 2024-11-21 [v1.2403.1]

* Add missing main entry point to package.json

## 2024-11-20 [v1.2403.0]

* Additionally includes data valid from 2024-12-09, removes data valid before 2024-09-09
* Upgraded dependencies
* Fixed package.json syntax
* Added Node 22 to pipeline, dropped Node 16 pipeline

## 2024-08-11 [v1.2402.0]

* Additionally includes data valid from 2024-09-09, removes data valid before 2024-06-03

## 2024-05-20 [v1.2401.0]

* Additionally includes data valid from 2024-06-03, removes data valid before 2024-03-04

## 2024-02-17 [v1.2400.0]

* Additionally includes data valid from 2024-03-04, removes data valid before 2023-12-04

## 2024-01-30 [v1.2303.1]

* Update package.json exports for TypeScript >4.7 ; [#1](https://github.com/baumerdev/bankdata-germany/pull/1)
* Add method for retrieving data by BIC ; [#2](https://github.com/baumerdev/bankdata-germany/pull/2)

## 2023-11-14 [v1.2303.0]

* Additionally includes data valid from 2023-12-04, removes data valid before 2023-09-04

## 2023-08-23 [v1.2302.0]

* Additionally includes data valid from 2023-09-04, removes data valid before 2023-06-05

## 2023-05-14 [v1.2301.0]

* Additionally includes data valid from 2023-06-05, removes data valid before 2023-03-06

## 2023-05-14 [v1.2300.1]

* Upgrade dependencies, including yaml, see CVE-2023-2251

## 2023-02-23 [v1.2300.0]

* Additionally includes data valid from 2023-03-06, removes data valid before 2022-12-05

## 2023-02-23 [v1.2201.2]

* Upgrade dependencies, including http-cache-semantics, see CVE-2022-25881 and cacheable-request, see GHSA-8x6c-cv3v-vp6g

## 2023-01-20 [v1.2201.1]

* Fix failing test for current/next BLZs
* Upgrade dependencies, including json5, see CVE-2022-46175

## 2022-11-24 [v1.2201.0]

* Additionally includes data valid from 2022-12-05

## 2022-10-26 [v1.2200.0]

* First release
