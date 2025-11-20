# projecttime_forecasting


# 📘 **Time Forecasting Project (2019–2021)**

### NeuralProphet • Cross-Validation • External Regressors • Hyperparameter Tuning • 180-Day Forecast

This project implements an end-to-end time-series forecasting pipeline using **NeuralProphet** with custom nonlinear external regressors. It is built according to the official university project specifications and includes dataset generation, baseline modeling, cross-validation, hyperparameter optimization, and future forecasting.

---

## 🚀 **Project Features**

### ✔ **Synthetic 3-Year Time Series (2019–2021)**

Generated using:

* Trend
* Weekly seasonality
* Yearly seasonality
* Gaussian noise
* **Non-linear external regressors**:

  * `price_shock` → multiplicative spike events
  * `weather_index` → smooth nonlinear oscillation

Dataset saved as:
📁 `dataset_timeseries.csv`

---

## 🔧 **Models Implemented**

### **1️⃣ Baseline Model — Naive Forecast**

Predicts future values using the last observed value.
Used for performance comparison.

### **2️⃣ Advanced Model — NeuralProphet**

Enabled components:

* Weekly seasonality
* Yearly seasonality
* External regressors
* Hyperparameter tuning
* Rolling-origin cross-validation

---

## 🔁 **Rolling-Origin Cross Validation (Expanding Window)**

Performed to evaluate model generalization:

* **Folds:** 4
* **Horizon:** 90 days per fold
* **Metrics:** RMSE, MAE, MAPE

Results saved in:
📁 `cv_results.csv`

---

## 🔍 **Hyperparameter Tuning**

Tested combinations:

| Learning Rate | Epochs |
| ------------- | ------ |
| 1.0           | 50     |
| 0.5           | 80     |
| 0.2           | 120    |

Best parameters selected based on lowest CV RMSE.

---

## 📈 **Final 180-Day Forecast**

The best model was retrained on full data and used to predict:

➡ **180 future days**

Future regressors:

* `price_shock = 1.0` constant
* `weather_index` repeated from last annual cycle

Forecast saved in:
📁 `forecast_results_180.csv`

---

## 📊 **Performance Comparison (Test Set)**

| Model                   | RMSE                  | MAE     | MAPE     |
| ----------------------- | --------------------- | ------- | -------- |
| Naive Baseline          | (value from your run) | (value) | (value)% |
| Optimized NeuralProphet | (value)               | (value) | (value)% |

Comparison file:
📁 `model_comparison_metrics.csv`

---

## 📝 **Full Detailed Report**

A professional academic-style report including:

* Methodology
* Dataset creation
* Cross-validation strategy
* Hyperparameter tuning results
* Forecast explanation
* Final evaluation

Report file:
📁 `REPORT.md`

---

## 📂 **Project Structure**

```
Time_forecastingProject/
│
├── dataset_timeseries.csv
├── cv_results.csv
├── forecast_results_180.csv
├── model_comparison_metrics.csv
├── REPORT.md
├── project_spec.png
└── README.md
```

---

## 🛠 **Technologies Used**

* Python
* NeuralProphet
* NumPy / Pandas
* Matplotlib
* Google Colab

---

## ✅ **How to Run**

1. Open the Colab notebook
2. Run Cell 1 → Install dependencies
3. Run Cells 2–13 in order
4. Download zipped project folder

---

## 🎯 **Project Completion Status**

✔ 3-year dataset
✔ External regressors
✔ Baseline model
✔ NeuralProphet model
✔ Cross-validation
✔ Hyperparameter tuning
✔ 180-day forecast
✔ Evaluation metrics
✔ README
✔ REPORT


👉 **“dude upgrade README”**
