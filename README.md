# 📊 Power BI & Business Intelligence Analytics Portfolio

An evolving portfolio of end-to-end Business Intelligence and Data Analytics projects developed using **Microsoft Power BI, Power Query (M), DAX, and Excel**.

This repository documents my practical learning and project development journey, with each project focusing on a real-world business scenario, from raw data preparation and data modeling to interactive dashboards, analytical insights, and business recommendations.

The portfolio currently contains two completed projects covering **Retail Sales Analytics** and **Operational Logistics & Supply Chain Analytics**.

---

## 📌 Portfolio Overview

| Project | Business Domain | Primary Focus | Status |
|---|---|---|---|
| 01 – Retail Sales & Profitability | Retail & Sales Analytics | Revenue, Profitability, Products & Regional Performance | ✅ Completed |
| 02 – Logistics & Delivery SLA Tracker | Supply Chain & Operations | Shipment Performance, Delivery Delays & SLA Monitoring | ✅ Completed |

### Technologies & Tools

- **Microsoft Power BI Desktop** – Interactive dashboards and business intelligence reporting.
- **Power Query (M)** – Data cleaning, transformation, and ETL.
- **DAX** – Business calculations, KPI development, ranking, and analytical measures.
- **Data Modeling** – Relationships, fact tables, dimension tables, and star schema.
- **Excel / CSV** – Source datasets and data preparation.
- **Git & GitHub** – Project version control and documentation.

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

### Dashboard Preview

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

### Dashboard Previews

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
![Table View](./03-financial-variance-analytics/images/03-dashboard-matrix-view.png)

### 2. Discount Band Profitability — Chart View (Bookmark State 2)
![Chart View](./03-financial-variance-analytics/images/04-dashboard-chart-view.png)

### 3. Custom Report Page Tooltip (Product Hover Breakdown)
![Custom Tooltip](./03-financial-variance-analytics/images/05-custom-report-tooltip.png)

---

## 🔍 Key Financial Insights
* **Strong Top-Line Expansion:** Total revenue reached **$92.31M** in 2014 compared to **$26.42M** in 2013 (**+249.46% YoY growth**), maintaining a healthy **14.10% net profit margin**.
* **Segment Margin Divergence:** *Channel Partners* achieved the highest profitability margin (**73.22%**), whereas the *Enterprise* segment generated **$15.56M** in revenue but posted a negative net margin (**-2.70%**) due to high COGS.
* **Product & Discount Impact:** *Paseo* leads all product lines in net profit, while *Low* and *Medium* discount bands generate significantly higher net profit than heavy discounting.


### Key Operational Insights

- Overall On-Time Delivery stands at 40.9%, with 98,977 late shipments.
- Central America contributes 15.7% of total delays, ranking first among the analyzed regions.
- Western Europe contributes 15.3%, ranking second.
- Together, these two regions account for 31.0% of total delivery delays.
- Standard Class handles the highest shipment volume, while First Class experiences significant SLA misses due to tight scheduled delivery windows.

**Detailed Documentation:** [View Logistics SLA Tracker Project](./02-logistics-sla-tracker/README.md)

---

# 🧠 Skills Demonstrated Across Projects

These projects demonstrate practical experience in the following areas:

| Skill Category | Technologies / Techniques |
|---|---|
| Business Intelligence | Microsoft Power BI |
| Data Cleaning | Power Query |
| ETL | Power Query M |
| Data Modeling | Star Schema, Fact & Dimension Tables |
| DAX | SUM, DIVIDE, DISTINCTCOUNT, CALCULATE, IN, RANKX, ALL |
| KPI Development | Sales, Profit, Profit Margin, OTD |
| Data Visualization | KPI Cards, Maps, Trend Charts, Conditional Formatting |
| Interactive Reporting | Slicers, Dynamic Ranking, Drill-Through |
| Business Analysis | Retail Profitability & Supply Chain Operations |
| Version Control | Git & GitHub |

---

# 📂 Repository Structure

```text
powerbi-analytics-portfolio/
│
├── 01-retail-sales-profitability/
│   ├── README.md
│   └── dashboard-overview.png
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
└── README.md
```

*The folder structure above highlights the documented project files and previews.*

---

# 🎯 Portfolio Development Roadmap

This is an evolving portfolio. Additional projects will be added as I continue developing my Business Intelligence and Data Analytics skills.

Future areas of development:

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
# Executive Financial Performance & Time Intelligence Dashboard (Power BI)

