# Power BI Analyst Portfolio Project

A multi-domain Power BI project designed to demonstrate the core skill set
expected across **Business Analyst, Data Analyst, Financial Analyst, HR
Analyst, and Marketing Analyst** roles — one cohesive semantic model, four
subject areas, one shared date dimension.

## Why this project
Most portfolio Power BI projects cover a single dataset (e.g. just retail
sales). This one is built as a **star-schema semantic model spanning four
business functions** so it demonstrates:
- Dimensional modeling (star schema, surrogate keys, role of a date table)
- Power Query (M) data transformation and cleaning
- DAX: time intelligence, ratios, variance analysis, rankings, dynamic KPIs
- Cross-functional reporting: Sales, Finance, HR, and Marketing in one model
- Report design: slicers, drill-through, bookmarks, synced filters

## Repository structure
```
PowerBI-Analyst-Portfolio/
├── data/                    # Source CSVs (dimensions + facts)
├── power-query/             # M scripts for each table's transformation
├── dax/                     # All DAX measures, organized by domain
├── docs/
│   ├── data-model.md        # ER diagram + relationship instructions
│   ├── data-dictionary.md   # Column-level definitions for every table
│   ├── build-instructions.md# Step-by-step .pbix assembly guide
│   └── screenshots/         # Add report screenshots here after building
└── README.md
```

## Data model
Star schema — one `Dim_Date` table joined to four fact tables
(`Fact_Sales`, `Fact_Finance`, `Fact_HR`, `Fact_Marketing`), each with its
own supporting dimensions (`Dim_Product`, `Dim_Customer`, `Dim_Employee`,
`Dim_Region`, `Dim_Campaign`). Full diagram in
[`docs/data-model.md`](docs/data-model.md).

## Getting started
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Follow [`docs/build-instructions.md`](docs/build-instructions.md) to load
   the CSVs, build relationships, and add the DAX measures — about 15–20
   minutes.
3. Save as `Analyst-Portfolio.pbix`.

> This repo ships as source (CSV + M + DAX + docs) rather than a compiled
> `.pbix` so every transformation and formula is readable and diffable on
> GitHub — which is itself a better portfolio signal than a black-box binary.

## Skills demonstrated
| Area | Example |
|---|---|
| Data modeling | Star schema, surrogate keys, date table, one-to-many relationships |
| ETL / Power Query | Type casting, calculated columns, table merges, parameterized source paths |
| DAX | `CALCULATE`, `SAMEPERIODLASTYEAR`, `TOTALYTD`, `RANKX`, `SWITCH`, variance %, ratios |
| Analysis | YoY growth, budget vs actual, attrition rate, funnel/conversion analysis, ROAS |
| Reporting | Multi-page report, synced slicers, drill-through, dynamic KPI cards |

## License
MIT — feel free to fork and adapt for your own portfolio.
