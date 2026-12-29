# Cafe Sales Performance Dashboard

A one-page Power BI dashboard built from a messy cafe sales dataset (2023), cleaned with Power Query.

![Dashboard](dashboard.png)

## Questions
- How much did the cafe sell, and how did sales change by month?
- Which products bring in the most sales?
- How do customers pay, and how do they order (in-store or takeaway)?

## Data cleaning (Power Query)
- Replaced `ERROR` and empty values in payment method and order type with `UNKNOWN`
- Recovered unit prices from total spent and quantity where possible
- Removed rows with no usable quantity or price
- Recalculated total sales as quantity × price
- Renamed `Location` to `Order Type`
- Assigned item names from the unit price

## Key results
| Metric | Value |
|---|---|
| Orders | 8,733 |
| Total sales | 77,966.50 |
| Best month | June (6,678) |
| Weakest month | February (6,055) |

- Monthly sales are fairly stable, between about 6,000 and 6,700.
- Cash, credit card and digital wallet are used almost equally (about 23% of sales each).
- In-store (30.5%) and takeaway (29.7%) sales are very close.

## Limitations
- Payment method is unknown for 30.9% of sales, and order type for 39.8%.
- 137 orders have no date, so they are not in the monthly trend.
- Items were named from their price. Products that share a price are grouped together, so item-level results (especially `Cake` at 3.0 and `Smoothie` at 4.0) should be read with caution.

## Tools
Power BI Desktop, Power Query, DAX

## File
[Cafe_Sales_Dashboard.pbix](Cafe_Sales_Dashboard.pbix)
