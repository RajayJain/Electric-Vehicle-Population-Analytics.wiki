# 📈 Tableau Dashboard Guide

This page explains the supplied Tableau workbook, the intended dashboard story, and the calculations that should be checked before publication.

## 🧭 Quick links

[Home](Home.md) · [Getting Started](Getting-Started.md) · [Data Dictionary](Data-Dictionary.md) · [Insights](Business-Questions-and-Insights.md)

## 🧩 Workbook components

The workbook contains **Dashboard 1** and the following nine worksheets:

| Worksheet | Purpose | Recommended visual |
|---|---|---|
| Total Vehicles | Distinct vehicle-population KPI | KPI card |
| Avg Electric Range | Mean published range KPI | KPI card |
| Total BEV Vehicles | BEV count / share KPI | KPI card |
| Total PHEV Vehicles | PHEV count / share KPI | KPI card |
| Total Vehicles by Model Year | Adoption pattern from 2010 onward | Line or area chart |
| Total Vehicles by State | Record distribution by state | Map |
| Top 10 Total Vehicles by Make | Leading makes | Bar chart |
| Total Vehicles by CAFV Eligibility | CAFV status distribution | Donut or pie chart |
| Total Models by Model | Leading vehicle models | Treemap |

## 🎛️ Interactions and controls

| Control | How to use it |
|---|---|
| **Top N parameter** | The default is 10. Adjust it to expand or narrow the ranked make/model views. |
| **Model year view** | Start at 2010 for the adoption trend described in the project brief; retain earlier years only when historical context is useful. |
| **State map** | Present it as record distribution, not national adoption. The data is 99.77% Washington-based. |
| **CAFV view** | Keep the “not researched” status separate from eligible/ineligible records. |

## 🧮 Core calculation library

```tableau
// Total Vehicles
COUNTD([DOL Vehicle ID])

// Average Electric Range
AVG([Electric Range])

// BEV Vehicles — corrected comparison value
COUNTD(
    IF [Electric Vehicle Type] = "Battery Electric Vehicle (BEV)"
    THEN [DOL Vehicle ID]
    END
)

// BEV Share
[Total BEV Vehicles] / [Total Vehicles]

// PHEV Vehicles
COUNTD(
    IF [Electric Vehicle Type] = "Plug-in Hybrid Electric Vehicle (PHEV)"
    THEN [DOL Vehicle ID]
    END
)

// PHEV Share
[Total PHEV Vehicles] / [Total Vehicles]
```

## ⚠️ Required calculation correction

The BEV calculation in the supplied workbook uses `Battery ELectric Vehicle (BEV)`. Correct it to `Battery Electric Vehicle (BEV)` to match the source data exactly. Once corrected:

| KPI | Expected result |
|---|---:|
| Total vehicles | 150,482 |
| Total BEV vehicles | 116,807 |
| BEV share | 77.62% |
| Total PHEV vehicles | 33,675 |
| PHEV share | 22.38% |

## 🎨 Publishing checklist

- Use readable titles that state the question being answered.
- Format count values with thousands separators and percentages to one or two decimals.
- Add a scope label such as “Predominantly Washington vehicle population extract.”
- Explain that range and MSRP zeros need interpretation.
- Ensure the Top N parameter updates all intended ranking visuals consistently.

---

Next: [Read the business insights](Business-Questions-and-Insights.md). 🔎
