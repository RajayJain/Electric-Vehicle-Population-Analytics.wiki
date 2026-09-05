# ✅ Data Quality and Validation

This page records the checks performed on the supplied CSV and the safeguards needed before publishing or extending the analysis.

## 🧭 Quick links

[Home](Home.md) · [Getting Started](Getting-Started.md) · [Data Dictionary](Data-Dictionary.md) · [Dashboard Guide](Tableau-Dashboard-Guide.md)

## 🔍 Validation summary

| Check | Result | Interpretation |
|---|---:|---|
| Row count | 150,482 | Baseline record count for refresh validation. |
| Unique `DOL Vehicle ID` count | 150,482 | No duplicate vehicle IDs found. |
| Model-year range | 1997–2024 | Use model year only as a vehicle attribute. |
| BEV count | 116,807 | Corrected raw-data result. |
| PHEV count | 33,675 | Matches the raw-data category. |
| Records in Washington | 150,141 (99.77%) | Dataset is strongly Washington-focused. |

## 🧹 Missing-value review

| Field | Blank records |
|---|---:|
| County | 3 |
| City | 3 |
| Postal Code | 3 |
| Electric Utility | 3 |
| 2020 Census Tract | 3 |
| Vehicle Location | 7 |
| Legislative District | 341 |

All other supplied columns are complete under a blank-value check. Missingness is low overall, but geographic fields should be checked before using a record in a map or geographic roll-up.

## ⚠️ Zero-value review

| Field | Zero records | Why it matters |
|---|---:|---|
| `Electric Range` | 69,698 | A zero affects the average; it may represent an unavailable/unresearched range rather than a true zero-mile vehicle. |
| `Base MSRP` | 147,027 | A zero should not be assumed to be a true vehicle price. It makes raw MSRP aggregates unsuitable without cleansing rules. |

### Recommended treatment

- Preserve the original values in the raw layer.
- Create a separate analysis field that identifies zero/unknown ranges and zero/unavailable MSRP values.
- Publish the metric definition alongside range or price visuals.
- Validate the rule with the data owner before excluding, imputing, or recoding records.

## 🧮 Workbook calculation issue

The supplied BEV calculation in the Tableau workbook uses the text value `Battery ELectric Vehicle (BEV)`. The raw data uses `Battery Electric Vehicle (BEV)`.

### Corrected calculation

```tableau
COUNTD(
    IF [Electric Vehicle Type] = "Battery Electric Vehicle (BEV)"
    THEN [DOL Vehicle ID]
    END
)
```

### Expected reconciliation

| KPI | Expected value |
|---|---:|
| Total vehicles | 150,482 |
| BEV vehicles | 116,807 |
| BEV percentage | 77.62% |
| PHEV vehicles | 33,675 |
| PHEV percentage | 22.38% |

## 🛡️ Publication safeguards

1. State the source-extract date once it is available.
2. Label all geographic views as predominantly Washington-focused.
3. Keep CAFV “not researched” distinct from eligible and ineligible categories.
4. Do not use base MSRP for pricing conclusions until zero values are resolved.
5. Re-run the row count, distinct key count, BEV/PHEV split, and Top N rankings after every refresh.

## 📋 Refresh QA checklist

- [ ] Confirm the CSV connection points to the intended source file.
- [ ] Confirm row count and distinct DOL Vehicle ID count.
- [ ] Confirm the BEV text comparison uses the corrected spelling.
- [ ] Confirm BEV + PHEV equals total vehicles.
- [ ] Check range and MSRP zero values before calculating averages or totals.
- [ ] Verify map fields before publishing geographic insights.
- [ ] Update scope/date labels and data-source documentation.

---

Return to [Home](Home.md). ⚡
