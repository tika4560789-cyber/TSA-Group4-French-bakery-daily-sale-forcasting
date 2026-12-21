# A3.1 — Project proposal
- **Group and team members:** Group 4 — Kim Sopheak (Leader), Malin Mutika, Sopheak Phalka, Neth Sreyim, Chhorn Roththida
- **Project title:** French Bakery Daily Sales Forecasting
- **Problem statement:** The French bakery must commit to next week’s ingredient purchases, production, staffing, and cash plan before demand and revenue are known. Because products are perishable and costs are paid before revenue arrives, over-forecasting causes waste and excess staff cost, while under-forecasting causes stock-outs, lost sales, and liquidity strain. The bakery therefore needs a short-horizon forecast of weekly demand and revenue to support these advance decisions under asymmetric over- and under-planning costs.
- **Intended decision-maker:** The intended user is the bakery owner, finance planner or the manager of a French bakery- who responsible and plan the coming week's spending (ingredient budget, staff hours) and cash flow before knowing how much money will come in. These users need a decision-oriented forecast and uncertainty range for the coming week to set ingredient budgets, authorize staff hours, plan production, and arrange cash before revenue arrives, using the forecast alongside supplier deadlines, perishability constraints, and risk tolerance.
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
- **What makes it actionable:**The forecast is actionable if it is produced before supplier ordering and shift-scheduling deadlines and provides both a point forecast and an uncertainty range, so the planner can set appropriate safety stock, staffing, and cash buffers using cost-aware thresholds rather than relying on a single guess.


## Proposal summary (format of the Guide v9 worked example)
| Proposal field | Group 4 response |
|---|---|
| Problem and intended user | A French bakery manager needs an estimate of next week's daily revenue to plan the ingredient budget, staff hours and cash flow. |
| Target and unit | Daily revenue = sum of `Quantity × unit_price` per day, returns netted (€/day). |
| Frequency and time index | Daily observations, indexed by calendar date. |
| Forecast horizon | 7 days ahead (days 1–7); a new forecast is issued each week. |
| Data suitability | Kaggle "French Bakery Daily Sales": 234,005 transactions, 2 Jan 2021 – 30 Sep 2022, 600 trading days. Checked: no missing values, no duplicate dates after aggregation, 37 closed days (mostly Wednesdays), 1,295 returns, prices rose ~4% in 2022 Q1 and Q3. Licence: [verify]. |
| Initial exploration | Training-period time plot, weekday profile, ACF (peaks at lags 7, 14, 21, 28) and ADF test (p ≈ 0.09). Strong weekly pattern (Sunday highest) and summer peak (seen once). |
| Tentative models | Seasonal naive (period 7) baseline; SES and Holt-Winters with weekly seasonality if suitable; SARIMA after it is taught if seasonal evidence supports it. |
| Decision use and limitation | One input for weekly budget and staffing, not a guarantee of revenue. Price changes, holidays, weather and events are not modelled; yearly seasonality is based on one summer. |

## Questions to answer before committing to the dataset
- **Genuine time index and numerical target? Frequency suits the decision?** Yes. Every transaction has a date and time; revenue is numeric (`Quantity × unit_price`). Daily totals match weekly planning of daily budget and staff.
- **Can we legally use and share the data?** [Group: check the licence on the Kaggle page.] If redistribution is not allowed, the CSV stays out of Git and `data/README.md` gives retrieval steps.
- **Enough history for training and comparison on unseen periods?** Yes for a 7-day horizon: ~90 weekly cycles. Train 515 days; validation and test 61 days each (≈8 forecast weeks each). Yearly seasonality is limited (one summer in training).
- **Missing periods, duplicates and units understood? Preprocessing assumptions?** Closed days are treated as closed, not missing; 1,210 identical rows are assumed genuine (kept, flagged); returns are netted; prices are parsed from French text format to €. The closed-day treatment for modelling is decided in notebook 02.

