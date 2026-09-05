# 🗂️ Data Dictionary

This page documents the structure of `Electric_Vehicle_Population_Data.csv` and the recommended analytical treatment of each field.

## 🧭 Quick links

[Home](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/wiki) · [Getting Started](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/wiki/Getting-Started) · [Dashboard Guide](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/wiki/Tableau-Dashboard-Guide) · [Validation](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/wiki/Data-Quality-and-Validation)

## 📐 Data grain and scope

- **Grain:** one vehicle record.
- **Key:** `DOL Vehicle ID` is complete and unique in the supplied extract.
- **Rows:** 150,482.
- **Columns:** 17.
- **Model years:** 1997–2024.
- **Geographic scope:** 99.77% of records are in Washington.

## 🧾 Field reference

| Field | Recommended type | Description and handling guidance |
|---|---|---|
| `VIN (1-10)` | Text | First 10 characters of the VIN; do not treat as the unique vehicle key. |
| `County` | Text | County of the registered vehicle. |
| `City` | Text | City of the registered vehicle. |
| `State` | Text | State or jurisdiction code. |
| `Postal Code` | Text | Postal code; retain text formatting to preserve leading zeros. |
| `Model Year` | Whole number | Manufacturer model year. It is not a registration or sales date. |
| `Make` | Text | Vehicle brand/manufacturer. |
| `Model` | Text | Vehicle model name. |
| `Electric Vehicle Type` | Categorical text | BEV or PHEV classification. |
| `Clean Alternative Fuel Vehicle (CAFV) Eligibility` | Categorical text | CAFV eligibility or research status. |
| `Electric Range` | Whole number | Published electric range in miles; see zero-value guidance below. |
| `Base MSRP` | Currency / whole number | Published base MSRP; do not automatically treat a zero as a genuine price. |
| `Legislative District` | Text / whole number | Legislative district; contains some blanks. |
| `DOL Vehicle ID` | Text | Department of Licensing identifier used for distinct vehicle counts. |
| `Vehicle Location` | Geographic text | Longitude/latitude `POINT` value used for map views. |
| `Electric Utility` | Text | Associated utility or utilities; a record can contain multiple values. |
| `2020 Census Tract` | Text | Census tract identifier; retain as text to avoid formatting/precision issues. |

## 🔢 Important category values

### Electric Vehicle Type

| Category | Records | Share |
|---|---:|---:|
| Battery Electric Vehicle (BEV) | 116,807 | 77.62% |
| Plug-in Hybrid Electric Vehicle (PHEV) | 33,675 | 22.38% |

### CAFV Eligibility

| Category | Records | Share |
|---|---:|---:|
| Eligibility unknown as battery range has not been researched | 69,698 | 46.32% |
| Clean Alternative Fuel Vehicle Eligible | 62,951 | 41.83% |
| Not eligible due to low battery range | 17,833 | 11.85% |

## ⚠️ Analytical treatment notes

- Keep `DOL Vehicle ID`, postal code, and census tract fields as text in new tools or extracts.
- Use `COUNTD([DOL Vehicle ID])` rather than row count for vehicle-population KPIs.
- Report the definition used for `Electric Range`; 69,698 rows contain a published zero.
- Treat multiple utility names in one field as a many-to-many relationship if utility-level analysis is required.

---

Next: [Review business questions and insights](https://github.com/RajayJain/Electric-Vehicle-Population-Analytics/wiki/Business-Questions-and-Insights). 💼
