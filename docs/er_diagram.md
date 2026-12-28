# Entity Relationship Diagram — Superstore Sales Dashboard

The diagram below reflects the actual TMDL model in `SuperstoreSalesDashboard.SemanticModel`: one fact table (`FactSales`), five dimension tables and **five user-defined relationships**. Auto date/time is turned off for this model, so there are no hidden `LocalDateTable_…` or `DateTableTemplate_…` tables and no helper relationship on `ShipDate`.

## Mermaid ER diagram

```mermaid
erDiagram
    DimCalendar ||--o{ FactSales : "OrderDate = Date"
    DimCustomer ||--o{ FactSales : "CustomerID"
    DimProduct ||--o{ FactSales : "ProductName"
    DimRegion ||--o{ FactSales : "RegionID"
    DimShipMode ||--o{ FactSales : "ShipModeID"

    FactSales {
        string OrderID PK "grain key (1 row per order)"
        date OrderDate FK "to DimCalendar[Date]"
        date ShipDate "shipment date; Days to Ship = ShipDate - OrderDate"
        string CustomerID FK "hidden"
        string ProductName FK "hidden"
        string RegionID FK "hidden"
        string ShipModeID FK "hidden"
        int Quantity "hidden"
        decimal UnitPrice "hidden"
        double Discount "hidden"
        decimal Sales "hidden"
        decimal Profit "hidden"
        int Days to Ship "hidden; renamed from raw DeliveryDays"
        int EstimatedDays "hidden; promised days"
        string OrderStatus "Completed / Cancelled / Returned"
    }

    DimCalendar {
        date Date PK
        int Year
        string Quarter "sorted by QuarterNumber"
        int QuarterNumber "hidden sort helper"
        string MonthName "sorted by MonthNumber"
        string MonthShort "sorted by MonthNumber"
        int MonthNumber "hidden sort helper"
        string YearMonth "sorted by MonthKey"
        int MonthKey "hidden sort helper"
        string YearQuarter "sorted by YearQuarterKey"
        int YearQuarterKey "hidden sort helper"
        int WeekNumber
        int DayOfWeek "hidden"
        bool IsWeekend "hidden"
    }

    DimCustomer {
        string CustomerID PK
    }

    DimProduct {
        string ProductName PK
        string Category
        string SubCategory
    }

    DimRegion {
        string RegionID PK "hidden"
        string RegionName
    }

    DimShipMode {
        string ShipModeID PK "hidden"
        string ShipModeName
    }
```

> **Note:** `FactSales[ShipDate]` is stored for `Days to Ship` (`ShipDate − OrderDate`) but has no relationship: shipment metrics are day-count measures, not a second date dimension. The model contains no hidden auto date/time tables and no static Top-10 / Bottom-10 flag columns on `DimProduct`; the rankings are DAX `RANKX` measures on `FactSales`.

## Text view

```text
DimCalendar[Date]          1 ─────< *  FactSales[OrderDate]
DimCustomer[CustomerID]    1 ─────< *  FactSales[CustomerID]
DimProduct[ProductName]    1 ─────< *  FactSales[ProductName]
DimRegion[RegionID]        1 ─────< *  FactSales[RegionID]
DimShipMode[ShipModeID]    1 ─────< *  FactSales[ShipModeID]
```

## Relationship summary

| From (one side) | To (many side) | Join column | Cardinality | Cross-filter | Active | Origin |
|---|---|---|---|---|---|---|
| `DimCalendar[Date]` | `FactSales[OrderDate]` | Date = OrderDate | One-to-many (1:*) | Single | Yes | User-defined |
| `DimCustomer[CustomerID]` | `FactSales[CustomerID]` | CustomerID | One-to-many (1:*) | Single | Yes | User-defined |
| `DimProduct[ProductName]` | `FactSales[ProductName]` | ProductName | One-to-many (1:*) | Single | Yes | User-defined |
| `DimRegion[RegionID]` | `FactSales[RegionID]` | RegionID | One-to-many (1:*) | Single | Yes | User-defined |
| `DimShipMode[ShipModeID]` | `FactSales[ShipModeID]` | ShipModeID | One-to-many (1:*) | Single | Yes | User-defined |

All relationships are active, single-direction (dimension filters the fact table) and one-to-many. There are no many-to-many relationships, no bidirectional cross-filters, no inactive relationships and no hidden auto date/time relationships.

## Key and column notes

- **Fact grain:** one row per order. `FactSales[OrderID]` is unique across all 5,000 rows (Completed 4,256, Cancelled 497, Returned 247).
- **`DimProduct` key:** `ProductName`, not `ProductID`. The raw `ProductID` column has only 149 distinct values for 539 product names, with every ID mapping to multiple names (up to 45), so it was dropped. `ProductName` maps consistently to one `Category` and one `SubCategory`. `DimProduct` carries only those three product attributes — no Power Query ranking flags.
- **`DimRegion` key:** synthetic `RegionID` assigned in alphabetical order — R01 Central, R02 East, R03 South, R04 West. `FactSales` applies the same fixed mapping when loading.
- **`DimShipMode` key:** `ShipModeID` from the CSV — SM01 Standard Class, SM02 Second Class, SM03 Same Day, SM04 First Class.
- **`DimCustomer`:** only `CustomerID` is available. The CSV contains no `CustomerName` or `Segment`; `State` and `City` are inconsistent with region (8 states and 8 cities each span multiple regions), so they are not modeled.
- **`DimCalendar`:** 731 dates from 2023-01-01 to 2024-12-31, marked as the date table (`dataCategory: Time`); hidden sort-helper columns (`QuarterNumber`, `MonthNumber`, `MonthKey`, `YearQuarterKey`) drive the visible sort orders and are hidden from report view.
- **Not in the model:** `Segment`, `CustomerName`, `State`, `City`, `FiscalPeriod`, `ProductID` (raw IDs are dropped from both the fact and dimension tables) and any auto date/time helper tables.

## Why this design works for Power BI

- **Unambiguous filter paths:** every dimension filters the fact table through exactly one active, single-direction relationship, so slicers and cross-highlighting behave predictably. The four page-1 slicers (Year, Category, Region, Ship mode) are synced to pages 2–3.
- **Time intelligence:** auto date/time is off (`annotation __PBI_TimeIntelligenceEnabled = 0`), and `DimCalendar` is the single marked date table covering the full order-date range, so `TOTALYTD`, `TOTALMTD`, `DATEADD` and `SAMEPERIODLASTYEAR` work on `DimCalendar[Date]` with no hidden helper tables. YoY revenue growth is surfaced on page 1 (KPI card and revenue-by-year chart).
- **Slicer-responsive rankings:** Top 10 / Bottom 10 product visuals on page 2 use the DAX measures `Product Revenue Rank` and `Product Profit Rank` (`RANKX` over `ALLSELECTED(DimProduct[ProductName])` with blank results excluded), so the lists recalculate with every slicer instead of relying on static Power Query flags.
- **Compact dimensions:** `DimCustomer` (199 rows), `DimProduct` (539), `DimRegion` (4) and `DimShipMode` (4) are small, distinct-key tables; `FactSales` holds all 5,000 orders at one row per order.
- **One measure home:** all 31 DAX measures live on `FactSales` (16 placed on report pages, 15 pre-built but not placed), so report visuals can pull consistent Completed-only metrics from any dimension. Profit is shown honestly as a near-constant ~33% margin and is not treated as a diagnostic.
