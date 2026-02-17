# Electricity Price Forecasting

Time series forecasting project for electricity price prediction using machine learning models, hyperparameter optimization, and MLflow experiment tracking.

## Overview

This project implements electricity price forecasting using advanced machine learning techniques. It uses historical electricity price data from the AutoGluon dataset to train, optimize, and evaluate predictive models — with full experiment tracking via MLflow.

## Features

- **Multiple ML Models**: XGBoost and LightGBM regressors for time series forecasting
- **Hyperparameter Optimization**: Automated Bayesian tuning using Hyperopt
- **Time Series Cross-Validation**: Proper time series split to prevent data leakage
- **Experiment Tracking**: MLflow integration for tracking experiments, metrics, and model versioning
- **Model Registry**: Production-ready model registration via MLflow
- **Visualization**: Comprehensive plots comparing model predictions against actual values

## Technologies Used

| Category | Tools |
|---|---|
| ML Models | XGBoost, LightGBM |
| Optimization | Hyperopt |
| MLOps | MLflow |
| Data | Pandas, scikit-learn |
| Visualization | Matplotlib |
| Language | Python |

## Dataset

The project uses the electricity price dataset from AutoGluon:

- **Source**: `https://autogluon.s3.amazonaws.com/datasets/timeseries/electricity_price/train.parquet`
- **Region**: Germany (DE)

| Feature | Description |
|---|---|
| `id` | Region identifier |
| `timestamp` | Time of observation |
| `target` | Electricity price (target variable) |
| `Amprion Load Forecast` | Load forecast data from Amprion TSO |
| `PV+Wind Forecast` | Photovoltaic and wind generation forecast |

## Installation

1. Clone the repository:
```bash
git clone https://github.com/NaoufalBgit/amazon-electricity-price-forecasting.git
cd amazon-electricity-price-forecasting
```

2. Install required dependencies:
```bash
pip install pandas matplotlib mlflow hyperopt xgboost lightgbm scikit-learn
```

## Usage

Open and run the Jupyter notebook:
```bash
jupyter notebook amazon.ipynb
```

The notebook covers the following steps:

1. Data loading and exploration
2. Data preprocessing and feature engineering
3. Model training with Bayesian hyperparameter optimization
4. Model evaluation using time series cross-validation
5. Experiment and model registration with MLflow
6. Predictions and visualization

## Project Structure

```
amazon-electricity-price-forecasting/
├── amazon.ipynb         # Main Jupyter notebook with the complete pipeline
├── .gitignore           # Git ignore configuration
└── README.md            # Project documentation
```

## Model Evaluation

Both models are evaluated using standard regression metrics:

- **RMSE** – Root Mean Squared Error
- **MAE** – Mean Absolute Error
- **R²** – Coefficient of determination

## MLflow Tracking

The project uses MLflow for full experiment lifecycle management:

- Logging hyperparameters and evaluation metrics
- Model versioning across experiment runs
- Model registry with production stage tracking
- Experiment comparison across runs

To launch the MLflow UI:
```bash
mlflow ui
```
Then open `http://localhost:5000` in your browser.

## Author

**Naoufal Benamar** –  [LinkedIn](https://www.linkedin.com/in/naoufal-benamar-97217b1a4/)
