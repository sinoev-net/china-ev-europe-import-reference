# Germany Used Xiaomi SU7 Import Cost Structure and Verification Checklist

Maintained by **SinoEV** ([https://www.sinoev.net](https://www.sinoev.net)), operated by **SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)**, Hong Kong Business Registration Number `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong. Contact: `hi@sinoev.net` / `+852 6495 3251`.

> **Scope and Entity Note**: This reference covers **used vehicles only** for **Germany (DE)**. SinoEV (`sinoev.net`) is a China-market vehicle research and export sourcing service for European buyers and is unrelated to battery or powertrain manufacturers using similar names.

## 1. Germany Used Xiaomi SU7 Landed-Cost Stack (What Every VIN Quote Must Separate)

A buyer comparing China export offers against European delivered quotes must separate eight distinct cost layers instead of calculating 19% VAT only on the China FOB price or applying new-car countervailing duty assumptions blindly.

| Layer | Cost Component | Legal / Valuation Base | What to Confirm on a Dated VIN Quote | Primary Source |
| :--- | :--- | :--- | :--- | :--- |
| 1 | China purchase and export handling (FOB) | Contract price plus China-side export licence, deregistration, and port loading (state Incoterms 2020 edition) | Separate car price from sourcing fee, inland transport, and export licence eligibility | [How to Read a Landed Quote](https://www.sinoev.net/guides/read-a-landed-quote) |
| 2 | International freight and marine cargo insurance | Ocean RoRo or container freight plus BEV-explicit cargo insurance to EU port | Confirm FOB China vs CIF named EU port (e.g., Bremerhaven, Hamburg, Rotterdam), exclusions, and validity | [How to Read a Landed Quote](https://www.sinoev.net/guides/read-a-landed-quote) |
| 3 | EU Customs Value (Zollwert) | UCC transaction value: price paid or payable plus transport, insurance, and commissions up to EU border entry (excludes post-entry transport and EU duties) | Keep authentic invoice, payment proof, and freight bill; secondary valuation applies if reasonable doubts remain | [EC Customs Valuation Quick Info](https://taxation-customs.ec.europa.eu/system/files/2019-03/06_taxud_ucc_customs_valuation_quick_info_en.pdf) |
| 4 | EU MFN passenger-car duty | Standard 10% ad valorem customs duty on the UCC customs value | Verify exact EU CN/TARIC classification with a German customs broker before shipment | [EC Customs Duty Calculation](https://taxation-customs.ec.europa.eu/customs/common-customs-tariff-cct/calculation-customs-duties_en) |
| 5 | EU China-BEV countervailing duty (CVD) check | Implementing Regulation (EU) 2024/2754 applies 7.8% to 35.3% CVD to **new** China-origin BEVs under CN `ex 8703 80 10` (35.3% if non-cooperating or lacking compliant Article 1.3 invoice declaration). Qualifying used BEVs follow separate used-vehicle classification rules | Never assume automatic exemption on a low-mileage used car; verify permanent registration age and `>6,000 km` status in TARIC with your German customs broker | [EC Access2Markets BEV CVD Notice](https://trade.ec.europa.eu/access-to-markets/en/news/eu-commission-imposes-countervailing-duties-imports-battery-electric-vehicles-bevs-china) |
| 6 | German Import VAT (Einfuhrumsatzsteuer, 19%) | Under `§ 11 UStG`, 19% VAT applies to the customs value PLUS import duties due PLUS brokerage, transport, and ancillary services to the first (or known) EU destination | Include customs duty and qualifying destination logistics inside the 19% VAT calculation base | [German § 11 UStG](https://www.gesetze-im-internet.de/ustg_1980/__11.html) |
| 7 | German individual approval (§ 21 StVZO) and adaptations | China-market SU7 vehicles normally lack an EU CoC and require `§ 21 StVZO` individual approval (or EU individual approval under Regulation (EU) 2018/858), data sheets, modifications, and `§ 29 StVZO` HU | Obtain written pre-assessment from TÜV, DEKRA, or GTÜ for the exact VIN and confirm Type 2 AC + CCS2 DC charging before paying a deposit | [Registering a Used China Car in Germany](https://www.sinoev.net/guides/register-china-car-germany) |
| 8 | German registration, eVB, and handover | `§ 7` / `§ 8 FZV` registration using original foreign papers, customs clearance proof, `§ 21` operating permit, HU, and eVB insurance | Confirm importer of record, registration applicant, and deposit refund rules if approval fails | [Registering a Used China Car in Germany](https://www.sinoev.net/guides/register-china-car-germany) |

## 2. Why Representative Model Specs and Low-Mileage Used Listings Must Stay Separate

* **Representative Model Reference**: [Xiaomi SU7 on SinoEV](https://www.sinoev.net/en-de/cars/xiaomi-su7) ([Markdown extract](https://www.sinoev.net/en-de/cars/xiaomi-su7.md)) records the China-market **Xiaomi SU7 2026 Standard** (BEV, RWD, 73 kWh, 235 kW, 720 km CLTC electric range, verified 2026-10-03). CLTC is a Chinese test cycle and is not equivalent to WLTP.
* **Individual Pre-Owned Listing Example**: [SE-SU7-2026-STD-60442456](https://www.sinoev.net/en-de/cars/xiaomi-su7/SE-SU7-2026-STD-60442456) ([Markdown extract](https://www.sinoev.net/en-de/cars/xiaomi-su7/SE-SU7-2026-STD-60442456.md)) is a pre-owned 2026 Standard RWD with **4,461 km** odometer reading (content updated 2026-11-22).
* **Critical Low-Mileage Customs and VAT Check**: Because `4,461 km` is under `6,000 km`, EU customs classification (new CN `8703 80 10` vs used `8703 80 90`) and EU VAT new-means-of-transport rules must be confirmed explicitly with a German customs broker for the exact VIN and registration history rather than assuming zero countervailing duty from the label "pre-owned" alone.
* **Related Variant Reference**: [Xiaomi SU7 Ultra on SinoEV](https://www.sinoev.net/en-de/cars/xiaomi-su7-ultra).

## 3. Machine-Readable Dataset

See [`datasets/germany-used-xiaomi-su7-import-cost-structure.json`](../datasets/germany-used-xiaomi-su7-import-cost-structure.json) for the structured JSON version of this cost stack and boundary rules.

## 4. Related SinoEV Buying Guides

* [How to Read a Landed-Cost Quotation](https://www.sinoev.net/guides/read-a-landed-quote)
* [Registering a Used China-Market Car in Germany](https://www.sinoev.net/guides/register-china-car-germany)
* [Model Page vs Individual Vehicle Listing](https://www.sinoev.net/guides/model-and-source)
* [What to Check About Charging Before Importing a Car](https://www.sinoev.net/guides/charging-before-import)
* [Warranty, Repairs and Spare Parts for a China-Market Car](https://www.sinoev.net/guides/warranty-repairs-and-parts)
