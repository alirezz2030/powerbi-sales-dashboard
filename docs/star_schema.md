# Star Schema — Superstore Sales Dashboard

## Overview

The semantic model is a classic star schema built from `data/superstore_sales.csv`: one fact table (`FactSales`) at **one row per order**, surrounded by five dimensions (`DimCalendar`, `DimCustomer`, `DimProduct`, `DimRegion`, `DimShipMode`). All five user-defined relationships are **one-to-many, single cross-filter direction, dimension → fact, active**.

| Property | Value |
|---|---|
| Source file | `data/superstore_sales.csv` — 5,000 rows × 21 columns, UTF-8, comma-delimited |
| Data nature | Synthetic Superstore-style sample (not real Superstore/UCI data) |
| Order dates | 2023-01-01 to 2024-12-31 (24 months); ShipDate 2023-01-03 to 2025-01-09 |
| Fact grain | One row per `OrderID` (5,000 rows, 5,000 unique OrderIDs) |
| Row filtering | **None** — all 5,000 orders are loaded, including Cancelled and Returned |
| Base rule | Performance measures count **Completed orders only (4,256)**; status diagnostics use all 5,000 orders |
| Measures | 31 on `FactSales` (16 placed on report pages, 15 pre-built but not placed) |
| Storage mode | Import (all six tables are Power Query `m` partitions) |

## Source columns: kept, transformed or dropped

| Raw column(s) | Destination | Notes |
|---|---|---|
| `OrderID` | `FactSales[OrderID]` | Unique order key (grain); visible |
| `OrderDate` | `FactSales[OrderDate]` | FK to `DimCalendar[Date]`; 2023-01-01 to 2024-12-31 |
| `ShipDate` | `FactSales[ShipDate]` | Ship date; `Days to Ship = ShipDate − OrderDate` |
| `CustomerID` | `DimCustomer[CustomerID]` (key) and `FactSales[CustomerID]` (hidden FK) | 199 distinct IDs |
| `ProductName` | `DimProduct[ProductName]` (key) and `FactSales[ProductName]` (hidden FK) | 539 distinct names; 1:1 with Category/SubCategory; 538 have Completed orders |
| `ProductID` | **Dropped** | 149 distinct IDs for 539 names; every ProductID maps to multiple ProductNames (up to 45). Not a valid key |
| `Category`, `SubCategory` | `DimProduct` attributes | Dropped from `FactSales` to keep one copy |
| `Region` | `DimRegion[RegionName]` through `RegionID` | Raw text is mapped to `R01`–`R04` in `FactSales` and not kept in the fact table |
| `State`, `City` | **Dropped** | Random per row: 8 states and 8 cities each appear in more than one region; 198 of 199 customers appear in all four regions (the 199th, `CUST-0135`, appears in three) |
| `ShipMode` / `ShipModeID` | `DimShipMode[ShipModeName]` / `[ShipModeID]` | `ShipModeID` also becomes a hidden FK in `FactSales`; raw text `ShipMode` is dropped |
| `DeliveryDays` (renamed to `Days to Ship`), `EstimatedDays` | `FactSales` | Integer days; `Days to Ship = ShipDate − OrderDate` for every Completed order |
| `Quantity` | `FactSales[Quantity]` | Integer units |
| `UnitPrice` | `FactSales[UnitPrice]` | Currency; `Quantity × UnitPrice` = gross before discount |
| `Discount` | `FactSales[Discount]` | Decimal fraction 0–1 (0.20 = 20%) |
| `Sales`, `Profit` | `FactSales[Sales]`, `[Profit]` | Currency; all rows are profitable (minimum profit $2.00; $3.17 among Completed) |
| `OrderStatus` | `FactSales[OrderStatus]` | Completed (4,256), Cancelled (497), Returned (247) |

There is no `Segment`, `CustomerName`, `FiscalPeriod` or `RegionID` column in the raw CSV.

## Tables

### `FactSales` (fact, 5,000 rows)

