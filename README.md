# 🛒 Easy Grocery Performance Dashboard

**A Power BI Business Intelligence Solution for Multi-National Grocery Retail Analytics**

[![Track](https://img.shields.io/badge/Track-Advanced%20Data%20Analysis%20%26%20Visualization-1F3864)](#)
[![Tool](https://img.shields.io/badge/Built%20with-Power%20BI-0F6E6A)](#)
[![Status](https://img.shields.io/badge/Status-Complete-1E7B45)](#)

> An interactive, self-service dashboard that gives Easy Grocery's Board of Directors real-time visibility into revenue, profit, cost, and return-rate performance across the USA, Mexico, and Canada — replacing seven disconnected spreadsheets with one validated data model and 20 DAX-calculated KPIs.

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Solution](#-solution)
4. [Repository Contents](#-repository-contents)
5. [Tools & Technologies](#-tools--technologies)
6. [Data Model & Methodology](#-data-model--methodology)
7. [Dashboard Pages](#-dashboard-pages)
8. [Key Findings & Recommendations](#-key-findings--recommendations)
9. [Verified Benchmark Figures](#-verified-benchmark-figures)
10. [Metric Derivation Notes](#-metric-derivation-notes)
11. [How to Explore This Project](#-how-to-explore-this-project)
12. [Challenges & Lessons Learned](#-challenges--lessons-learned)
13. [Future Improvements](#-future-improvements)
14. [Author & Acknowledgments](#-author--acknowledgments)

---

## 📖 Project Overview

The **Easy Grocery Performance Dashboard** is an interactive Power BI reporting solution built for a multi-national grocery chain operating across the USA, Mexico, and Canada. It transforms raw transaction, product, customer, store, and return data (1997–1998) into four linked report pages, giving the Board instant, filterable visibility into revenue, profit, cost, and returns performance — without manual spreadsheet work.

This repository contains the complete, end-to-end deliverable set for the project: raw datasets, the finished `.pbix` dashboard, documentation, presentation slides, and a recorded video demonstration.

---

## ❓ Problem Statement

Easy Grocery's Board of Directors could not answer basic performance questions — which products and regions drive revenue, what costs erode profit, and whether returns are rising — without manually combining **seven separate spreadsheets** covering **269,720 transactions** across two years and three countries. This fragmented, error-prone process delayed decisions and left leadership unable to monitor profitability or return rates in real time.

Specifically, the Board needed to track:
- **Profit status** and the costs driving company expenses
- **Which products** generate the most revenue
- **Which region** generates the highest revenue
- **Return volumes and return rates**, with a tool to monitor and help reduce them going forward

---

## 💡 Solution

All seven source tables were connected through **Power Query** into a single validated **star-schema data model** (5 dimension tables, 2 fact tables, 8 one-to-many relationships, zero redundancy). **20 DAX measures** across five KPI families (Revenue, Cost/Profit, Returns, Time-Trend, and Volume/Reach) power **four interactive report pages**, each with a synced slicer panel, cross-filtering, drillthrough, and bookmark navigation — giving Board members self-service answers instead of static monthly reports.

---

## 📂 Repository Contents

This project is packaged as a single zip archive containing the following structure:

```
EasyGrocery-Performance-Dashboard/
│
├── README.md                                  # This file
│
├── Datasets/                                   # Raw source data (Excel)
│   ├── Transactions_1997-1998.xlsx              # 269,720 transaction line items
│   ├── Returns_1997-1998.xlsx                    # 7,087 return events
│   ├── Products.xlsx                             # 1,560 SKUs
│   ├── Customers.xlsx                            # 10,281 customer records
│   ├── Stores.xlsx                               # 24 stores (USA, Mexico, Canada)
│   ├── Regions.xlsx                              # 109 sales districts/regions
│   └── Calendar.xlsx                             # Date table, 01-Jan-1997–31-Dec-1998
│
├── Documentation/
│   ├── Project_Instructions.pdf                  # Original Case 3 brief & requirements
│   └── Executive_Summary_Findings_Recommendations.pdf   # Findings, analysis & recommendations
│
├── Dashboard/
│   └── EasyGrocery_DataAnalysis.pbix              # Complete Power BI dashboard file
│
└── Presentation/
    ├── EasyGrocery_Project_Presentation.pptx      # 7-slide project presentation deck
    └── Video_Presentation_Demo.mp4                # Recorded video walkthrough & demo
```

---

## 🛠 Tools & Technologies

| Tool | Purpose |
|---|---|
| **Excel** | Raw source data (7 workbooks) |
| **Power Query** | Data connection, cleaning, type conversion, table combination |
| **Power BI Desktop** | Data modeling, DAX authoring, report/dashboard build |
| **DAX** | 20 calculated measures across 5 KPI families |
| **Python (pandas)** | Independent verification of KPI totals against raw source files |
| **Clipchamp** | Video recording trim/edit for the final presentation demo |

---

## 🧩 Data Model & Methodology

The project followed a six-stage build process:

1. **Data Audit** — verified all 7 source files, row counts, date ranges, and referential integrity *before* modeling began
2. **Connect & Clean** — Power Query: `Get Data`, explicit column typing, blank-flag normalization, table renaming (to avoid DAX syntax conflicts with hyphenated auto-generated names)
3. **Build the Model** — 8 relationships forming a star/snowflake schema; `Calendar` marked as an official Date table to enable time-intelligence DAX
4. **Author DAX** — 20 measures written and checked against independently pre-calculated benchmark totals (see below)
5. **Build Reports** — four pages, 5–9 visuals each, KPI/trend/detail zoning, Top N filtering, synced slicer panel across all tabs
6. **QA & Theme** — custom navy/teal/green/red brand theme applied; every KPI cross-checked against raw-file totals; layout and legibility passes for presentation

---

## 📊 Dashboard Pages

| # | Page | What It Shows |
|---|---|---|
| 1 | **Executive Summary** | Headline KPIs, Revenue/Profit trend, Revenue by Sales Region, Top 10 Products by Revenue |
| 2 | **Revenue, Profit & Cost Analysis** | Revenue by Product Brand, Revenue vs. Cost by Store Type, Profit by Customer Segment |
| 3 | **Returns & Returns-Rate Monitor** | Return Rate % trend, Top 10 Products by Return Quantity, Store-level return detail with data bars |
| 4 | **Store & Regional Performance** | Revenue by Country, Revenue by Store Type, full store-level performance detail |

Each page includes a synced filter panel (Date, Country, City, Product, Store Type) so any selection updates every visual across all four tabs simultaneously.

---

## 🔍 Key Findings & Recommendations

1. **Headline growth is expansion-driven, not organic.** Total revenue grew 112% in 1998, but revenue at the 13 stores open in *both* years grew only **8.4%** — the Board should track like-for-like growth as the core health metric, not total revenue growth.
2. **New stores are healthy, not diluting margin.** All 11 stores opened in 1998 (9 Mexico, 2 Canada) run at 59.67% margin — statistically identical to the established base.
3. **Returns are stable, not a crisis.** Return rate held at 0.99% (1997) and 1.00% (1998) — a maintain-and-monitor item, not an urgent fix.
4. **USA stores outsell Mexico/Canada stores per location** (~$90.6K vs. ~$53.5K revenue/store) at equal margin — a demand-side opportunity (marketing, assortment), not a cost problem.
5. **Revenue is highly diversified** — the single top-selling product accounts for under 0.15% of total revenue, so category/brand-level strategy matters more than individual SKU management.

Full analysis, methodology, and recommendations are documented in `Documentation/Executive_Summary_Findings_Recommendations.pdf`.

---

## ✅ Verified Benchmark Figures

Every KPI in the dashboard was independently verified against the raw source files before being trusted. Use these to cross-check the dashboard's KPI cards:

| Metric | Verified Value |
|---|---|
| Total Revenue (1997–1998) | **$1,764,546.44** |
| Total Cost | **$711,727.66** |
| Total Profit | **$1,052,818.78** |
| Gross Margin / Profit Margin % | **59.67%** |
| Cost Ratio % | **40.33%** |
| Total Quantity Sold | **833,489 units** |
| Total Quantity Returned | **8,289 units** |
| Return Rate % | **0.99%** |
| Total Network Revenue Growth (1997→1998) | **112.18%** |
| Like-for-Like Growth (13 stores open both years) | **8.4%** |
| Source Tables Connected | **7** |
| DAX Measures Authored | **20** |
| Dashboard Report Pages | **4** |

---

## 🧮 Metric Derivation Notes

Some figures in the dashboard are **derived**, not raw sums — documented here for transparency and verification:

- **Total Profit** = Total Revenue − Total Cost = $1,764,546.44 − $711,727.66 = **$1,052,818.78**
- **Profit Margin %** = Total Profit ÷ Total Revenue = **59.67%**
- **Cost Ratio %** = Total Cost ÷ Total Revenue = **40.33%** *(note: Cost Ratio % + Profit Margin % always sums to 100% — a quick internal consistency check)*
- **Return Rate %** = Total Quantity Returned ÷ Total Quantity Sold = 8,289 ÷ 833,489 = **0.99%**
- **Revenue YoY %** — the in-dashboard DAX card (using `SAMEPERIODLASTYEAR`) shows **212.18%** when no year filter is applied, because it compares the *full two-year total* against *1997 alone*. The correct single-year-over-single-year figure is **112.18%** ($565,238.13 in 1997 → $1,199,308.31 in 1998), calculated independently and used throughout the written analysis. Filtering the dashboard to a single year resolves the card to the correct 112.18% figure.
- **Like-for-Like Growth (8.4%)** is a manual analytical calculation (not a stored DAX measure): revenue at the 13 stores active in *both* 1997 and 1998, isolating organic growth from the 11 new-store openings.

---

## 🚀 How to Explore This Project

1. Start with `Documentation/Project_Instructions.pdf` for the original business brief.
2. Open `Dashboard/EasyGrocery_DataAnalysis.pbix` in **Power BI Desktop** to explore the live, interactive dashboard.
3. Read `Documentation/Executive_Summary_Findings_Recommendations.pdf` for the full written analysis.
4. Review `Presentation/EasyGrocery_Project_Presentation.pptx` for the slide-deck summary.
5. Watch `Presentation/Video_Presentation_Demo.mp4` for a full narrated walkthrough and live dashboard demo.

---

## 🧗 Challenges & Lessons Learned

- **DAX syntax failure on hyphenated table names** — an unquoted hyphen in `Transactions1997-1998` was parsed as a minus operator. Resolved by renaming fact tables to underscore form.
- **Chronological sorting on trend charts** — a text-based Month field defaulted to alphabetical order. Resolved with a calculated `Month-Year` column and a numeric `Sort by Column`.
- **Top N filters returning more rows than specified** — caused by tied values at the boundary rank (Power BI includes all ties by default), diagnosed by inspecting the underlying data directly rather than assuming a filter misconfiguration.
- **Map visual failed to render** — internet connectivity and Power BI's map settings were both verified as functioning; the classic Map/Filled Map visuals still failed to load tiles in this environment. Substituted with a donut chart conveying the same geographic-concentration message.

---

## 🔮 Future Improvements

- Publish the dashboard to the **Power BI Service** for Board-wide, browser-based access
- Schedule **automatic data refresh** as new transactions arrive
- Extend the model once **1999 data** becomes available
- Add **drillthrough** product-detail pages and **bookmarked** year-over-year comparison views

---

## 👤 Author & Acknowledgments

| | |
|---|---|
| **Project Title** | Easy Grocery Performance Dashboard |
| **Track** | Advanced Data Analysis and Visualization |
| **Presented by** | [Abideen Abiola Yisau] |
| **Mentor** | [Tosin Ilesanmi] |
| **Group** | [Advanced Data Analysis & Visualizations 001] |
| **Contact** | [abideen4real@gmail.com/+234-803-067-3320] |

Built as part of an end-of-cohort project assignment using Easy Grocery's simulated transactional dataset (FY1997–1998).

---

*For questions about this repository or the dashboard, please reach out via the contact details above.*
