# Operational Logistics & Delivery SLA Tracker (Power BI)

## 📌 Project Overview
An end-to-end **Operational Logistics & Supply Chain SLA Dashboard** built in Power BI to monitor shipment volumes, on-time delivery (OTD) rates, shipping mode efficiency, and regional delivery bottlenecks across **180,519 shipments** (`53K+` orders).

Designed for **Operations Data Coordinator, MIS Executive, and BI Analyst** workflows, this multi-page report enables leadership to identify high-delay regions and drill down into country- and category-level root causes.

---

## 🛠️ Technical Stack & Skills Demonstrated
* **ETL & Data Modeling (Power Query M & Star Schema):**
  * Cleaned and standardized raw transactional supply chain records (`100% Valid` column profiling).
  * Engineered a custom `Shipping Variance` column (`[Actual Ship Days] - [Scheduled Ship Days]`) to quantify early vs. delayed deliveries.
  * Modeled a **Star Schema** connecting a dynamic DAX `Dim_Date` table to `Fact_Shipments` via an active `1:*` single-direction relationship.
* **Intermediate & Advanced DAX:**
  * **Filter Context (`CALCULATE` & `IN`):** Isolated late shipments (`98,977`) and calculated `On-Time Delivery %` (`40.9%`).
  * **Window & Ranking Functions (`RANKX` & `ALL`):** Dynamically ranked 23 global shipping regions by delay volume (`Region Delay Rank`) and computed each region's share of company-wide delays (`% of Total Delays`).
* **Interactive Report UX:**
  * Built modern **Button Slicers** (`Year`) and **List Slicers** (`Order Region`).
  * Added **Conditional Data Bars** to highlight top bottleneck regions (`Central America` at `15.7%` and `Western Europe` at `15.3%` of all delays).
  * Configured a **Drill-Through Page (`Region Drillthrough`)** allowing users to right-click any region to inspect country- and category-level SLA metrics.

---

## 📸 Dashboard & Architecture Previews

### 1. Executive Logistics Overview
![Executive Overview](images/04-dashboard-page1-overview.png)

### 2. Regional Bottlenecks & Category SLA Breakdown
![Bottleneck Analysis](images/05-dashboard-page2-bottlenecks.png)

### 3. Region Drill-Through Deep Dive
![Region Drillthrough](images/06-dashboard-page3-drillthrough.png)

### 4. Star Schema Data Model & Power Query ETL

| Star Schema Data Model | Power Query ETL Pipeline |
| :---: | :---: |
| ![Data Model](images/01-star-schema-data-model.png) | ![Power Query](images/02-power-query-etl-steps.png) |

---

## 🔍 Key Operational Insights
* **Overall SLA Performance:** Across **180,519 shipments**, the overall **On-Time Delivery (OTD) rate stands at 40.9%**, with **98,977 late shipments**.
* **Top Regional Bottlenecks:** **Central America** (`Rank #1`, `15.7%` of all delays) and **Western Europe** (`Rank #2`, `15.3%` of all delays) together account for **31.0%** of total late deliveries.
* **Shipping Mode Impact:** *Standard Class* handles the highest volume of shipments, whereas *First Class* exhibits severe SLA misses due to tight scheduled delivery windows.