| Column | TMDL type | Hidden | Description |
|---|---|---|---|
| `OrderID` | string | No | Unique order identifier (grain key) |
| `OrderDate` | dateTime | No | Order date, formatted `yyyy-mm-dd`; FK → `DimCalendar[Date]` |
| `ShipDate` | dateTime | No | Ship date, formatted `yyyy-mm-dd`; source for `Days to Ship` (no delivery date exists) |
| `CustomerID` | string | Yes | FK → `DimCustomer[CustomerID]` |
| `ProductName` | string | Yes | FK → `DimProduct[ProductName]` |
| `RegionID` | string | Yes | FK → `DimRegion[RegionID]`; mapped `Central → R01`, `East → R02`, `South → R03`, `West → R04` |
| `ShipModeID` | string | Yes | FK → `DimShipMode[ShipModeID]` |
| `Quantity` | int64 | Yes | Units ordered |
| `UnitPrice` | decimal | Yes | Price per unit, format `$ #,##0.00` |
| `Discount` | double | Yes | Discount fraction, format `0.00%` |
| `Sales` | decimal | Yes | Net sales amount, format `$ #,##0.00` |
| `Profit` | decimal | Yes | Profit amount, format `$ #,##0.00` |
| `Days to Ship` | int64 | Yes | Days from order to shipment (`ShipDate − OrderDate`), renamed from raw `DeliveryDays` |
| `EstimatedDays` | int64 | Yes | Promised days — the only shipping target in the data; compared with `Days to Ship`, not an actual delivery date |
| `OrderStatus` | string | No | Completed, Cancelled or Returned |

All 31 measures are stored on this table. `FactSales` contains **no** `State`, `City`, `ProductID`, `Region`, `ShipMode`, `Category` or `SubCategory` columns.

### `DimCalendar` (date dimension, 731 rows, marked as date table)

