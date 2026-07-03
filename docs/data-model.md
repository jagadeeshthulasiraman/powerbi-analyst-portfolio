# Data Model

Star schema with one shared date dimension and four fact tables, one per
analyst domain. Relationships are single-direction, one-to-many, from each
dimension to the facts.

```mermaid
erDiagram
    Dim_Date ||--o{ Fact_Sales : DateKey
    Dim_Date ||--o{ Fact_Finance : DateKey
    Dim_Date ||--o{ Fact_HR : DateKey
    Dim_Date ||--o{ Fact_Marketing : DateKey

    Dim_Product ||--o{ Fact_Sales : ProductID
    Dim_Customer ||--o{ Fact_Sales : CustomerID
    Dim_Employee ||--o{ Fact_Sales : EmployeeID
    Dim_Region ||--o{ Fact_Sales : RegionID

    Dim_Region ||--o{ Fact_Finance : RegionID

    Dim_Employee ||--o{ Fact_HR : EmployeeID
    Dim_Region ||--o{ Fact_HR : RegionID

    Dim_Campaign ||--o{ Fact_Marketing : CampaignID
    Dim_Region ||--o{ Fact_Marketing : RegionID

    Dim_Date {
        date Date PK
        int DateKey
        int Year
        string Quarter
        string MonthName
    }
    Dim_Product {
        int ProductID PK
        string ProductName
        string Category
        number UnitCost
        number UnitPrice
    }
    Dim_Customer {
        int CustomerID PK
        string Segment
        int RegionID FK
    }
    Dim_Employee {
        int EmployeeID PK
        string Department
        string JobTitle
        int RegionID FK
    }
    Dim_Region {
        int RegionID PK
        string Region
        string Country
    }
    Dim_Campaign {
        int CampaignID PK
        string Channel
        number Budget
    }
    Fact_Sales {
        int SalesID PK
        int DateKey FK
        int ProductID FK
        int CustomerID FK
        int EmployeeID FK
        number Revenue
        number Profit
    }
    Fact_Finance {
        int FinanceID PK
        int DateKey FK
        string Department
        number Budget
        number Actual
    }
    Fact_HR {
        int HR_ID PK
        int DateKey FK
        int EmployeeID FK
        int IsActive
        number PerformanceRating
    }
    Fact_Marketing {
        int MarketingID PK
        int DateKey FK
        int CampaignID FK
        number Spend
        int Conversions
    }
```

## Build steps in Power BI Desktop

1. **Get Data > Text/CSV** for each file in `/data`, or use the M scripts in
   `/power-query/M_queries.md` via Advanced Editor for cleaner typed imports.
2. Mark `Dim_Date` as a **Date Table** (Table tools > Mark as Date Table).
3. Go to **Model view** and create relationships:
   - `Dim_Date[DateKey]` → `Fact_Sales[DateKey]`, `Fact_Finance[DateKey]`,
     `Fact_HR[DateKey]`, `Fact_Marketing[DateKey]` — all **one-to-many**,
     single filter direction (dimension → fact).
   - `Dim_Product[ProductID]` → `Fact_Sales[ProductID]`
   - `Dim_Customer[CustomerID]` → `Fact_Sales[CustomerID]`
   - `Dim_Employee[EmployeeID]` → `Fact_Sales[EmployeeID]` and `Fact_HR[EmployeeID]`
   - `Dim_Region[RegionID]` → `Fact_Sales`, `Fact_Finance`, `Fact_HR`, `Fact_Marketing`
   - `Dim_Campaign[CampaignID]` → `Fact_Marketing[CampaignID]`
4. Hide foreign key columns and unused columns in Report view for a clean
   field list (Model view > right-click column > Hide in Report View).
5. Load the DAX measures from `/dax/measures.dax` into a dedicated measure
   table (create a blank table named `_Measures` and paste each measure in
   individually via the formula bar).
