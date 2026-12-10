# E-Commerce Sales & Customer Analytics Dashboard

End-to-end analytics project: **Python + Excel** for cleaning, **SQL** for business metrics, **Power BI** for the interactive dashboard.

> **About the data:** the 50K+ transaction dataset is **synthetic** (seeded, reproducible), generated to behave like a real Indian e-commerce store, including realistic mess (duplicates, mixed date formats, inconsistent spellings, missing values). Insights below are therefore illustrative. Say this plainly in interviews, or swap in a real dataset and re-run steps 2-5 (column mapping needed).

## Project at a glance
| | |
|---|---|
| Period | Jan 2024 - Dec 2025 (24 months) |
| Raw rows | 52,648 order lines (651 duplicates plus 17 other logged issue types) |
| Clean rows | 51,932 order lines, 30,514 orders, 8,997 customers |
| Realised revenue (Delivered) | INR 29.36 crore (293.6M) |
| Profit / margin | INR 7.17 crore / 24.4% |
| Avg order value | INR 10,312 |
| Repeat customer rate | 65.4% |

## Folder structure
```
python/    01_generate_raw_data.py   -> data/raw/raw_ecommerce_orders.csv
           02_clean_data.py          -> data/clean/fact_orders, dim_products, dim_date, data_quality_log
           03_customer_rfm.py        -> data/clean/dim_customers.csv (RFM segmentation)
           04_run_sql.py             -> builds SQLite DB, runs all queries, saves sql/results/*.csv
           05_build_excel.py         -> excel/ecommerce_analytics_workbook.xlsx
sql/       01_schema_and_load.sql, 02_analysis_queries.sql (12 query groups), results/
excel/     ecommerce_analytics_workbook.xlsx (9 sheets, 340 live formulas, 2 charts)
powerbi/   POWERBI_BUILD_GUIDE.md (model, DAX, 4 pages), theme.json, data/ (import-ready CSVs)
```
Run order: `pip install -r requirements.txt`, then `python python/01_...py` through `05_...py` from the project root.

## 1. Data cleaning (Python / Excel)
Logged row by row in `data/clean/data_quality_log.csv` and the **Data_Quality_Log** sheet. Highlights:
- 651 exact duplicate rows removed.
- Category, status, payment method and city standardised (about 6,000 category variants such as `ELECTRONICS`, `home and kitchen `; aliases like Bangalore -> Bengaluru, COD -> Cash on Delivery).
- Three date formats parsed into one; 150 missing dates, 107 recovered from other lines of the same order, 43 unrecoverable rows dropped.
- 294 discounts stored as text (`"10%"`) converted; missing price / cost / product name repaired from the product master; missing segment / city filled from the customer's other orders; payment method filled from the same order.
- Validation checks (qty, price, discount range) and derived fields: gross sales, discount amount, net revenue, cost, profit, region, year/quarter/month, festive-season flag.
- **Business rule:** only `Delivered` lines count as realised revenue and profit; returns and cancellations are tracked separately.

## 2. SQL analysis
`sql/02_analysis_queries.sql` covers revenue, profit margin, AOV, MoM and YoY growth (window functions, `LAG`), category performance, top products with `RANK() OVER (PARTITION BY ...)`, discount-band margin, repeat-purchase rate, **monthly cohort retention** (CTEs), segment, region and payment analysis, and festive-season lift. Written in SQLite-compatible SQL and tested; for MySQL/PostgreSQL only date helpers (`SUBSTR`, `CAST`) need small changes.

## 3. Key findings
1. **Electronics is the volume engine but the margin problem.** 52% of revenue at only 16.4% margin, versus Fashion (15% of revenue at 42.1%) and Beauty (41.6%). Electronics earns INR 2.5 crore profit; Fashion earns INR 1.9 crore on about a third of the revenue.
2. **Discounts erode Electronics margin fast:** 21.7% margin with no discount, falling to 8.0% at 11-15% off. Six above-average-revenue products (Lite Tracker, Nova X1, Orbit 5G, Pixel Edge, ANC Elite, Kids Safe Headset) earn under 15% margin. Worth testing a discount cap or bundling accessories.
3. **Festive season matters.** Oct-Nov months bring 1.8-2.0x the average monthly revenue of other months and about 26-29% of annual revenue in two months, so inventory and campaign planning should front-load Q4.
4. **A small group drives most revenue.** Champions + Loyal customers are 40% of buyers but 74% of revenue. 777 **At Risk** customers hold INR 1.74 crore of past revenue: a clear win-back target.
5. **Business buyers are worth more.** Corporate and Small Business are 39% of customers but 59% of revenue, with AOV of about INR 12K versus INR 8.5K for consumers.
6. **Returns hurt specific spots.** Fashion return rate is 14.6% (others 3-7%); Cash on Delivery orders return at 11.5% versus 6-8% for prepaid methods. Returned lines represent about INR 2.5 crore of revenue.
7. **Retention is the growth lever.** Only about 14% of a monthly cohort orders again in the next month; moving that figure is worth more than the same spend on acquisition.
8. **Regional gap.** South contributes 33% of revenue; East only 15%, the clearest expansion region. Top cities: Delhi, Mumbai, Bengaluru.
9. **Growth:** 2025 revenue of INR 19.9 crore vs INR 9.4 crore in 2024 (+111%), partly driven by synthetic customer growth.

## 4. Power BI
Follow `powerbi/POWERBI_BUILD_GUIDE.md`: star-schema model, 20 DAX measures, four pages (Executive Overview, Product Performance, Customer Analytics, Returns & Operations), slicers, KPI cards, trend and category views. The guide ends with expected values so you can verify your cards.

## Resume bullets
**E-Commerce Sales & Customer Analytics Dashboard** | Python, Excel, SQL, Power BI
- Analyzed 50K+ e-commerce transactions (INR 29 crore revenue, 8.8K customers) to uncover sales trends, customer behavior, product performance and profitability.
- Cleaned and transformed raw data with Python and Excel, resolving duplicates, mixed date formats, inconsistent categories and missing values; documented every fix in a data-quality log.
- Wrote SQL (CTEs, window functions) for revenue, profit margin, AOV, repeat-purchase rate, cohort retention and category performance.
- Built an interactive Power BI dashboard with KPI cards, filters, sales trends and category views; identified that Electronics drives 52% of revenue at a 16% margin and that 40% of customers generate 74% of revenue, supporting discount and retention recommendations.

## Dashboard preview
![Executive Overview](screenshots/page1_overview.png)
![Product Performance](screenshots/page2_products.png)
![Customer Analytics](screenshots/page3_customers.png)
![Returns](screenshots/page4_returns.png)
