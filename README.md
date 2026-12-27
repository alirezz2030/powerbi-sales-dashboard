# 📊 Power BI Sales Dashboard — Superstore Portfolio Project

![Executive Overview page](screenshots/01_executive_overview.png)

A three-page Power BI report built in **Power BI Desktop** on a **synthetic Superstore-style sample** of 5,000 orders (January 2023 – December 2024). This repository contains a real `.pbix`, the editable Power BI Project (`.pbip`) with its TMDL semantic model and PBIR report source, the source CSV, a DAX reference, model documentation and screenshots captured from Power BI Desktop.

## At a glance

| Item | Detail |
|---|---|
| **Tool** | Power BI Desktop 2.161.732.0 (Windows); Power BI Project format (PBIP) with TMDL + PBIR |
| **Data** | `data/superstore_sales.csv` — 5,000 rows, 21 columns, one row per order, 0 missing cells, 0 duplicate OrderIDs |
| **Base rule** | **Performance measures count Completed orders only: 4,256 of 5,000.** Cancelled (497) and Returned (247) orders stay in the model for status diagnostics only |
| **Model** | 1 fact + 5 dimensions, 5 user-defined single-direction relationships, 26 DAX measures (13 on report pages, 13 pre-built but not placed) |
| **Report** | 3 pages, 1280×720 each: Executive Overview · Products & Regions · Delivery & Operations |
| **Screenshots** | Real captures from `SuperstoreSalesDashboard.pbix` opened in Power BI Desktop — no mockups |

---

## ⚠️ What this data is — and is not

Read this before quoting any number from the report.

- **Synthetic sample, not real Superstore/UCI data.** No real company, customer or transaction data is included; the sales, profit and delivery values are simulated. Treat the report as a BI/DAX demonstration, not as a real business finding.
- **Some raw columns were left out of the model** because profiling showed they cannot support honest analysis:
  - The CSV has **no `Segment` and no `CustomerName` column**, so the report has no customer segment or customer name visuals.
  - **`State` and `City` are assigned independently per row:** 8 states and 8 cities each appear in more than one region, and 198 of 199 customers appear in all four regions. They are removed in Power Query and are not part of the model.
  - **`ProductID` is not a valid key:** there are only 149 distinct IDs for 539 `ProductName`s, and every ProductID maps to multiple names (up to 45). `ProductName` is used as the product key instead; it maps 1:1 to `Category` and `SubCategory`.
  - `ProductID`, `Region`, `ShipMode`, `Category` and `SubCategory` are dropped from `FactSales`; the dimensions carry those attributes.
- **All 5,000 rows are profitable.** The smallest order profit is $2.00 ($3.17 among Completed orders), so the "Bottom 10 products by profit" chart shows the ten *smallest positive* product profits, not losses.
- **Every customer repeats.** All 199 customers have Completed orders, with 9–34 orders each (mean 21.4). `Repeat Customers` = 199 and `Repeat Customer Rate` = 100.0%; both measures exist in the model but are deliberately not on a report page because they add no insight for this sample.
- **Delivery timing looks synthetic.** 56.65% of Completed orders arrive after `EstimatedDays`, and the on-time rate varies only from 42.82% to 43.96% across all four ship modes (less than 1.2 percentage points apart). The report describes these numbers without claiming a real operational cause.
- **`Phones Product 29`** has no Completed order (its only order, `ORD-101555`, is Cancelled), so it is in the 539-product dimension but absent from Completed-only product charts and flags.
- **Page 1 slicers filter page 1 only** (Year, Category, Region, Ship mode); they are not synced to pages 2–3. Top-10 / bottom-10 product flags are computed in Power Query over the full period and are therefore static.
- **`DimRegion` keys are synthetic:** `Central = R01`, `East = R02`, `South = R03`, `West = R04`. `DimRegion` generates IDs in alphabetical order and `FactSales` applies the same fixed mapping. This works for the current four-region dataset and would need updating if regions changed.
- **Cancelled and Returned orders are treated as not delivered** and are excluded from both revenue KPIs and delivery KPIs. Status diagnostics use all 5,000 orders.

