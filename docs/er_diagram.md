# Entity Relationship Diagram (Text-Based)

```text
┌─────────────────┐      ┌─────────────────────────────────────┐
│   DimCalendar   │      │              FactSales              │
│  (Date Table)   │      │                                     │
│─────────────────│      │─────────────────────────────────────│
│ Date       PK───┼─────<│ OrderDate          (FK → DimCalendar)│
│ Year            │      │ OrderID          PK                 │
│ Month           │      │ CustomerID      (FK → DimCustomer)   │
│ MonthName       │      │ ProductID        (FK → DimProduct)   │
│ Quarter         │      │ RegionID         (FK → DimRegion)    │
│ Week            │      │ ShipModeID       (FK → DimShipMode)  │
│ IsWeekend       │      │ Sales                (measure source)│
│ FiscalPeriod    │      │ Profit                 (measure source)│
│                 │      │ Quantity                           │
│                 │      │ Discount                           │
│                 │      │ ShipDate                           │
│                 │      │ DeliveryDays                       │
│                 │      │ EstimatedDays                      │
└─────────────────┘      └─────────────────────────────────────┘
       ▲                                                    ▲
       │                                                    │
       │ 1:N                                                │ 1:N
       │                                                    │
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│  DimCustomer    │      │   DimProduct    │      │   DimRegion     │
│─────────────────│      │─────────────────│      │─────────────────│
│ CustomerID PK───┴─────<│ ProductID PK────┴─────<│ RegionID PK─────┴──│
│ CustomerName         │ ProductName       │      │ RegionName      │
│ Segment              │ Category          │      │ State           │
│ Region               │ SubCategory       │      │ City            │
└─────────────────┘      └─────────────────┘      └─────────────────┘
                                                                   ▲
                                                                   │ 1:N
                                                                   │
                                                          ┌─────────────────┐
                                                          │   DimShipMode   │
                                                          │─────────────────│
                                                          │ ShipModeID PK───┴────<│
                                                          │ ShipModeName        │
                                                          └─────────────────────┘
```

## Relationship Summary

| From (One) | To (Many) | Join Column | Cardinality | Cross-Filter |
|------------|-----------|-------------|-------------|--------------|
| DimCalendar | FactSales | Date → OrderDate | 1:Many | Single |
| DimCustomer | FactSales | CustomerID → CustomerID | 1:Many | Single |
| DimProduct | FactSales | ProductID → ProductID | 1:Many | Single |
| DimRegion | FactSales | RegionID → RegionID | 1:Many | Single |
| DimShipMode | FactSales | ShipModeID → ShipModeID | 1:Many | Single |

## Why This Design Works for Power BI
- **Single-direction filtering:** Slicers on dimensions correctly filter the fact table without ambiguous bidirectional relationships.
- **VertiPaq optimized:** Star schema compresses well in Power BI's in-memory engine.
- **Easy to extend:** Add new dimensions (e.g., DimEmployee, DimPromotion) without breaking existing measures.
- **Time intelligence ready:** DimCalendar marked as Date table enables DAX time functions out of the box.
