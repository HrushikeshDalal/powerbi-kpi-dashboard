# Weekly KPI Performance Dashboard — Power BI

> **Live portfolio project** · Superstore Sales Analytics · Jan 2023 – Dec 2024

**Stack:** Power BI Desktop · DAX · Excel (openpyxl)  
**Dataset:** 9,994 orders · 500 customers · 16 features · 2 years of data

---

## Dashboard Pages (5 sheets → 4 Power BI pages)

| Page | Title | Key Visuals |
|------|-------|-------------|
| **P1** | Executive Summary | 4 KPI cards (Revenue · Orders · AOV · Customers) + WoW % change + 20-week trend table |
| **P2** | Sales Trend | Monthly & weekly revenue table + MoM % + DAX SWITCH period toggle |
| **P3** | Channel & Category Performance | Revenue vs Target by category + sub-category matrix with ✅/⚠️ status |
| **P4** | RFM Customer Segmentation | Champions / Loyal / At Risk tiers + top 50 customer RFM scores |
| **P5** | DAX Reference | All 15 measures — copy-paste into Power BI (base KPIs · time-intelligence · RFM) |

---

## Key Metrics (from dataset)

| Metric | Value |
|--------|-------|
| Total Revenue | **$7,742,292** |
| Total Orders | **9,994** |
| Unique Customers | **500** |
| Average Order Value | **$774.69** |
| Profit Margin | **~20%** |
| Top Category | Technology ($4.1M — 53% of revenue) |
| Top Region | West ($2.5M) |
| Champions (top RFM tier) | **47% of customers** |
| Champions Revenue Share | **59% of total revenue** |

---

## Critical DAX Measures

### Week-over-Week Revenue Change
```dax
WoW Revenue Change % =
VAR CurrentWeek = [Total Revenue]
VAR PrevWeek =
    CALCULATE(
        [Total Revenue],
        DATEADD('Calendar'[Date], -7, DAY)
    )
RETURN
    DIVIDE(CurrentWeek - PrevWeek, PrevWeek, 0) * 100
```

### SWITCH Period Toggle (Daily / Weekly / Monthly slicer)
```dax
Selected Revenue =
SWITCH(
    SELECTEDVALUE(Slicer[Period], "Monthly"),
    "Daily",   CALCULATE([Total Revenue], DATESMTD('Calendar'[Date])),
    "Weekly",  CALCULATE([Total Revenue],
                   DATESINPERIOD('Calendar'[Date], LASTDATE('Calendar'[Date]), -7, DAY)),
    "Monthly", CALCULATE([Total Revenue], DATESMTD('Calendar'[Date]))
)
```

### RFM Customer Segmentation
```dax
Recency Score =
SWITCH(TRUE(),
    [Days Since Last Purchase] <= 30,  5,
    [Days Since Last Purchase] <= 60,  4,
    [Days Since Last Purchase] <= 90,  3,
    [Days Since Last Purchase] <= 180, 2,
    1
)

Customer Segment =
SWITCH(TRUE(),
    [RFM Score] >= 13, "Champions",
    [RFM Score] >= 10, "Loyal",
    [RFM Score] >= 7,  "At Risk",
    "Lost"
)
```

### Time Intelligence (YTD · MoM · YoY)
```dax
YTD Revenue    = TOTALYTD([Total Revenue], 'Calendar'[Date])
PY Revenue     = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Calendar'[Date]))
YoY Growth %   = DIVIDE([Total Revenue] - [PY Revenue], [PY Revenue], 0) * 100
MoM Change %   =
    VAR CurMo = [Total Revenue]
    VAR PrvMo = CALCULATE([Total Revenue], DATEADD('Calendar'[Date], -1, MONTH))
    RETURN DIVIDE(CurMo - PrvMo, PrvMo, 0) * 100
```

---

## How to Load into Power BI Desktop

```
1. Open Power BI Desktop
2. Get Data → Excel → select KPI_Dashboard_PowerBI.xlsx
3. Load sheets: Sales_Data + Calendar
4. Model view → link Sales_Data[Order Date] → Calendar[Date]
5. Open P5_DAX_Reference tab in Excel
6. Copy each measure into Power BI (Modeling → New Measure)
7. Build 4 pages using Card, Line, Bar, Matrix, Table visuals
8. Add a Slicer with Period values (Daily / Weekly / Monthly) for the SWITCH toggle
9. File → Export → PDF
```

---

## File Structure

```
powerbi-kpi-dashboard/
├── KPI_Dashboard_PowerBI.xlsx     ← Main workbook (7 sheets)
│   ├── Sales_Data                 (9,994 rows — fact table)
│   ├── Calendar                   (730 rows — date dimension)
│   ├── P1_Executive_Summary       (KPI cards + WoW trend)
│   ├── P2_Sales_Trend             (monthly/weekly + DAX)
│   ├── P3_Channel_Performance     (category vs target matrix)
│   ├── P4_RFM_Segmentation        (customer tiers + top 50)
│   └── P5_DAX_Reference           (all 15 measures)
├── superstore_sales.csv           ← Raw dataset (9,994 rows)
└── README.md
```

---

## Key Insights (for interviews)

- **Technology dominates** at 53% of revenue ($4.1M) — single largest growth driver
- **West region leads** with $2.5M (33% of total) — highest ROI market
- **Champions tier (47% of customers) drives 59% of revenue** — classic Pareto concentration
- **WoW volatility** visible in 20-week trend: peaks in Q4 each year, trough in Q1
- **Sub-category targeting opportunity**: several sub-categories below target — discount optimisation needed

---

## Resume Bullet

```
Weekly KPI Performance Dashboard | Power BI · DAX · Excel | 2025
• Built 4-page Power BI dashboard (9,994 orders · $7.7M revenue) with WoW/MoM/YoY
  time-intelligence using DAX DATEADD and TOTALYTD functions
• Implemented RFM customer segmentation — Champions tier (47% of customers)
  contributes 59% of revenue; insight presented as stakeholder-ready KPI summary
```
