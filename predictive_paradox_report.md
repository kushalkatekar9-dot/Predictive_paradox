# **REPORT**



DATASET

\- hourly electricity data from Bangladesh's national grid (PGCB)

\- spans April 2015 to June 2025, around 92,650 rows

\- columns: generation, demand, load shedding, fuel-wise breakdown (gas, coal, liquid fuel, hydro, solar, wind), imports from India and Nepal

\- average demand \~8,800 MW, average generation \~9,400 MW

\- gas dominates generation at \~5,100 MW average

\- solar and wind are tiny (46 MW and 9 MW average) but slowly growing

\- demand has basically doubled from 2015 to 2025



DATA ISSUES / CLEANING

\- solar had 22k missing rows, wind had 74k

\- Adani and Nepal import columns were 92-94% empty, basically useless

\- dropped any column with more than 50% missing values

\- found 432 duplicate timestamps

\- outlier removal done via rolling z-score (24hr window, threshold=3), spikes replaced with rolling mean

\- remaining gaps filled with interpolation + forward/backward fill





FEATURE ENGINEERING

\- merged weather data on datetime

\- temperature, humidity, dew point, precipitation, cloud cover, sunshine duration, wind direction

\- merged World Bank economic indicators by year

\- GDP, energy use per capita, electricity access, production mix etc.

\- most of these ended up being useless (zero feature importance in the model)

\- annual data just doesn't help much for hourly forecasting

\- time features: hour, day of week, month, quarter, day of year, is\_weekend

\- sine/cosine encoding for hour, month, day of week (so model knows 23:00 and 00:00 are close)

\- lag features at 1, 2, 3, 6, 12, 24, 48, 168 hours

\- rolling mean and std at windows of 3, 6, 12, 24, 48, 168 hours





MODELLING - ROUND 1 (with data leakage)

\- model: XGBoost (200 estimators, learning rate 0.05)

\- train: all data before 2024 | test: year 2024

\- MAPE came out at 2.19% which looked suspiciously good

\- checked feature importance - generation\_mw alone had 79.5% weight

\- that's a data leak, generation and demand are nearly identical in this dataset since the grid runs close to equilibrium

\- basically the model was predicting demand using demand





MODELLING - ROUND 2 (leakage fixed)

\- dropped generation\_mw

\- also removed all economic columns with zero feature importance

\- retrained both XGBoost and Random Forest

\- XGBoost MAPE: 3.52%

\- Random Forest (100 trees) MAPE: 3.00% (winner)

\- top features after fixing leakage (Random Forest):

\- lag\_1 (88.9%) - previous hour's demand

\- hour\_cos (2.3%)

\- lag\_24 (2.1%) - same hour yesterday

\- hour\_sin (1.6%)

\- hour (0.8%)

\- lag\_1 dominates because demand doesn't swing wildly hour to hour

\- time of day comes in second, makes sense (peaks in evening, low at night)

\- weather had small but real contribution, temperature/humidity matter in a tropical climate

\- thought to do hyperparameter tuning on xgboost but Mape was not improving and it was taking a lot of time to run, so left it as it is

&#x20;

FINAL GRAPH

\- actual vs predicted plot for first 7 days of 2024 test set (168 hours)

\- predicted line follows actual very closely, model captures daily peaks and overnight dips well

\- no major drift or systematic error visible

\- 3% MAPE on a clean model is solid for hour-ahead demand forecasting





OVERALL TAKEAWAYS

\- biggest predictor of next hour demand is last hour demand (lag\_1 = 0.984 correlation)

\- time of day is the next most useful thing

\- most economic/world bank features added no value at annual granularity

\- India imports (especially Bheramara HVDC at \~663 MW avg) play a meaningful role in supply



