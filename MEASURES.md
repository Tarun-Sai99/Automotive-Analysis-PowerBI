# DAX Measures

All measures live in the `car_ad` table.

| Measure | DAX | What it returns |
|---|---|---|
| Total Listings | `Total Listings = COUNTROWS(car_ad)` | Number of listings in the current filter context |
| Avg Price | `Avg Price = AVERAGE(car_ad[price])` | Average listing price |
| Avg Mileage | `Avg Mileage = AVERAGE(car_ad[mileage])` | Average mileage (in thousands of km) |
| Median Price | `Median Price = MEDIAN(car_ad[price])` | Middle listing price, robust to a few very expensive cars (Day 3) |
| % of Listings | `% of Listings = DIVIDE([Total Listings], CALCULATE([Total Listings], ALL(car_ad)))` | Share of all listings in the current filter context (Day 3) |
| Avg Engine Volume | `Avg Engine Volume = AVERAGE(car_ad[engV])` | Average engine size in litres; blanks (former "NA") are ignored (Day 4) |
| Price vs 1 Year Older % | see below | How much more (or less) cars of this model year cost than cars one year older (Day 4) |

```dax
Price vs 1 Year Older % =
VAR CurrentYear = MAX(car_ad[year])
VAR ThisYearPrice = [Avg Price]
VAR PrevYearPrice =
    CALCULATE([Avg Price], REMOVEFILTERS(car_ad[year]), car_ad[year] = CurrentYear - 1)
RETURN DIVIDE(ThisYearPrice - PrevYearPrice, PrevYearPrice)
```
| Price vs Market % | `Price vs Market % = DIVIDE([Avg Price], CALCULATE([Avg Price], ALL(car_ad))) - 1` | How much more or less the current selection costs than the whole market (Day 5) |
| Registered % | `Registered % = DIVIDE(CALCULATE([Total Listings], car_ad[registration] = "yes"), [Total Listings])` | Share of listings that are registered (Day 5) |
| Brand Rank | `Brand Rank = IF(HASONEVALUE(car_ad[car]), RANKX(ALL(car_ad[car]), [Total Listings]))` | A brand's rank by number of listings, 1 = most listed (Day 5) |
| Selected Brand | `Selected Brand = SELECTEDVALUE(car_ad[car], "All brands")` | Dynamic title text on the Brand Detail drill-through and tooltip pages (Day 6) |

## Calculated columns

| Column | DAX | Why |
|---|---|---|
| Price Band | `SWITCH(TRUE(), car_ad[price] < 5000, "Under 5K", car_ad[price] < 10000, "5K-10K", ..., "100K+")` | Groups prices into bands for the price distribution chart (Day 3) |
| Price Band Order | `SWITCH(TRUE(), car_ad[price] < 5000, 1, ..., 6)` (hidden) | Used as *Sort by column* for Price Band so bands sort by price, not alphabetically (Day 3) |

## Notes

- **Measure vs calculated column:** a calculated column is computed once per row at refresh and stored, so it can go on an axis or slicer (Price Band). A measure is computed at query time for the current filters, so it reacts to slicers but can't be an axis.
- **`SWITCH(TRUE(), ...)`** is the DAX pattern for an if / else-if chain: it returns the result of the first condition that is true.
- **`CALCULATE` + `ALL`:** `ALL(car_ad)` removes every filter on the table, so `CALCULATE([Total Listings], ALL(car_ad))` is always the grand total (9,223). Dividing by it gives a share of the whole market.
- **Variables (`VAR` / `RETURN`)** store an intermediate result once, which makes long measures readable and avoids computing the same thing twice. `CurrentYear` is captured *before* `CALCULATE` changes the filter context, which is why it still holds the year on the chart axis.
- **`REMOVEFILTERS(car_ad[year])`** clears the axis filter for year so `CALCULATE` can apply its own filter (`year = CurrentYear - 1`).
- **`CALCULATE` with a filter argument** (`car_ad[registration] = "yes"`) changes the filter context for just that calculation, so `Registered %` is "registered listings / all listings" for whatever is selected.
- **`RANKX(ALL(car_ad[car]), [Total Listings])`** ranks the current brand against *all* brands. `ALL` matters: without it, the brand on the row would only be ranked against itself and always be 1. `HASONEVALUE` returns blank in totals, where a rank makes no sense.
- **`SELECTEDVALUE(column, alternate)`** returns the value when exactly one is in the current filter context, and the alternate text otherwise. On a drill-through page the brand is filtered to one value, so the title reads "BMW"; with no filter it falls back to "All brands".
- **`DIVIDE`** is used instead of `/` because it returns blank instead of an error when the denominator is 0.

- **Measures vs columns:** measures are calculated on the fly for whatever filters are active (a slicer, a clicked bar), so `Total Listings` recounts automatically when you filter to one brand.
- **Column references** use the `Table[Column]` syntax, e.g. `car_ad[price]`.
- **Units:** `mileage` is stored in thousands of km, so an Avg Mileage of 141 means about 141,000 km.

## Results on the cleaned data (Day 2)

| Measure | Value |
|---|---|
| Total Listings | 9,223 |
| Avg Price | 15,702 |
| Median Price | 9,500 |
| Avg Mileage | 141 (thousand km) |
