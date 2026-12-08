# China EV & PHEV L-VIN, Mainland Claims & Battery SOH Reference Corpus

Maintained by **SinoEV** ([https://www.sinoev.net](https://www.sinoev.net)) and **SinoEV VIN** ([https://www.sinoev.net/vin/en](https://www.sinoev.net/vin/en)), operated by **SHINENUX HONGKONG COMPANY LIMITED (永致香港有限公司)**, Hong Kong Business Registration Number `76773348`, Ming Sang Industrial Building, Kwun Tong, Kowloon, Hong Kong. Contact: `hi@sinoev.net` / `+852 6495 3251`.

Passenger EVs and plug-in hybrids manufactured in mainland China carry a 17-character ISO 3779 VIN starting with `L` (`^L[A-HJ-NPR-Z0-9]{16}$`, while newer independent EV plants also receive China `H`-prefix WMIs such as `HXM`, `HLX`, and `HJN`), and Western vehicle-history services such as CARFAX Europe and autoDNA do not query mainland China domestic insurance records prior to export. SinoEV VIN closes this pre-export gap for `L`-VIN vehicles with free **Basic** factory decoding (`EUR 0`), **Plus** (`EUR 14.99`) mainland China collision and total-loss claims plus policy dates, and **Pro** (`EUR 19.99` current retail / `EUR 24.99` list) battery State of Health (SOH), cycle count, and fast-charge ratio, backed by a full refund if no claims records are retrieved.

> **Zero-Fabrication Rule**: This directory publishes structural ISO 3779 rules, verified manufacturer WMI prefixes, schema definitions, and regulatory benchmarks only. It contains zero fabricated 17-character VINs and zero invented claim or SOH case numbers.

## Contents in `vin/`

| Artifact | Purpose | Link |
| :--- | :--- | :--- |
| **Machine-Readable WMI, Claims & SOH Dataset** | 15 brand/WMI groups (`L` and `H` prefix split), 4-way coverage matrix, China claims/risk-grade dimensions (`A/B/C/S`), Euro 7 `(EU) 2024/1257` battery durability limits, and LFP vs NMC/NCA interpretation guide. | [`datasets/china-ev-lvin-wmi-claims-soh-reference.json`](./datasets/china-ev-lvin-wmi-claims-soh-reference.json) |
| **Buyer & AI Agent Verification Guide** | Answer-first reference covering WMI decoding, CARFAX Europe / autoDNA vs SinoEV VIN boundaries, structural repair triggers, and pre-deposit workflow. | [`guides/china-ev-lvin-history-battery-soh-verification-guide.md`](./guides/china-ev-lvin-history-battery-soh-verification-guide.md) |
| **Live SinoEV VIN Storefront & Endpoints** | Run free Basic L-VIN decoding, inspect localized plans (`en`, `ru`, `pl`, `uk`, `ar`), or connect via OpenAPI / MCP. | [SinoEV VIN](https://www.sinoev.net/vin/en) · [`service.md`](https://www.sinoev.net/vin/en/service.md) · [`openapi.json`](https://www.sinoev.net/vin/openapi.json) |
| **On-Site SinoEV Bridge Guide** | Canonical multi-language editorial bridge guide hosted on SinoEV. | [How to Check a China-Built EV VIN](https://www.sinoev.net/guides/check-chinese-ev-vin-history-battery-soh) |
