# 📊 Retail Sales & Profitability Dashboard

An end-to-end Business Intelligence dashboard developed using **Microsoft Power BI, Power Query, and DAX** to analyze multi-year retail sales performance, profitability, customer activity, product contribution, and regional trends.

The project uses the Superstore dataset to demonstrate how transactional retail data can be transformed into meaningful business insights through interactive reporting and KPI-driven analysis.

## 📌 Business Objectives

- Monitor overall sales and profit performance.
- Evaluate profitability across product categories and subcategories.
- Identify high-performing and loss-making regions.
- Analyze monthly sales and profit trends.
- Identify top-performing products.
- Understand customer and segment performance.
- Support data-driven retail business decisions.

## 📊 Key Business Metrics

| KPI | Result |
|---|---:|
| Total Sales | $2.30M |
| Total Profit | $286K |
| Profit Margin | 12.5% |
| Total Orders | 5,009 |
| Unique Customers | 793 |

## 📸 Dashboard Preview

![Retail Sales & Profitability Dashboard](images/01-dashboard-overview.png)

## 🛠️ Technical Implementation

### 1. Data Cleaning & Transformation — Power Query

- Imported raw Superstore CSV data.
- Standardized date formats.
- Verified currency and numerical data types.
- Cleaned and structured transactional data for analysis.
- Prepared fields for reporting and analytical calculations.

### 2. DAX Measures

Developed analytical measures to calculate business KPIs.

**Total Sales**
```dax
Total Sales = SUM(Orders[Sales])
```

**Total Profit**
```dax
Total Profit = SUM(Orders[Profit])
```

**Profit Margin**
```dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

**Total Orders**
```dax
Total Orders =
DISTINCTCOUNT(Orders[Order ID])
```

**Total Customers**
```dax
Total Customers =
DISTINCTCOUNT(Orders[Customer ID])
```

### 3. Dashboard Design & Visualization

The dashboard includes:

- Executive KPI cards for key business metrics.
- Conditional red-to-green geographical profitability map.
- Monthly sales and profit trend analysis across 2014–2017.
- Dynamic Top-10 product ranking.
- Interactive Segment, Region, Category, and Year slicers.
- Product and regional performance analysis.

## 🔍 Key Business Insights

### Category Profitability
Technology and Office Supplies drive strong profitability, while certain Furniture subcategories generate substantial revenue with relatively low or negative net profit.

### Regional Performance
The West and East regions lead overall profitability.

### Discounting Impact
Heavily discounted states in the Central region, including Texas and Ohio, show negative net margins.

### Product Performance
Product-level analysis helps identify high-performing products and areas requiring pricing or discount optimization.

## 💡 Business Value

This dashboard provides a consolidated view of retail performance and helps business stakeholders:

- Monitor revenue and profitability.
- Identify underperforming product categories.
- Compare regional performance.
- Investigate sales trends.
- Make more informed pricing and discounting decisions.

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query (M) | Data cleaning and transformation |
| DAX | KPI calculations and analytical measures |
| CSV | Source dataset |

## 📂 Project Files

```text
01-retail-sales-profitability/
│
├── README.md
└── dashboard-overview.png
```

Additional report or dataset files can be included in this folder if available.

## ▶️ How to Explore

1. Review the dashboard screenshot above.
2. Download the Power BI `.pbix` file if included.
3. Open it using Microsoft Power BI Desktop.
4. Interact with the slicers and visuals to explore the analysis.

**Note:** GitHub does not render `.pbix` files directly in the browser.

---

**Project:** Retail Sales & Profitability Dashboard

**Focus:** Power BI | DAX | Power Query | Retail Analytics | Business Intelligence
