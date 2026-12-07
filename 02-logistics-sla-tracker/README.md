# 🚚 Operational Logistics & Delivery SLA Tracker

An end-to-end **Operational Logistics & Supply Chain Analytics Dashboard** developed using Microsoft Power BI, Power Query (M), and DAX.

The project analyzes **180,519 shipments across 53K+ orders**, focusing on shipment performance, On-Time Delivery (OTD), delivery delays, shipping efficiency, and regional operational bottlenecks.

The dashboard is designed to help operations teams and business stakeholders monitor SLA performance, identify problematic regions, and investigate delivery issues through interactive reporting.

## 📌 Business Objectives

- Monitor total shipment volumes and delivery performance.
- Measure On-Time Delivery (OTD) rates.
- Identify late shipments and operational bottlenecks.
- Compare shipping mode performance.
- Rank global regions by delivery delays.
- Investigate country- and category-level SLA performance.
- Enable detailed operational analysis through drill-through reporting.

## 📊 Key Operational Metrics

| KPI | Result |
|---|---:|
| Total Shipments | 180,519 |
| Total Orders | 53K+ |
| Late Shipments | 98,977 |
| On-Time Delivery Rate | 40.9% |
| Central America Share of Delays | 15.7% |
| Western Europe Share of Delays | 15.3% |

## 🛠️ Technical Implementation

### 1. Data Cleaning & ETL — Power Query

- Imported raw supply chain transactional records.
- Cleaned and standardized source data.
- Performed column profiling to validate data quality.
- Engineered a custom Shipping Variance column.

**Shipping Variance:**

```text
Shipping Variance =
Actual Ship Days - Scheduled Ship Days
```

This calculation identifies whether a shipment was delivered earlier or later than its scheduled delivery duration.

### 2. Data Modeling — Star Schema

Developed a Star Schema connecting the shipment fact table with a dynamic date dimension.

**Data Model Components:**
- `Fact_Shipments` — shipment-level transactional data.
- `Dim_Date` — dynamic date dimension.
- Active one-to-many relationship.
- Single-direction filtering.

### 3. DAX & Analytical Measures

Applied intermediate and advanced DAX functions for operational analysis.

**Key techniques:**

- `CALCULATE` and `IN` — isolate late shipments.
- `RANKX` and `ALL` — dynamically rank global shipping regions.
- Percentage calculations — measure regional contribution to overall delays.
- OTD calculations — evaluate delivery reliability.

**Key Measures Developed:**
- Total Shipments
- Late Shipments
- On-Time Delivery %
- Region Delay Rank
- % of Total Delays

## 📸 Dashboard & Architecture Previews

### 1. Executive Logistics Overview

Provides a high-level overview of shipment volumes, delivery performance, and operational KPIs.

![Executive Logistics Overview](images/04-dashboard-page1-overview.png)

### 2. Regional Bottlenecks & Category SLA Breakdown

Highlights regions contributing the highest proportion of delivery delays and enables category-level comparisons.

![Regional Bottlenecks](images/05-dashboard-page2-bottlenecks.png)

### 3. Region Drill-Through Analysis

Allows users to investigate individual regions and explore country- and category-level SLA performance.

![Region Drillthrough](images/06-dashboard-page3-drillthrough.png)

### 4. Data Model & Power Query ETL

| Star Schema Data Model | Power Query ETL Pipeline |
|---|---|
| ![Star Schema](images/01-star-schema-data-model.png) | ![Power Query ETL](images/02-power-query-etl-steps.png) |

## 🎛️ Interactive Dashboard Features

- Year button slicer.
- Order Region list slicer.
- Conditional data bars for regional delay contributions.
- Interactive Region Drill-Through page.
- Country- and category-level investigation.
- Dynamic regional delay rankings.

## 🔍 Key Operational Insights

### Overall SLA Performance

Across 180,519 shipments, the On-Time Delivery rate stands at 40.9%, with 98,977 late shipments.

### Regional Bottlenecks

Central America contributes 15.7% of all delays, ranking first among the analyzed regions.

Western Europe contributes 15.3%, ranking second.

Together, these regions account for 31.0% of total delivery delays.

### Shipping Mode Performance

Standard Class handles the highest shipment volume, whereas First Class experiences significant SLA misses due to tighter scheduled delivery windows.

## 💡 Business Value

This dashboard helps operations teams:

- Identify regions requiring operational improvement.
- Monitor delivery reliability.
- Investigate shipment delays.
- Compare shipping mode performance.
- Prioritize corrective actions using regional delay contributions.
- Support supply chain and logistics decision-making.

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboards and reporting |
| Power Query (M) | Data cleaning and ETL |
| DAX | Operational KPI calculations |
| Star Schema | Data modeling |
| CSV / Source Data | Transactional shipment records |

## 📂 Project Structure

```text
02-logistics-sla-tracker/
│
├── README.md
│
└── images/
    ├── 01-star-schema-data-model.png
    ├── 02-power-query-etl-steps.png
    ├── 04-dashboard-page1-overview.png
    ├── 05-dashboard-page2-bottlenecks.png
    └── 06-dashboard-page3-drillthrough.png
```

## ▶️ How to Explore

1. Review the dashboard screenshots and data-model documentation.
2. Download the Power BI `.pbix` report if included.
3. Open it using Microsoft Power BI Desktop.
4. Use the slicers and drill-through features to investigate delivery performance.

**Note:** GitHub cannot render `.pbix` files directly in the browser.

---

**Project:** Operational Logistics & Delivery SLA Tracker

**Focus:** Power BI | Power Query | DAX | Star Schema | Supply Chain Analytics | SLA Monitoring
