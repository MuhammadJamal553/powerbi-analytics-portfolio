# 📊 Power BI & Business Intelligence Analytics Portfolio

An evolving portfolio of end-to-end **Business Intelligence and Data Analytics projects** developed using Microsoft Power BI, Power Query (M), DAX, and Excel.

This repository showcases practical experience in transforming raw datasets into meaningful business insights through data cleaning, ETL, data modeling, advanced DAX calculations, and interactive dashboards.

The portfolio currently features **three completed projects** covering Retail Analytics, Logistics & Supply Chain Operations, and Financial Performance Analytics.

---

## 📌 Portfolio Overview

| # | Project | Business Domain | Status |
|---|---|---|---|
| 01 | [Retail Sales & Profitability Dashboard](./01-retail-sales-profitability/) | Retail & Sales Analytics | ✅ Completed |
| 02 | [Logistics & Delivery SLA Tracker](./02-logistics-sla-tracker/) | Supply Chain & Operations | ✅ Completed |
| 03 | [Financial Variance Analytics Dashboard](./03-financial-variance-analytics/) | Financial & Business Analytics | ✅ Completed |

## 🛠️ Technologies & Tools

- **Microsoft Power BI Desktop** – Interactive dashboards and BI reporting.
- **Power Query (M)** – Data cleaning, transformation, and ETL.
- **DAX** – Business calculations, KPI development, time intelligence, and analytical measures.
- **Data Modeling** – Star Schema, relationships, fact tables, and dimension tables.
- **Excel / CSV** – Data sources and preparation.
- **Git & GitHub** – Version control and project documentation.

---

# 🚀 Projects

## 01. Retail Sales & Profitability Dashboard

**Business Domain:** Retail & Sales Analytics

**Project Folder:** [`01-retail-sales-profitability`](./01-retail-sales-profitability/)

An end-to-end retail analytics solution developed using Power BI to analyze multi-year sales performance, profitability, customer activity, regional performance, and product contribution.

### Business Objectives

- Monitor overall sales and profit performance.
- Evaluate profit margins across product categories.
- Identify high-performing and loss-making regions.
- Analyze monthly sales and profit trends.
- Identify top-performing products.
- Support business decisions through interactive reporting.

### Key Business Metrics

| KPI | Result |
|---|---:|
| Total Sales | $2.30M |
| Total Profit | $286K |
| Profit Margin | 12.5% |
| Total Orders | 5,009 |
| Unique Customers | 793 |

### Technical Implementation

**Data Transformation**
- Cleaned and standardized raw Superstore CSV data.
- Standardized date formats and currency data types.
- Structured transactional data for reporting.

**DAX Measures**
- Total Sales
- Total Profit
- Profit Margin %
- Total Orders
- Total Customers

**Dashboard Features**
- Executive KPI cards.
- Regional profitability map with conditional formatting.
- Monthly sales and profit trend analysis.
- Dynamic Top-10 product ranking.
- Interactive Segment, Region, Category, and Year slicers.

### Key Business Insights

- Technology and Office Supplies contribute strongly to profitability.
- Certain Furniture subcategories generate high revenue but relatively low or negative profit.
- West and East regions lead overall profitability.
- Discounting in certain Central region states, including Texas and Ohio, is associated with negative margins.

### 📸 Dashboard Preview

![Retail Sales & Profitability Dashboard](./01-retail-sales-profitability/images/01-dashboard-overview.png)

**Detailed Documentation:** [View Retail Sales Project](./01-retail-sales-profitability/README.md)

---

## 02. Operational Logistics & Delivery SLA Tracker

**Business Domain:** Supply Chain & Operations Analytics

**Project Folder:** [`02-logistics-sla-tracker`](./02-logistics-sla-tracker/)

An end-to-end operational logistics and supply chain analytics dashboard built using Power BI to monitor shipment volumes, on-time delivery performance, shipping efficiency, and regional delivery bottlenecks.

The project analyzes **180,519 shipments across 53K+ orders**, helping operations teams identify delivery delays and investigate the underlying causes of SLA performance issues.

### Business Objectives

- Monitor overall shipment volumes and delivery performance.
- Measure On-Time Delivery (OTD) rates.
- Identify late shipments and delivery bottlenecks.
- Compare shipping mode performance.
- Rank regions based on delivery delays.
- Investigate country- and category-level SLA performance.
- Support operational decisions through drill-through analysis.

### Key Operational Metrics

