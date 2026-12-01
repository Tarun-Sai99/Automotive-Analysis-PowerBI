# Automotive Analysis using Power BI

An end-to-end data analysis project on 9,000+ used-car sale listings, built in Power BI Desktop as a Data Analyst portfolio project: data cleaning in Power Query, a DAX measure layer, and a four-page interactive report.

![Overview page](docs/screenshots/01_overview.jpg)

## Key findings

- The **median** listing price is 9,500 while the **average** is 15,702: prices are heavily right-skewed by a small luxury segment.
- **Model year** drives price more than mileage: 2014-2016 cars average about 47K vs about 12.5K for 2006-2010.
- **Mercedes-Benz** listings average about 90% above the market, and full-drive cars cost 3.6x front-drive cars.

Full write-up: [INSIGHTS.md](INSIGHTS.md). Report as PDF: [docs/Automotive_Analysis_Report.pdf](docs/Automotive_Analysis_Report.pdf).

## Skills demonstrated

- **Power Query (M):** type fixes, null handling, full-row deduplication, outlier filtering, file encoding fix, text translation step
- **DAX:** `CALCULATE`, `ALL` / `REMOVEFILTERS`, `VAR` / `RETURN`, `RANKX`, `SELECTEDVALUE`, `DIVIDE`, `MEDIAN`, calculated columns with `SWITCH(TRUE())`
- **Report design:** KPI cards, Top N and advanced visual filters, slicers, custom theme, report page tooltip, drill-through, mobile layout
- **Version control:** report saved as a Power BI Project (PBIP) so every visual and measure is diffable in Git

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `Automotive_Analysis.pbix`, or open `pbip/Automotive_Analysis.pbip` for the project version.
3. The data source path points to `car_ad.csv`. If prompted, go to **Transform data > Data source settings** and point it at your copy of the CSV.

## Report pages

| Page | What it answers |
|---|---|
| Overview | What does the market look like? KPIs, price bands, body types, top brands |
| Trends | What drives price? Model year, mileage, engine type |
| Brand Deep Dive | Slice by brand, body, engine and year; models table; drive types |
| Brand Detail | Drill-through for a single brand |
| Brand Tooltip | Hover card for any brand |

## Dataset

`car_ad.csv`: about 9,576 used-car listings, inspired by the Kaggle "Car Sale Advertisements" dataset.

| Column | Description |
|---|---|
| car | Manufacturer / brand |
| price | Listing price |
| body | Body type (sedan, crossover, van, ...) |
| mileage | Mileage |
| engV | Engine volume (litres) |
| engType | Engine / fuel type |
| registration | Whether the car is registered |
| year | Model year |
| model | Model name |
| drive | Drive type (front, rear, full) |

## Project plan

| Day | Focus | Status |
|---|---|---|
| 1 | Import CSV and clean data in Power Query | Done |
| 2 | Outlier handling, data model, core DAX measures | Done |
| 3 | Overview dashboard: KPIs, price distribution, listings by body type and brand | Done |
| 4 | Trend analysis: price vs year, mileage vs price, engine type breakdown | Done |
| 5 | Brand and segment deep dive with slicers | Done |
| 6 | Polish: theme, report page tooltip, drill-through, mobile layout | Done |
| 7 | Final review, insights write-up, PDF export | Done |

## Day 1: Data import and cleaning

- Imported `car_ad.csv` with **Get Data > Text/CSV > Transform Data**, so cleaning happens in Power Query before loading.
- **Engine volume (`engV`)**: the column was text with `"NA"` strings mixed in. Replaced `"NA"` with null and changed the type to Decimal Number, so missing values are handled correctly in calculations.
- **Duplicates**: removed true full-row duplicates with `Table.Distinct` across all columns (deduplicating on a single column would wrongly drop distinct cars that share a value).
- **Noted for Day 2**: listings with `price = 0` or `mileage = 0` looked suspicious and were investigated on Day 2.

## Day 2: Outlier handling and core DAX measures

- **Price = 0**: 240 listings (about 2.5%) had a price of 0. These are missing prices, not free cars, and would drag every average down, so they were removed in Power Query (`Table.SelectRows(..., each [price] <> 0)`, step "Removed zero prices").
- **Mileage = 0**: kept. Most of these are 2016 models, so they are most likely genuinely new cars.
- **Row count**: 9,576 raw listings → 9,223 after removing 113 duplicate rows (Day 1) and 240 zero-price rows (Day 2).
- **Data model**: a single clean table (`car_ad`), so no relationships are needed at this stage.
- **DAX measures**: Total Listings, Avg Price and Avg Mileage, checked with card visuals. See [MEASURES.md](MEASURES.md).

## Day 3: Overview dashboard page

The first report page, **Overview**, answers "what does this market look like?" at a glance.

- **KPI cards**: Total Listings (9,223), Avg Price (15,702), Median Price (9,500), Avg Mileage (141K km). Measures now use a `#,0` format string so cards show exact numbers instead of "9K".
- **Price distribution**: a new calculated column, `Price Band` (Under 5K, 5K-10K, 10K-20K, 20K-50K, 50K-100K, 100K+), plotted as a column chart. A hidden `Price Band Order` column is set as its *Sort by column* so the bands appear in price order, not alphabetical order.
- **Listings by body type** and **Top 10 brands by listings**: bar charts sorted by `Total Listings`. The brand chart uses a visual-level **Top N filter** (top 10 by Total Listings).
- **Average vs median price by body type**: shows how skewed prices are. Crossovers average 30K but the median is 20K, because a few luxury SUVs pull the average up.
- **New measures**: `Median Price` and `% of Listings` (uses `CALCULATE` + `ALL` to compare against the whole market). See [MEASURES.md](MEASURES.md).

