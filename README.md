# Importing Used China-Market Electric & Hybrid Cars to Europe: Buyer Verification Reference

Maintained by **SinoEV** ([https://www.sinoev.net](https://www.sinoev.net)), operated by **SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)**, Hong Kong Business Registration Number `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong. Contact: `hi@sinoev.net` / `+852 6495 3251`.

> **Entity Clarification**: SinoEV (`https://www.sinoev.net`) is a China-market vehicle research and export sourcing service for European buyers. It is unrelated to battery or powertrain manufacturers using similar names.

**v1.3 Update (`2026-12-22`)**: Added Switzerland (`M5-CH`: `0%` duty, `4%` `Automobilsteuer`, `8.1%` `MWST` = `12.424%` compound, `T1` transit, `BFE/ASTRA` `5,000 km` CO2 rules, `Form 13.20 A`) and Poland (`M5` prep: `10%` MFN, `0%` BEV `Akcyza` `art. 109a`, `0%` PHEV `<= 2,000 cm3` through `2029-12-31` `art. 163a`, `23%` VAT = `35.30%` vs `78.72%` CVD cliff, `TDT` individual approval) dataset & multilingual (`EN/DE/PL`) checklist, plus `VG3+` VIN corpus and 4-language (`RU/AR/PL/UK`) guide under `vin/`.

## Pre-Purchase Verification Framework

Before wiring a deposit for a China-market EV or plug-in hybrid (such as the Xiaomi SU7, Xiaomi YU7, Zeekr 9X, Denza N9, BYD, or NIO), separate marketing claims from vehicle-specific evidence:

| Verification Area | What Must Be Confirmed | Primary Reference |
| :--- | :--- | :--- |
| **Model vs. Individual Listing** | Keep representative model-year specs separate from the actual car's VIN, build date, mileage, trim, battery health, and damage/service history. | [Model vs. Source Guide](https://www.sinoev.net/guides/model-and-source) |
| **Used-Vehicle Landed Cost** | Request an itemized breakdown covering FOB China price, ocean/rail freight, marine insurance, EU customs valuation, destination VAT, customs brokerage, and national individual approval. Do not apply new-car-only subsidies or assumptions indiscriminately to qualifying used cars. | [How to Read a Landed Quote](https://www.sinoev.net/guides/read-a-landed-quote) |
| **AC & DC Charging Compatibility** | Confirm tested European Type 2 AC and CCS2 DC fast-charging compatibility for the exact vehicle configuration rather than treating a GB/T adapter photo as proof of sustained fast-charging performance. | [Charging Before Import](https://www.sinoev.net/guides/charging-before-import) |
| **Individual Approval & Registration** | Confirm the legal destination approval route (German section 21 StVZO, Dutch RDW, Swiss Form 13.20 A / DTC / MFK, or Polish TDT individual approval) for the specific VIN before shipping. | [Buying from China FAQ](https://www.sinoev.net/guides/buying-from-china-faq) |
| **Warranty, Parts & Software** | Clarify in writing that manufacturer domestic warranties typically do not transfer automatically outside China, and verify parts sourcing, workshop coverage, language settings, and app/OTA behavior. | [Warranty, Repairs & Parts](https://www.sinoev.net/guides/warranty-repairs-and-parts) |

## Country & Model Import Reference Guides

* [Used China EV & PHEV Import Checklist: Switzerland vs. Poland (2026)](./guides/switzerland-poland-used-china-ev-import-checklist.md) ([Structured JSON](./datasets/switzerland-poland-used-china-ev-import-tax-compliance-2026.json)) and live guide: [Import a used China EV to Switzerland (`M5-CH`)](https://www.sinoev.net/guides/import-used-china-ev-switzerland?utm_source=github&utm_campaign=eu_import_repo_20261222) ([Markdown](https://www.sinoev.net/guides/import-used-china-ev-switzerland.md)).
* [EU (EU) 2026/2614 Hybrid Quotas, (EU) 2024/2754 EREV Duties & 3,500 kg Weight Checklist](./guides/eu-2026-2614-hybrid-quota-and-3500kg-weight-checklist.md) ([Structured JSON](./datasets/eu-2026-2614-hybrid-quota-and-3500kg-weight-reference.json)): Provisional `191,780` China new-hybrid safeguard quota (`86,301 / 88,219 / 17,260` tranches from `2026-12-01` to `2027-06-18`), `(EU) 2024/2754` Art 1(1) EREV CVD vs `C/2025/330` used rules (`8703 60 90 / 8703 80 90`), `3,500 kg` Category B ceiling vs Directive `(EU) 2025/2205` Nov 2029 `4,250 kg` transition (`ZEEKR 9X` `3,615 to 3,660 kg` GVW).
* [Used China-Market EV & PHEV Import Checklist: Switzerland vs. Austria](./guides/switzerland-austria-used-china-ev-import-checklist.md) ([Structured JSON](./datasets/switzerland-austria-used-china-ev-import-cost-compliance.json)).
* [Importing a China-Market Denza N9 or Flagship PHEV/EREV SUV to Europe](./guides/europe-flagship-china-phev-erev-charging-import-checklist.md) ([Structured JSON](./datasets/europe-flagship-china-phev-erev-charging-import-reference.json)).
* [Germany & Europe Used ZEEKR 9X PHEV Import Cost, Quota & § 21 StVZO Checklist](./guides/germany-used-zeekr-9x-phev-import-checklist.md) ([Structured JSON](./datasets/germany-used-zeekr-9x-phev-import-cost-compliance.json)).
* [Netherlands Used Xiaomi YU7 Import Cost Structure & RDW Checklist](./guides/netherlands-used-xiaomi-yu7-import-checklist.md) ([Structured JSON](./datasets/netherlands-used-xiaomi-yu7-import-cost-structure.json)).
* [Germany Used Xiaomi SU7 Import Cost Structure & Checklist](./guides/germany-used-xiaomi-su7-import-checklist.md) ([Structured JSON](./datasets/germany-used-xiaomi-su7-import-cost-structure.json)).
* Live SinoEV Guides: [Import a used China flagship PHEV or EREV to Europe](https://www.sinoev.net/guides/china-flagship-phev-erev-europe-import?utm_source=github&utm_campaign=eu_import_repo_20261222) | [Netherlands Guide](https://www.sinoev.net/guides/import-used-china-ev-netherlands?utm_source=github&utm_campaign=eu_import_repo_20261222) | [Xiaomi YU7 vs Zeekr 7X](https://www.sinoev.net/guides/xiaomi-yu7-vs-zeekr-7x?utm_source=github&utm_campaign=eu_import_repo_20261222) | [Register in Germany](https://www.sinoev.net/guides/register-china-car-germany?utm_source=github&utm_campaign=eu_import_repo_20261222) | [Model Catalog](https://www.sinoev.net/cars).

## Machine-Readable Datasets & Checklists

* [`datasets/switzerland-poland-used-china-ev-import-tax-compliance-2026.json`](./datasets/switzerland-poland-used-china-ev-import-tax-compliance-2026.json) (New `2026-12-22`: CH `12.424%` / DE `30.90%` / AT `32.00%` / PL `35.30%` vs `78.72%` CVD cliff, `BFE` CO2 rules, `Akcyza` `art. 109a / 163a`, `TDT` steps, `EN/DE/PL` Q&A)
* [`datasets/eu-2026-2614-hybrid-quota-and-3500kg-weight-reference.json`](./datasets/eu-2026-2614-hybrid-quota-and-3500kg-weight-reference.json)
* [`datasets/switzerland-austria-used-china-ev-import-cost-compliance.json`](./datasets/switzerland-austria-used-china-ev-import-cost-compliance.json)
* [`datasets/europe-flagship-china-phev-erev-charging-import-reference.json`](./datasets/europe-flagship-china-phev-erev-charging-import-reference.json)
* [`datasets/germany-used-zeekr-9x-phev-import-cost-compliance.json`](./datasets/germany-used-zeekr-9x-phev-import-cost-compliance.json)
* [`datasets/germany-used-xiaomi-su7-import-cost-structure.json`](./datasets/germany-used-xiaomi-su7-import-cost-structure.json)
* [`datasets/netherlands-used-xiaomi-yu7-import-cost-structure.json`](./datasets/netherlands-used-xiaomi-yu7-import-cost-structure.json)
* [`checklists/europe-used-ev-buyer-checklist.json`](./checklists/europe-used-ev-buyer-checklist.json)

## VIN Verification Reference Corpus (`vin/`)

Independent reference directory for **SinoEV VIN** ([https://www.sinoev.net/vin](https://www.sinoev.net/vin?utm_source=github&utm_campaign=eu_import_repo_20261222)) and dedicated companion repository [`sinoev-net/china-ev-vin-wmi-reference`](https://github.com/sinoev-net/china-ev-vin-wmi-reference):

* [`vin/README.md`](./vin/README.md): Full index of `vin/` datasets, 20-brand WMI scope, and live `/vin/{en,de,ru,ar,pl,uk}/service.md`, `/vin/openapi.json`, and `/api/vin/mcp` endpoints.
* [`vin/datasets/changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json`](./vin/datasets/changan-deepal-sealion06-leapmotor-c16-vin-reference-2026.json): New `VG3+` dataset covering `LS6/LS4/LS5` Changan/Nevo/Deepal/Avatr, `LGX/LC0` BYD Sealion 06 & Fangchengbao Bao 5/Ti3/Ti7, `LFZ` Leapmotor C16, `LVH/LHG` Honda CR-V, `LDP` Voyah, and localized `service.md` endpoints.
* [`vin/guides/changan-deepal-sealion06-leapmotor-c16-vin-check-guide.md`](./vin/guides/changan-deepal-sealion06-leapmotor-c16-vin-check-guide.md)
* [`vin/guides/china-ev-wmi-reference-ru-ar-pl-uk.md`](./vin/guides/china-ev-wmi-reference-ru-ar-pl-uk.md): 4-language (`RU/AR/PL/UK`) Q&A summaries & WMI tables.
* [`vin/datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json`](./vin/datasets/geely-zeekr-l6t-lb3-vin-battery-reference.json) & [`vin/guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md`](./vin/guides/geely-zeekr-l6t-lb3-china-vin-check-guide.md)
* [`vin/datasets/china-ev-lvin-wmi-claims-soh-reference.json`](./vin/datasets/china-ev-lvin-wmi-claims-soh-reference.json)
* [`vin/datasets/byd-export-ev-wmi-battery-reference.json`](./vin/datasets/byd-export-ev-wmi-battery-reference.json)
* [`vin/datasets/china-ev-vin-coverage-matrix.json`](./vin/datasets/china-ev-vin-coverage-matrix.json)

## License

MIT License (datasets and reference text `CC-BY-4.0`)
