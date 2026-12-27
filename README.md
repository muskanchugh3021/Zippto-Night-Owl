# Zippto-Night-Owl
Zepto delivery data analysis: KPIs, weekly trends, unit economics, hourly SLA, A/B experiment impact, and interactive Tableau Public dashboard.
# Zepto Delivery Data Analysis

An end-to-end analysis of Zepto delivery performance covering KPIs, weekly order/GMV trends, unit economics, hourly SLA performance, A/B experiment impact, and store-level drill-downs.

## Live Dashboard
- **Tableau Public:**https://public.tableau.com/app/profile/muskan.chugh3771/viz/ZiptoAnalysis/Dashboard1?

## Datasets Used
- `orders_clean.csv` — Cleaned order-level delivery, GMV, city, hour, and SLA data.
- `experiment_assignment.csv` — Customer-level experiment group assignments (`control` vs `free_delivery`), joined on `customer_id`.

## Key Calculated Fields
- **Hour Band:** Day (`04–23`) vs Night (`00–03`)
- **Orders:** Distinct count of orders
- **On-Time %:** Percentage of orders delivered within SLA
- **Rider Cost/Order:** Cost logic based on `hour_ist`
- **Margin/Order:** Unit economics factoring 22% gross margin, ₹7 packaging, and rider cost

## Dashboards Included
1. **Dashboard 1 (`Executive Overview`):** KPIs (`AOV`, `GMV`, `Margin/Order`, `On-Time %`, `Orders`), Weekly Trend (dual-axis), City/Hour Margin bars, Hourly SLA line, and Experiment split with global filters (`City`, `Hour Band`, `Week`, `Experiment Group`).
2. **Dashboard 2 (`Store Details`).
