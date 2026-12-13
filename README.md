# eSIM Device Compatibility Dataset（手机 eSIM 兼容性开放数据库）

> [English README](./README_EN.md) | [完整机型对照表 (DEVICES.md)](./DEVICES.md) | [在线搜索与筛选工具](https://esimpingce.com/compatibility/)

本仓库维护一份结构化的**主流智能手机 eSIM 兼容性数据集**（JSON / CSV / Markdown），当前收录 **112 款机型**（11 个品牌）。

与常见的“只按型号打勾”的列表不同，本数据集重点记录**同一型号在不同发售地区（中国大陆国行 / 港澳版 / 美版 / 国际版）的硬件与激活边界**：

- 例如：多数国行双 Nano-SIM iPhone 无法原生安装境外旅行 eSIM；美版 iPhone 14 及以后机型则无实体卡槽、仅支持 eSIM；
- 依据 [Apple 支持文档 123879](https://support.apple.com/zh-cn/123879)，中国大陆支持 eSIM 的 5 款国行 iPhone（iPhone Air、Duo、17e、18 Pro、18 Pro Max）在中国大陆境内无法安装境外运营商 eSIM，须出境抵达后开启定位再安装。

## 在线工具与相关参考

如果你不是开发者、只想快速查自己的手机能不能用 eSIM，可以直接使用在线版：

- **在线兼容查询（支持按品牌与状态筛选）**：[https://esimpingce.com/compatibility/](https://esimpingce.com/compatibility/)（[繁體中文](https://esimpingce.com/tw/compatibility/)）
- **无原生 eSIM 国行机替代方案（实体写卡器对比）**：[https://esimpingce.com/physical-esim/](https://esimpingce.com/physical-esim/)
- **出境漫游与 eSIM 费用对比计算器**：[https://esimpingce.com/tools/roaming-cost/](https://esimpingce.com/tools/roaming-cost/)

## 品牌覆盖统计

| 品牌 | 收录数 | 支持 (`yes`) | 因地区而异 (`region`) | 不支持 (`no`) |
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

## 文件说明

- [`devices.json`](./devices.json) — 结构化 JSON 数据，适合程序直接读取
- [`devices.csv`](./devices.csv) — UTF-8 BOM CSV，适合 Excel / Google Sheets 直接打开
- [`DEVICES.md`](./DEVICES.md) — 按品牌分组的完整 Markdown 表格，可直接在 GitHub 页面检索

### JSON 字段格式

```json
{
  "brand": "Apple",
  "model": "iPhone 15",
  "esim": "region",
  "note": "国际版支持 eSIM；大陆国行版无原生 eSIM...",
  "gsmarena": "https://www.gsmarena.com/...",
  "verified": true
}
```

- `esim` 取值：`yes`（主流版本原生支持）、`region`（随发售地区版本而异，务必查看 `note`）、`no`（无原生 eSIM 硬件）。

## 纠错与贡献（PR / Issue）

欢迎提交 Issue 或 Pull Request 补充新机型（如新款旗舰机型的国行/港版/美版型号后缀）或纠正错误：

1. 请尽量附上设备完整型号编号（如 iPhone 的 `Axxxx` 或安卓的型号后缀）与发售地区；
2. 附上官方规格页或实机设置界面说明；
3. 也可以发送邮件至 `contact@esimpingce.com`。

## 许可协议（License）

本数据集采用 **CC BY 4.0（署名 4.0 国际）** 许可协议开放使用。欢迎在博客、工具或应用中免费引用或二次分发，请保留数据来源署名与链接：[eSIM 评测网 (esimpingce.com)](https://esimpingce.com/compatibility/)。
