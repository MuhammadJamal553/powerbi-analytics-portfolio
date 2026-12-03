# Retail Sales & Profitability Dashboard (Power BI & DAX)

An end-to-end Business Intelligence dashboard built in **Microsoft Power BI** analyzing multi-year retail sales, profit margins, regional performance, and top-selling products.

![Dashboard Overview](dashboard-overview.png)

## Key Business Metrics Tracked
* **Total Sales:** $2.30M
* **Total Profit:** $286K
* **Profit Margin:** 12.5%
* **Total Orders:** 5,009
* **Unique Customers:** 793

## Technical Implementation
* **Data Cleaning & Transformation (Power Query):** Standardized date formats, verified currency types, and structured fact/dimension columns from the raw Superstore CSV dataset.
* **DAX Measures Written:**
  * `Total Sales = SUM(Orders[Sales])`
  * `Total Profit = SUM(Orders[Profit])`
  * `Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)`
  * `Total Orders = DISTINCTCOUNT(Orders[Order ID])`
  * `Total Customers = DISTINCTCOUNT(Orders[Customer ID])`
* **Visual & UX Design:**
  * Executive KPI card banner for instant high-level performance scanning.
  * Conditional red-to-green filled map highlighting profitable vs. loss-making states.
  * Time-series monthly trend line tracking sales and profit across 2014–2017.
  * Dynamic Top-10 product ranking and multi-dimensional slicers (Segment, Region, Category, Year).

## Key Analytical Insights
* **Category Profitability:** Technology and Office Supplies drive the highest profit margins, whereas certain Furniture sub-categories generate high revenue with low or negative net profit.
* **Regional Performance:** The West and East regions lead overall profitability, while heavily discounted states in the Central region (such as Texas and Ohio) show negative net margins.
