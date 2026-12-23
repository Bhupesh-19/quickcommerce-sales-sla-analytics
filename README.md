# Quick-Commerce Sales & Delivery SLA Analytics

An end-to-end Data Analytics project analyzing 4,500 quick-commerce orders across 5 Indian cities using **SQLite** for data cleaning/modeling and **Power BI** for interactive KPI and operations reporting.

## Key Business Insights
- **Revenue Leader:** Bengaluru drives the highest net revenue and gross profit across the 5 cities tracked.
- **Operational Bottleneck:** Hyderabad shows a higher late-delivery share compared to other markets, highlighting a targeted SLA review opportunity.
- **Overall Performance:** ₹1.60M Net Revenue | ₹444.59K Gross Profit | 27.80% Gross Margin | ₹355.33 AOV | 82.36% On-Time Delivery.
- **Delivery Quality:** 11.72 minutes average actual delivery time with a 4.20/5.00 average delivery rating across 4,500 orders.

## Dashboard Preview

### 1. Executive Overview
Tracks headline financial KPIs, city-wise revenue vs. profit, category performance, monthly revenue trends, and membership tier split.
![Executive Overview](Executive%20Overview.png)

### 2. Delivery & SLA Operations
Monitors On-Time Delivery %, city-level SLA breakdowns, average delivery time by rider partner, and a detailed partner/city drill-down table.
![Delivery & SLA Operations](Delivery-SLA-Operations.png)

## Tools & Skills Used
- **SQL (SQLite):** Raw data auditing, deduplication, city standardization, and multi-table joins across `orders`, `customers`, `products`, and `delivery`.
- **Power BI (DAX & Data Modeling):** Authored 6 core DAX measures (`Total Orders`, `Total Net Revenue`, `Total Gross Profit`, `Gross Margin %`, `Average Order Value`, `On-Time Delivery %`) and built a 2-page interactive report with dynamic city filtering.

## Repository Contents
- `SQL project.pbix` — Interactive Power BI dashboard file
- `customers.csv`, `delivery.csv`, `orders.csv`, `products.csv` — Source datasets
- `Executive Overview.png` — Page 1 dashboard screenshot
- `Delivery-SLA-Operations.png` — Page 2 dashboard screenshot
