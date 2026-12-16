# Rossmann Store 1: Six-Week Sales Forecasting Pipeline

A reproducible time-series pipeline that forecasts daily sales six weeks (42 days) ahead for a Rossmann drugstore, and measures how much better it is than simple "guessing" baselines.

## Background

Rossmann is a European drugstore chain with 3,000+ stores. The full dataset covers 1,115 of them, with daily sales, customer counts, promotion flags and holiday indicators over roughly two and a half years.

Store managers currently forecast their own sales up to six weeks ahead, and those forecasts drive staffing rotas and stock orders. Too low means empty shelves; too high means idle staff. Because each manager forecasts separately, accuracy varies. The chain wants a consistent method it can apply across stores, plus a measure of its gain over guessing.

This notebook is a proof of concept on **Store 1 only**.

## Repository contents

| File | Description |
|---|---|
| `Rossmann_Store1_TimeSeries_Pipeline.ipynb` | Full executable pipeline |
| `Rossman_store.csv` | Input data (not included; place in the working directory) |

## Requirements

- Python 3.9+
- `pandas`, `numpy`, `matplotlib`, `statsmodels`

```bash
pip install pandas numpy matplotlib statsmodels jupyter
```

## How to run

1. Put `Rossman_store.csv` next to the notebook (or edit `DATA_PATH` in the data-prep cell).
2. Launch `jupyter notebook` and run all cells top to bottom.

## Pipeline

1. **Data prep**: filter to Store 1, build a complete daily index (2013-01-01 to 2015-07-31, 942 days). Closed days (161) are kept as true zeros, never imputed.
2. **Explore and decompose**: additive decomposition (weekly and annual). Additive is used because multiplicative models break on zero sales. The weekly cycle dominates.
3. **Split and baselines**: last 42 days held out (2015-06-20 to 2015-07-31). Baselines: naive, seasonal naive (repeat last week), MA(7), drift.
4. **Stationarity and identification**: ADF tests on raw and differenced series, ACF/PACF plots, leading to the candidate SARIMA(1,1,1)(1,1,1,7).
5. **Model and validation**: fit SARIMA on the same hold-out, check residuals, and run a rolling-origin back-test (3 origins, 42-day horizon).
6. **Recommendation**: compare against the best baseline.

## Metrics

- **MAE** and **RMSE** over all days in the hold-out.
- **MAPE (open days)**: computed only where the store was open and sales were above zero.

## Baseline results (42-day hold-out)

| Model | MAE | RMSE | MAPE (open) |
|---|---|---|---|
| Naive (last value) | 1150.6 | 1734.6 | 14.3% |
| **Seasonal naive (w=7)** | **581.4** | **725.8** | 16.2% |
| MA(7) | 1150.1 | 1686.2 | 14.5% |
| Drift | 1136.1 | 1754.8 | 13.9% |

Seasonal naive is the best baseline by MAE and RMSE, roughly halving the error of the other baselines. It has a higher open-day MAPE because it repeats last week's zeros and shapes, which hurts on days where the pattern shifts.

## Findings and recommendation

- Closed days are true zeros and should be kept, not imputed.
- Weekly seasonality dominates, so seasonal naive is already a strong, almost free baseline.
- The notebook's written conclusion is that SARIMA improves on it only modestly (about 3% on this hold-out), so the recommended default is **seasonal naive**: transparent, cheap and hard to beat consistently.
- Invest in SARIMA or richer models only after measuring the lift across many stores and confirming it covers the cost of building and maintaining the pipeline.

Note: the SARIMA scores and back-test figures are printed when the notebook runs but are not saved in the file, so rerun it to see them.

## Limitations and next steps

- Single store, single hold-out window; results may not generalise.
- Promotions, holidays and customer counts are not used as predictors. A SARIMAX or gradient-boosting model with these regressors is the natural extension.
- Scale the same pipeline across all 1,115 stores and compare aggregate error against the managers' own forecasts.
