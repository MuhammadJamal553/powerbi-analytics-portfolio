# 💰 Financial Performance & Variance Analytics Dashboard

An interactive **Financial Performance & Variance Analytics Dashboard** developed using Microsoft Power BI, Power Query (M), and DAX.

The dashboard analyzes revenue, net profit, profitability margins, year-over-year growth, customer segment performance, product profitability, and discount band performance.

This project demonstrates practical financial reporting techniques, including Time Intelligence DAX, Star Schema data modeling, bookmark-based navigation, and custom report page tooltips.

## 📌 Business Objectives

- Monitor financial performance across multiple years.
- Analyze revenue and net profit trends.
- Calculate year-over-year revenue growth.
- Evaluate net profit margins.
- Compare profitability across customer segments.
- Analyze product-level financial performance.
- Investigate the impact of discount bands on profitability.
- Build interactive financial reporting for business stakeholders.

## 📊 Key Financial Metrics

| KPI | Result |
|---|---:|
| 2014 Revenue | $92.31M |
| 2014 Net Profit | $13.02M |
| Net Profit Margin | 14.10% |
| 2013 Revenue | $26.42M |
| YoY Revenue Growth | +249.46% |

## 🛠️ Technical Implementation

### 1. Data Cleaning & Transformation — Power Query

Performed data preparation and standardization using Power Query.

- Cleaned and trimmed text fields, including Month Name.
- Standardized currency data types.
- Standardized date fields.
- Prepared the financial dataset for analytical modeling.

### 2. Data Modeling — Star Schema

Developed a Star Schema connecting a dynamic date dimension with the financial fact table.

**Data Model Components:**
- `Fact_Financials` — financial transactional data.
- `Dim_Date` — dynamic date dimension.
- Active one-to-many relationship.
- Single-direction filtering.
- Chronological Month Number sorting.

### 3. Time Intelligence & Advanced DAX

Implemented DAX measures for financial performance and year-over-year analysis.

**Prior Year Revenue**

Used `SAMEPERIODLASTYEAR` to calculate revenue for the equivalent period in the previous year.

**YoY Revenue Growth**

Calculated revenue growth by comparing current-period revenue against prior-year revenue.

**Net Profit Margin**

Used `DIVIDE` and `CALCULATE` to evaluate profitability.

**Key Analytical Measures**
- Revenue
- Net Profit
- Prior Year Revenue
- YoY Revenue Growth %
- Net Profit Margin %

### 4. Advanced Dashboard Interactivity

**Bookmark Navigator — Table View vs. Chart View**

- Created custom bookmarks.
- Configured selection states.
- Enabled users to switch between a detailed financial matrix and a profitability chart.

**Custom Report Page Tooltip — Product Tooltip**

Developed a dynamic hover tooltip displaying country-level net profit breakdowns for:

- Canada
- USA
- Mexico
- France
- Germany

This enables users to explore product profitability across different markets without leaving the main report page.

## 📸 Dashboard & Feature Previews

### 1. Executive Financial Summary — Table View

Displays detailed financial performance across customer segments.

![Executive Financial Summary](images/03-dashboard-matrix-view.png)

### 2. Discount Band Profitability — Chart View

Provides a visual comparison of profitability across discount bands.

![Discount Band Profitability](images/04-dashboard-chart-view.png)

### 3. Custom Report Page Tooltip — Product Analysis

Displays country-level net profit breakdowns when hovering over individual products.

![Custom Product Tooltip](images/05-custom-report-tooltip.png)

## 🔍 Key Financial Insights

### 1. Strong Revenue Growth

Revenue reached $92.31M in 2014 compared to $26.42M in 2013, representing +249.46% year-over-year growth.

### 2. Overall Profitability

The dashboard reports a net profit of $13.02M and a net profit margin of 14.10%.

### 3. Segment Profitability Differences

Channel Partners achieved the highest profitability margin at 73.22%.

In comparison, Enterprise generated $15.56M in revenue but recorded a negative net margin of -2.70%, associated with high COGS.

### 4. Product Performance

Paseo leads the analyzed product lines in net profit.

### 5. Discount Impact

Low and Medium discount bands generate significantly higher net profit than heavy discounting.

## 💡 Business Value

This financial dashboard helps business stakeholders:

- Track financial KPIs.
- Compare current and prior-year performance.
- Evaluate revenue growth and profitability.
- Identify high- and low-performing customer segments.
- Understand product-level financial performance.
- Investigate discount-related profitability trends.
- Explore market-level financial performance through custom tooltips.

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Financial dashboard development |
| Power Query (M) | Data cleaning and transformation |
| DAX | Financial calculations and KPI development |
| SAMEPERIODLASTYEAR | Time Intelligence |
| Star Schema | Data modeling |
| Bookmarks | Interactive report navigation |
| Report Page Tooltips | Contextual financial analysis |

## 📂 Project Structure

```text
03-financial-variance-analytics/
│
├── README.md
│
└── images/
    ├── 03-dashboard-matrix-view.png
    ├── 04-dashboard-chart-view.png
    └── 05-custom-report-tooltip.png
```

## ▶️ How to Explore

1. Review the dashboard screenshots.
2. Download the Power BI `.pbix` file if included.
3. Open the report using Microsoft Power BI Desktop.
4. Switch between Table View and Chart View using the bookmark navigator.
5. Hover over products to explore the custom tooltip.

**Note:** GitHub cannot render `.pbix` files directly in the browser.

---

**Project:** Financial Performance & Variance Analytics Dashboard

**Focus:** Power BI | DAX | Power Query | Time Intelligence | Financial Analytics | Interactive Reporting