| KPI | Result |
|---|---:|
| Total Shipments | 180,519 |
| Total Orders | 53K+ |
| On-Time Delivery Rate | 40.9% |
| Late Shipments | 98,977 |
| Central America Delay Contribution | 15.7% |
| Western Europe Delay Contribution | 15.3% |

### Technical Implementation

**ETL & Data Modeling**
- Cleaned and standardized raw supply chain transactional records.
- Performed Power Query data profiling.
- Created a custom Shipping Variance column to identify early and delayed shipments.
- Developed a Star Schema data model.
- Connected a dynamic DAX Dim_Date table to Fact_Shipments through an active one-to-many relationship.

**Advanced DAX**
- Used `CALCULATE` and `IN` to isolate late shipments.
- Developed On-Time Delivery percentage calculations.
- Implemented `RANKX` and `ALL` for dynamic regional delay rankings.
- Calculated each region's contribution to total delivery delays.

**Dashboard & Interactive Features**
- Executive Logistics Overview.
- Regional Bottleneck Analysis.
- Category-Level SLA Breakdown.
- Year and Order Region slicers.
- Conditional data bars for regional performance.
- Interactive Region Drill-Through page.
- Country- and category-level operational investigation.

### 📸 Dashboard Previews

**1. Executive Logistics Overview**

![Executive Logistics Overview](./02-logistics-sla-tracker/images/04-dashboard-page1-overview.png)

**2. Regional Bottlenecks & Category SLA Breakdown**

![Regional Bottleneck Analysis](./02-logistics-sla-tracker/images/05-dashboard-page2-bottlenecks.png)

**3. Region Drill-Through Analysis**

![Region Drillthrough](./02-logistics-sla-tracker/images/06-dashboard-page3-drillthrough.png)

### Data Modeling & ETL

| Star Schema Data Model | Power Query ETL |
|---|---|
| ![Star Schema](./02-logistics-sla-tracker/images/01-star-schema-data-model.png) | ![Power Query ETL](./02-logistics-sla-tracker/images/02-power-query-etl-steps.png) |

### Key Business Insights

- Overall On-Time Delivery stands at 40.9%, with 98,977 late shipments.
- Central America contributes 15.7% of total delays.
- Western Europe contributes 15.3%.
- Together, these two regions account for 31% of total delivery delays.
- Standard Class handles the highest shipment volume, while First Class experiences significant SLA misses.

**Detailed Documentation:** [View Logistics SLA Tracker Project](./02-logistics-sla-tracker/README.md)

---

## 03. Financial Performance & Variance Analytics Dashboard

**Business Domain:** Financial & Business Analytics

**Project Folder:** [`03-financial-variance-analytics`](./03-financial-variance-analytics/)

An interactive Financial Performance & Variance Analytics Dashboard built in Power BI to evaluate multi-year revenue, net profit, profitability margins, and year-over-year growth across customer segments, products, and global markets.

Designed around BI Analyst, Financial Data Analyst, and MIS Executive reporting workflows, this project demonstrates advanced Time Intelligence DAX, custom report page tooltips, and interactive bookmark-based view switching.

### Business Objectives

- Monitor financial performance across multiple years.
- Analyze revenue and net profit trends.
- Evaluate year-over-year revenue growth.
- Compare profitability across customer segments.
- Analyze product-level financial performance.
- Evaluate discount band profitability.
- Enable interactive financial reporting through bookmarks and custom tooltips.

### Key Financial Metrics

| KPI | Result |
|---|---:|
| 2014 Revenue | $92.31M |
| 2014 Net Profit | $13.02M |
| Net Profit Margin | 14.10% |
| 2013 Revenue | $26.42M |
| YoY Revenue Growth | +249.46% |

### Technical Implementation

**ETL & Data Modeling (Power Query M & Star Schema)**
- Cleaned and trimmed text fields, including Month Name.
- Standardized currency and date data types in Power Query.
- Modeled a Star Schema linking a dynamic DAX Dim_Date table to Fact_Financials.
- Implemented chronological Month Number sorting.
- Configured an active one-to-many single-direction relationship.

**Time Intelligence DAX**
- Used `SAMEPERIODLASTYEAR` to calculate Prior Year Revenue.
- Developed dynamic year-over-year revenue calculations.
- Calculated YoY Revenue Growth %.
- Developed Net Profit Margin % using `DIVIDE` and `CALCULATE`.

