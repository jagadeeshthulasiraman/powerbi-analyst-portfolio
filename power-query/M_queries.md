# Power Query (M) — Transformation Scripts

Paste these into Power BI Desktop via **Home > Transform Data > Advanced Editor**
(create one blank query per table, then paste the matching script).
Update the file path at the top of each script to wherever you place the
`/data` folder on your machine.

> Tip: keep all CSVs in one folder and set a single `Source Folder` parameter
> in Power Query (**Manage Parameters**) so you only update the path once.

---

## Parameter: SourceFolder

```m
// Manage Parameters > New Parameter
// Name: SourceFolder | Type: Text | Current Value: C:\PowerBI-Analyst-Portfolio\data\
"C:\PowerBI-Analyst-Portfolio\data\"
```

---

## Dim_Date

```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "Dim_Date.csv"),
        [Delimiter=",", Columns=10, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedType = Table.TransformColumnTypes(PromotedHeaders, {
        {"Date", type date}, {"DateKey", Int64.Type}, {"Year", Int64.Type},
        {"Quarter", type text}, {"Month", Int64.Type}, {"MonthName", type text},
        {"Day", Int64.Type}, {"Weekday", type text}, {"IsWeekend", type logical},
        {"YearMonth", type text}
    })
in
    ChangedType
```

---

## Dim_Product (with margin column added in Power Query)

```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "Dim_Product.csv"),
        [Delimiter=",", Columns=6, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedType = Table.TransformColumnTypes(PromotedHeaders, {
        {"ProductID", Int64.Type}, {"ProductName", type text}, {"Category", type text},
        {"SubCategory", type text}, {"UnitCost", type number}, {"UnitPrice", type number}
    }),
    AddMargin = Table.AddColumn(ChangedType, "UnitMargin", each [UnitPrice] - [UnitCost], type number)
in
    AddMargin
```

---

## Fact_Sales

```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "Fact_Sales.csv"),
        [Delimiter=",", Columns=12, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedType = Table.TransformColumnTypes(PromotedHeaders, {
        {"SalesID", Int64.Type}, {"DateKey", Int64.Type}, {"ProductID", Int64.Type},
        {"CustomerID", Int64.Type}, {"EmployeeID", Int64.Type}, {"RegionID", Int64.Type},
        {"Quantity", Int64.Type}, {"UnitPrice", type number}, {"Discount", type number},
        {"Revenue", type number}, {"COGS", type number}, {"Profit", type number}
    }),
    RemoveErrors = Table.RemoveRowsWithErrors(ChangedType)
in
    RemoveErrors
```

*(Repeat the same pattern — Csv.Document > PromoteHeaders > TransformColumnTypes —
for `Fact_Finance.csv`, `Fact_HR.csv`, `Fact_Marketing.csv`, `Dim_Region.csv`,
`Dim_Customer.csv`, `Dim_Employee.csv`, and `Dim_Campaign.csv`, matching each
column to the types listed in `docs/data-dictionary.md`.)*

---

## Example transformation: Fact_Finance with a calculated Variance column

```m
let
    Source = Csv.Document(File.Contents(SourceFolder & "Fact_Finance.csv"),
        [Delimiter=",", Columns=7, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedType = Table.TransformColumnTypes(PromotedHeaders, {
        {"FinanceID", Int64.Type}, {"DateKey", Int64.Type}, {"Department", type text},
        {"Category", type text}, {"RegionID", Int64.Type}, {"Budget", type number},
        {"Actual", type number}
    }),
    AddVariance = Table.AddColumn(ChangedType, "Variance", each [Actual] - [Budget], type number),
    AddVariancePct = Table.AddColumn(AddVariance, "VariancePct",
        each if [Budget] = 0 then 0 else [Variance] / [Budget], type number)
in
    AddVariancePct
```

---

## Merging a lookup example (Fact_Sales + Dim_Product for a flattened export)

```m
let
    Sales = Fact_Sales,
    Merged = Table.NestedJoin(Sales, {"ProductID"}, Dim_Product, {"ProductID"}, "ProductInfo", JoinKind.LeftOuter),
    Expanded = Table.ExpandTableColumn(Merged, "ProductInfo", {"ProductName", "Category"}, {"ProductName", "Category"})
in
    Expanded
```
