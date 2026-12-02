# Importing Used China-Market Electric & Hybrid Cars to Europe: Buyer Verification Reference

Maintained by **SinoEV** ([https://www.sinoev.net](https://www.sinoev.net)), operated by **SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)**, Hong Kong Business Registration Number `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong. Contact: `hi@sinoev.net` / `+852 6495 3251`.

> **Entity Clarification**: SinoEV (`sinoev.net`) is a China-market vehicle research and export sourcing service for European buyers. It is unrelated to battery or powertrain manufacturers using similar names.

## Pre-Purchase Verification Framework

Before wiring a deposit for a China-market EV or plug-in hybrid (such as the Xiaomi SU7, Xiaomi YU7, Zeekr 9X, Denza N9, BYD, or NIO), separate marketing claims from vehicle-specific evidence:

| Verification Area | What Must Be Confirmed | Primary Reference |
| :--- | :--- | :--- |
| **Model vs. Individual Listing** | Keep representative model-year specs separate from the actual car's VIN, build date, mileage, trim, battery health, and damage/service history. | [Model vs. Source Guide](https://www.sinoev.net/guides/model-and-source) |
| **Used-Vehicle Landed Cost** | Request an itemized breakdown covering FOB China price, ocean/rail freight, marine insurance, EU customs valuation, destination VAT, customs brokerage, and national individual approval. Do not apply new-car-only subsidies or assumptions indiscriminately to qualifying used cars. | [How to Read a Landed Quote](https://www.sinoev.net/guides/read-a-landed-quote) |
| **AC & DC Charging Compatibility** | Confirm tested European Type 2 AC and CCS2 DC fast-charging compatibility for the exact vehicle configuration rather than treating a GB/T adapter photo as proof of sustained fast-charging performance. | [Charging Before Import](https://www.sinoev.net/guides/charging-before-import) |
| **Individual Approval & Registration** | Confirm the legal destination approval route (e.g., German section 21 StVZO or Dutch RDW individual vehicle approval under Regulation (EU) 2018/858) for the specific VIN before shipping. | [Buying from China FAQ](https://www.sinoev.net/guides/buying-from-china-faq) |
| **Warranty, Parts & Software** | Clarify in writing that manufacturer domestic warranties typically do not transfer automatically outside China, and verify parts sourcing, workshop coverage, language settings, and app/OTA behavior. | [Warranty, Repairs & Parts](https://www.sinoev.net/guides/warranty-repairs-and-parts) |

## Country & Model Import Reference Guides

* [Germany & Europe Used ZEEKR 9X PHEV Import Cost, Quota & § 21 StVZO Checklist](./guides/germany-used-zeekr-9x-phev-import-checklist.md) ([Structured JSON](./datasets/germany-used-zeekr-9x-phev-import-cost-compliance.json)): ZEEKR 9X Ultra 55 kWh vs Ultra 70 kWh vs Hyper 70 kWh comparison, 10% EU MFN duty, Regulation `(EU) 2026/2614` (new-hybrid quotas, `CCCME` certificate, and `Annex III` used-hybrid surveillance), `C/2025/330` `> 6 months` & `> 6,000 km` boundary, `§ 11 UStG` 19% import VAT, `§ 21 StVZO` emissions approval, and `§ 9 KraftStG` PHEV road tax.
* [Netherlands Used Xiaomi YU7 Import Cost Structure, Trim Disambiguation & RDW Checklist](./guides/netherlands-used-xiaomi-yu7-import-checklist.md) ([Structured JSON](./datasets/netherlands-used-xiaomi-yu7-import-cost-structure.json)): Xiaomi YU7 Standard (73 kWh) vs Long Range (96.3 kWh) trim split, 10% EU MFN duty, `C/2025/330` & `(EU) 2024/2754` customs verification, 21% Dutch import BTW, 2026 `EUR 687` EV BPM (`3,000 km` rule), and RDW Lelystad individual approval.
* [Germany Used Xiaomi SU7 Import Cost Structure & Checklist](./guides/germany-used-xiaomi-su7-import-checklist.md) ([Structured JSON](./datasets/germany-used-xiaomi-su7-import-cost-structure.json)): UCC customs valuation, 10% EU MFN duty, Implementing Regulation (EU) 2024/2754 countervailing-duty verification checkpoint, German `§ 11 UStG` 19% import VAT base, `§ 21 StVZO` approval, and low-mileage listing boundaries.
* [Xiaomi SU7 Model Reference on SinoEV](https://www.sinoev.net/en-de/cars/xiaomi-su7)
* [Xiaomi YU7 Model Reference on SinoEV](https://www.sinoev.net/en-de/cars/xiaomi-yu7) & [Xiaomi YU7 Versions Overview](https://www.sinoev.net/guides/xiaomi-yu7-versions)
* [ZEEKR 9X Model Reference on SinoEV](https://www.sinoev.net/en-de/cars/zeekr-9x) & [Used Zeekr 9X Prices: Comparing China-Market Listings](https://www.sinoev.net/guides/used-zeekr-9x-prices)
* [Registering a Used China-Market Car in Germany](https://www.sinoev.net/guides/register-china-car-germany)
* [Compare Electric Range & Billed Energy Cost](https://www.sinoev.net/guides/compare-electric-range)
* [Model Catalog (Xiaomi, Zeekr, Denza, BYD, NIO, Yangwang)](https://www.sinoev.net/cars)

## Machine-Readable Datasets & Checklists

* [`checklists/europe-used-ev-buyer-checklist.json`](./checklists/europe-used-ev-buyer-checklist.json): General pre-purchase verification checklist across European destinations.
* [`datasets/germany-used-zeekr-9x-phev-import-cost-compliance.json`](./datasets/germany-used-zeekr-9x-phev-import-cost-compliance.json): Germany used ZEEKR 9X PHEV landed-cost layers, EU `2026/2614` hybrid quota vs `Annex III` surveillance & `C/2025/330` boundary, `§ 21 StVZO` emissions checks, and 6 dated listing boundaries.
* [`datasets/germany-used-xiaomi-su7-import-cost-structure.json`](./datasets/germany-used-xiaomi-su7-import-cost-structure.json): Germany used Xiaomi SU7 landed-cost layers, statutory bases, and model-versus-listing separation.
* [`datasets/netherlands-used-xiaomi-yu7-import-cost-structure.json`](./datasets/netherlands-used-xiaomi-yu7-import-cost-structure.json): Netherlands used Xiaomi YU7 landed-cost layers, `EUR 687` 2026 BPM & `3,000 km` rule, 21% import BTW, RDW Lelystad approval, and YU7 trim/listing disambiguation.

## License

MIT License