`DimCalendar.tmdl` has table-level `dataCategory: Time` (Power BI's *Mark as date table*), and every time-intelligence measure uses `DimCalendar[Date]`. The table is generated in Power Query for 2023-01-01 through 2024-12-31 (365 + 366 = 731 dates).

| Column | Type | Hidden | Notes |
|---|---|---|---|
| `Date` | dateTime | No | Key; `yyyy-mm-dd` |
| `Year` | int64 | No | 2023, 2024 |
| `Quarter` | string | No | `Q1`–`Q4`, sorted by `QuarterNumber` |
| `QuarterNumber` | int64 | Yes | 1–4 (sort helper) |
| `MonthName` | string | No | English month name, sorted by `MonthNumber` |
| `MonthShort` | string | No | English short month, sorted by `MonthNumber` |
| `MonthNumber` | int64 | Yes | 1–12 (sort helper) |
| `YearMonth` | string | No | `YYYY-MM` (e.g. `2023-01`), sorted by `MonthKey`; used as the monthly axis |
| `MonthKey` | int64 | Yes | `Year × 100 + Month` (sort helper) |
| `YearQuarter` | string | No | `YYYY-Qn`, sorted by `YearQuarterKey` |
| `YearQuarterKey` | int64 | Yes | `Year × 10 + Quarter` (sort helper) |
| `WeekNumber` | int64 | No | Week number of the year with Monday as the first day of the week (`Date.WeekOfYear([Date], Day.Monday)`) |
| `DayOfWeek` | int64 | Yes | Monday = 1 … Sunday = 7 |
| `IsWeekend` | boolean | Yes | `DayOfWeek >= 6` (Saturday/Sunday) |

### `DimCustomer` (199 rows)

| Column | Type | Hidden | Notes |
|---|---|---|---|
| `CustomerID` | string | No | Key; distinct CustomerIDs from the CSV |

No other customer attributes exist in the source: there is no name, segment, or stable customer region.

### `DimProduct` (539 rows)

| Column | Type | Hidden | Notes |
|---|---|---|---|
| `ProductName` | string | No | Key (natural key); 539 distinct names |
| `Category` | string | No | Furniture, Office Supplies, Technology |
| `SubCategory` | string | No | 11 values: Accessories, Art, Binders, Bookcases, Chairs, Copiers, Envelopes, Machines, Paper, Phones, Tables |

`DimProduct` carries only the three product attributes. The old Power Query `Top 10 Revenue Flag` and `Bottom 10 Profit Flag` columns were removed; the product rankings are now **slicer-responsive DAX measures** on `FactSales`:

- `Product Revenue Rank` ranks each product by Completed-order revenue (`[Total Revenue]`) in the current filter context (`ALLSELECTED(DimProduct[ProductName])` filtered to products with non-blank revenue, `RANKX(..., DESC, DENSE)`).
- `Product Profit Rank` ranks each product by Completed-order profit (`[Total Profit]`) ascending in the current filter context. Products with no Completed orders (only `Phones Product 29`) are excluded from the ranking.
- `Top 10 Products by Revenue` and `Bottom 10 Products by Profit` return the respective measure only when the rank is ≤ 10 and blank otherwise, so the page-2 bar charts drop every other product. They recalculate whenever the synced Year, Category, Region or Ship mode slicers change.

With all slicers at All, the top-10 revenue leader is Tables Product 16 at $16,575.59 and tenth is Envelopes Product 45 at $9,852.45. The lowest Completed-order profit is Bookcases Product 9 at $160.56 and tenth-lowest is Copiers Product 37 at $320.19; rank 11 is $321.57, so there is no tie at the boundary. Every product with Completed orders is profitable, so the "bottom 10" chart shows the ten smallest positive profits, not losses.

### `DimRegion` (4 rows)

| Column | Type | Hidden | Notes |
|---|---|---|---|
| `RegionID` | string | Yes | Key; `R01`–`R04` generated from the alphabetically sorted region list |
| `RegionName` | string | No | Central (`R01`), East (`R02`), South (`R03`), West (`R04`) |

`DimRegion` builds its IDs by sorting distinct region names alphabetically and adding an index (`"R" & Text.PadStart(..., 2, "0")`). `FactSales` applies the matching explicit map `Central = R01`, `East = R02`, `South = R03`, `West = R04`. This is correct for the current four regions but is a fixed mapping: if regions were added or renamed, both queries would need updating. A production model would join to a region dimension instead.

### `DimShipMode` (4 rows)

| Column | Type | Hidden | Notes |
|---|---|---|---|
| `ShipModeID` | string | Yes | Key taken from the CSV: `SM01`–`SM04` |
| `ShipModeName` | string | No | SM01 Standard Class, SM02 Second Class, SM03 Same Day, SM04 First Class |

## Relationships

| # | From (one side) | To (many side) | Cardinality | Cross-filter | Active | Notes |
|---|---|---|---|---|---|---|
| 1 | `DimCalendar[Date]` | `FactSales[OrderDate]` | 1:* | Single | Yes | Main date relationship used by all time intelligence |
| 2 | `DimCustomer[CustomerID]` | `FactSales[CustomerID]` | 1:* | Single | Yes | |
| 3 | `DimProduct[ProductName]` | `FactSales[ProductName]` | 1:* | Single | Yes | Natural key; ProductID is invalid in this dataset |
| 4 | `DimRegion[RegionID]` | `FactSales[RegionID]` | 1:* | Single | Yes | |
| 5 | `DimShipMode[ShipModeID]` | `FactSales[ShipModeID]` | 1:* | Single | Yes | |

Auto date/time is turned off for this model (`annotation __PBI_TimeIntelligenceEnabled = 0` in `model.tmdl`), so there are no hidden `LocalDateTable_…` or `DateTableTemplate_…` tables and no relationship from `FactSales[ShipDate]`. All time intelligence (`Revenue MTD`, `Revenue Last Month`, `DATEADD`, `SAMEPERIODLASTYEAR`, `TOTALYTD`) runs on the marked `DimCalendar` date table.

## Power Query design

The semantic model has one text parameter and six table queries, in this order:

| Query | Type | What it does |
|---|---|---|
| `DataFolder` | Text parameter | Base URL for the CSV. Committed value: `https://raw.githubusercontent.com/alirezz2030/powerbi-sales-dashboard/main/data` |
| `FactSales` | Table (`m`) | Reads CSV, promotes headers, types 21 columns, renames `DeliveryDays` to `Days to Ship`, adds `RegionID` from the fixed region map, removes State, City, Category, SubCategory, ProductID, ShipMode and Region, reorders columns |
| `DimCalendar` | Table (`m`) | Generates dates 2023-01-01 to 2024-12-31 and calendar attributes; does not read the CSV |
| `DimCustomer` | Table (`m`) | Reads CSV, keeps distinct `CustomerID`, sorts |
| `DimProduct` | Table (`m`) | Reads CSV, keeps distinct `ProductName`, `Category`, `SubCategory`, sorts (no ranking columns; ranking is done by DAX measures) |
| `DimRegion` | Table (`m`) | Reads CSV, keeps distinct `Region`, sorts, generates `RegionID`, renames to `RegionName` |
| `DimShipMode` | Table (`m`) | Reads CSV, keeps distinct `ShipModeID` + `ShipMode`, renames to `ShipModeName`, sorts |

Every CSV-reading query reads the file independently from GitHub with:

```m
Csv.Document(
    Web.Contents(DataFolder & "/superstore_sales.csv"),
    [Delimiter = ",", Columns = 21, Encoding = 65001, QuoteStyle = QuoteStyle.Csv]
)
```

The source/typing block is repeated in each of the five CSV queries (there is no shared staging query). Changing `DataFolder` once (Home → Transform data → Edit parameters) updates all of them. On the first refresh Power BI may prompt for web credentials: choose Anonymous for `raw.githubusercontent.com`. To use a local copy instead, replace `Web.Contents(...)` with `File.Contents(DataFolder & "\superstore_sales.csv")` and set `DataFolder` to the local folder path. Partitions are `mode: import` over a flat CSV (no query folding, no gateway).

## Measure summary

All 31 measures are defined on `FactSales`; the full DAX text is mirrored in [`dax/measures.dax`](../dax/measures.dax). “On page” means the measure appears in at least one visual on the three report pages (16 of 31 do).

| Measure | Group | Format | On page | Definition summary |
|---|---|---|---|---|
| `Total Revenue` | Core — Completed | `$ #,##0` | Yes | `CALCULATE(SUM(Sales), OrderStatus = "Completed")` |
| `Total Profit` | Core — Completed | `$ #,##0` | Yes | `CALCULATE(SUM(Profit), OrderStatus = "Completed")` |
| `Profit Margin %` | Core — Completed | `0.00%` | Yes | `DIVIDE([Total Profit], [Total Revenue])` |
| `Completed Orders` | Core — Completed | `#,##0` | Yes | `CALCULATE(DISTINCTCOUNT(OrderID), OrderStatus = "Completed")` |
| `Average Order Value (AOV)` | Core — Completed | `$ #,##0.00` | Yes | `DIVIDE([Total Revenue], [Completed Orders])` |
| `Customer Count` | Core — Completed | `#,##0` | Yes | Distinct CustomerIDs with Completed orders |
| `Total Quantity` | Core — Completed | `#,##0` | No | Sum of Quantity on Completed orders = 10,717 |
| `Gross Sales Before Discount` | Core — Completed | `$ #,##0` | No | `SUMX(Quantity × UnitPrice)` on Completed orders = $2,772,769.07 |
| `Total Discount Value` | Core — Completed | `$ #,##0` | No | Gross sales − Total Revenue = $281,681.78 |
| `Average Discount %` | Core — Completed | `0.00%` | No | Discount value ÷ gross sales (sales-weighted) = 10.16% |
| `Repeat Customers` | Core — Completed | `#,##0` | No | Customers with 2+ Completed orders in context = 199 |
| `Repeat Customer Rate` | Core — Completed | `0.0%` | No | Repeat Customers ÷ Customer Count = 100.0% |
| `Revenue MTD` | Time intelligence | `$ #,##0` | No | `TOTALMTD([Total Revenue], DimCalendar[Date])` |
| `Revenue Last Month` | Time intelligence | `$ #,##0` | No | `CALCULATE([Total Revenue], DATEADD(DimCalendar[Date], -1, MONTH))` |
| `MoM Growth %` | Time intelligence | `0.00%` | No | `(Current − Last Month) ÷ Last Month`; blank if prior is missing |
| `Revenue YoY (SPLY)` | Time intelligence | `$ #,##0` | No | `CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimCalendar[Date]))` |
| `Revenue YoY Growth %` | Time intelligence | `0.00%` | No | `(Current − SPLY) ÷ SPLY`; blank if prior is missing |
| `Revenue YTD` | Time intelligence | `$ #,##0` | No | `TOTALYTD([Total Revenue], DimCalendar[Date])` |
| `YoY Revenue Growth (Latest Year)` | Time intelligence | `0.00%` | Yes | `[Revenue YoY Growth %]` evaluated for the latest year in context (2024 vs 2023 = +5.89%); stays meaningful when the Year slicer is All |
| `Average Days to Ship` | Shipping — Completed | `0.00` | Yes | `CALCULATE(AVERAGE([Days to Ship]), OrderStatus = "Completed")` = 5.56 |
| `Average Promised Days` | Shipping — Completed | `0.00` | Yes | `CALCULATE(AVERAGE(EstimatedDays), OrderStatus = "Completed")` = 4.51 |
| `Late Shipments Count` | Shipping — Completed | `#,##0` | Yes | Completed orders with `[Days to Ship] > EstimatedDays` = 2,411 |
| `On-Time Shipment %` | Shipping — Completed | `0.00%` | Yes | `([Completed Orders] − [Late Shipments Count]) ÷ [Completed Orders]` = 43.35% |
| `Product Revenue Rank` | Ranking | `0` | No | `RANKX` over products by Completed revenue in the current filter context (helper for Top 10) |
| `Top 10 Products by Revenue` | Ranking | `$ #,##0` | Yes | `IF([Product Revenue Rank] <= 10, [Total Revenue])`; blank outside the top 10 |
| `Product Profit Rank` | Ranking | `0` | No | `RANKX` over products by Completed profit ascending in the current filter context (helper for Bottom 10) |
| `Bottom 10 Products by Profit` | Ranking | `$ #,##0` | Yes | `IF([Product Profit Rank] <= 10, [Total Profit])`; blank outside the bottom 10 |
| `All Orders` | Status diagnostics | `#,##0` | No | `DISTINCTCOUNT(OrderID)` across all statuses = 5,000 |
| `Cancelled Orders` | Status diagnostics | `#,##0` | Yes | Distinct OrderIDs with status Cancelled = 497 |
| `Returned Orders` | Status diagnostics | `#,##0` | Yes | Distinct OrderIDs with status Returned = 247 |
| `Completion Rate %` | Status diagnostics | `0.0%` | Yes | `DIVIDE([Completed Orders], [All Orders])` = 85.12% |

The 15 measures not placed on a page are still live model measures and can be dropped into a visual or table without editing DAX.

## Why this star schema works

- **Single-direction filtering:** filters flow from each dimension to `FactSales` without ambiguous bidirectional paths.
- **One row per order:** 5,000 rows, unique `OrderID`; all six tables are small import tables.
- **Natural product key:** using `ProductName` avoids many-to-many relationships caused by the non-unique `ProductID`.
- **Marked date table:** `DimCalendar` supports `TOTALYTD`, `TOTALMTD`, `DATEADD` and `SAMEPERIODLASTYEAR`.
- **Base-rule consistency:** every performance measure applies the Completed filter inside DAX, so the Completed-only rule holds for every visual, card and pivot without relying on page-level filters.
- **Status awareness:** Cancelled and Returned orders remain in `FactSales` so they can be reported on accurately (497, 247, 85.1% completion) without contaminating revenue or shipping KPIs.

## Data quality rules actually applied

- Headers promoted and all 21 columns typed; UTF-8 file with comma delimiter.
- **No rows were removed** — all 5,000 orders load; there are 0 missing cells and 0 duplicate OrderIDs in the source.
- `State` and `City` removed because they are not consistent with `Region` (8 states and 8 cities each span multiple regions).
- `ProductID` removed because it is not unique (149 IDs for 539 ProductNames); `ProductName` is used and is consistent with `Category`/`SubCategory` for every row.
- `Category`, `SubCategory`, `ShipMode` and `Region` removed from `FactSales` after the corresponding dimension keys/attributes are derived.
- Region keys generated in a fixed mapping (`R01`–`R04`); top-10/bottom-10 product rankings are DAX `RANKX` measures evaluated in the current slicer context, not stored columns.
- `DimCalendar` limited to 2023-01-01 through 2024-12-31 (731 dates), matching the fact order-date range.

**Caveats and things deliberately not claimed**

- No negative-profit handling or conditional formatting exists, because no zero/negative profit rows exist in the source (minimum profit: $2.00 all rows, $3.17 Completed).
- Profit is nearly a fixed share of Sales: every status averages ~33% margin (Cancelled 33.12%, Completed 33.22%, Returned 33.76%) and row-level margins span 24.9%–40.0%. Profit figures are descriptive only; profit rankings largely restate revenue.
- There is no Segment/CustomerName analysis and no customer-level geography because those fields do not exist or are inconsistent in the source.
- There is no “last 12 months” relative-date filter: the report opens on the full 24-month range. The Year, Category, Region and Ship mode slicers are synced across all three pages via sync groups.
- The sample has no delivery date, so only days to ship (`ShipDate − OrderDate`) and shipment against the promised `EstimatedDays` can be measured. Shipment timing is synthetic: 56.65% of Completed orders ship after `EstimatedDays` and on-time rates are 42.82%–43.96% across all ship modes. A Same Day order can take 8 days to ship (ORD-100000), and State/City are random (Ohio is paired with Atlanta).
- Repeat customer analytics are not meaningful in this sample (all 199 customers repeat; 9–34 Completed orders each), so those two measures are left off the pages.
