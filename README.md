# Wine Sales Analysis – Excel Dashboard Project

## Objective
Analyse four years of wine sales (2010–2013) in Excel and build an interactive dashboard that shows revenue, orders and units sold by time, segment, region and state.

## Dataset
| Item | Detail |
|---|---|
| Source file | `WineSales_Project.xlsx` (sheets: raw data, Dashboard) |
| Records | 9,367 order lines (6,429 unique orders, 2,373 customers) |
| Period | 1 Jan 2010 – 31 Dec 2013 (orders placed) |
| Country | Australia (8 states and territories) |
| Columns | Order ID, customer, freight mode, segment, region, priority, sub segment, state, item, packaging, city, order and dispatch dates, quantity, discount %, unit price, freight expense, revenue |

## Dashboard Features
- KPI cards: Overall Revenue, Total Orders, Total Unit Count
- Pivot tables and charts: revenue by year, orders by year, units by state
- Slicers: **Segment** and **Region** (the dashboard pivots currently show one filtered selection; clear the slicers to see the full data)
- Helper columns added to the raw data: **Quarters** and **Years**

## Key Results (full data)
| Metric | Value |
|---|---|
| Total revenue | **9,240,379** |
| Total units sold | **129,284** |
| Order lines / unique orders | 9,367 / 6,429 |
| Total freight expense | 119,699 (1.3% of revenue) |

## Key Insights
- Revenue grew from 1,974,080 in 2010 to 2,940,105 in 2013 (**+49%**).
- **Q4** is the strongest quarter (39.6% of revenue), probably because of festive demand.
- **Rose / Sparkling Wine** earns the most revenue (40.9%), while **Red Wine** sells the most units (55% of units) but earns only 24.4% of revenue.
- **South** region and **New South Wales** state lead in revenue (36.3% and 27.7%).
- **Express Road Cargo** carries 51.2% of revenue; Air Cargo carries 40.9% from far fewer units.

## Data Notes
- `Revenue` = Quantity × Unit Price. The discount % is **not** applied. Revenue after discount would be about **8,789,550**.
- The dashboard card "Total Orders" shows 9,367, which is the number of order lines. Unique orders are 6,429.
- Some sub segments do not match the segment (for example "Sangiovese Rose" under White Wine), and some item names do not match the segment. Results by sub segment and item should be read with care.

## Excel Skills Used
Pivot tables, pivot charts, slicers, KPI cards, date grouping (year / quarter), data cleaning and validation.

## Files
- `WineSales_Project.xlsx` – workbook with raw data and dashboard
- `Project_Report.pdf` – full project report
- `README.md` – this file

## Author
Avani Vyas – [GitHub](https://github.com/AvaniVyasSurat)