**Advanced Report UX & Interactivity**
- Implemented a Bookmark Navigator for switching between Table View and Chart View.
- Created custom bookmarks and selection states.
- Developed a detailed Segment financial matrix.
- Built a Discount Band profitability chart.
- Configured a custom Product Tooltip displaying country-level net profit breakdowns across Canada, USA, Mexico, France, and Germany.

### 📸 Dashboard & Feature Previews

**1. Executive Financial Summary — Table View**

![Executive Financial Summary](./03-financial-variance-analytics/images/03-dashboard-matrix-view.png)

**2. Discount Band Profitability — Chart View**

![Discount Band Profitability](./03-financial-variance-analytics/images/04-dashboard-chart-view.png)

**3. Custom Report Page Tooltip — Product Hover Breakdown**

![Custom Product Tooltip](./03-financial-variance-analytics/images/05-custom-report-tooltip.png)

### 🔍 Key Financial Insights

- **Strong Top-Line Expansion:** Total revenue reached $92.31M in 2014 compared to $26.42M in 2013, representing +249.46% YoY growth.
- **Profitability:** The dashboard reports a 14.10% net profit margin.
- **Segment Margin Divergence:** Channel Partners achieved the highest profitability margin at 73.22%, whereas Enterprise generated $15.56M in revenue but posted a negative net margin of -2.70% due to high COGS.
- **Product Performance:** Paseo leads all product lines in net profit.
- **Discount Impact:** Low and Medium discount bands generate significantly higher net profit than heavy discounting.

**Detailed Documentation:** [View Financial Variance Analytics Project](./03-financial-variance-analytics/README.md)

---

# 🧠 Skills Demonstrated Across Projects

| Skill Category | Technologies / Techniques |
|---|---|
| Business Intelligence | Microsoft Power BI |
| Data Cleaning | Power Query |
| ETL | Power Query M |
| Data Modeling | Star Schema, Fact & Dimension Tables |
| DAX | SUM, DIVIDE, DISTINCTCOUNT, CALCULATE, IN, RANKX, ALL |
| Time Intelligence | SAMEPERIODLASTYEAR, YoY Analysis |
| KPI Development | Sales, Profit, Profit Margin, OTD, Revenue Growth |
| Data Visualization | KPI Cards, Maps, Trend Charts, Conditional Formatting |
| Interactive Reporting | Slicers, Dynamic Ranking, Drill-Through, Bookmarks |
| Advanced UX | Custom Report Page Tooltips |
| Business Analysis | Retail, Logistics, Supply Chain & Financial Analytics |
| Version Control | Git & GitHub |

---

# 📂 Repository Structure

```text
powerbi-analytics-portfolio/
│
├── 01-retail-sales-profitability/
│   ├── README.md
│   └── images/
│       └── 01-dashboard-overview.png
│
├── 02-logistics-sla-tracker/
│   ├── README.md
│   └── images/
│       ├── 01-star-schema-data-model.png
│       ├── 02-power-query-etl-steps.png
│       ├── 04-dashboard-page1-overview.png
│       ├── 05-dashboard-page2-bottlenecks.png
│       └── 06-dashboard-page3-drillthrough.png
│
├── 03-financial-variance-analytics/
│   ├── README.md
│   └── images/
│       ├── 03-dashboard-matrix-view.png
│       ├── 04-dashboard-chart-view.png
│       └── 05-custom-report-tooltip.png
│
└── README.md
```

*The structure above highlights the documented files and dashboard previews. Additional project files may exist in the respective folders.*

---

# 🎯 Portfolio Development Roadmap

This is an evolving portfolio. Future areas of development include:

- Advanced DAX and time intelligence.
- SQL integration with Power BI.
- Advanced data modeling.
- Financial and business performance dashboards.
- Power BI Service and report deployment.
- Automated data refresh and reporting workflows.

---

## 👨‍💻 About

I am continuously developing my practical skills in Business Intelligence, Data Analytics, and data-driven problem-solving.

My focus is on building complete analytics solutions that transform raw business data into meaningful insights, interactive dashboards, and actionable recommendations.

**Core Focus:** Power BI | Data Analytics | DAX | Power Query | Business Intelligence

---

## 📬 Connect

- **GitHub:** [MuhammadJamal553](https://github.com/MuhammadJamal553)
- **Repository:** [Power BI Analytics Portfolio](https://github.com/MuhammadJamal553/powerbi-analytics-portfolio)

---

⭐ If you find these projects useful, feel free to explore the individual project folders and their documentation.
