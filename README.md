# 📈 Time Series Learning Path

A comprehensive beginner-to-advanced time series forecasting course using the **Online Retail II** dataset.

## 🗂️ Notebooks

| # | Notebook | Level | Topics |
|---|----------|-------|--------|
| 00 | [Theory Overview](notebooks/00_theory_overview.ipynb) | Reference | Complete conceptual foundations, formulas, flowcharts |
| 01 | [Quickstart](notebooks/01_time_series_quickstart.ipynb) | Beginner | Data prep, decomposition, stationarity |
| 02 | [ARIMA](notebooks/02_arima_fundamentals.ipynb) | Beginner | AR, MA, differencing, ACF/PACF |
| 03 | [SARIMA](notebooks/03_sarima_seasonal.ipynb) | Intermediate | Seasonal components (P,D,Q,s) |
| 04 | [SARIMAX](notebooks/04_sarimax_exogenous.ipynb) | Intermediate | Exogenous variables, holidays |
| 05 | [Auto-ARIMA](notebooks/05_auto_arima_optimization.ipynb) | Intermediate | pmdarima, grid search, CV |
| 06 | [Prophet](notebooks/06_prophet_neuralprophet.ipynb) | Intermediate | Facebook Prophet, Neural Prophet |
| 07 | [ML Models](notebooks/07_ml_models_xgboost.ipynb) | Intermediate | XGBoost, LightGBM, feature engineering |
| 08 | [LSTM](notebooks/08_lstm_deep_learning.ipynb) | Advanced | PyTorch, RNN, sequences |
| 09 | [TimeGPT](notebooks/09_timegpt_transformers.ipynb) | Advanced | Foundation models, transformers |
| 10 | [Optimization](notebooks/10_hyperparameter_optimization.ipynb) | Advanced | Optuna, Bayesian optimization |

## 📊 Dataset

**Online Retail II** (UCI ML Repository)
- ~1M transactions from UK gift retailer
- Dec 2009 - Dec 2011
- Columns: Invoice, StockCode, Description, Quantity, InvoiceDate, Price, CustomerID, Country

## 🚀 Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Start Jupyter
jupyter notebook notebooks/01_time_series_quickstart.ipynb
```

## 📦 Key Libraries

| Category | Libraries |
|----------|-----------|
| **Core** | pandas, numpy, matplotlib, seaborn |
| **Classical** | statsmodels, pmdarima |
| **ML** | scikit-learn, xgboost, lightgbm |
| **Deep Learning** | pytorch, tensorflow |
| **Prophet** | prophet, neuralprophet |
| **Optimization** | optuna |
| **TimeGPT** | nixtla |

## 📚 Learning Path

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CONCEPTUAL FLOW                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  📖 THEORY (00)                                                         │
│  ──────────────  All concepts, formulas, decision flowcharts           │
│       │                                                                 │
│       ▼                                                                 │
│  📊 FOUNDATIONS (01)                                                    │
│  ──────────────────  Data → Time Series → Stationarity                 │
│       │                                                                 │
│       ▼                                                                 │
│  📈 CLASSICAL (02-05)                                                   │
│  ────────────────────────────────────────────                          │
│  ARIMA → SARIMA → SARIMAX → Auto-ARIMA                                 │
│  (Linear) (Seasonal) (External) (Automated)                            │
│       │                                                                 │
│       ▼                                                                 │
│  🔮 MODERN (06-07)                                                      │
│  ─────────────────────────────                                         │
│  Prophet → XGBoost/LightGBM                                            │
│  (Decomposition) (Feature Engineering)                                 │
│       │                                                                 │
│       ▼                                                                 │
│  🧠 DEEP LEARNING (08-09)                                               │
│  ──────────────────────────                                            │
│  LSTM → Transformers → TimeGPT                                         │
│  (Sequences) (Attention) (Foundation)                                  │
│       │                                                                 │
│       ▼                                                                 │
│  ⚙️ OPTIMIZATION (10)                                                   │
│  ─────────────────────  Optuna, Bayesian Search                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 🎯 What You'll Build

- Time series from raw transactions
- Forecast models (statistical & ML & DL)
- Feature engineering pipelines
- Hyperparameter optimization
- Model comparison framework

---

Created with ❤️ for time series learning
