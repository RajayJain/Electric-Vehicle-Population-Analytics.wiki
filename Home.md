# ⚡ Electric Vehicle Population Analytics Wiki

<p align="center">
  <img src="https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/blob/7f0f450c5960f9df0b64056d69fa1baa0e62adc7/assets/EV.jpeg?raw=true" alt="Electric vehicle charging illustration" width="100%" />
</p>
Welcome to the documentation hub for the Electric Vehicle Population Analytics project. This Tableau project explores vehicle population, BEV/PHEV mix, range, CAFV eligibility, leading makes and models, and regional concentration from the supplied EV population extract.

## 🧭 Wiki navigation

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started.md) | Open the workbook, reconnect the CSV, and validate the dashboard. |
| [Data Dictionary](Data-Dictionary.md) | Field definitions, recommended types, and data grain. |
| [Tableau Dashboard Guide](Tableau-Dashboard-Guide.md) | Worksheets, KPIs, interactions, and calculation logic. |
| [Business Questions and Insights](Business-Questions-and-Insights.md) | Answered business questions and the project’s headline findings. |
| [Data Quality and Validation](Data-Quality-and-Validation.md) | Completeness checks, limitations, zero-value treatment, and the BEV formula fix. |

## 📌 Project snapshot

| Item | Summary |
|---|---|
| Population | 150,482 records and 150,482 unique `DOL Vehicle ID` values |
| Coverage | Model years 1997–2024; 99.77% of records are in Washington |
| Vehicle mix | 116,807 BEVs (77.62%) and 33,675 PHEVs (22.38%) |
| Primary tool | Tableau Desktop |
| Core source | `Electric_Vehicle_Population_Data.csv` |

## 🎯 What this project is designed to answer

- How large is the registered EV population in the source extract?
- How does the population split between BEVs and PHEVs?
- Which makes, models, counties, and model years lead the population?
- What is the reported electric range, and how should zero values be treated?
- How does CAFV eligibility distribute across the extract?

## 📁 Project assets

| Asset | Role |
|---|---|
| [Project README](../README.md) | Main project overview, results, and asset links. |
| [Raw CSV](../data/raw/Electric_Vehicle_Population_Data.csv) | Vehicle-level analysis source. |
| [Tableau workbook](../tableau/Electric_Vehicle.twb) | Dashboard, worksheets, and calculations. |
| [Presentation brief](<../presentation/Electric Vehicle Presentation.pptx>) | Original KPI and chart requirements. |

> ⚠️ **Scope reminder:** Interpret this as a predominantly Washington-focused vehicle-population extract, not as national EV sales data. A model year is not necessarily the year in which a vehicle was sold or registered.

---

Start with [Getting Started](Getting-Started.md) to open and validate the dashboard. 🚀
