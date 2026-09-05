# 🚀 Getting Started

This page explains how to open the Tableau project and reproduce the documented results.

## 🧭 Quick links

[[Home|Home]] · [[Getting Started|Getting Started]] · [[Data Dictionary|Data Dictionary]] · [[Dashboard Guide|Tableau Dashboard Guide]]

## ✅ Prerequisites

- Tableau Desktop with permission to open `.twb` workbooks.
- Access to the project folder and the supplied CSV.
- A local copy of the project maintained with the existing folder structure.

## 📂 Files you need

| File | Use |
|---|---|
| [`Electric_Vehicle.twb`](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/blob/7f0f450c5960f9df0b64056d69fa1baa0e62adc7/assets/Electric_Vehicle.twb) | Open this file in Tableau Desktop. |
| [`Electric_Vehicle_Population_Data.csv`](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/blob/7f0f450c5960f9df0b64056d69fa1baa0e62adc7/assets/Electric_Vehicle_Population_Data.csv) | Reconnect to this file if Tableau reports a missing data source. |
| [`Electric Vehicle Presentation.pptx`](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/blob/7f0f450c5960f9df0b64056d69fa1baa0e62adc7/assets/Electric%20Vehicle%20Presentation.pptx) | Review this file for the original KPI and chart requirements. |

## 🛠️ Open the dashboard

1. Open `Electric_Vehicle.twb` in Tableau Desktop.
2. If Tableau cannot locate the source file, select **Data → Edit Connection**.
3. Browse to `data/raw/Electric_Vehicle_Population_Data.csv` and confirm the connection.
4. Refresh the data source.
5. Open **Dashboard 1** and test the **Top N** parameter used by the make/model ranking views.

## 🔍 First validation check

Before sharing the dashboard, correct the BEV calculation. The supplied workbook compares against `Battery ELectric Vehicle (BEV)`, which does not exactly match the raw-data category. Use:

```tableau
COUNTD(
    IF [Electric Vehicle Type] = "Battery Electric Vehicle (BEV)"
    THEN [DOL Vehicle ID]
    END
)
```

After refreshing, the BEV KPI should equal **116,807** and the BEV share should equal **77.62%**.

## 📊 Recommended review sequence

1. Confirm the **Total Vehicles**, **Avg Electric Range**, **BEV**, and **PHEV** KPIs.
2. Review the model-year trend from 2010 onward.
3. Compare the leading makes and models using the Top N control.
4. Review CAFV eligibility before forming conclusions about incentives.
5. Check geographic patterns with the Washington-focused scope in mind.

## 🧠 Interpretation guardrails

- Counts represent records in the supplied extract, not nationwide sales.
- Do not interpret model year as transaction or registration year.
- The overall electric-range average includes zero values. Read [Data Quality and Validation](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/wiki/Data-Quality-and-Validation) before presenting that KPI.

---

Next: [[Explore the dashboard guide|Tableau Dashboard Guide]]. 📈
