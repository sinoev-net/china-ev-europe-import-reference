# GB/T to CCS2 Adapter Legality in Germany: § 21 StVZO, AFIR & Eichrecht (2026 EN / DE)

Maintained by SHINENUX HONGKONG COMPANY LIMITED (BRN 76773348, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong). Contact: hi@sinoev.net. Used China-origin vehicles only.

## EN Summary: Private Equipment vs Public German Charging
Possessing a portable GB/T to CCS2 adapter is not banned as private workshop equipment in Germany, but using a loose third-party DC protocol converter on public German fast chargers generally violates charging-point operator (CPO) terms of use and sits outside the standardized Combo 2 interoperability loop under Regulation (EU) 2023/1804 (AFIR), Bundesnetzagentur charging rules, and § 31 MessEG (Eichrecht) calibrated billing.

| Charging setup | § 21 StVZO / TUV scope | Public German network (AFIR / CPO / Eichrecht) | Practical tradeoff |
| :--- | :--- | :--- | :--- |
| Portable AC Type 2 to GB/T cable (GB/T 20234.2-2015) | External Mode 3 accessory, not a permanent vehicle alteration | Usable on private wallboxes and AC posts permitting detachable cables | Often capped near 3.7 kW single-phase (230 V, 16 A) on 11 kW 3-phase wallboxes |
| Active DC CCS2 to GB/T adapter (GB/T 20234.3-2023 + GB/T 27930-2023) | Loose device without universal TUV ABE approval for public charging | Generally barred by CPO terms; outside AFIR fixed plug and § 31 MessEG Eichrecht | Firmware-dependent handshake across charger brands; requires thermal checks |
| Permanent CCS2 inlet conversion (retrofit) | Modifies HV wiring; must be declared under § 21 StVZO with UN R100 and UN R10 proof | Enables native CCS2 DC charging and Eichrecht billing once approved | Higher upfront workshop cost; can affect manufacturer warranty |

## DE Zusammenfassung: Rechtslage in Deutschland (2026)
Der Besitz eines tragbaren GB/T auf CCS2 Adapters ist in Deutschland im privaten Rahmen nicht verboten, doch der Einsatz eines losen DC-Protokollwandlers von Drittanbietern an öffentlichen Schnellladern verstößt meist gegen die Nutzungsbedingungen der Betreiber (CPO) und liegt außerhalb von Combo 2 nach Verordnung (EU) 2023/1804 (AFIR), Bundesnetzagentur-Rahmen sowie § 31 MessEG (Eichrecht). Ein fester CCS2-Umbau verändert das Hochvoltsystem und muss nach § 21 StVZO mit Nachweisen zu UN R100 und UN R10 offengelegt werden.

## Primary Official References
- § 21 StVZO: https://www.gesetze-im-internet.de/stvzo_2012/__21.html
- Regulation (EU) 2023/1804 (AFIR): https://eur-lex.europa.eu/eli/reg/2023/1804/oj
- Regulation (EU) 2018/858 (UN R100 / UN R10): https://eur-lex.europa.eu/eli/reg/2018/858/oj
- § 31 MessEG (Eichrecht): https://www.gesetze-im-internet.de/messeg/__31.html
- Bundesnetzagentur E-Mobility: https://www.bundesnetzagentur.de/DE/Fachthemen/ElektrizitaetundGas/E-Mobilitaet/start.html
- SAMR GB/T 27930-2023: https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=6ECF725CD2BCCA2819082279F6B2E243

## Related SinoEV Guides (Live)
- Charging before import: https://www.sinoev.net/guides/charging-before-import?utm_source=github&utm_campaign=gh_gbt_ccs2_20261228
- Germany registration (§ 21 StVZO): https://www.sinoev.net/guides/register-china-car-germany?utm_source=github&utm_campaign=gh_gbt_ccs2_20261228
- China EV VIN & SOH pre-check: https://www.sinoev.net/vin?utm_source=github&utm_campaign=gh_gbt_ccs2_20261228
