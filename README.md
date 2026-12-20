# Finnish E-commerce Profitability — Excel Analysis

## Question
Which products, customers, regions and discount levels actually make money for a Finnish online store, and where are sales hiding weak profit, returns or cancellations?

## Data
Synthetic e-commerce order data generated for portfolio practice (December 2026). It is not real customer or company data and contains no personal data. Results describe the synthetic dataset only — they are not findings about a real store.

- 1,200 unique orders after cleaning
- 1,025 completed, 99 returned (8.25%), 76 cancelled (6.33%)
- Headline KPIs use *completed orders only*

## Tools
Microsoft Excel — Power Query, Excel Tables, SUMIFS / COUNTIFS, PivotTables with a calculated field, linked dashboard KPI tiles and charts.

## Cleaning (Power Query)
- Fixed a leading-space header (` Sales`)
- Trimmed and proper-cased text fields; standardised category spelling variants (e.g. Home And Living → Home & Living)
- Parsed mixed-format dates using Finnish locale
- Converted text numbers and decimal-comma prices to numbers
- Removed blank rows and exact duplicates: 1,235 raw rows → 1,200 unique orders
- Loaded as qryOrders / tblOrders

## Method
- KPI reconciliation first: every grouped table (category, segment, region, discount) reconciles back to the completed-order totals, difference 0
- Margin is always Profit ÷ Sales — percentages are never summed
- Discount margin is a PivotTable calculated field (=Profit/Sales) inside the pivot, so it stays correct when filtered

## Headline results (completed orders)
| KPI | Value |
|---|---|
| Orders | 1,025 |
| Sales | €443,576 |
| Profit | €42,285 |
| Margin | 9.53% |
| Units | 1,753 |

## Key findings
1. *Electronics drives sales, not profit.* It is 71.79% of sales (€318,438) at only 3.99% margin — the lowest of any category.
2. *Home & Living is the profit engine.* €18,456 profit (about 44% of total profit) at 23.83% margin on about 17% of sales; Beauty has the best margin, 28%, on only about 5% of sales (€23,048).
3. *Deep discounts destroy margin.* Margin falls from 13.63% at 0% discount to 2.66% at 20% and −0.97% (a loss) at 30%.
4. *Regions differ.* Helsinki leads sales (31.77%) and profit; Espoo has the weakest margin at 8.37%; Rovaniemi the best at 11.10%, on a small base. Segment margins are similar (9.4–9.8%), with Consumer the largest segment.
5. *Returns and cancellations leak value.* 99 returns (8.25%) and 76 cancellations mean 175 of 1,200 orders never completed — €67,749 of order value lost without a sale.

## Dashboard
![Profit by Category](Profit%20by%20category.png)

![Margin by Discount](Margin%20by%20discount.png)

## Limitations
- Synthetic data: patterns were designed in, so findings show method, not market truth
- No date-based trend, customer-level, or shipping-cost analysis in this version
- Return reasons are not in the data, so leakage is quantified but not explained

## Files
- Project 2 Finnish ecommerce sales.xlsx — analysis workbook with Clean, Analysis, Pivot and Dashboard sheets
- Profit by category.png and Margin by discount.png — chart screenshots
- README.md — this file

## What I learned
- Cleaning in Power Query (trim/clean, proper case, Finnish-locale dates, decimal commas) is faster and more repeatable than fixing cells by hand.
- Reconciling every grouped table back to the headline KPIs catches mistakes early — all my tables tie to 1,025 orders / €443,576 sales / €42,285 profit.
- Margin must be calculated as Profit ÷ Sales at each level; summing percentages gives a meaningless number.
- A PivotTable calculated field keeps margin correct under filtering, unlike a helper column outside the pivot.
- A dashboard needs the insight sentences next to the charts — numbers alone do not tell a manager what to do.
