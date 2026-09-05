# 💼 Business Questions and Insights

The findings below are calculated directly from the supplied CSV. They should be presented as insights from this extract—not as estimates of the whole US electric-vehicle market.

## 🧭 Quick links

[Home](Home.md) · [Data Dictionary](Data-Dictionary.md) · [Dashboard Guide](Tableau-Dashboard-Guide.md) · [Validation](Data-Quality-and-Validation.md)

## ❓ Questions answered

| Business question | Answer |
|---|---|
| How large is the EV population? | **150,482** records and the same number of unique DOL Vehicle IDs are present. |
| Is the population predominantly BEV or PHEV? | **BEVs lead**: 116,807 records (77.62%) versus 33,675 PHEVs (22.38%). |
| Which make leads the extract? | **Tesla** has 68,983 records (45.84%), followed by Nissan (13,497) and Chevrolet (12,026). |
| Which models are most common? | **Tesla Model Y** has 28,502 records (18.94%) and **Tesla Model 3** has 27,709 (18.41%). Together they represent 37.35%. |
| Where are vehicles concentrated? | **King County** has 79,075 records (52.55%), followed by Snohomish County (17,307) and Pierce County (11,542). |
| What is the CAFV status mix? | 62,951 records (41.83%) are eligible; 17,833 (11.85%) are ineligible due to low range; 69,698 (46.32%) are not researched. |
| What is the reported range level? | The all-record average is **67.88 miles**; the positive-range-only average is **126.44 miles**. |
| Which model year is largest? | **2023**, with 37,079 records (24.64%). Treat 2024 cautiously because it has only 642 records and the extract date/completeness is unknown. |

## 🌟 Headline insights

### 1. Battery-electric vehicles clearly dominate

BEVs make up more than three quarters of the extract. The dashboard should lead with this split because it sets the context for range, model, and CAFV analysis.

### 2. Tesla is the central make/model story in this extract

Tesla accounts for 45.84% of vehicle records, while Model Y and Model 3 alone account for 37.35%. Describe this as **extract share**, not national market share.

### 3. Geography is highly concentrated

King County holds 52.55% of records and Washington represents 99.77% of the extract. The geographic story is therefore about local concentration, not comparisons among states.

### 4. CAFV “unknown” is a material analytical category

Almost half of records are not researched for battery-range eligibility. Do not combine this category with “not eligible,” and do not imply it reflects a negative incentive outcome.

### 5. Range needs a documented definition

Zero electric range appears in 69,698 records. The 67.88-mile all-record average and 126.44-mile positive-range-only average answer different questions; a published dashboard must state which definition it uses.

## 🎯 Decision-support uses

| Audience | How the analysis can help |
|---|---|
| EV program team | Identify BEV/PHEV mix, CAFV research gaps, and leading local vehicle segments. |
| Charging planner | Focus exploratory demand analysis on counties with the largest record concentrations. |
| Commercial analyst | Compare leading make/model concentrations and range distribution with local strategy. |
| Executive audience | Track population scale, vehicle mix, top brands, and model-year distribution through concise KPIs. |

## ⚠️ Interpretation boundaries

- Counts should not be described as sales, registrations by year, or national market share.
- 2024 must not be compared with completed model years without confirming source freshness and completeness.
- MSRP zeros and range zeros need a formal business rule before use in financial or technical performance conclusions.

---

Next: [Review data quality and validation](Data-Quality-and-Validation.md). ✅
