# 📊 Power BI & Business Intelligence Analytics Portfolio

An evolving portfolio of end-to-end Business Intelligence and Data Analytics projects developed using **Microsoft Power BI, Power Query (M), DAX, and Excel**.

This repository showcases practical experience in transforming raw business datasets into meaningful insights through data cleaning, ETL processes, data modeling, DAX calculations, and interactive dashboard development.

Each project focuses on a different business domain, demonstrating how data analytics can support business performance monitoring, operational efficiency, and informed decision-making.

## 📌 Portfolio Overview

| # | Project | Business Domain | Status |
|---|---|---|---|
| 01 | [Retail Sales & Profitability Dashboard](./01-retail-sales-profitability/) | Retail & Sales Analytics | ✅ Completed |
| 02 | [Operational Logistics & Delivery SLA Tracker](./02-logistics-sla-tracker/) | Supply Chain & Operations Analytics | ✅ Completed |

## 🛠️ Technologies & Tools

| Technology | Application |
|---|---|
| Microsoft Power BI | Interactive dashboards and business intelligence |
| Power Query (M) | Data cleaning, transformation, and ETL |
| DAX | KPIs, business calculations, filtering, and ranking |
| Data Modeling | Star schema, fact tables, and dimension tables |
| Excel / CSV | Source datasets and data preparation |
| Git & GitHub | Version control and project documentation |

---

# 🚀 PROJECT 01 — Retail Sales & Profitability Dashboard

**Business Domain:** Retail & Sales Analytics

**Tools:** Power BI Desktop, Power Query, DAX, CSV

**Project Folder:** [01-retail-sales-profitability](./01-retail-sales-profitability/)

## 📊 Dashboard Preview

![Retail Sales & Profitability Dashboard](./01-retail-sales-profitability/images/01-dashboard-overview.png)

## Project Overview

An end-to-end Business Intelligence dashboard built in Microsoft Power BI to analyze multi-year retail sales, profit margins, regional performance, product profitability, and customer activity.

The objective was to transform raw Superstore transactional data into an interactive dashboard that provides a clear overview of business performance and helps identify profitable and underperforming areas.

## Key Business Metrics

| KPI | Result |
|---|---:|
| Total Sales | $2.30M |
| Total Profit | $286K |
| Profit Margin | 12.5% |
| Total Orders | 5,009 |
| Unique Customers | 793 |

## Technical Implementation

### 1. Data Cleaning & Transformation
- Imported and prepared raw Superstore CSV data.
- Standardized date formats.
- Verified currency data types.
- Structured transactional data for reporting.

### 2. DAX Measures

Developed the following business measures:

```dax
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

Total Orders =
DISTINCTCOUNT(Orders[Order ID])

Total Customers =
DISTINCTCOUNT(Orders[Customer ID])
```

### 3. Dashboard Features
- Executive KPI cards.
- Regional profitability map with conditional red-to-green formatting.
- Monthly sales and profit trend analysis.
- Dynamic Top-10 product ranking.
- Interactive Segment, Region, Category, and Year slicers.

## Key Business Insights

- Technology and Office Supplies generate strong profitability.
- Certain Furniture subcategories generate high revenue but relatively low or negative profit.
- West and East regions lead overall profitability.
- Heavily discounted states in the Central region, including Texas and Ohio, show negative net margins.

**Detailed Documentation:** [View Day 1 Project README](./01-retail-sales-profitability/README.md)

---

# 🚀 PROJECT 02 — Operational Logistics & Delivery SLA Tracker

**Business Domain:** Supply Chain & Operations Analytics

**Tools:** Power BI Desktop, Power Query (M), DAX, Star Schema Data Modeling

**Project Folder:** [02-logistics-sla-tracker](./02-logistics-sla-tracker/)

## Project Overview

An end-to-end Operational Logistics and Supply Chain SLA Dashboard developed using Power BI to monitor shipment volumes, delivery performance, shipping mode efficiency, and regional delivery bottlenecks.

The project analyzes **180,519 shipments across 53K+ orders**, providing operational visibility into delivery delays and helping identify regions that require performance improvements.

## Key Operational Metrics

| KPI | Result |
|---|---:|
| Total Shipments | 180,519 |
| Total Orders | 53K+ |
| On-Time Delivery Rate | 40.9% |
| Late Shipments | 98,977 |
| Central America Delay Contribution | 15.7% |
| Western Europe Delay Contribution | 15.3% |

## 📸 Dashboard Previews

### 1. Executive Logistics Overview

