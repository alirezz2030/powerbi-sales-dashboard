# 📊 Power BI Sales Dashboard — Superstore Portfolio Project

## Executive Summary

**Audience:** Regional Sales Managers, Operations Directors, and Category Leads  
**Decisions this dashboard supports:**
- Which regions and product categories need promotional focus?
- Which products are underperforming (bottom 10) vs. driving profit (top 10)?
- Is sales momentum improving month-over-month or year-over-year?
- Which orders are delayed or at risk, requiring operations intervention?
- Which customer segments are most profitable?

> **Goal:** A one-stop view to monitor sales performance and quickly find problems before they impact the bottom line.

---

## 🗂️ Repository Structure

```
powerbi-sales-dashboard/
│
├── .pbix placeholder                         # powerbi-sales-dashboard.pbix (built in Power BI Desktop)
├── README.md                                 # This file
├── requirements.txt                          # Python dependencies (for optional EDA)
│
├── data/                                     # Source data (Superstore CSV)
│   └── superstore_sales.csv
│
├── dax/                                      # DAX measure definitions
│   └── measures.dax
│
├── docs/
│   ├── star_schema.md                        # Fact + dimension + calendar table design
│   └── er_diagram.md                         # Text-based ER diagram
│
└── screenshots/                              # Dashboard page mockups (PNG)
    ├── 01_executive_overview.png
    ├── 02_product_customer_analysis.png
    ├── 03_details_diagnostics.png
    └── 04_how_to_use.png
```

---

## 🎯 Audience & Decisions

| Role | Key Decisions |
|------|---------------|
| **Regional Sales Manager** | Where to allocate promo budget; which regions are underperforming |
| **Operations Director** | Which shipping modes cause delays; which orders need expediting |
| **Category Lead** | Which products to discount (bottom 10) vs. promote (top 10) |
| **Executive** | MoM and YoY revenue trend; overall profit margin health |

---

## 🏗️ Star Schema

The model uses a classic star schema: one central fact table surrounded by dimension tables, plus a dedicated Calendar table for time intelligence.

### Tables

| Table | Type | Key Columns | Role |
|-------|------|-------------|------|
| `FactSales` | Fact | OrderID, OrderDateKey, CustomerID, ProductID, RegionID, Sales, Profit, Quantity, Discount, ShipDate, DeliveryDays | Central transaction table |
| `DimProduct` | Dimension | ProductID, ProductName, Category, SubCategory | Product master |
| `DimCustomer` | Dimension | CustomerID, CustomerName, Segment, Region | Customer master |
| `DimRegion` | Dimension | RegionID, RegionName, State, City | Geographic dimension |
| `DimCalendar` | Dimension | Date, Year, Month, MonthName, Quarter, Week, IsWeekend, FiscalPeriod | Time intelligence |
| `DimShipMode` | Dimension | ShipModeID, ShipModeName | Shipping dimension |

### Relationships (all single-direction, filter from dimension → fact)

```
DimCalendar[Date] ───┬──< FactSales[OrderDate]
DimCustomer[CustomerID] ───┬──< FactSales[CustomerID]
DimProduct[ProductID] ───┬──< FactSales[ProductID]
DimRegion[RegionID] ───┬──< FactSales[RegionID]
DimShipMode[ShipModeID] ───┬──< FactSales[ShipModeID]
```

All dimensions are on the "one" side; FactSales is on the "many" side.  
**Cardinality:** One-to-Many (1:*)  
**Cross-filter direction:** Single (dimension → fact)

> **Note:** `DimCalendar` is marked as a Date table in Power BI Model view to enable time-intelligence DAX (YTD, same-period-last-year, etc.).

---

## ⚡ DAX Measures

All measures live in `dax/measures.dax`.

### Revenue Measures

```dax
Total Revenue =
SUM(FactSales[Sales])

Total Profit =
SUM(FactSales[Profit])

Profit Margin % =
DIVIDE([Total Profit], [Total Revenue], 0)

Average Order Value (AOV) =
DIVIDE([Total Revenue], DISTINCTCOUNT(FactSales[OrderID]), 0)

Total Quantity =
SUM(FactSales[Quantity])

Total Discount Given =
SUM(FactSales[Discount])
```

