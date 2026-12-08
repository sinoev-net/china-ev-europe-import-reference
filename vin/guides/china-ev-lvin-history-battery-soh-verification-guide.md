# China EV & PHEV L-VIN Verification Guide: WMI Lookup, Mainland Claims & Battery SOH

Published by **SinoEV** ([https://www.sinoev.net](https://www.sinoev.net)) and **SinoEV VIN** ([https://www.sinoev.net/vin/en](https://www.sinoev.net/vin/en)), operated by **SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)**, Hong Kong Business Registration Number `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong. Contact: `hi@sinoev.net` / `+852 6495 3251`.

Most China-built electric and plug-in hybrid passenger cars carry a 17-character ISO 3779 VIN starting with `L` (`^L[A-HJ-NPR-Z0-9]{16}$`, supplemented by China `H`-prefix WMIs such as `HXM`, `HLX`, and `HJN` for newer independent EV factories), while CARFAX Europe (`~30` European countries plus US/CA) and autoDNA (`26+` European countries plus North America) do not query mainland China domestic insurance records from before export. Run **SinoEV VIN Basic** (`EUR 0`, free) to decode factory battery capacity and rated range, **Plus** (`EUR 14.99`) to check participating mainland China collision and total-loss claims, and **Pro** (`EUR 19.99` retail / `EUR 24.99` list) for battery State of Health (SOH), cycle count, and DC fast-charge ratio, backed by a full automatic refund if no claims records are retrieved.

## 1. 17-Character China L-VIN Structure Under ISO 3779

Under ISO 3779, valid passenger-car VINs use 17 alphanumeric characters excluding `I`, `O`, and `Q` to prevent misreading against `1` and `0`. Online checks at [sinoev.net/vin/en](https://www.sinoev.net/vin/en) enforce `^L[A-HJ-NPR-Z0-9]{16}$` and reject published example identifiers so real lookups only run on buyer-supplied chassis numbers.

| Position | ISO 3779 Role | What It Proves and Leaves Open |
| :--- | :--- | :--- |
| `1 to 3` (`WMI`) | World Manufacturer Identifier (`LA to LZ`, `L0 to L9`; plus newer `H` block for independent EV licences) | Identifies the mainland China manufacturer; does not prove EU CoC or national type approval. |
| `4 to 8` (`VDS`) | Vehicle Descriptor Section (platform, body, drivetrain) | Identifies model series; exact China-market `kWh` battery and cell maker require factory build matching. |
| `9` (`Check / filler`) | Check digit or manufacturer position under China GB and ISO rules | Flags transcription typos copied from listing screenshots or auction spreadsheets. |
| `10` (`Model year`) | Standard ISO production year character | Separates model-year generations; does not replace first permanent domestic registration date under EU `C/2025/330`. |
| `11 to 17` (`Plant & serial`) | Assembly plant code and unique production sequence | Binds mainland insurance claims, battery logs, and physical workshop reports to one vehicle. |

## 2. Chinese Brand WMI Prefix Lookup (`L` vs. Newer `H` Independent Licences)

Self-serve checkout on SinoEV VIN accepts 17-character **`L`-prefix** VINs (`sinoevOnlineCheckSupported: true`). If a newer Xiaomi, NIO, or Li Auto build carries an **`H`-prefix** WMI issued after independent MIIT manufacturing qualification, confirm the prefix first and contact `hi@sinoev.net` instead of submitting an incompatible string.

| Brand Group | WMI Prefix | Prefix Family | Manufacturer / Scope Note | Online `L`-VIN Check |
| :--- | :--- | :--- | :--- | :--- |
| **BYD / Fangchengbao** | `LGX` | `L` | BYD Auto Co., Ltd. (Ocean, Dynasty, Fangchengbao) | Yes |
| **BYD / Denza** | `LC0` | `L` | BYD Auto Industry Company Limited (BYD, Denza) | Yes |
| **Zeekr / Lynk & Co / Geely** | `L6T` | `L` | Zhejiang Geely Holding Group (Zeekr, Lynk & Co) | Yes |
| **Tesla (Shanghai)** | `LRW` | `L` | Tesla, Inc. Gigafactory Shanghai (Model 3, Model Y) | Yes |
| **MG / SAIC / IM / Rising** | `LSJ` | `L` | SAIC Motor (MG4, Roewe, IM Motors, Rising Auto) | Yes |
| **Chery / Omoda / Jaecoo** | `LVV` (`LNN`, `LVT`, `LVU`) | `L` | Chery Automobile export and domestic passenger lines | Yes |
| **XPeng Motors** | `L1N` (early G3: `LMV`) | `L` | XPeng self-manufactured plants (`L1N`) vs early Haima (`LMV`) | Yes |
| **NIO (JAC contract / Independent)** | `LJ1` / `HJN` | `L` / `H` | Early JAC-built (`LJ1`) vs post-2023 NIO/Firefly (`HJN`) | `LJ1`: Yes / `HJN`: Contact |
| **Li Auto** | `LW4` / `HLX` | `L` / `H` | Core L-series (`LW4`) vs expanded independent lines (`HLX`) | `LW4`: Yes / `HLX`: Contact |
| **Xiaomi / BAIC** | `LNB` / `HXM` | `L` / `H` | Early BAIC-qualified SU7 (`LNB`) vs post-July 2024 Xiaomi (`HXM`) | `LNB`: Yes / `HXM`: Contact |
| **Seres / AITO** | `LM8` | `L` | Seres Group (`AITO M5 / M7 / M8 / M9`) | Yes |
| **Leapmotor** | `LFZ` | `L` | Zhejiang Leapmotor Technology (`C10 / C11 / C16 / T03`) | Yes |
| **Polestar (China)** | `LPS` | `L` | Zhejiang Haoqing Automobile Mfg Co., Ltd. | Yes |
| **Volvo Cars (China)** | `LYV`, `LVY` | `L` | Volvo Car Manufacturing China (Chengdu, Taizhou, Daqing) | Yes |

## 3. CARFAX Europe & autoDNA vs. SinoEV VIN vs. Physical Inspection

European vehicle-history platforms and mainland China pre-export checks cover complementary slices of due diligence rather than replacing one another:

| Verification Dimension | CARFAX Europe & autoDNA | SinoEV VIN (`Basic`, `Plus`, `Pro`) | Independent Physical / OBD Inspection |
| :--- | :--- | :--- | :--- |
| **Mainland China collision & total-loss claims** | Not covered prior to European export | `Plus` (`EUR 14.99`) and `Pro` (`EUR 19.99`) query participating mainland China insurer records | Detects repainted panels or repairs, not insurer payouts or claim dates |
| **Mainland China policy dates** | Absent from European/North American registries | `Plus` and `Pro` display recorded `firstInsurance`, `lastInsurance`, and `endInsurance` dates | Requires paper policy evidence if unrecorded |
| **Factory battery `kWh`, maker & `CLTC` rating** | Limited or generic for China-domestic trims | `Basic` (`EUR 0` free) decodes powertrain, trim, `capacityKwh`, `cellMaker`, `chemistry`, and `ratedKm` | Confirms physical battery pack label matches chassis stamp |
| **Battery SOH, cycles & DC fast-charge share** | Excluded from standard history checks | `Pro` outputs `soh`, `observed` date, `cycles`, `charges`, `fastPercent`, `decayFactor`, and `elevated` flag | Live workshop discharge test directly measures pack capacity |
| **Post-import EU registration & theft** | Covers ~30 (`CARFAX Europe`) / 26+ (`autoDNA`) European countries plus US/CA | Pre-export mainland China records through query date only | Verifies physical cluster and roadworthiness |

## 4. Mainland China Claims Dimensions & SinoEV Risk Grades (`A / B / C / S`)

SinoEV `Plus` and `Pro` reports separate minor cosmetic claims from structural or total-loss events using deterministic grade rules (`lib/vin/domain.ts`):

1. **Grade `S` (Severe)**: Triggered when mainland China records show `totalLoss = true` or `major = true`.
2. **Grade `C` (Structural or Elevated Battery Wear)**: Triggered when claim parts include `replace longitudinal rail` or `repair longitudinal rail`, or when `Pro` telemetry sets `battery.elevated = true` without an `S` event.
3. **Grade `B` (Minor / Non-Structural Claim)**: One or more claims recorded (`count >= 1`) without `major`, `totalLoss`, longitudinal rail replacement/repair, or elevated battery wear.
4. **Grade `A` (Zero Claims Verified)**: `count = 0` with explicit `major = false`, `totalLoss = false`, no longitudinal rail events, and no elevated battery flag.

## 5. Battery SOH Benchmarks: Euro 7 Limits & LFP vs. NMC/NCA Interpretation

Under **Euro 7 Regulation `(EU) 2024/1257` Annex II**, passenger EVs (`PEV`) and plug-in hybrids (`OVC-HEV`) must retain at least **`80%`** of certified battery energy up to **5 years or 100,000 km** (whichever comes first) and **`72%`** up to **8 years or 160,000 km** (whichever comes first). Use that statutory durability baseline alongside battery chemistry when reviewing SinoEV `Pro` reports:

| Dimension | LFP (Lithium Iron Phosphate) | Ternary (NMC / NCA) |
| :--- | :--- | :--- |
| **Typical Chinese EV Packs** | BYD Blade, Xiaomi SU7/YU7 Standard & Long Range, Shanghai Model 3/Y RWD | High-capacity long-range / AWD packs (e.g., Li Auto i9 Home, Xiaomi SU7 Max, Zeekr performance packs) |
| **SOH Telemetry Behaviour** | High cycle tolerance; flat voltage curve requires periodic `100%` AC balancing for accurate BMS `soh` estimates | Sensitive to sustained high state of charge and high `fastPercent` DC fast-charge ratios |
| **Key Pre-Deposit Check** | Verify `observed` measurement date and match `capacityKwh` to the trim | Check `fastPercent`, `cycles`, and `elevated` flag; pair elevated flags with a physical discharge test |
| **Ownership Caveat** | Check battery ownership documentation on export papers | For battery-swap vehicles (such as NIO BaaS), verify battery ownership vs rental status separately in writing |

## 6. Machine-Readable Dataset, Live Endpoints & Verified Authorities

* Structured JSON dataset: [`china-ev-lvin-wmi-claims-soh-reference.json`](../datasets/china-ev-lvin-wmi-claims-soh-reference.json)
* Live SinoEV VIN portal: [https://www.sinoev.net/vin/en](https://www.sinoev.net/vin/en) & [Plans & Refund Policy](https://www.sinoev.net/vin/en/plans)
* Machine-readable service spec: [`service.md`](https://www.sinoev.net/vin/en/service.md) · [`openapi.json`](https://www.sinoev.net/vin/openapi.json) (`POST /api/vin/check`, `POST /api/vin/get-report`, `x-mcp-url`: `https://www.sinoev.net/api/vin/mcp`)
* On-site bridge guide: [How to Check a China-Built EV VIN for Accident History and Battery SOH](https://www.sinoev.net/guides/check-chinese-ev-vin-history-battery-soh)
* Primary regulatory & registry sources: [EUR-Lex Regulation (EU) 2024/1257 (Euro 7)](https://eur-lex.europa.eu/eli/reg/2024/1257/oj/eng) · [NHTSA vPIC API](https://vpic.nhtsa.dot.gov/api/) · [CARFAX Europe](https://www.carfax.eu/) · [autoDNA](https://www.autodna.com/) · [Wikibooks ISO 3779 WMI Registry](https://en.wikibooks.org/wiki/Vehicle_Identification_Numbers_%28VIN_codes%29/World_Manufacturer_Identifier_%28WMI%29)