---

## 📈 Headline numbers (Completed orders only, full period)

| Report KPI | Displayed | Exact / note |
|---|---|---|
| Total Revenue | $2,491,087 | $2,491,087.29 |
| Total Profit | $827,426 | $827,425.80 |
| Profit Margin | 33.22% | $827,425.80 ÷ $2,491,087.29 = 33.2155% |
| Completed Orders | 4,256 | 85.12% of 5,000 all orders |
| Avg Order Value (AOV) | $585.31 | Total Revenue ÷ Completed Orders |
| Customers | 199 | Distinct CustomerIDs with at least one Completed order |
| Completed Order Share | 85.1% | 4,256 ÷ 5,000 = 85.12%, shown with one decimal |
| Cancelled Orders | 497 | 9.94% of all 5,000 orders |
| Returned Orders | 247 | 4.94% of all 5,000 orders |
| Delayed Orders | 2,411 | 56.65% of Completed orders (`DeliveryDays > EstimatedDays`) |
| On-Time Delivery | 43.35% | 1,845 of 4,256 Completed orders arrived on or before `EstimatedDays` |
| Avg Delivery Days | 5.56 | Mean `DeliveryDays`, Completed orders |
| Avg Promised Days | 4.51 | Mean `EstimatedDays`, Completed orders |
| Completed revenue, 2023 → 2024 | — | $1,209,933.34 → $1,281,153.95 (+5.89%); direct CSV calculation, not a report visual |
| Completed profit, 2023 → 2024 | — | $401,420.46 → $426,005.34 (+6.12%); direct CSV calculation, not a report visual |

