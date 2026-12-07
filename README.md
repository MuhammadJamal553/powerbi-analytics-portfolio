# Executive Financial Performance & Time Intelligence Dashboard (Power BI)

## 📌 Project Overview
An interactive **Financial Performance & Variance Analytics Dashboard** built in Power BI to evaluate multi-year revenue (`$92.31M` in 2014), net profit (`$13.02M`), profit margins (`14.10%`), and year-over-year growth (`+249.46%` YoY) across customer segments, products, and global markets.

Designed for **BI Analyst, Financial Data Analyst, and MIS Executive** workflows, this report demonstrates advanced Time Intelligence DAX, custom report page tooltips, and interactive bookmark view switching.

---

## 🛠️ Technical Stack & Skills Demonstrated
* **ETL & Data Modeling (Power Query M & Star Schema):**
  * Cleaned and trimmed text fields (`Month Name`) and standardized currency and date data types in Power Query.
  * Modeled a **Star Schema** linking a dynamic DAX `Dim_Date` table (with chronological `Month Number` sorting) to `Fact_Financials` via an active `1:*` single-direction relationship.
* **Time Intelligence DAX:**
  * **`SAMEPERIODLASTYEAR`:** Calculated Prior Year Revenue (`PY Revenue = $26.42M`) dynamically across selected years and countries.
  * **YoY Variance Analysis:** Computed `YoY Revenue Growth %` (`+249.46%`) and `Net Profit Margin %` (`14.10%`) using `DIVIDE` and `CALCULATE`.
* **Advanced Report UX & Interactivity:**
  * **Bookmark Navigator (`Table View` vs. `Chart View`):** Built custom bookmarks and selection states allowing executives to toggle seamlessly between a detailed Segment financial matrix and a Discount Band profitability chart.
  * **Custom Report Page Tooltip (`Product Tooltip`):** Configured a dynamic hover tooltip displaying country-level net profit breakdowns (`Canada`, `USA`, `Mexico`, `France`, `Germany`) for any selected product.

---

## 📸 Dashboard & Feature Previews

### 1. Executive Financial Summary — Table View (Bookmark State 1)
![Table View](images/03-dashboard-matrix-view.png)

### 2. Discount Band Profitability — Chart View (Bookmark State 2)
![Chart View](images/04-dashboard-chart-view.png)

### 3. Custom Report Page Tooltip (Product Hover Breakdown)
![Custom Tooltip](images/05-custom-report-tooltip.png)

---

## 🔍 Key Financial Insights
* **Strong Top-Line Expansion:** Total revenue reached **$92.31M** in 2014 compared to **$26.42M** in 2013 (**+249.46% YoY growth**), maintaining a healthy **14.10% net profit margin**.
* **Segment Margin Divergence:** *Channel Partners* achieved the highest profitability margin (**73.22%**), whereas the *Enterprise* segment generated **$15.56M** in revenue but posted a negative net margin (**-2.70%**) due to high COGS.
* **Product & Discount Impact:** *Paseo* leads all product lines in net profit, while *Low* and *Medium* discount bands generate significantly higher net profit than heavy discounting.
