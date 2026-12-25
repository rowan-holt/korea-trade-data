# Korea trade data (monthly, by product and country)

South Korea's exports and imports in US dollars, tidied into plain CSV files.
Source: Korea Customs Service, published through data.go.kr. Updated 2026-12-25, latest full month 2026-11.

Charts and plain-English notes for each product live at [holtnews.com/en/trade](https://holtnews.com/en/trade/index.html?from=github).

## Files

| File | Rows | What it holds |
|---|---|---|
| `data/total_monthly.csv` | 37 | Korea's total exports and imports per month |
| `data/products_monthly.csv` | 812 | Monthly exports/imports per product, in dollars and kilograms |
| `data/products_by_country_12m.csv` | 330 | Last 12 months by product and partner country |
| `data/countries_monthly.csv` | 629 | Monthly trade with major partner countries |
| `data/products_price_volume.csv` | 812 | Each product's export change split into volume and price, with the price in won |

### Price or volume?

When exports of a product rise 20%, it matters whether Korea shipped more or was paid more per kilogram.
`products_price_volume.csv` splits each month's year-on-year change in export value into a volume change (kilograms)
and a unit value change (dollars per kilogram): (1 + value) = (1 + volume) x (1 + unit value).
It then converts the unit value into won at that month's average exchange rate (European Central Bank reference rates),
which is closer to what an exporter actually books. Unit value per kilogram is a rough price gauge: it also moves when the mix
of goods inside an HS code changes, and it says little for goods not sold by weight, such as ships or chips.

Values are in US dollars. A product is the sum of its HS code prefix, so a product line here can differ from the
"10 major items" in customs press releases, which use a different grouping.

## Products

| Product | HS code | Page |
|---|---|---|
| Semiconductors (integrated circuits) | 8542 | [https://holtnews.com/en/trade/semiconductors.html](https://holtnews.com/en/trade/semiconductors.html?from=github) |
| Passenger cars | 8703 | [https://holtnews.com/en/trade/cars.html](https://holtnews.com/en/trade/cars.html?from=github) |
| Auto parts | 8708 | [https://holtnews.com/en/trade/auto-parts.html](https://holtnews.com/en/trade/auto-parts.html?from=github) |
| Refined petroleum products | 2710 | [https://holtnews.com/en/trade/refined-petroleum.html](https://holtnews.com/en/trade/refined-petroleum.html?from=github) |
| Ships | 8901 | [https://holtnews.com/en/trade/ships.html](https://holtnews.com/en/trade/ships.html?from=github) |
| Batteries | 8507 | [https://holtnews.com/en/trade/batteries.html](https://holtnews.com/en/trade/batteries.html?from=github) |
| Iron and steel | 72 | [https://holtnews.com/en/trade/steel.html](https://holtnews.com/en/trade/steel.html?from=github) |
| Phones and telecom equipment | 8517 | [https://holtnews.com/en/trade/phones.html](https://holtnews.com/en/trade/phones.html?from=github) |
| Cosmetics | 3304 | [https://holtnews.com/en/trade/cosmetics.html](https://holtnews.com/en/trade/cosmetics.html?from=github) |
| Instant noodles (ramyeon) | 190230 | [https://holtnews.com/en/trade/ramen.html](https://holtnews.com/en/trade/ramen.html?from=github) |
| Laver (gim, dried seaweed) | 121221 | [https://holtnews.com/en/trade/laver.html](https://holtnews.com/en/trade/laver.html?from=github) |
| Kimchi | 2005991000 | [https://holtnews.com/en/trade/kimchi.html](https://holtnews.com/en/trade/kimchi.html?from=github) |
| Cigarettes | 2402 | [https://holtnews.com/en/trade/tobacco.html](https://holtnews.com/en/trade/tobacco.html?from=github) |
| Medicines | 3004 | [https://holtnews.com/en/trade/pharmaceuticals.html](https://holtnews.com/en/trade/pharmaceuticals.html?from=github) |
| Biopharmaceuticals | 3002 | [https://holtnews.com/en/trade/biopharma.html](https://holtnews.com/en/trade/biopharma.html?from=github) |
| Ginseng | 121120 | [https://holtnews.com/en/trade/ginseng.html](https://holtnews.com/en/trade/ginseng.html?from=github) |
| Sauces (gochujang, soy sauce, etc.) | 2103 | [https://holtnews.com/en/trade/sauces.html](https://holtnews.com/en/trade/sauces.html?from=github) |
| Cookies, crackers and baked snacks | 1905 | [https://holtnews.com/en/trade/snacks.html](https://holtnews.com/en/trade/snacks.html?from=github) |
| Coffee preparations (instant coffee mix) | 210112 | [https://holtnews.com/en/trade/coffee-mix.html](https://holtnews.com/en/trade/coffee-mix.html?from=github) |
| Strawberries | 081010 | [https://holtnews.com/en/trade/strawberries.html](https://holtnews.com/en/trade/strawberries.html?from=github) |
| Soju and other spirits | 220890 | [https://holtnews.com/en/trade/soju.html](https://holtnews.com/en/trade/soju.html?from=github) |
| Tires | 4011 | [https://holtnews.com/en/trade/tires.html](https://holtnews.com/en/trade/tires.html?from=github) |

## Quick start

```python
import pandas as pd

base = "https://raw.githubusercontent.com/rowan-holt/korea-trade-data/main/data/"
products = pd.read_csv(base + "products_monthly.csv", dtype={"hs_code": str})
chips = products[products["product"] == "semiconductors"].set_index("month")["exports_usd"]
print(chips.pct_change(12).tail())  # year-on-year change in chip exports
```

```r
products <- read.csv("https://raw.githubusercontent.com/rowan-holt/korea-trade-data/main/data/products_monthly.csv",
                     colClasses = c(hs_code = "character"))
```

## Columns

| Column | Meaning |
|---|---|
| `month` | Calendar month, `YYYY-MM` |
| `product` | Short product name used in this dataset (see the table above) |
| `hs_code` | HS code prefix the product is summed over. Read it as text: some codes start with 0 |
| `country_code`, `country` | ISO 3166-1 alpha-2 code and English name of the partner country |
| `exports_usd`, `imports_usd` | Customs-cleared value in US dollars |
| `exports_kg`, `imports_kg` | Net weight in kilograms (0 where customs reports none) |
| `unit_value_usd_per_kg`, `unit_value_krw_per_kg` | Export value divided by weight, in dollars and in won |
| `krw_per_usd` | Monthly average won per dollar |
| `*_yoy_pct` | Change from the same month a year earlier, in percent |

The newest month can be revised by customs in later releases; each update here replaces the whole file.

## Use

Also on Kaggle: [Korea Trade: Monthly Exports & Imports by Product](https://www.kaggle.com/datasets/rowanholt/korea-trade-monthly-exports-and-imports-by-product) (pulled from this repository weekly).
On Hugging Face: [holtnews/korea-trade-data](https://huggingface.co/datasets/holtnews/korea-trade-data).

To cite: HOLT NEWS, *Korea trade data: monthly exports and imports by product and country*, Zenodo, [doi:10.5281/zenodo.25519087](https://doi.org/10.5281/zenodo.25519087) (all versions).

Released under [CC0 1.0](LICENSE). A link back to the source and to [holtnews.com](https://holtnews.com/en/trade/index.html?from=github) is appreciated.
