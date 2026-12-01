# Mortgage Rate Forecasting: Benchmarking AI Models and Lock-or-Wait Decisions

**Author:** Dyamond Bryant | CSI 4130/5130 Course Project

## Problem
Can machine-learning models forecast the 30-year mortgage rate better than the naive "no change" forecast, and does any improvement lower the rate a borrower pays when deciding when to lock? Evaluated with leakage-safe walk-forward validation at horizons of 1, 4 and 12 weeks, plus a lock-or-wait backtest. A negative result is an acceptable finding if it is tested rigorously.

## Key results
- At the 1-week horizon, gradient boosting cuts mean absolute error by about 22% versus the naive forecast (Diebold-Mariano p < 0.001). The advantage holds in the volatile 2022-onward period (25% reduction).
- At 4 and 12 weeks, neither the autoregression nor gradient boosting beats the naive forecast.
- In the lock-or-wait backtest (8-week window), model-guided decisions did not significantly change the rate paid versus locking immediately (GBM: +0.31 bps, 95% CI [-3.61, 4.63]). A hindsight oracle would save about 13.8 bps, so the models did not capture the available savings.

## Links
- Final report (PDF): [report/FINAL_REPORT.pdf](report/FINAL_REPORT.pdf)
- Presentation: https://docs.google.com/videos/d/1x6yUd-QZwCmSZAl4kNZ1SIMXQC7QO1XohDHeP5kREXw/play?usp=sharing


## How to run
1. Open `mortgage_forecasting.ipynb` in Google Colab (colab.research.google.com, then File, then Upload notebook).
2. Click Runtime, then Run all. The notebook downloads the data directly from FRED (no API key needed) and takes a few minutes on a CPU.
3. Outputs: `results_forecast_2015.csv`, `results_forecast_2022.csv`, `results_backtest.csv`, and figures in `figures/`.
4. Replay a historical lock-or-wait decision (demo) with `show_scenario("2022-06-02")` in the last section of the notebook.

## Method in brief
Data are aligned to weekly dates with release lags for monthly series (no lookahead). Models: naive, linear autoregression, and gradient boosting. Models are refit every 26 weeks using only data known at that time, and the notebook includes a test that checks for lookahead. Comparison uses MAE/RMSE relative to naive and the Diebold-Mariano test. The lock-or-wait backtest compares the average rate paid with locking immediately, with a moving-block bootstrap for confidence intervals.

## Repository structure
- `mortgage_forecasting.ipynb`: the full pipeline
- `results_*.csv`: result tables
- `figures/`: plots used in the report
- `report/`: final report (PDF)
- `requirements.txt`: Python dependencies

## Data (public; no proprietary or employer data)
FRED series:
- MORTGAGE30US: 30-Year Fixed Rate Mortgage Average (Freddie Mac), weekly
- DGS10: 10-Year Treasury Constant Maturity Rate, daily
- FEDFUNDS: Effective Federal Funds Rate, monthly
- CPIAUCSL: Consumer Price Index, monthly
- UNRATE: Unemployment Rate, monthly

## Citations and acknowledgments
- Freddie Mac, 30-Year Fixed Rate Mortgage Average in the United States [MORTGAGE30US], retrieved from FRED, Federal Reserve Bank of St. Louis, https://fred.stlouisfed.org/series/MORTGAGE30US. Also DGS10, FEDFUNDS, CPIAUCSL and UNRATE, retrieved from FRED.
- Libraries: pandas, NumPy, SciPy, scikit-learn, Matplotlib.
- Methods: Diebold and Mariano (1995); Harvey, Leybourne and Newbold (1997); Künsch (1989). The full reference list is in the report.

