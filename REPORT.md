
# 📘 Time Forecasting Project — Final Report

## 1. Project Overview
This project focuses on building a time-series forecasting model using:
- NeuralProphet (with weekly, yearly seasonality)
- Two external nonlinear regressors:
  - price_shock (multiplicative spikes)
  - weather_index (nonlinear oscillation)
- Rolling-origin cross-validation
- Hyperparameter tuning
- 180-day future forecasting
- Baseline vs Optimized model comparison

---

## 2. Dataset Summary
- Date range: 2019-01-01 to 2021-12-31
- Frequency: Daily
- Duration: 3 years
- Components generated:
  - Trend
  - Weekly seasonality
  - Yearly seasonality
  - Gaussian noise
  - price_shock (event spikes)
  - weather_index (smooth seasonal regressor)

Dataset file: dataset_timeseries.csv

---

## 3. Baseline Model
Naive Forecast (last value carried forward).

Metrics (test set):
- RMSE: 8624.9593
- MAE: 3844.3533
- MAPE: 12.27%

---

## 4. Rolling-Origin Cross Validation
- Method: Expanding window CV
- Folds: 4
- Horizon: 90 days
- Prevents leakage and simulates real forecasting

CV results saved in cv_results.csv

---

## 5. Hyperparameter Tuning
Grid tested:
- learning_rate = [1.0, 0.5, 0.2]
- epochs = [50, 80, 120]

Best parameters:
- learning_rate: 1.0
- epochs: 50

---

## 6. Final Model
Final model used:
- Weekly + yearly seasonality
- Regressors: price_shock, weather_index
- Best hyperparameters
- Trained on full training dataset

---

## 7. 180-Day Forecast
Future values:
- price_shock = 1.0 constant
- weather_index = last year pattern repeated

Forecast file: forecast_results_180.csv

---

## 8. Final Comparison (Test Set)

| Model | RMSE | MAE | MAPE |
|------|------|------|------|
| Naive Baseline | 8624.959 | 3844.353 | 12.27% |
| Optimized NeuralProphet | 4689.184 | 3064.241 | 11.69% |

Comparison saved in model_comparison_metrics.csv

---

## 9. Project Specification
Original project spec image saved as:
project_spec.png
