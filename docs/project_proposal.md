# A3.1 — Project proposal
- **Group and team members:** Group 4 — [Member 1], [Member 2], [Member 3], [Member 4] *(fill in)*
- **Project title:** French Bakery Daily Sales Forecasting
- **Problem and intended decision-maker:** The manager of a French bakery must plan the coming week's spending (ingredient budget, staff hours) and cash flow before knowing how much money will come in. Products are perishable: over-estimating revenue leads to waste and excess staff cost, under-estimating leads to stock-outs and lost sales.
- **Why a forecast is useful:** Spending is committed days before revenue arrives, so planning depends on future revenue. Revenue follows regular weekly and seasonal patterns that can be learned from history. A forecast is actionable if its error (€) is clearly smaller than the simple rule "same weekday last week", enough to change budget and staffing decisions.
- **Target variable and units:** Daily revenue = sum of `Quantity × unit_price` per day (returns reduce revenue). Unit: **€/day**.
- **Time index and frequency:** Calendar date, daily.
- **Forecast horizon (periods and meaning):** 7 days (days 1–7 ahead), issued once a week to plan the next week's budget, ordering, staffing and cash flow.
- **Dataset source, licence, time span, observation count:** Kaggle "French Bakery Daily Sales" (`Bakery sales.csv`), licence: [see data/README.md, verify]. 2021-01-02 → 2022-09-30; 234,005 transaction rows → 637 calendar days, 600 trading days.
- **Data quality checks and initial plot(s):** No missing values; no duplicate dates after aggregation; 37 closed days (mostly Wednesdays, plus two closure periods); 1,295 returns kept (reduce revenue); 1,210 identical rows kept and flagged; prices rose ~4% in 2022 Q1 and again in 2022 Q3. Figures: `results/figures/01_training_time_plot.png`, `01_weekday_profile.png`, `01_training_acf.png`. Details in `notebooks/project/01_data_exploration.ipynb` and `data/README.md`.
- **Initial observations and risks:** Strong weekly pattern (Sunday ≈€1,280, Saturday ≈€960, Mon–Thu ≈€690–750; ACF peaks at lags 7, 14, 21, 28). Strong summer peak (≈€1,570/day in Aug 2021 vs ≈€590 in Jan 2021), seen only once in training. No clear long-term trend. ADF p ≈ 0.09 (not stationary at 5%). Risks: closed days break seasonal lags; yearly seasonality is estimated from one summer; price increases mix pricing with demand; no holiday/weather data; validation and test are both in summer.
- **Tentative baseline and model candidates (revise as you learn):** Baseline: seasonal naive (period 7). Candidates: SES, then Holt-Winters with weekly seasonality if taught; SARIMA later if suitable.
- **Team roles and next steps:** Roles in README team table. Next (A3.2): decide closed-day treatment, build the preparation workflow, implement the seasonal naive baseline and one more model, compare on validation.
- **Repository URL:** https://github.com/tika4560789-cyber/TSA-Group4-French-bakery-daily-sale-forcasting

## Topic registration (17 Dec)
- Preferred topic and category: French bakery daily sales forecasting — Retail and e-commerce
- Preferred dataset link: https://www.kaggle.com/datasets/matthieugimbert/french-bakery-daily-sales *(verify)*
- Alternative topic, category and dataset link: [fill in what your group registered]
- Target / frequency / horizon / intended decision for each: Preferred: daily revenue (€) / daily / 7 days / weekly budget, staffing and cash-flow planning. Alternative: [fill in]
- Duplicate check (registration list): [fill in]
- Approval status: Pending / Approved / Revise *(keep one)*
- Final test dates reserved before model-selection EDA: **Train 2021-01-02 → 2022-05-31; Validation 2022-06-01 → 2022-07-31; Test 2022-08-01 → 2022-09-30**

## Topic suggestions (Guide v9)
| Category | Example targets |
|---|---|
| Agricultural markets | Rice, cassava, pepper or vegetable prices |
| Crop production | Harvest volume or crop yield |
| Weather and climate | Temperature, rainfall, humidity |
| Smart farming and irrigation | Soil moisture, irrigation demand, greenhouse temperature |
| Energy | Electricity demand, solar generation, building power |
| Water resources | Water consumption, river level, reservoir inflow |
| Retail and e-commerce | Sales, demand, order volume |
| Transportation | Traffic counts, bus ridership, passenger volume |
| Environment | PM2.5, air quality index, waste collection |
| Tourism and hospitality | Visitor arrivals, hotel occupancy |
| Finance and economics | Exchange rates, inflation index, commodity prices |
| Public services and health | Permitted aggregate clinic visits or service demand |

Other suitable topics are welcome. Maximum two groups per category; no substantially identical dataset, target and objective combinations. Submit preferred and alternative topics by 17 Dec via the lecturer-announced registration channel. Target approval: 18 Dec. Pending groups may inspect data and set up GitHub, but should not finalize topic or models until approval. If still pending at A3.1, submit the best candidate and flag its status.