### Time Intelligence

```dax
Revenue MTD =
TOTALMTD([Total Revenue], 'DimCalendar'[Date])

Revenue Last Month =
CALCULATE([Total Revenue], DATEADD('DimCalendar'[Date], -1, MONTH))

MoM Growth % =
DIVIDE([Total Revenue] - [Revenue Last Month], [Revenue Last Month], 0)

Revenue YoY (Same Period Last Year) =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('DimCalendar'[Date]))

Revenue YoY Growth % =
DIVIDE([Total Revenue] - [Revenue YoY], [Revenue YoY], 0)

Revenue YTD =
TOTALYTD([Total Revenue], 'DimCalendar'[Date])
```

### Top N & Ranking

```dax
Top 10 Products by Revenue =
VAR TopProducts =
    TOPN(10, VALUES(DimProduct[ProductName]), [Total Revenue], DESC)
RETURN
    IF(
        HASONEVALUE(DimProduct[ProductName]) &&
        VALUES(DimProduct[ProductName]) IN TopProducts,
        [Total Revenue],
        BLANK()
    )

Bottom 10 Products by Profit =
VAR BottomProducts =
    TOPN(10, VALUES(DimProduct[ProductName]), [Total Profit], ASC)
RETURN
    IF(
        HASONEVALUE(DimProduct[ProductName]) &&
        VALUES(DimProduct[ProductName]) IN BottomProducts,
        [Total Profit],
        BLANK()
    )

Customer Count =
DISTINCTCOUNT(FactSales[CustomerID])

Repeat Customer Rate =
VAR TotalCustomers = [Customer Count]
VAR RepeatCustomers =
    CALCULATE(
        [Customer Count],
        FILTER(
            DimCustomer,
            CALCULATE(COUNT(FactSales[OrderID]), ALL(DimCalendar[Date])) > 1
        )
    )
RETURN
    DIVIDE(RepeatCustomers, TotalCustomers, 0)
```

### Delivery / Operations

```dax
Avg Delivery Days =
AVERAGE(FactSales[DeliveryDays])

On-Time Delivery % =
DIVIDE(
    COUNTROWS(FILTER(FactSales, FactSales[DeliveryDays] <= FactSales[EstimatedDays])),
    COUNTROWS(FactSales),
    0
)

Delayed Orders Count =
COUNTROWS(FILTER(FactSales, FactSales[DeliveryDays] > FactSales[EstimatedDays]))
```

---

## 📄 Report Pages (3 Pages)

### Page 1 — Executive Overview
**Purpose:** High-level health check at a glance.

**Layout:**
- **Top row (KPI cards):** Total Revenue, Total Profit, Profit Margin %, AOV, Customer Count, MoM Growth %
- **Middle-left (line chart):** Revenue trend by month (last 12 months) with MoM growth annotation
- **Middle-right (donut):** Profit Margin % by Region
- **Bottom-left (bar):** Revenue by Category (descending)
- **Bottom-right (bar):** Revenue by Region (descending)

**Slicers on this page:** Date (relative: last 12 months), Region, Category

---

### Page 2 — Product & Customer Analysis
**Purpose:** Find winners and losers in the product portfolio and customer base.

**Layout:**
- **Top-left (bar chart):** Top 10 Products by Revenue (green)
- **Top-right (bar chart):** Bottom 10 Products by Profit (red) — with data labels showing loss amount
- **Middle-left (scatter):** Profit vs. Sales by Product (bubble size = Quantity, color = Category)
- **Middle-right (bar):** Revenue by Customer Segment (Consumer, Corporate, Home Office)
- **Bottom-left (matrix):** Category × SubCategory × Revenue × Profit Margin %
- **Bottom-right (donut):** Profit by Segment

**Slicers:** Category, Region, Date

---

