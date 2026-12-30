# SWYNEX-Present-quantified-recommendations
SWYNEX Data Analyst Internship — Task 04: Simulated retail profitability analysis (492 valid orders from synthetic data) ranking three margin-improvement scenarios with quantified gross profit estimates. Includes Decision Memo, 6-slide Presentation, cleaned dataset, validation log, charts, and README.

SWYNEX Data Analyst Internship — Task 04
Present Quantified Recommendations (Retail Profitability)

Intern: Vaishnavi Vaidya (SWX-2026-008935)
Project: Retail Profitability (Simulated Practice Case)
Date: December 30, 2026

Data Hygiene Notice: All inputs use synthetic practice data (retail-sales-raw.csv). No passwords, API keys, real customer records, or confidential files are included.

Repository Contents

| File | Description |
| :--- | :--- |
| `retail-sales-raw.csv` | Original supplied input (525 rows x 8 columns; untouched). |
| `data-dictionary.csv` | Supplied field definitions. |
| `retail-sales-cleaned.csv` | Cleaned working dataset (492 valid financial rows with derived `revenue`, `cost`, `gross_profit`, `margin_pct`, `date_parsed`). |
| `decision-memo.pdf` | Executive decision memo with baseline KPIs, three ranked actions, assumptions, risks, and next steps. |
| `presentation.pdf` | 6-slide presentation following the SWYNEX outline. |
| `validation-completed.csv` | Completed validation log covering T01 (Normal), T02 (Missing `unit_price`), and T03 (Duplicates & `invalid-date`). |
| `chart_category_kpis.png` | Reproducible KPI chart (Category Margin % & Return Rate %). |
| `chart_region_scenarios.png` | Reproducible scenario chart (Region Margin % & Uplift Estimates). |

Tools Used

- Python (`pandas`, `numpy`, `matplotlib`, `weasyprint`)

Data Cleaning Steps

1. Deduplication: Dropped 25 exact duplicate rows (525 to 500 unique `order_id`s).
2. Standardization: Applied `.strip().title()` to `category` and `region` (merged lowercase variants such as `home` to `Home`).
3. Date Validation: Parsed `date` to ISO datetime; flagged 10 `invalid-date` rows as `NaT`.
4. Missing Price Handling: Excluded 8 deduplicated rows with missing `unit_price` (500 to 492 valid financial rows).

Observed Baseline KPIs (492 Valid Orders)

| Metric | Value |
| :--- | ---: |
| Total Revenue | $774,330.00 |
| Total Cost | $501,545.52 |
| Total Gross Profit | $272,784.48 |
| Gross Margin % | 35.23% |
| Return Rate | 8.13% (40 orders; $57,790.00 returned revenue; $21,356.31 returned GP) |

Ranked Recommendations (Illustrative Scenario Estimates)

| Rank | Initiative | Assumption | Est. GP Uplift |
| :---: | :--- | :--- | ---: |
| 1 | Reduce Electronics & Accessories Returns | 30% reduction in returned GP ($15,778.24) | +$4,733.47 |
| 2 | Raise Office Category Margin | +2.0 pp lift on $181,860.00 revenue | +$3,637.20 |
| 3 | Optimize West Region Margin | +1.0 pp lift on $210,180.00 revenue | +$2,101.80 |
| Total | Combined Illustrative Impact | vs. $272,784.48 baseline GP | +$10,472.47 (+3.84%) |

Assumptions & Limitations

- Scenario uplifts are illustrative estimates, not guarantees, assuming constant sales volume.
- The dataset is synthetic and lacks SKU IDs, return-reason codes, and operational costs of QA or price changes.
- The 10 `invalid-date` rows are excluded from time-series analysis but retained for order-level totals.

<img width="2100" height="1350" alt="management_kpi_dashboard" src="https://github.com/user-attachments/assets/f91f8b29-4c6a-4a75-a91d-b72d6e608f80" />
