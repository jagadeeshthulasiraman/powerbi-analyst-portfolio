# Data Dictionary

## Dim_Date (1,096 rows — 2023-01-01 to 2025-12-31)
| Column | Type | Description |
|---|---|---|
| Date | Date | Calendar date (mark as the table's date column) |
| DateKey | Integer | YYYYMMDD surrogate key used to join facts |
| Year | Integer | Calendar year |
| Quarter | Text | Q1–Q4 |
| Month | Integer | Month number (1-12) |
| MonthName | Text | Full month name |
| Day | Integer | Day of month |
| Weekday | Text | Day name |
| IsWeekend | Boolean | True for Sat/Sun |
| YearMonth | Text | "YYYY-MM" sort helper |

## Dim_Region (10 rows)
| Column | Type | Description |
|---|---|---|
| RegionID | Integer | Primary key |
| Region | Text | North America / Europe / Asia Pacific / Latin America |
| Country | Text | Country name |

## Dim_Product (91 rows)
| Column | Type | Description |
|---|---|---|
| ProductID | Integer | Primary key |
| ProductName | Text | Product name |
| Category | Text | Top-level category |
| SubCategory | Text | Sub-category |
| UnitCost | Decimal | Cost per unit |
| UnitPrice | Decimal | List price per unit |

## Dim_Customer (300 rows)
| Column | Type | Description |
|---|---|---|
| CustomerID | Integer | Primary key |
| CustomerName | Text | Customer name |
| Segment | Text | Consumer / Small Business / Corporate / Enterprise |
| RegionID | Integer | FK to Dim_Region |

## Dim_Employee (120 rows)
| Column | Type | Description |
|---|---|---|
| EmployeeID | Integer | Primary key |
| EmployeeName | Text | Employee name |
| Department | Text | Sales / Finance / HR / Marketing / Operations |
| JobTitle | Text | Job title |
| HireDate | Date | Hire date |
| RegionID | Integer | FK to Dim_Region |
| Salary | Decimal | Annual salary |
| ManagerID | Integer | FK to EmployeeID (self-referencing, nullable) |

## Dim_Campaign (24 rows)
| Column | Type | Description |
|---|---|---|
| CampaignID | Integer | Primary key |
| CampaignName | Text | Campaign name |
| Channel | Text | Email / Social Media / Search Ads / Display / Events / Referral |
| StartDate | Date | Campaign start |
| EndDate | Date | Campaign end |
| Budget | Decimal | Total planned budget |

## Fact_Sales (~12,000 rows)
| Column | Type | Description |
|---|---|---|
| SalesID | Integer | Primary key |
| DateKey | Integer | FK to Dim_Date |
| ProductID | Integer | FK to Dim_Product |
| CustomerID | Integer | FK to Dim_Customer |
| EmployeeID | Integer | FK to Dim_Employee (sales rep) |
| RegionID | Integer | FK to Dim_Region |
| Quantity | Integer | Units sold |
| UnitPrice | Decimal | Price per unit at sale |
| Discount | Decimal | Discount rate applied (0–0.15) |
| Revenue | Decimal | Net revenue after discount |
| COGS | Decimal | Cost of goods sold |
| Profit | Decimal | Revenue − COGS |

## Fact_Finance (~1,260 rows — monthly)
| Column | Type | Description |
|---|---|---|
| FinanceID | Integer | Primary key |
| DateKey | Integer | FK to Dim_Date (first of month) |
| Department | Text | Department name |
| Category | Text | Revenue / COGS / Payroll / Marketing Spend / Operations / R&D / G&A |
| RegionID | Integer | FK to Dim_Region |
| Budget | Decimal | Planned amount |
| Actual | Decimal | Actual amount |

## Fact_HR (~3,900 rows — monthly employee snapshot)
| Column | Type | Description |
|---|---|---|
| HR_ID | Integer | Primary key |
| DateKey | Integer | FK to Dim_Date (first of month) |
| EmployeeID | Integer | FK to Dim_Employee |
| Department | Text | Department at time of snapshot |
| RegionID | Integer | FK to Dim_Region |
| IsActive | Integer (0/1) | Employment status that month |
| TenureMonths | Integer | Months since hire |
| PerformanceRating | Decimal | 1–5 scale |
| EngagementScore | Decimal | 0–100 scale |

## Fact_Marketing (~1,100 rows — daily campaign performance)
| Column | Type | Description |
|---|---|---|
| MarketingID | Integer | Primary key |
| DateKey | Integer | FK to Dim_Date |
| CampaignID | Integer | FK to Dim_Campaign |
| Channel | Text | Marketing channel |
| RegionID | Integer | FK to Dim_Region |
| Impressions | Integer | Ad impressions |
| Clicks | Integer | Ad clicks |
| Conversions | Integer | Conversions attributed |
| Spend | Decimal | Daily spend |