### Page 3 — Details & Diagnostics (Drill-Through)
**Purpose:** Investigate specific orders, customers, or products in detail.

**Layout:**
- **Left (filtered table):** Order-level detail table — OrderID, OrderDate, CustomerName, ProductName, Category, Region, Sales, Profit, DeliveryDays, ShipMode, OrderStatus
- **Right (card visuals):** Selected order's Profit, DeliveryDays, DiscountGiven
- **Bottom (bar):** Delayed orders by ShipMode (red highlight for > estimated days)

**Drill-through fields:** OrderID, CustomerID, ProductID  
**Page-level filter:** OrderStatus ≠ "Cancelled" (optional toggle)

**Slicers:** Date, Region, Category, ShipMode

---

## 🎨 Slicers, Tooltips & Styling

### Slicers (report-level where possible)
| Slicer | Type | Placement |
|--------|------|-----------|
| OrderDate | Relative date (last 12 months) | Top-left of each page |
| Region | Dropdown | Top-left |
| Category | Dropdown | Top-left |
| ShipMode | Dropdown | Page 3 only |
| Customer Segment | Dropdown | Page 2 only |

### Tooltips
- **Revenue by Category:** Show total orders, avg order value, and profit margin in tooltip
- **Top 10 Products:** Show profit margin %, units sold, and region breakdown
- **DeliveryDays:** Show order date, ship date, and customer name

### Styling Guidelines
- **Primary color:** `#2E5496` (deep corporate blue)
- **Secondary color:** `#E74C3C` (alert red for negative/problem areas)
- **Success color:** `#2ECC71` (green for positive KPIs)
- **Font:** Segoe UI, 12pt for body, 14pt for titles, bold for KPI values
- **Background:** White with light gray (`#F2F2F2`) panel headers
- **Conditional formatting:** Profit < 0 → red font; DeliveryDays > Estimate → amber highlight

---

## 📖 How to Use

1. **Open the .pbix file** in Power BI Desktop (free download from Microsoft).
2. **Refresh data** → `Home` → `Refresh` (points to `data/superstore_sales.csv`).
3. **Use slicers** on the left/top of each page to filter by date, region, or category.
4. **Click a bar** in any chart to cross-filter all other visuals on that page.
5. **Right-click a data point** → `Drill through` to jump to Page 3 for order-level detail.
6. **Hover over bars/points** to see tooltips with additional context.
7. **Export visual** (ellipsis `...` → `Export data`) for offline analysis in Excel.

---

## 📸 Screenshots

| Page | File | Description |
|------|------|-------------|
| Executive Overview | `screenshots/01_executive_overview.png` | KPI cards, revenue trend, category/region breakdown |
| Product & Customer | `screenshots/02_product_customer_analysis.png` | Top/Bottom 10, profit vs sales scatter, segment breakdown |
| Details & Diagnostics | `screenshots/03_details_diagnostics.png` | Order-level table, drill-through, delayed orders |
| How to Use | `screenshots/04_how_to_use.png` | Annotated guide to slicers, drill-through, tooltips |

> **Note:** Screenshots are mockups created from the schema design. Replace with real Power BI screenshots after building the `.pbix` file in Power BI Desktop.

---

## 👤 Author

**Alireza** — Data Analyst / BI Enthusiast  
GitHub: [github.com/alirezz2030](https://github.com/alirezz2030)  
LinkedIn: [linkedin.com/in/narimannamjo](https://www.linkedin.com/in/narimannamjo)

---

## 🔗 Share

[![Share on LinkedIn](https://img.shields.io/badge/Share%20on-LinkedIn-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/shareArticle?mini=true&url=https://github.com/alirezz2030/powerbi-sales-dashboard&title=Power%20BI%20Sales%20Dashboard&summary=A%20sales%20operations%20dashboard%20built%20in%20Power%20BI%20with%20DAX%20measures%2C%20star%20schema%2C%20and%203%20report%20pages.&source=https://github.com/alirezz2030)

---

## 📄 License

MIT License.
