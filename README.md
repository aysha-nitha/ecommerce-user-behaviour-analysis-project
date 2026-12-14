# E-Commerce User Behavior Analysis

**Tools:** Excel · SQL (SQLite via Python/pandas in Jupyter) · Tableau Public
**Live dashboard:** [E-Commerce User Behavior Dashboard on Tableau Public](https://public.tableau.com/views/ecommerce_project_17913270500660/Dashboard1)

![Dashboard preview](images/Ecommerce_User_Behaviour_Dashboard.png)

## Business question

Where do users drop off in the view → add-to-cart → purchase funnel, and do different acquisition channels and behavioral segments show patterns worth acting on?

## Dataset

A synthetic e-commerce clickstream dataset I generated for this project (generator script included), so the data has realistic structure and known messiness to clean.

| Table | Rows | Description |
|---|---|---|
| users | 2,000 | signup date, acquisition channel, country, primary device |
| sessions | 17,190 after cleaning | session start time and device |
| events | 94,816 | view / add_to_cart / remove_from_cart / purchase events |
| products | 150 | category and price |

> Because the data is synthetic, the patterns below reflect how it was generated. The project is a demonstration of the analysis workflow, not a claim about real-world e-commerce benchmarks.

## Workflow

### 1. Cleaning (Excel)
- Removed duplicate rows from all files (about 1% of sessions were duplicates, 17,362 → 17,190).
- Standardized text inconsistencies: casing and stray whitespace in `device`, lowercase entries in `country`.
- **Missing `acquisition_channel` (60 users):** filled with `UNKNOWN` instead of dropping, so those users stay in every downstream analysis.
- **Missing `product_id` in events (948 rows):** kept, because those events still count toward funnel analysis. They would be excluded from any product-level analysis.
- **Placeholder prices:** 3 products had a price of `-1`. This was a placeholder, not a real price, so I left the cells blank (true NULLs) and excluded those products from price-based analysis. Flipping the sign would have invented a price.

### 2. Analysis (SQL)
- **Funnel:** built both a simple version and a strict chained version (each stage must include the prior one) using CTEs. Both returned identical counts, confirming no "phantom" carts or purchases.
- **Funnel by channel and device:** device was joined through `sessions.device` (the device actually used) rather than the user's usual device, which avoids double counting.
- **Behavioral segmentation:** Window Shopper, Cart Abandoner, One-time Buyer, Repeat Buyer.
- **Cohort retention:** monthly signup cohorts, measured as the share of the *whole* cohort that purchased N months later.

### 3. Validation notes
- **Repeat Buyer definition:** my first definition (2+ purchase *events*) produced 984 repeat buyers. Purchases are logged one row per product, so a single multi-item checkout counted as "repeat." Redefining by distinct purchase *sessions* gave 798, and I used that.
- **Date format bug:** after the Excel export, dates were in `DD/MM/YYYY` format and SQLite's `strftime()` silently returned NULL. I parsed them with `dayfirst=True` in pandas and rewrote them as ISO timestamps.
- **Retention denominator:** dividing by month-0 purchasers produced retention above 100%. The fix was to use total cohort size.

## Key findings

- **The biggest drop-off is cart → purchase.** 2,000 users viewed products, 1,893 added to cart (94.7%), and 1,183 purchased (62.5% of carters, 59.2% overall).
- **Email is the strongest channel:** 64.1% overall conversion and 45.5% repeat buyers.
- **Paid Search is the weakest:** 55.8% conversion, 34.1% repeat buyers, and 40.4% cart abandoners. It brings users who engage readily but convert and return less often, which points to retargeting or cart-recovery opportunities.
- **Cart abandoners are the largest non-buying group:** 710 users (35.5%).
- **Segment sizes:** 798 Repeat Buyers, 710 Cart Abandoners, 385 One-time Buyers, 107 Window Shoppers.
- **Device barely matters:** purchasers were roughly balanced across Mobile (506), Desktop (498) and Tablet (496).
- **Retention peaks in months 1 to 2** at roughly 35 to 40% of a cohort purchasing, then fades to about 12% by month 6 for the earliest cohort. Month 0 is a partial period for most users, which is why month 1 is higher.

## Limitations
- Synthetic data, so findings illustrate method rather than real-world behavior.
- The `UNKNOWN` channel covers only 60 users, so its rates are less reliable.
- Cohorts from later months have fewer months of history.

