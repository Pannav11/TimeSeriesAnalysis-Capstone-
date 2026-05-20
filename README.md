# Time Series Analysis Capstone 2026
**Consulting & Analytics Club, IIT Guwahati × StockGro**

> Data-Driven Stock Analysis using Time Series Models on StockGro

---

## Project Overview

This capstone applies time series forecasting to select and allocate a **₹10,00,000 virtual portfolio** on StockGro, using NSE historical data from Jan 2021 – Dec 2025.

## Stock Universe

| Stock | Company | Sector |
|-------|---------|--------|
| RELIANCE.NS | Reliance Industries | Energy |
| HDFCBANK.NS | HDFC Bank | Banking |
| TCS.NS | Tata Consultancy Services | IT |
| SUNPHARMA.NS | Sun Pharmaceutical | Pharma |
| MARUTI.NS | Maruti Suzuki | Auto |

## Models Used

- **ARIMA** — AIC/BIC grid search tuning, walk-forward validation
- **Facebook Prophet** — multiplicative seasonality, yearly + weekly components
- **Ensemble** — average of ARIMA + Prophet for improved directional accuracy

## Tasks Completed

| Task | Description |
|------|-------------|
| Task 1 | Stock universe selection with rolling volatility & sector rationale |
| Task 2 | Data preprocessing — forward fill, ADF stationarity test, MinMax scaling, train/test split |
| Task 3 | ARIMA + Prophet forecasting; 5-day ahead predictions; MAPE, RMSE, DirAcc evaluation |
| Task 4 | Log returns, GARCH/rolling-std volatility, STL decomposition |
| Task 5 | Portfolio construction — Strategy A (Forecast-Guided) + Strategy B (Volatility-Aware) blend |
| Task 6 | Comparative model evaluation table + discussion |
| Task 7 | StockGro virtual trading execution (fill in trades placed) |
| Task 8 | Predicted vs actual comparison table + reflection |

## Setup & Run

```bash
pip install yfinance prophet arch statsmodels scikit-learn matplotlib seaborn pandas numpy
jupyter notebook TSA_Capstone_2026.ipynb
```

> **Python 3.8+** required. All cells run top-to-bottom.

## After Trading (Task 8)

In the notebook, fill in your actual StockGro closing prices:

```python
actual_prices_day1 = { 'RELIANCE': <price>, 'HDFCBANK': <price>, ... }
actual_prices_day2 = { 'RELIANCE': <price>, 'HDFCBANK': <price>, ... }
```

Then re-run Task 8 cells to generate the prediction vs actual comparison table.

## Output Figures

| File | Description |
|------|-------------|
| `closing_prices.png` | Historical closing prices |
| `rolling_volatility_selection.png` | Stock selection volatility rationale |
| `forecast_comparison.png` | ARIMA vs Prophet test forecasts |
| `stl_decomposition.png` | Trend/seasonality/residual decomposition |
| `portfolio_allocation.png` | Allocation pie + sector bar chart |
| `correlation_heatmap.png` | Return correlation matrix |
| `model_comparison.png` | MAPE / RMSE / DirAcc comparison |

## Dataset

- **Source:** Yahoo Finance via `yfinance`
- **Period:** 2021-01-01 to 2025-12-31
- **Interval:** Daily (1d)
- **Train set:** Jan 2021 – Jun 2025
- **Test set:** Jul 2025 – Dec 2025

---

*Submitted for TSA Capstone 2026 — Team C&A, IIT Guwahati*
