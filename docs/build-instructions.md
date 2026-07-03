# Build Instructions — Assemble the .pbix

This repo ships the data, transformations, and DAX as source files rather than
a compiled `.pbix`, so it stays diff-friendly in Git and works on any machine.
Assembling the report in Power BI Desktop takes about 15–20 minutes.

## 1. Load the data
1. Open **Power BI Desktop** (free download from Microsoft).
2. **Get Data > Text/CSV**, import every file in `/data`.
   - Or, for typed imports with pre-built transformations, use
     **Transform Data > Advanced Editor** and paste the matching script from
     `/power-query/M_queries.md`.
3. In Power Query, confirm column data types match `/docs/data-dictionary.md`.
4. Click **Close & Apply**.

## 2. Build the model
1. Switch to **Model view**.
2. Follow the relationship list in `/docs/data-model.md` (dimension → fact,
   one-to-many, single direction).
3. Right-click `Dim_Date` > **Mark as date table** > select `Date` column.

## 3. Add DAX measures
1. **Home > Enter Data**, create an empty table named `_Measures`, load it.
2. Open the formula bar, create a new measure, and paste each measure body
   from `/dax/measures.dax` one at a time (rename as shown in the file).
3. Organize measures into display folders per section (Sales, Finance, HR,
   Marketing) via the **Properties** pane for a cleaner field list.

## 4. Build report pages
Suggested pages, one per analyst persona:

| Page | Audience | Suggested visuals |
|---|---|---|
| Executive Summary | All analysts | KPI cards (Revenue, Profit Margin, Attrition Rate, ROAS), trend line, region map |
| Sales Analysis | Business/Sales Analyst | Revenue by product/category, YoY line chart, top customers table, rep leaderboard |
| Financial Performance | Financial Analyst | Budget vs Actual bar chart, variance waterfall, department matrix |
| Workforce Analytics | HR Analyst | Headcount trend, attrition rate by department, performance vs engagement scatter |
| Marketing Performance | Marketing Analyst | Funnel (Impressions→Clicks→Conversions), CTR/CPC by channel, spend vs ROAS |

Use slicers for `Dim_Date[Year]`, `Dim_Region[Region]`, and `Dim_Employee[Department]`
synced across pages (**View > Sync Slicers**) so the whole report is
cross-filterable — this is usually the single most-noticed skill in a
portfolio review.

## 5. Polish for a portfolio
- Apply a consistent theme (**View > Themes**, or import a custom JSON theme).
- Add tooltips pages for drill-through on Sales and Marketing.
- Add a bookmark-driven "Story mode" button on the Executive Summary page.
- Export 3–4 screenshots into `/docs/screenshots` and reference them in the
  root `README.md` so the GitHub page previews the work without requiring
  Power BI Desktop.

## 6. Save & publish
- Save as `Analyst-Portfolio.pbix` in the repo root.
- Optionally publish to the Power BI Service and add the public/share link to
  the README.
- `.pbix` files are binary; Git will version them as opaque blobs (see
  `.gitignore` note if you'd rather keep only source files under version
  control and store the `.pbix` via Git LFS or a release asset instead).