Additional model measures (not placed on the three pages): Total Quantity 10,717; Gross Sales Before Discount $2,772,769.07; Total Discount Value $281,681.78; Average Discount % 10.16% (sales-weighted); status and time-intelligence measures as listed under [DAX measures](#-dax-measures).

Category and region splits of Completed revenue:

| Category | Revenue | Profit | Margin | Completed orders |
|---|---|---|---|---|
| Technology | $853,077.63 | $281,445.96 | 32.99% | 1,470 |
| Furniture | $824,177.40 | $274,165.29 | 33.27% | 1,412 |
| Office Supplies | $813,832.26 | $271,814.55 | 33.40% | 1,374 |

| Region | Revenue | Profit | Margin | Completed orders | On-Time Delivery |
|---|---|---|---|---|---|
| South | $634,681.18 | $211,879.91 | 33.38% | 1,043 | 41.61% |
| Central | $631,394.58 | $210,885.38 | 33.40% | 1,072 | 42.07% |
| East | $625,114.04 | $205,942.50 | 32.94% | 1,099 | 45.77% |
| West | $599,897.49 | $198,718.01 | 33.13% | 1,042 | 43.86% |

---

## 📄 Report pages

All three pages share a navy header band (`#1F2A44`) on a light grey page background (`#EEF1F5`) and use the same visual style. The report is built and saved in Power BI Desktop.

### Page 1 — Executive Overview

![Executive Overview](screenshots/01_executive_overview.png)

- **Slicers:** four dropdowns — Year, Category, Region and Ship mode. They filter this page only.
- **KPI cards:** Total Revenue, Total Profit, Profit Margin, Completed Orders, Avg Order Value, Customers.
- **Monthly revenue (Completed orders):** line chart of the 24 months `2023-01` to `2024-12` by `YearMonth`.
- **Revenue share by category:** donut chart — Technology $853K, Furniture $824K, Office Supplies $814K.
- **Revenue by region:** sorted horizontal bar chart — South $634,681, Central $631,395, East $625,114, West $599,897.
- **Status cards:** Cancelled Orders 497, Returned Orders 247, Completed Order Share 85.1%.
- **Base-rule note:** explains that performance measures use Completed orders only.

### Page 2 — Products & Regions

![Products & Regions](screenshots/02_products_and_regions.png)

- **Top 10 products by revenue:** bar chart filtered by `DimProduct[Top 10 Revenue Flag] = "Yes"`. Leader: Tables Product 16 at $16,575.59; tenth: Envelopes Product 45 at $9,852.45. (Labels display whole dollars.)
- **Bottom 10 products by profit (all positive):** bar chart filtered by `DimProduct[Bottom 10 Profit Flag] = "Yes"`, sorted ascending. Lowest: Bookcases Product 9 at $160.56; tenth: Copiers Product 37 at $320.19. Rank 11 is $321.57, so there is no tie at the boundary.
- **Subcategory performance:** pivot of all 11 subcategories by Total Revenue, Total Profit, Profit Margin %, Completed Orders. Highest margin: Binders 33.71%; lowest: Phones 32.15%.
- **Regional performance:** pivot of the 4 regions by Total Revenue, Total Profit, Profit Margin %, Completed Orders and On-Time Delivery %.
- **Note:** explains the product key, the 538 products with Completed orders, the positive-profit caveat, full-period flags and that page 1 slicers are not synced.

### Page 3 — Delivery & Operations

![Delivery & Operations](screenshots/03_delivery_and_operations.png)

- **KPI cards:** Delayed Orders 2,411; On-Time Delivery 43.35%; Avg Delivery Days 5.56; Avg Promised Days 4.51.
- **Avg delivery days vs promised:** monthly line chart of `Average Delivery Days` and `Average Estimated Days` by `YearMonth`.
- **On-time delivery % by ship mode:** Second Class 43.96%, Standard Class 43.47%, Same Day 43.13%, First Class 42.82%.
- **Ship mode delivery detail:** pivot with Completed Orders, Delayed Orders Count, On-Time Delivery %, Average Delivery Days and Average Estimated Days per ship mode, with totals.
- **Status cards and note:** Cancelled Orders 497 and Returned Orders 247, with a note on why they are excluded and the synthetic-delivery caveat.

---

## 🏗️ Semantic model

Classic star schema: one fact table, five dimensions, single-direction relationships from dimension to fact. Full column-level details are in [`docs/star_schema.md`](docs/star_schema.md) and [`docs/er_diagram.md`](docs/er_diagram.md).

| Table | Rows | Key / grain | Modeled columns | Notes |
|---|---|---|---|---|
| `FactSales` | 5,000 | One row per order (`OrderID` unique) | OrderID, OrderDate, ShipDate, CustomerID, ProductName, RegionID, ShipModeID, Quantity, UnitPrice, Discount, Sales, Profit, DeliveryDays, EstimatedDays, OrderStatus | FK columns and numeric measures' source columns are hidden; OrderID, OrderDate, ShipDate and OrderStatus are visible |
| `DimCalendar` | 731 | `Date` (2023-01-01 to 2024-12-31) | Date, Year, Quarter, QuarterNumber (hidden), MonthName, MonthShort, MonthNumber (hidden), YearMonth, MonthKey (hidden), YearQuarter, YearQuarterKey (hidden), WeekNumber, DayOfWeek (hidden), IsWeekend (hidden) | Marked as date table (`dataCategory: Time`); sort-by columns for Quarter, MonthName, MonthShort, YearMonth and YearQuarter |
| `DimCustomer` | 199 | `CustomerID` | CustomerID | Only customer attribute available in the raw CSV |
| `DimProduct` | 539 | `ProductName` | ProductName, Category, SubCategory, Top 10 Revenue Flag (hidden), Bottom 10 Profit Flag (hidden) | Flags computed in Power Query over Completed orders, full period |
| `DimRegion` | 4 | `RegionID` | RegionID (hidden), RegionName | R01 Central, R02 East, R03 South, R04 West |
| `DimShipMode` | 4 | `ShipModeID` | ShipModeID (hidden), ShipModeName | SM01 Standard Class, SM02 Second Class, SM03 Same Day, SM04 First Class |

**Relationships** (all one-to-many, single cross-filter direction, dimension → fact, active):

- `DimCalendar[Date]` → `FactSales[OrderDate]`
- `DimCustomer[CustomerID]` → `FactSales[CustomerID]`
- `DimProduct[ProductName]` → `FactSales[ProductName]`
- `DimRegion[RegionID]` → `FactSales[RegionID]`
- `DimShipMode[ShipModeID]` → `FactSales[ShipModeID]`

Power BI Desktop also auto-created hidden auto-date/time objects (a `LocalDateTable_…` table with a relationship from `FactSales[ShipDate]`, plus a disconnected `DateTableTemplate_…` table). No measure or visual uses them; all time intelligence uses `DimCalendar`. They are documented in `docs/star_schema.md`.

**Why `ProductName` and not `ProductID`?** `ProductName` is the only column that uniquely identifies a product in this file and it is 1:1 with Category/SubCategory. `ProductID` collides across dozens of names.

---

## ⚡ DAX measures

All 26 measures live on `FactSales` in TMDL. [`dax/measures.dax`](dax/measures.dax) is an exact, human-readable reference copy of those measures (verified against the TMDL); it is documentation only — Power BI does not import `.dax` files.

**Conventions**

- Every performance measure applies `FactSales[OrderStatus] = "Completed"` inside the measure, so it returns the Completed-order value in any filter context.
- Status diagnostics (`All Orders`, `Cancelled Orders`, `Returned Orders`, `Completion Rate %`) intentionally count all statuses. `Completion Rate % = Completed Orders ÷ All Orders`.
- `Delayed Orders Count` counts Completed orders with `DeliveryDays > EstimatedDays`; `On-Time Delivery % = (Completed Orders − Delayed Orders Count) ÷ Completed Orders`.
- `DIVIDE` is used without a fallback where a blank result is the honest answer (no revenue or no prior period → blank).
- Top-10 and bottom-10 product lists are **not** `TOPN` measures; they are Power Query flags applied as visual-level filters (`= "Yes"`), so they always reflect the full period and are not affected by slicers.
- Time intelligence uses the marked date table `DimCalendar[Date]`.

**Measures placed on the report (13)**

| Measure | Used on | Definition summary |
|---|---|---|
| `Total Revenue` | Pages 1–2 | `CALCULATE(SUM(FactSales[Sales]), OrderStatus = "Completed")` |
| `Total Profit` | Pages 1–2 | `CALCULATE(SUM(FactSales[Profit]), OrderStatus = "Completed")` |
| `Profit Margin %` | Pages 1–2 | `DIVIDE([Total Profit], [Total Revenue])` |
| `Completed Orders` | Pages 1–3 | Distinct Completed OrderIDs |
| `Average Order Value (AOV)` | Page 1 | `DIVIDE([Total Revenue], [Completed Orders])` |
| `Customer Count` | Page 1 | Distinct CustomerIDs with Completed orders |
| `Cancelled Orders` | Pages 1, 3 | Distinct OrderIDs with status Cancelled |
| `Returned Orders` | Pages 1, 3 | Distinct OrderIDs with status Returned |
| `Completion Rate %` | Page 1 | `DIVIDE([Completed Orders], [All Orders])` |
| `Delayed Orders Count` | Page 3 | Completed orders with `DeliveryDays > EstimatedDays` |
| `On-Time Delivery %` | Pages 2–3 | On-time Completed orders ÷ Completed orders |
| `Average Delivery Days` | Page 3 | Mean `DeliveryDays`, Completed orders |
| `Average Estimated Days` | Page 3 | Mean `EstimatedDays`, Completed orders |

**Measures in the model but not placed on a report page (13)**

| Measure | Group | Definition summary |
|---|---|---|
| `Total Quantity` | Core | Sum of `Quantity`, Completed orders |
| `Gross Sales Before Discount` | Core | `SUMX(Quantity × UnitPrice)`, Completed orders |
| `Total Discount Value` | Core | `Gross Sales Before Discount − Total Revenue` |
| `Average Discount %` | Core | `Total Discount Value ÷ Gross Sales Before Discount` (sales-weighted) |
| `Repeat Customers` | Core | Customers with 2+ Completed orders in the filter context |
| `Repeat Customer Rate` | Core | `Repeat Customers ÷ Customer Count` |
| `Revenue MTD` | Time | `TOTALMTD([Total Revenue], DimCalendar[Date])` |
| `Revenue Last Month` | Time | `CALCULATE([Total Revenue], DATEADD(DimCalendar[Date], -1, MONTH))` |
| `MoM Growth %` | Time | `(Current − Last Month) ÷ Last Month`, blank when prior is missing |
| `Revenue YoY (SPLY)` | Time | `CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(DimCalendar[Date]))` |
| `Revenue YoY Growth %` | Time | `(Current − SPLY) ÷ SPLY`, blank when prior is missing |
| `Revenue YTD` | Time | `TOTALYTD([Total Revenue], DimCalendar[Date])` |
| `All Orders` | Status | Distinct OrderIDs across all statuses |

Format strings: currency measures `$ #,##0` (AOV `$ #,##0.00`), counts `#,##0`, margins/rates `0.00%` except `Repeat Customer Rate` and `Completion Rate %` at `0.0%`, delivery days `0.00`.

---

## 🗂️ Repository structure

```
powerbi-sales-dashboard/
├── SuperstoreSalesDashboard.pbip            # Power BI Project entry point
├── SuperstoreSalesDashboard.pbix            # Real Desktop file with cached data (~400 KB)
├── SuperstoreSalesDashboard.Report/         # PBIR report definition: 3 pages, 42 visuals
├── SuperstoreSalesDashboard.SemanticModel/  # TMDL semantic model: 6 user tables, 26 measures
├── .gitignore                               # Ignores Power BI Desktop's local .pbi/ cache
├── README.md
├── data/
│   └── superstore_sales.csv                 # Synthetic sample: 5,000 rows × 21 columns
├── dax/
│   └── measures.dax                         # DAX reference mirroring the 26 model measures
├── docs/
│   ├── star_schema.md                       # Tables, keys, M design, flags, caveats
│   └── er_diagram.md                        # Mermaid ER diagram + relationship table
└── screenshots/
    ├── 01_executive_overview.png            # Real Desktop capture (1316×740)
    ├── 02_products_and_regions.png          # Real Desktop capture (1316×740)
    └── 03_delivery_and_operations.png       # Real Desktop capture (1316×740)
```

There is no `requirements.txt` and no Python dependency: the CSV is read directly by Power Query and the report is opened in Power BI Desktop.

**About the `.pbip` source files**

- `SuperstoreSalesDashboard.Report/definition/report.json` — report settings.
- `SuperstoreSalesDashboard.Report/definition/pages/pages.json` — page order (`ExecutiveOverview`, `ProductsAndRegions`, `DeliveryOperations`) and the active page (`ExecutiveOverview`).
- `SuperstoreSalesDashboard.Report/definition/pages/<Page>/page.json` and `visuals/<id>/visual.json` — one JSON file per page and visual (21 + 8 + 13 = 42 visuals).
- `SuperstoreSalesDashboard.SemanticModel/definition/model.tmdl`, `relationships.tmdl`, `expressions.tmdl` and `tables/*.tmdl` — semantic model, relationships, `DataFolder` parameter and table/measure definitions.
- `SuperstoreSalesDashboard.SemanticModel/definition.pbism` and `diagramLayout.json` — model settings and Model view layout.
- `.pbi/` folders created by Desktop (local settings, cache, editor settings) are gitignored and not part of the repository.

---

## 🚀 Open, refresh and edit

**Requirements:** Power BI Desktop on Windows (tested with version 2.161.732.0). No Python, no `requirements.txt`, no other tooling.

### Quick look (no refresh needed)

Open `SuperstoreSalesDashboard.pbix`. It is a real Power BI Desktop file with cached data, so all three pages render immediately with the numbers shown above.

### Edit the report or model (PBIP)

Open `SuperstoreSalesDashboard.pbip` in Power BI Desktop. The report opens from `SuperstoreSalesDashboard.Report` and points by path to `SuperstoreSalesDashboard.SemanticModel`; report and model definitions are plain-text PBIR/TMDL. Because the Desktop cache is not committed, the PBIP needs one refresh before visuals show data.

### Point Power Query at your data folder

The committed PBIP ships with the placeholder parameter value `C:\PowerBI\powerbi-sales-dashboard\data`. Power BI stores absolute file paths, so after cloning to a different folder — and before refreshing either the PBIP or the PBIX — do this:

1. In Power BI Desktop open **Home → Transform data → Edit parameters**.
2. Select `DataFolder` and set it to the full path of your clone's `data` folder, for example `C:\PowerBI\powerbi-sales-dashboard\data` (no trailing slash).
3. Click **OK**, then **Home → Refresh**. For the PBIP, also click **Apply changes** if Desktop prompts about pending query changes.

Every CSV-reading query (FactSales, DimCustomer, DimProduct, DimRegion, DimShipMode) reads `File.Contents(DataFolder & "\superstore_sales.csv")`; `DimCalendar` is generated in Power Query. The PBIX does not need refreshing just to view the cached report.

### Screenshots

`screenshots/01…03` were captured from the report canvas of `SuperstoreSalesDashboard.pbix` opened in Power BI Desktop, at 100% zoom, then cropped to the 1280×720 page (1316×740 px including the page border). They are genuine Desktop captures, not mockups or redrawn images.

---

## ✅ Data quality checks (from `data/superstore_sales.csv`)

- 5,000 rows, 21 columns, **0 missing cells**, **0 duplicate OrderIDs**.
- Status mix: Completed 4,256 · Cancelled 497 · Returned 247. All 5,000 rows are loaded into `FactSales`; no rows are filtered out.
- OrderDate range 2023-01-01 to 2024-12-31; ShipDate range 2023-01-03 to 2025-01-09. For every Completed order, `DeliveryDays = ShipDate − OrderDate`.
- Completed totals: Sales $2,491,087.29; Profit $827,425.80; Quantity 10,717; Quantity × UnitPrice (gross) $2,772,769.07; gross − sales (discount value) $281,681.78 = 10.16% of gross.
- Products: 539 distinct `ProductName` values (538 with Completed orders), 149 distinct `ProductID` values (all non-unique, up to 45 names per ID), 3 categories, 11 subcategories; `ProductName` → (`Category`, `SubCategory`) is consistent for every row.
- Customers: 199 distinct IDs; 198 appear in all four regions and the remaining one (`CUST-0135`, 13 orders) appears in three (Central, East, West), so region is not a stable customer attribute. No customer names or segments exist in the file.
- Geography: 8 states and 8 cities each appear in more than one region — this is why `State`/`City` are excluded from the model.
- Profit: minimum row profit $2.00 (all rows) and $3.17 (Completed orders); no zero or negative profit rows exist.
- Delivery: 2,411 late of 4,256 Completed orders (56.65%); average `DeliveryDays` 5.56 vs average `EstimatedDays` 4.51.
- Month count: 24 months, 2023-01 through 2024-12.

---

## 👤 Author

**Alireza** — Data Analyst / BI Enthusiast  
GitHub: [github.com/alirezz2030](https://github.com/alirezz2030)  
LinkedIn: [linkedin.com/in/narimannamjo](https://www.linkedin.com/in/narimannamjo)

---

## 📄 License

MIT License.