Key takeaway: the median listing costs 9,500 while the average is 15,702. Prices are right-skewed, so the median is the more honest "typical price".

## Day 4: Trends page

The **Trends** page looks at what drives price.

- **Average and median price by model year** (line chart, 1990-2016, continuous axis). Prices climb slowly until about 2010 and then steeply: 2014-2016 cars average about 47K versus about 12K for 2006-2010 models. The tooltip also shows `Price vs 1 Year Older %`.
- **Listings by model year** (column chart): the market is dominated by 2005-2013 cars, with a peak around 2008.
- **Mileage vs price** (scatter chart, top 50 models by listings via a Top N filter): each bubble is a model, sized by listing count. Higher-mileage models cluster at lower prices (price/mileage correlation about -0.33 at the listing level).
- **Listings by engine type** (donut) and **price by engine type** (columns): petrol is the most common (46%), diesel lists highest (avg about 18.6K), and gas (LPG) cars are the cheapest (avg about 9.5K).
- **Visual-level filter**: the time charts use an advanced filter `year >= 1990`, because pre-1990 listings are too few to plot meaningfully.
- **New measures**: `Avg Engine Volume` and `Price vs 1 Year Older %`, which introduces DAX **variables** (`VAR` / `RETURN`) and `REMOVEFILTERS`. See [MEASURES.md](MEASURES.md).

## Day 5: Brand & Segment Deep Dive page

An interactive page for exploring any slice of the market.

- **Slicers**: Brand, Body type and Engine type (dropdowns) and Model year (range slider). Every visual on the page responds to them.
- **KPI cards**: Total Listings, Avg Price, **Avg Price vs Whole Market** and **Registered Listings %**.
- **Models table**: brand, model, listings, average and median price, average mileage and engine volume, sorted by listings. With no filters, the Mercedes-Benz E-Class (186 listings) is the most listed model.
- **Price by drive type**: full (4x4) drive cars average about 32K versus about 9K for front-drive cars. 491 listings with an unknown drive type are excluded with a visual-level filter.
- **Average price of the 15 most-listed brands**: Top N filter on listings, sorted by price, with the brand's rank in the tooltip.
- **New measures**: `Price vs Market %` (`ALL` ignores the slicers to get the market baseline), `Registered %` (`CALCULATE` with a filter argument) and `Brand Rank` (`RANKX`). See [MEASURES.md](MEASURES.md).

Try it: pick **BMW** in the Brand slicer and the "vs Whole Market" card shows how much of a premium BMW listings carry over the average car.

## Day 6: Polish

- **Custom theme** (`AutomotiveTheme.json`): one colour palette (blue, navy, orange), a light grey page background, rounded white cards with a soft shadow, and consistent padding. A theme styles every visual at once, so new visuals match automatically instead of being formatted one by one.
- **Report page tooltip** ("Brand Tooltip", 480x270, hidden in view mode): hovering a brand bar on the Overview or Brand pages shows a mini report card for that brand (listings, rank, average and median price, premium vs market) instead of the default one-line tooltip.
- **Drill-through page** ("Brand Detail"): right-click any brand and choose **Drill through > Brand Detail** to open a page filtered to that brand, with its price trend by year, engine mix, body types and model table. A back button returns to the page you came from. The page title uses the `Selected Brand` measure (`SELECTEDVALUE`), so it always names the brand being shown.
- **Mobile layout**: the Overview, Trends and Brand pages have a phone layout (stacked KPI cards, then charts), so the report is readable in the Power BI mobile app.
- **Fixed garbled model names**: the CSV is encoded in Windows-1251 (Cyrillic), so a few Ukrainian model suffixes showed as unreadable characters. The import now uses `Encoding=1251`, and a Power Query step translates the suffixes ("пасс." to "(passenger)", "груз." to "(cargo)"). The row count is unchanged at 9,223.

### Screenshots

| Overview | Trends |
|---|---|
| ![Overview](docs/screenshots/01_overview.jpg) | ![Trends](docs/screenshots/02_trends.jpg) |
| **Brand Deep Dive** | **Brand Detail (drill-through, BMW)** |
| ![Brand Deep Dive](docs/screenshots/03_brand_deep_dive.jpg) | ![Brand Detail](docs/screenshots/04_brand_detail_drillthrough.jpg) |

Report page tooltip on hover:

![Tooltip](docs/screenshots/05_report_page_tooltip.jpg)

## Day 7: Final review and insights

- Reviewed every page with and without filters, and checked the key numbers in the report against an independent calculation in Python (pandas), which matched.
- Wrote up the findings and recommendations in [INSIGHTS.md](INSIGHTS.md).
- Exported the report pages to [a PDF](docs/Automotive_Analysis_Report.pdf) for reviewers without Power BI.
- Tidied the README: summary, key findings, skills, how to open, and page guide at the top.

## Files

- `Automotive_Analysis.pbix`: the Power BI report (open with Power BI Desktop)
- `MEASURES.md`: DAX measure definitions and notes
- `INSIGHTS.md`: findings and recommendations
- `docs/Automotive_Analysis_Report.pdf`: PDF of the report pages
- `docs/screenshots/`: screenshots of each report page
- `pbip/`: the same report saved as a Power BI Project (PBIP). The model is stored as TMDL and each visual as JSON, so changes are readable in Git diffs.

## Tools

Power BI Desktop, Power Query (M), DAX
