# Insights: Used-Car Listings Analysis

Findings from the Power BI report (`Automotive_Analysis.pbix`) on 9,223 cleaned car sale listings.

## Executive summary

1. **The typical car is cheaper than the average suggests.** The median listing is 9,500 while the average is 15,702. A small number of luxury cars (126 listings over 100K) pull the average up, so the median is the fairer "typical price".
2. **Age is the strongest price driver in the data.** 2014-2016 models average about 47K, almost four times the 2006-2010 average of about 12.5K. Price correlates more with model year (+0.39) than with mileage (-0.33).
3. **German brands dominate the market.** Volkswagen (899), Mercedes-Benz (831) and BMW (661) are the three most listed brands. Volkswagen is the mass-market volume leader (18% below the market average), while Mercedes-Benz listings average 29,757, about 90% above the market.
4. **Drivetrain and body type split the market into two tiers.** Full-drive (4x4) cars average about 32K, 3.6 times the front-drive average of about 8.8K. Crossovers are the priciest common body type.

## Market overview

| Metric | Value |
|---|---|
| Listings (after cleaning) | 9,223 |
| Average price | 15,702 |
| Median price | 9,500 |
| Average mileage | about 141,000 km |
| Registered listings | 94.0% |

**Price distribution:** most cars sit between 5K and 20K.

| Price band | Listings |
|---|---|
| Under 5K | 2,190 |
| 5K-10K | 2,744 |
| 10K-20K | 2,525 |
| 20K-50K | 1,307 |
| 50K-100K | 331 |
| 100K+ | 126 |

## Body type

- Sedans are the most common body type (3,564 listings).
- Crossovers average about 30.1K, but their median is 20K. The gap shows a long tail of expensive SUVs, so average vs median is worth checking before quoting a "typical" price for any segment.

## Brands and models

| Brand | Listings | Avg price | vs market |
|---|---|---|---|
| Volkswagen | 899 | 12,842 | -18% |
| Mercedes-Benz | 831 | 29,757 | +90% |
| BMW | 661 | 22,988 | +46% |

- The most listed single model is the Mercedes-Benz E-Class (186 listings).
- Mercedes-Benz is both high volume and high price, which makes it the most valuable brand segment in the dataset. Volkswagen leads on volume but sits below the market average, a mass-market brand.

## Engine and drivetrain

- **Fuel type:** petrol is the most common engine type (46.2% of listings). Diesel cars list highest (average about 18.6K) and gas (LPG) cars lowest (about 9.5K), which fits LPG conversions being common on older, cheaper cars.
- **Drive type:** full 32.1K vs front 8.8K average price. 491 listings have no drive type recorded and are excluded from that comparison.

## Age, mileage and registration

- Prices rise slowly until about 2010 and then steeply for newer model years.
- Listings peak around the 2008 model year, so most of the market is 5-10 year old cars.
- Higher-mileage models cluster at lower prices, but mileage explains less of the price than age does (the two are related: older cars have more km).
- Unregistered cars (6% of listings) average only about 4K, so they are mostly older or damaged cars sold cheaply.

## Data quality notes

- 113 duplicate rows and 240 zero-price rows (missing prices) were removed: 9,576 raw rows down to 9,223.
- Zero-mileage rows were kept, because they are mostly 2016 models and likely genuinely new.
- Missing engine volumes ("NA") were converted to nulls so they don't distort averages.
- The CSV is Windows-1251 encoded. Reading it with the right encoding fixed garbled Cyrillic model suffixes.

## Recommendations (if this were a dealer or marketplace)

- **Quote medians, not averages,** in pricing guidance and search filters, because the price distribution is heavily right-skewed.
- **Feature 2012+ premium German cars and 4x4s** in promoted listings: they carry the highest prices and so the most commission value.
- **Flag listings with missing price or drive type** at submission. 2.5% of listings had no price and 5% had no drive type, which weakens buyer search and any pricing model.
- **Next analysis:** a simple price model (year, mileage, brand, drive, engine type) to suggest a fair price for each new listing.
