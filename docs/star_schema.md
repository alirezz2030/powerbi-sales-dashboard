# Star Schema — Superstore Sales Dashboard

## Overview
A single fact table (`FactSales`) surrounded by dimension tables plus a dedicated Calendar table. All relationships are single-direction (1:Many, dimension → fact).

## Tables

### FactSales (Fact Table)
| Column | Type | Description |
|--------|------|-------------|
| OrderID | Text | Unique order identifier |
| OrderDate | Date | Date the order was placed |
| CustomerID | Text | FK → DimCustomer |
| ProductID | Text | FK → DimProduct |
| RegionID | Text | FK → DimRegion |
| ShipModeID | Text | FK → DimShipMode |
| Sales | Decimal (currency) | Revenue amount |
| Profit | Decimal (currency) | Profit amount |
| Quantity | Integer | Units ordered |
| Discount | Decimal | Discount % applied (0–1) |
| ShipDate | Date | Date shipped |
| DeliveryDays | Integer | Actual days to deliver |
| EstimatedDays | Integer | Promised delivery days |

### DimProduct (Dimension)
| Column | Type | Description |
|--------|------|-------------|
| ProductID | Text | PK |
| ProductName | Text | Product name |
| Category | Text | Furniture, Office Supplies, Technology |
| SubCategory | Text | Chairs, Phones, Storage, etc. |

### DimCustomer (Dimension)
| Column | Type | Description |
|--------|------|-------------|
| CustomerID | Text | PK |
| CustomerName | Text | Full name |
| Segment | Text | Consumer, Corporate, Home Office |
| Region | Text | Region name (denormalized for easy slicing) |

### DimRegion (Dimension)
| Column | Type | Description |
|--------|------|-------------|
| RegionID | Text | PK |
| RegionName | Text | West, East, South, Central |
| State | Text | State/Province |
| City | Text | City |

### DimShipMode (Dimension)
| Column | Type | Description |
|--------|------|-------------|
| ShipModeID | Text | PK |
| ShipModeName | Text | Standard Class, Second Class, Same Day, First Class |

### DimCalendar (Dimension — marked as Date table)
| Column | Type | Description |
|--------|------|-------------|
| Date | Date | PK |
| Year | Integer | 2023, 2024, etc. |
| Month | Integer | 1–12 |
| MonthName | Text | January, February, etc. |
| Quarter | Integer | 1–4 |
| Week | Integer | Week number |
| IsWeekend | Boolean | Saturday/Sunday |
| FiscalPeriod | Text | Q1-FY24, etc. |

## Relationships (All 1:Many, Single direction)

```
DimCalendar[Date] ───────< FactSales[OrderDate]
DimCustomer[CustomerID] ───< FactSales[CustomerID]
DimProduct[ProductID] ─────< FactSales[ProductID]
DimRegion[RegionID] ───────< FactSales[RegionID]
DimShipMode[ShipModeID] ───< FactSales[ShipModeID]
```

## Why Star Schema?
- **Simple:** Business users can build reports without understanding joins.
- **Fast:** Denormalized dimensions reduce join complexity for the VertiPaq engine.
- **Filter propagation:** Slicers on dimensions flow correctly to the fact table.
- **Time intelligence:** Marking DimCalendar as a Date table enables YTD, SAMEPERIODLASTYEAR, etc.

## Data Quality Rules Applied
- OrderDate cannot be blank (filtered out in Power Query).
- Negative Sales/Profit values investigated before load.
- Discount stored as decimal (0.20 = 20%).
- DeliveryDays = ShipDate − OrderDate (calculated in Power Query).
