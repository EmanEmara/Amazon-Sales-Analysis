# Amazon Sales Analysis (Excel Dashboard)

An exploratory sales analysis of ~129K Amazon India (apparel) order lines, built in Excel with pivot tables, slicers and a multi-page dashboard.

## Dataset

| | |
|---|---|
| Source | Public Amazon India sales dataset |
| Rows | 128,975 order lines (120,378 unique orders) |
| Period | 31 Mar 2022 to 29 Jun 2022 |
| Columns | Order ID, Date, Status, Fulfilment, Service level, Style, Category, Size, Qty, Amount, Ship city/state, B2B, Cancellation |
| Currency | INR |

## Workbook structure

- **Amazon_Sales**: raw order data
- **Sales Overview**: headline KPIs
- **Region**: sales by state and city
- **Products**: category and status breakdown
- **Pivot Tables** (sales, products, region): the pivots behind each dashboard page

## Headline KPIs

- **Total sales:** ₹78.6M
- **Units sold:** 116,649
- **Order lines:** 128,975
- **Average order value:** ₹609
- **Cancellation rate:** 14.2% (18,332 cancelled lines)

## Key findings

1. **Sets and kurtas drive the business.** Set (₹39.2M) and Kurta (₹21.3M) make up about 77% of revenue. Western Dress is third at ₹11.2M. Dupatta, Saree and Bottom are negligible.
2. **Sales are concentrated geographically.** Maharashtra (₹13.3M) and Karnataka (₹10.5M) lead, followed by Telangana, Uttar Pradesh and Tamil Nadu. Bengaluru is the top city (₹7.3M), then Hyderabad and Mumbai.
3. **Amazon fulfilment outperforms merchant fulfilment.** Amazon fulfils about 70% of orders and has a lower cancellation rate (12.8% vs 17.5% for Merchant).
4. **Expedited shipping cancels less than Standard** (12.9% vs 17.1%) and brings in about 69% of revenue.
5. **Demand is centred on mid sizes.** M, L and XL lead unit sales.
6. **The business is almost entirely B2C.** B2B is under 1% of revenue.

## Data cleaning notes

- **Date format issue:** dates with a day of 12 or less were read with day and month swapped, which shows up as fake January to March sales. Swapping them back gives the true window of 31 Mar to 29 Jun 2022 (about ₹28.8M in April, ₹26.2M in May and ₹23.4M in June). If you build monthly charts, fix this first.
- 33 rows are missing ship city, state and postal code.
- 10,138 rows have `Amount = 0`, mostly cancelled or pending orders.
- 8,597 repeated Order IDs are multi-item orders, so one row is an order line, not an order.

## Tools

Microsoft Excel (PivotTables, slicers, charts). Analysis cross-checked in Python (pandas).

## Possible next steps

- Cancellation drivers by state and fulfilment type
- Return and cancellation cost estimate
- Rebuild the dashboard in Power BI or Tableau
- Forecast demand by category

## About

Built as part of my data analytics learning journey. Feedback welcome.
