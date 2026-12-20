# Data documentation
Put your permitted project data in `raw/` or document authorized retrieval. The fictional practice dataset is in the separate Learning Materials ZIP; do not include it in this repository unless the lecturer has approved a synthetic-data project.

For your own data, record: original source URL, publisher, access date, licence/permission, time span, frequency, target, units, missing values, duplicates, and processing steps. If redistribution is restricted, do not commit the data; explain how an authorized user can retrieve it. Never commit private information, credentials or restricted data.

## Dataset record (complete for your project)
> ⚠️ **Group to verify before submitting:** the source URL, licence and access date below. Check them on the dataset page you downloaded from.

- **Dataset title / provider / source URL / access date:** "French Bakery Daily Sales", published on Kaggle (uploader: Matthieu Gimbert). URL: https://www.kaggle.com/datasets/matthieugimbert/french-bakery-daily-sales *(verify)*. File: `Bakery sales.csv` (14.7 MB). Accessed 2026-12-20 *(verify)*.
- **Licence or permission and retrieval steps:** Licence: **[copy the licence shown on the Kaggle page]**. Retrieval: sign in to Kaggle → open the dataset page → Download → unzip → place `Bakery sales.csv` in `data/raw/`. The notebooks read `data/raw/Bakery sales.csv`.
- **Time range / expected frequency / observation count:** 2021-01-02 to 2022-09-30. Raw data are transaction-level (234,005 rows, 149 distinct articles). After daily aggregation: 637 calendar days, **600 trading days**, 37 days with no sales.
- **Column definitions and units:**

  | Column | Meaning | Type / unit |
  |---|---|---|
  | `Unnamed: 0` | Row index from the original export | Integer (dropped) |
  | `date` | Sale date | YYYY-MM-DD |
  | `time` | Sale time | HH:MM |
  | `ticket_number` | Receipt ID; one ticket = one customer purchase | Number |
  | `article` | Product name (e.g. TRADITIONAL BAGUETTE, CROISSANT) | Text, 149 values |
  | `Quantity` | Number of units on this line; negative = return/correction | Items |
  | `unit_price` | Price per unit, French format (`"0,90 €"`) | Text → parsed to euros |

- **Primary forecasting target and horizon:** `revenue_eur` = daily sum of `Quantity × unit_price` (net revenue per day, unit: **€/day**; returns reduce revenue). Horizon: **7 days ahead**, issued weekly.
- **Duplicate timestamps, missing periods/values, unusual values and planned handling:**
  - No missing values in any column. No duplicate dates after aggregation.
  - 1,210 rows identical in every column (mostly quantity 1, same ticket): most likely one item rung up as two lines. **Kept**, flagged as a limitation.
  - 2 rows where clock time goes backwards within a day; dates are ordered, so daily totals are unaffected.
  - 1,295 negative quantities (returns/corrections, e.g. +200/−200 coffee = ±€200 on 2021-06-12). **Kept**: they reduce daily revenue.
  - **Price increases:** main items rose about 4% in 2022 Q1 and again in 2022 Q3 (traditional baguette €1.20 → €1.25 → €1.30; croissant €1.10 → €1.15 → €1.20). **Kept** (revenue is what was actually earned) and documented as a limitation: part of any revenue change is price, not demand.
  - 32 zero-price rows (miscellaneous `DIVERS ...` items). **Kept**: they add €0.
  - Largest single lines: 11 × GD NANTAIS at €11 (€121), party cakes up to €35 each. Genuine large orders, kept.
  - 37 days with no sales: 29 Wednesdays (weekly closing day in Jan–Apr 2021 and Nov 2021–Feb 2022), closure periods 17–20 May 2021 and 6–8 Dec 2021, 1 Jan 2022, and single days 2022-05-04, 2022-09-01 and 2022-09-19. Treated as **closed days**, left as NaN in the daily calendar. The modelling treatment (open days only vs 0 + closed indicator) is decided in notebook 02. No values are fabricated.
  - Very low days (€116 on 2021-09-22, €128 on 2022-01-04) may be partial trading days: flagged, not removed.
- **Suitability for training, validation and test; seasonal cycles if relevant:** About 90 weekly cycles, so weekly seasonality is well covered. Yearly seasonality (summer peak) appears only once in the training data (~1.7 years in total), so yearly effects are uncertain. Meets the course guideline of 1+ year of daily data.
- **Reserved test dates (before modelling EDA):**
  - Train: 2021-01-02 → 2022-05-31 (515 days)
  - Validation: 2022-06-01 → 2022-07-31 (61 days)
  - **Test: 2022-08-01 → 2022-09-30 (61 days), held out until model selection is frozen**

## Processing steps (notebook 01)
1. Drop `Unnamed: 0`; parse `date`; parse `unit_price` to numeric euros.
2. Line revenue = `Quantity × unit_price_eur`; sum by date → `revenue_eur`.
3. Reindex to a full daily calendar; closed days = NaN.
4. Split chronologically using the dates above; explore training data only.

Suggested history (not a grading requirement): hourly 3+ months; daily 1+ year; weekly 2+ years; monthly 5+ years. Longer history may be needed for annual seasonality or long horizons.