![Executive Logistics Overview](./02-logistics-sla-tracker/images/04-dashboard-page1-overview.png)

### 2. Regional Bottlenecks & Category SLA Breakdown

![Regional Bottleneck Analysis](./02-logistics-sla-tracker/images/05-dashboard-page2-bottlenecks.png)

### 3. Region Drill-Through Analysis

![Region Drillthrough](./02-logistics-sla-tracker/images/06-dashboard-page3-drillthrough.png)

## 🏗️ Data Modeling & ETL

The project implements a Star Schema data model and Power Query ETL workflow to organize shipment records and support reliable operational reporting.

| Star Schema Data Model | Power Query ETL Pipeline |
|---|---|
| ![Star Schema](./02-logistics-sla-tracker/images/01-star-schema-data-model.png) | ![Power Query ETL](./02-logistics-sla-tracker/images/02-power-query-etl-steps.png) |

## Technical Implementation

### 1. ETL & Data Modeling
- Cleaned and standardized raw transactional supply chain records.
- Used Power Query column profiling to validate data quality.
- Created a custom Shipping Variance calculated column:

```text
Shipping Variance =
Actual Ship Days - Scheduled Ship Days
```

- Developed a Star Schema data model.
- Created a dynamic DAX `Dim_Date` table.
- Connected `Dim_Date` to `Fact_Shipments` through an active one-to-many, single-direction relationship.

### 2. Intermediate & Advanced DAX

Implemented DAX techniques including:

- `CALCULATE` and `IN` for identifying late shipments.
- On-Time Delivery percentage calculations.
- `RANKX` and `ALL` for dynamic regional delay rankings.
- Percentage contribution of each region to total delivery delays.

### 3. Interactive Dashboard Features
- Executive Logistics Overview.
- Regional Bottleneck Analysis.
- Category-Level SLA Breakdown.
- Year button slicers.
- Order Region list slicers.
- Conditional data bars.
- Interactive Region Drill-Through page.
- Country- and category-level investigation.

## Key Operational Insights

- Overall On-Time Delivery stands at 40.9%, with 98,977 late shipments.
- Central America ranks first among regional bottlenecks, contributing 15.7% of total delays.
- Western Europe ranks second, contributing 15.3%.
- Together, these two regions account for 31.0% of total delivery delays.
- Standard Class handles the highest shipment volume, while First Class exhibits significant SLA misses due to tight scheduled delivery windows.

**Detailed Documentation:** [View Day 2 Project README](./02-logistics-sla-tracker/README.md)

---

# 🧠 Skills Demonstrated Across Projects

These projects demonstrate practical experience in the following areas:

| Skill Category | Skills & Techniques |
|---|---|
| Business Intelligence | Microsoft Power BI |
| Data Transformation | Power Query, Power Query M |
| ETL | Data profiling, cleaning, standardization |
| DAX | SUM, DIVIDE, DISTINCTCOUNT, CALCULATE, IN, RANKX, ALL |
| Data Modeling | Star Schema, Fact Tables, Dimension Tables |
| KPI Development | Sales, Profit, Profit Margin, On-Time Delivery |
| Data Visualization | KPI Cards, Maps, Trend Charts, Conditional Formatting |
| Interactive Reporting | Slicers, Dynamic Ranking, Drill-Through |
| Business Analysis | Retail Profitability, Logistics & Supply Chain Analytics |
| Version Control | Git & GitHub |

## 📂 Repository Structure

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

---

# 🎯 Future Development Roadmap

This repository is continuously evolving as I expand my practical knowledge and build additional Business Intelligence projects.

Planned areas of development include:

- Advanced DAX and Time Intelligence.
- SQL integration with Power BI.
- Advanced data modeling and optimization.
- Financial and business performance dashboards.
- Power BI Service and cloud-based reporting.
- Automated data refresh and reporting workflows.
- Additional real-world business analytics projects.

---

# 👨‍💻 About

I am continuously developing my technical skills in Business Intelligence, Data Analytics, and data-driven problem-solving.

My focus is on building end-to-end analytics solutions that transform raw business data into meaningful insights, interactive dashboards, and actionable business recommendations.

**Core Focus:** Power BI | Data Analytics | DAX | Power Query | Business Intelligence

## 📬 Connect

- **GitHub:** [MuhammadJamal553](https://github.com/MuhammadJamal553)
- **Portfolio Repository:** [Power BI Analytics Portfolio](https://github.com/MuhammadJamal553/powerbi-analytics-portfolio)

---

⭐ If you find these projects useful, feel free to explore the individual project folders and their documentation.
