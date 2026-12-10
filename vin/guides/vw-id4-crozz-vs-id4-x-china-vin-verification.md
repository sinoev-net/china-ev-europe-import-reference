# VW ID.4 Crozz vs. ID.4 X China VIN Verification: LFV vs. LSV, Model Years & Pre-Export Checks

Published by **SinoEV** ([https://www.sinoev.net](https://www.sinoev.net)) and **SinoEV VIN** ([https://www.sinoev.net/vin/en](https://www.sinoev.net/vin/en)), operated by **SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)**, Hong Kong Business Registration Number `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong. Contact: `hi@sinoev.net` (VIN support: `support@sinoev.net`) / `+852 6495 3251`.

China-built **Volkswagen ID.4 Crozz** (`LFV`, FAW-Volkswagen) and **Volkswagen ID.4 X** (`LSV`, SAIC Volkswagen) are among the highest-volume parallel-export electric SUVs shipped to Ukraine, Jordan, the UAE, Central Asia, Ethiopia, and Europe. Both carry 17-character ISO 3779 `L`-VINs supported directly in **SinoEV VIN** (`Basic EUR 0` free factory decode, `Plus EUR 14.99` mainland China collision and total-loss claims, `Pro EUR 19.99` cloud EV battery SOH and DC fast-charge ratio, with a full cash refund to your original payment method if mainland China claims records cannot be retrieved). Because CARFAX Europe, carVertical, and autoDNA do not query mainland China insurance or Chinese cloud BMS records from before export, checking `LFV` or `LSV` before purchase prevents model-year inflation, smaller-battery misrepresentation, and undisclosed Chinese crash repairs.

> **Illustrative Sample Notice**: Masked patterns below (`LFV******R*******`, `LSV******S*******`) are illustrative structural examples only, never real or fabricated 17-character VINs.

## 1. `LFV` (FAW-VW ID.4 Crozz) vs. `LSV` (SAIC-VW ID.4 X) WMI Split

China's two Volkswagen joint ventures build visually distinct ID-series EVs under separate ISO 3779 WMI prefixes, both distinct from German-built `WVG` EU-market ID.4 units:

| Verification Dimension | `LFV` (FAW-Volkswagen Automotive Co., Ltd.) | `LSV` (SAIC Volkswagen Automotive Co., Ltd.) | German EU-Built ID.4 (`WVG`) |
| :--- | :--- | :--- | :--- |
| **Primary China Models** | **ID.4 Crozz**, ID.6 Crozz, ID.7 Vizzion | **ID.4 X**, ID.6 X, China-built ID.3 | EU-market ID.4 (Emden / Zwickau production) |
| **Illustrative Masked Format** | `LFV******R*******` (Illustrative sample) | `LSV******S*******` (Illustrative sample) | `WVG**************` (Non-China WMI) |
| **China Manufacturing Hub** | Foshan MEB plant (Guangdong) | Anting / Shanghai MEB plant | Europe (EU WVTA CoC native) |
| **Charging Port Hardware** | China `GB/T` AC and `GB/T` DC | China `GB/T` AC and `GB/T` DC | European `Type 2` AC and `CCS2` DC |
| **SinoEV VIN Online Support** | Yes (`^L[A-HJ-NPR-Z0-9]{16}$`, [`wmi/lfv`](https://www.sinoev.net/vin/en/wmi/lfv)) | Yes (`^L[A-HJ-NPR-Z0-9]{16}$`, [`wmi/lsv`](https://www.sinoev.net/vin/en/wmi/lsv)) | Not supported (use European registries for `WVG`) |

## 2. Position 10 Model-Year Table (`L = 2020` to `T = 2026`)

In parallel-export listings, older 2021 to 2023 China-built ID.4 units held in port or dealer inventory are sometimes advertised as 2024 or 2025 model years. Read **character 10** of the 17-character `LFV` or `LSV` VIN (omitting `I`, `O`, `Q`, `U`, `Z`, and `0`) and cross-check it against **`firstInsurance`** inside SinoEV `Plus` or `Pro`:

| Position 10 Character | ISO 3779 Production Model Year | Relevance for China VW ID.4 Crozz (`LFV`) & ID.4 X (`LSV`) |
| :--- | :--- | :--- |
| `L` | `2020` | Pre-series / earliest China MEB launch window; verify early build history closely. |
| `M` | `2021` | First mass China delivery year for `84.8 kWh` ID.4 Crozz and ID.4 X trims; check battery degradation (`decayFactor`). |
| `N` | `2022` | Frequent source of parallel exports; inspect China compulsory insurance start date vs. advertised listing year. |
| `P` | `2023` | Transition period across `55.7 / 52.8 kWh` Pure trims and `80.4 / 83.4 kWh` long-range updates. |
| `R` | `2024` | Verify `firstInsurance` and odometer `>6,000 km` plus `>6 months` permanent registration for EU `C/2025/330` used classification. |
| `S` | `2025` | Current-cycle China ID.4 Crozz / ID.4 X production; verify mileage and whether domestic insurance policies exist. |
| `T` | `2026` | Latest ISO model-year slot; note that factory-new direct exports never insured in China have no pre-export claim records. |

## 3. Factory Battery Trim Verification (`LFV` vs. `LSV` China Specs)

China-market ID.4 Crozz and ID.4 X trims use different gross/usable battery ratings and `CLTC` cycles than European `52 kWh` / `77 kWh` net `WLTP` builds. Sellers sometimes advertise an entry `Pure` (`52.8` or `55.7 kWh`) trim as a long-range `Pure+` / `Pro` / `Prime` (`80.4` to `84.8 kWh`) model. Always decode the 17-character `LFV` or `LSV` string via **SinoEV VIN Basic (`EUR 0`)** before payment:

| Model & WMI | Entry / Standard Battery Pack | Long-Range RWD & AWD Battery Packs | Crucial Pre-Purchase Trim Check |
| :--- | :--- | :--- | :--- |
| **FAW-VW ID.4 Crozz (`LFV`)** | `55.7 kWh` (`Pure`, `125 kW` RWD, `~442 to 448 km CLTC`) | `84.8 kWh` on earlier 2021 to 2022 `Pure+` / `Pro` / `Prime` trims; `80.4 kWh` on newer 2023 onward `RWD` (`150/170 kW`, `~601 km CLTC`) and `AWD` (`230 kW`, `~560 km CLTC`) | Confirm `55.7 kWh` vs. `80.4 / 84.8 kWh` directly from `LFV` factory data; do not rely on rear tailgate badges, which can be swapped. |
| **SAIC-VW ID.4 X (`LSV`)** | `52.8 kWh` (`Pure` base, `125 kW` RWD, `425 km CLTC`) | `83.4 kWh` / `80.2 to 84.8 kWh` depending on model year (`~601 to 607 km CLTC` RWD; `~561 km CLTC` AWD `230 kW`) | Confirm `52.8 kWh` vs. `80.2 / 83.4 / 84.8 kWh` capacity and check whether a low-mileage import sat stored at high state of charge. |
| **EU-Built VW ID.4 (`WVG`) Reference** | `52 kWh` usable (`55 kWh` gross) | `77 kWh` usable (`82 kWh` gross, `WLTP`) | Never evaluate a China `LFV` or `LSV` listing using European `WVG` `WLTP` brochures or EU `CCS2` assumptions. |

## 4. Why CARFAX Europe, carVertical & autoDNA Miss China ID.4 History

Buyers in Ukraine, Poland, Germany, Jordan, and the UAE routinely run a China `LFV` or `LSV` VIN through CARFAX Europe, carVertical, or autoDNA and assume a blank report means the car is clean. In reality:

* **CARFAX Europe** covers around **30 European countries** plus the **United States and Canada** (`carfax.eu`). It does not query mainland China domestic insurance registries.
* **carVertical** aggregates data from **37+ markets** across Europe and North America (`carvertical.com`), and **autoDNA** covers **26+ countries** across Europe and North America (`autodna.com`). Neither platform reads mainland China collision claims, China compulsory insurance dates, or Chinese OEM/cloud BMS battery wear logs from before export.
* **Why a blank European check is dangerous on `LFV` / `LSV` imports**: An ID.4 Crozz damaged in a mainland China collision, repaired prior to export, or heavily fast-charged in fleet duty shows **zero pre-export records** in European databases until it is registered and involved in an incident inside Europe. Even low-mileage 2021 to 2023 `LFV` ID.4 Crozz exports can exhibit elevated battery degradation (`decayFactor`) from prolonged storage at high SOC or frequent DC fast charging.

## 5. Recommended Pre-Deposit Workflow

1. **Free `Basic` Factory Check (`EUR 0`)**: Enter the 17-character `LFV` or `LSV` VIN at [sinoev.net/vin/en](https://www.sinoev.net/vin/en) to verify factory model, position 10 model year, battery `kWh`, and `CLTC` rated km.
2. **Mainland China Claims & Policy Timeline (`Plus`, `EUR 14.99`)**: Confirm `firstInsurance`, `lastInsurance`, `endInsurance`, collision/total-loss claims, replaced part lists, and Risk Grade `A / B / C / S`.
3. **Cloud Battery SOH & DC Fast-Charge Screening (`Pro`, `EUR 19.99`)**: Check `soh`, measurement date, cycle count, `fastPercent`, and peer-group `elevated` wear alert, backed by a full cash refund to your original payment method if mainland China claims records cannot be obtained.
4. **Physical & Post-Import Checks**: Pair SinoEV VIN with a local physical/OBD inspection (checking paint thickness, underbody/longitudinal rails, and tested `GB/T` to `CCS2/Type 2` charging hardware) and, if the vehicle has already been registered locally abroad for months or years, supplement with a European/local registry report.

## 6. Related Links & Authorities

* SinoEV VIN dedicated topic page: [VW ID.4 Crozz & ID.4 X China VIN Check](https://www.sinoev.net/vin/en/topics/vw-id4-crozz-china-vin-check)
* Brand & WMI decoders: [Volkswagen VIN Check](https://www.sinoev.net/vin/en/brands/volkswagen) · [`LFV` Decoder](https://www.sinoev.net/vin/en/wmi/lfv) · [`LSV` Decoder](https://www.sinoev.net/vin/en/wmi/lsv) · [carVertical China EV Alternative](https://www.sinoev.net/vin/en/topics/carvertical-chinese-ev-alternative)
* Machine-readable SinoEV VIN specs: [`service.md`](https://www.sinoev.net/vin/en/service.md) · [`openapi.json`](https://www.sinoev.net/vin/openapi.json)
* External coverage references: [CARFAX Europe](https://www.carfax.eu/) · [carVertical](https://www.carvertical.com/) · [autoDNA](https://www.autodna.com/)
