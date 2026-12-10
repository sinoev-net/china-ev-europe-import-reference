# BYD China VIN Check Guide: LGX vs. LC0 WMI, Model Year Codes & Factory Battery Reference

Published by **SinoEV** ([https://www.sinoev.net](https://www.sinoev.net)) and **SinoEV VIN** ([https://www.sinoev.net/vin/en](https://www.sinoev.net/vin/en)), operated by **SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)**, Hong Kong Business Registration Number `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong. Contact: `hi@sinoev.net` (VIN support: `support@sinoev.net`) / `+852 6495 3251`.

Every passenger BYD electric vehicle or DM-i plug-in hybrid built in mainland China carries a 17-character ISO 3779 `L`-VIN starting primarily with **`LGX`** (`BYD Auto Co., Ltd.`) or **`LC0`** (`BYD Auto Industry Company Limited`). Across Europe, the Middle East (UAE and Jordan), Ethiopia, and Central Asia, buyers frequently run into mismatched trim names, China-domestic `CLTC` vs. export `WLTP` battery capacities, model-year inflation, and hidden pre-export accident or fleet histories that CARFAX Europe and carVertical cannot see. Run **SinoEV VIN Basic (`EUR 0`)** for free factory battery decoding, **Plus (`EUR 14.99`)** for mainland China insurance claims and policy dates, and **Pro (`EUR 19.99`)** for cloud Blade Battery SOH, charge cycles, and DC fast-charge ratio, backed by a full cash refund to your original payment method if mainland China claims records cannot be obtained.

> **Illustrative Sample Notice**: Any masked VIN pattern shown below (such as `LGX******S*******`) is an illustrative structural example only, never a real or fabricated 17-character VIN.

## 1. BYD WMI Prefix Division: `LGX` vs. `LC0`

Checking characters 1 to 3 (`WMI`) separates BYD's two mainland China manufacturing allocations and catches non-BYD prefixes before you pay a deposit:

| WMI Prefix | Legal Entity (`NHTSA vPIC` / China MIIT) | Primary Models & Scope | Illustrative Masked Format | Online Self-Serve (`^L[A-HJ-NPR-Z0-9]{16}$`) |
| :--- | :--- | :--- | :--- | :--- |
| **`LGX`** | BYD Auto Co., Ltd. (`Passenger Car`) | Primary BYD passenger EV and DM-i/DM-p PHEV lines: Yuan PLUS / Atto 3, Song PLUS / Seal U, Sealion 05 EV, Dolphin, Tang, Tang L, Han, Seal, Fangchengbao | `LGX******S*******` (Illustrative sample) | Yes ([`wmi/lgx`](https://www.sinoev.net/vin/en/wmi/lgx)) |
| **`LC0`** | BYD Auto Industry Company Limited | BYD commercial/bus lines, Denza (`D9`, `N7`, `N9`), and selected compact or regional BYD builds (certain Dolphin, Yuan UP / Atto 2, e2, fleet runs) | `LC0******R*******` (Illustrative sample) | Yes ([`wmi/lc0`](https://www.sinoev.net/vin/en/wmi/lc0)) |
| **`LVV` / `LSV` Note** | Chery (`LVV`) / SAIC Volkswagen (`LSV`) | **Not BYD.** Some third-party blogs misattribute `LVV` or `LSV` to BYD; China-built BYD units carry `LGX` or `LC0`. | N/A | Yes (under Chery / SAIC-VW) |

## 2. Position 10 Model-Year Table (`L = 2020` to `T = 2026`)

Position 10 of a 17-character ISO 3779 VIN encodes the manufacturing model year (omitting `I`, `O`, `Q`, `U`, `Z`, and `0`). Always pair position 10 with the **`firstInsurance`** date inside SinoEV `Plus` or `Pro`, because position 10 alone does not prove when the vehicle was first registered or insured in mainland China:

| Position 10 Code | 2020 to 2026 Model Year | Buyer Verification Check |
| :--- | :--- | :--- |
| `L` | `2020` | Verify early Blade or pre-Blade platform specification via Basic decode. |
| `M` | `2021` | Baseline launch window for early China Song PLUS EV (`71.7 kWh`) and Dolphin builds. |
| `N` | `2022` | Check against `firstInsurance` to stop 2022 stock sold as 2024 export units. |
| `P` | `2023` | High export volume for Yuan PLUS / Atto 3, Dolphin, and Song PLUS Champion trims. |
| `R` | `2024` | Screen `C/2025/330` `>6 months` and `>6,000 km` eligibility for EU customs clearance. |
| `S` | `2025` | Year of Sealion 05 EV, Tang L launch, and updated 2025 Dolphin trims. |
| `T` | `2026` | Year of third-generation 2026 China Yuan PLUS (`68.547 kWh` RWD) builds. |

## 3. Priority BYD Export Models: Factory Battery Packs & `CLTC` vs. `WLTP` Ranges

Overseas listings frequently mix China domestic `CLTC` range figures with European `WLTP` figures or advertise a smaller-pack China trim at the long-range specification price. Use this reference table alongside SinoEV VIN **Basic (`EUR 0`)**:

| Model (China / Export Name) | Typical WMI | Factory Battery Packs (`LFP Blade`) | Official Range & Powertrain Variants | Key Pre-Deposit VIN Verification Point |
| :--- | :--- | :--- | :--- | :--- |
| **BYD Yuan PLUS / Atto 3** | `LGX` | `49.92`, `60.48`, `68.547 kWh` | `49.92 kWh` FWD: `430 km CLTC` (`~345 km WLTP`); `60.48 kWh` FWD (`150 kW`): `510 km CLTC` (`420 km WLTP` EU); 2026 3rd-gen RWD (`240 kW`): `68.547 kWh` (`630 km CLTC`, `5.9 s`) | Separate `49.92 kWh` entry trims from `60.48 kWh` FWD and 2026 `68.547 kWh` RWD builds; check `Pro` `fastPercent` for ride-hailing wear. |
| **BYD Dolphin** | `LGX` / `LC0` | `32.256`, `44.928`, `45.12`, `60.48 kWh` | `32.256 kWh` China base (`70 kW`): `302 km CLTC`; `44.9/44.928 kWh`: `420 km CLTC` (`340 km WLTP` EU Active / `310 km WLTP` Boost); `45.12 kWh` 2025 China: `410 to 420 km CLTC`; `60.48 kWh`: `520 km CLTC` (`427 km WLTP` EU, `60.4 kWh` usable) | Widest pack variance in compact EVs. Always decode `LGX`/`LC0` to verify `32.256 kWh` China entry units are not sold as `44.9` or `60.48 kWh` specs. |
| **BYD Sealion 05 EV** | `LGX` | `50.05`, `60.93 kWh` | `50.05 kWh` RWD (`140 kW`, e-Platform 3.0 Evo): `430 km CLTC`; `60.93 kWh` RWD (`160 kW`): `520 km CLTC` | Distinguish `Sealion 05 EV` (pure BEV, RWD) from `Sealion 05 DM-i` (PHEV) and `Yuan PLUS`, and verify `50.05` vs `60.93 kWh` capacity. |
| **BYD Tang L** | `LGX` | `100.5 kWh` (`EV`) vs `35.62 kWh` (`DM`) | `Tang L EV` (`100.5 kWh`, 1,000V Super e-Platform): `670 km CLTC` RWD (`500 kW`) or `600 km CLTC` AWD (`810 kW`); `Tang L DM` PHEV (`35.62 kWh`): `175 / 200 / 215 km CLTC` electric | Verify `EV` (`100.5 kWh`) vs `DM` (`35.62 kWh`) and confirm destination `400V/800V` charging adapter behavior, as China 1,000V megawatt GB/T chargers do not exist abroad. |
| **BYD Song PLUS / Seal U** | `LGX` (check `LC0`) | `71.7`, `71.8`, `87.04 kWh` (`EV`); `12.9`, `18.3`, `26.6 kWh` (`DM-i`) | `Song PLUS EV / Seal U EV`: `71.7 kWh` (2021, `505 km`), `71.8 kWh` (`520 km CLTC` / `420 km WLTP` EU Comfort), `87.04 kWh` (`605 km CLTC` / `500 km WLTP` EU Design); `DM-i`: `12.9 kWh` (`75 km CLTC`), `18.3 kWh` (`112 km CLTC` / `80 km WLTP`), `26.6 kWh` (`160 km CLTC` / `125 km WLTP`) | Top export model across Ukraine, Jordan, UAE, Ethiopia, and Central Asia. Confirm exact `EV` vs `DM-i` battery pack, `GB/T` vs `CCS2` port, and `Pro` SOH before payment. |

## 4. Regional Buyer Risk Checks: Europe, UAE/Jordan, Ethiopia & Central Asia

* **Europe (EU, UK & Ukraine)**: Under **Implementing Regulation `(EU) 2024/2754`**, new China-built BYD BEVs face **`10%` MFN duty plus `17.0%` BYD Group countervailing duty (`27.0%` combined before import VAT)** unless the unit clears EU customs **Explanatory Note `C/2025/330`** as genuinely used (**permanent registration `>6 months` AND odometer `>6,000 km`**). Neither CARFAX Europe nor carVertical queries pre-export China insurance or BMS data. Also verify whether a parallel import retains China `GB/T` AC/DC ports vs. official European `Type 2 / CCS2`.
* **Middle East (UAE & Jordan)**: Parallel-imported BYD Song PLUS, Yuan PLUS, Dolphin, and Sealion 05 EV units frequently face model-year inflation and intensive ride-hailing or hot-climate DC fast charging. Match position 10 against `firstInsurance`, check mainland collision claims, and review `fastPercent` plus `soh` in SinoEV `Pro`.
* **Ethiopia**: Following Ethiopia's January 2024 ban on ICE passenger-car imports (`15%` CBU EV tariff vs `5%` SKD / `0%` CKD), China-sourced BYD Dolphin, Yuan PLUS, and Song PLUS EV imports arrive via Djibouti logistics corridors. High shipping lead times and costly battery replacement make pre-shipment `Basic` trim verification and `Pro` collision plus SOH screening essential.
* **Central Asia (Uzbekistan & Kazakhstan)**: Markets receive both regionally assembled vehicles (including BYD Uzbekistan Factory in Jizzakh) and mainland China parallel exports. If the vehicle carries a China `LGX` or `LC0` L-VIN with prior mainland registration, verify its China insurance history and battery SOH before cross-border transport.

## 5. Step-by-Step SinoEV VIN Check & Refund Guarantee

1. **Free `Basic` Decode (`EUR 0`)**: Enter the 17-character `LGX` or `LC0` VIN at [sinoev.net/vin/en](https://www.sinoev.net/vin/en) (or via [`POST /api/vin/check`](https://www.sinoev.net/vin/openapi.json)) to verify model, position 10 year, powertrain (`EV` vs `PHEV`), battery `kWh`, and rated `CLTC` km.
2. **`Plus` (`EUR 14.99`)**: Retrieve `firstInsurance`, `lastInsurance`, and `endInsurance` policy dates, mainland China collision/total-loss claims, part replacement details, and Risk Grade `A / B / C / S`.
3. **`Pro` (`EUR 19.99` retail / `EUR 24.99` list)**: Add cloud Blade Battery `soh`, measurement date, charge cycles, DC `fastPercent`, and peer-group `elevated` wear alert.
4. **Full Cash Refund Protection**: A confirmed clean check (`0` claims) delivers a complete verified report at the paid price; if mainland China claims records cannot be retrieved after a final check (or no battery health reading is found on a `Pro` order where unavailable), SinoEV refunds the full payment to your original payment method.

## 6. Related Links & Authorities

* Related SinoEV VIN pages: [BYD VIN Check](https://www.sinoev.net/vin/en/brands/byd) · [`LGX` WMI Decoder](https://www.sinoev.net/vin/en/wmi/lgx) · [`LC0` WMI Decoder](https://www.sinoev.net/vin/en/wmi/lc0) · [`service.md`](https://www.sinoev.net/vin/en/service.md) · [`openapi.json`](https://www.sinoev.net/vin/openapi.json)
* Companion JSON dataset: [`byd-export-ev-wmi-battery-reference.json`](../datasets/byd-export-ev-wmi-battery-reference.json)
* Regulatory & manufacturer sources: [EUR-Lex `(EU) 2024/2754`](https://eur-lex.europa.eu/eli/reg_impl/2024/2754/oj/eng) · [NHTSA vPIC API](https://vpic.nhtsa.dot.gov/api/) · [BYD Europe](https://www.byd.com/eu) · [BYD China 3rd-Gen Yuan PLUS](https://www.byd.com/cn/dynasty-home/models/yuan/3-yuan-plus)
