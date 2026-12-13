# Smartphone eSIM Compatibility Dataset (Regional Variants)

> [中文 README](./README.md) | [Full Device Table](./DEVICES.md) | [Interactive Web Lookup](https://esimpingce.com/compatibility/)

An open, structured dataset of **112 smartphones** across **11 brands**, specifically documenting **regional hardware and activation differences** (Mainland China, Hong Kong/Macau, US eSIM-only, and Global variants).

## Why Regional Variants Matter

Most eSIM compatibility lists only show a simple checkmark per model name. In practice, hardware support varies sharply by region:

- **Mainland China iPhones**: Most dual physical nano-SIM models lack native eSIM. Even the 5 China-mainland models supporting eSIM (per [Apple Support 123879](https://support.apple.com/zh-cn/123879)) cannot install foreign travel eSIMs while physically inside Mainland China and require location services enabled abroad.
- **US iPhone 14 and newer**: eSIM-only with no physical SIM tray.
- **Android regional SKUs**: Identical model names (Xiaomi, Samsung, OPPO, vivo) often have eSIM enabled on global/EU/JP SKUs while disabled on China-domestic SKUs.

## Files Included

- [`devices.json`](./devices.json) — Machine-readable JSON dataset
- [`devices.csv`](./devices.csv) — Spreadsheet-friendly CSV (UTF-8 with BOM)
- [`DEVICES.md`](./DEVICES.md) — Full Markdown table grouped by brand

## Coverage Summary

| Brand | Models | Supported (`yes`) | Region-dependent (`region`) | Not supported (`no`) |
| --- | ---: | ---: | ---: | ---: |
| Apple | 37 | 0 | 37 | 0 |
| Samsung | 22 | 0 | 22 | 0 |
| Google | 17 | 16 | 1 | 0 |
| Huawei | 8 | 0 | 3 | 5 |
| Xiaomi | 8 | 0 | 4 | 4 |
| OPPO | 6 | 0 | 4 | 2 |
| vivo | 5 | 0 | 3 | 2 |
| OnePlus | 4 | 0 | 3 | 1 |
| Motorola | 2 | 0 | 2 | 0 |
| Sony | 2 | 0 | 2 | 0 |
| Honor | 1 | 0 | 1 | 0 |

## Online Tools

- Interactive Compatibility Checker (ZH-Hans / ZH-Hant): [esimpingce.com/compatibility/](https://esimpingce.com/compatibility/)
- Removable eUICC / Physical eSIM Adapters Guide (for phones without native eSIM): [esimpingce.com/physical-esim/](https://esimpingce.com/physical-esim/)

## License

Released under **CC BY 4.0**. Free to use in apps, blogs, and tools with attribution to [esimpingce.com](https://esimpingce.com/compatibility/).
