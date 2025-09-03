# Inflation Prediction Model for Pakistan

This project implements a machine learning model to predict inflation in
Pakistan using historical economic data. The model uses a **Random
Forest Regressor** to forecast **Year-over-Year (YoY) inflation rates**
based on several economic indicators.

------------------------------------------------------------------------

## 📊 Project Overview

The goal of this project is to build a predictive model for Pakistan's
inflation using key economic indicators:

-   Oil prices (USD/Barrel)
-   Exchange rates (PKR/USD)
-   Interest rates
-   Money supply (M2 Billion)

The model is trained on historical data from **June 2016 to July 2025**
and evaluated on the most recent **12 months of data**.

------------------------------------------------------------------------

## 🏗️ Model Architecture

-   **Algorithm**: Random Forest Regressor
-   **Hyperparameters**:
    -   n_estimators: 300
    -   max_depth: 15
    -   min_samples_split: 5
    -   min_samples_leaf: 2
    -   random_state: 42

------------------------------------------------------------------------

## 📈 Results

The model achieved the following performance metrics:

-   **Mean Absolute Error (MAE):** 1.52%
-   **Root Mean Squared Error (RMSE):** 2.02%
-   **Error Percentage:** 37.6% (relative to average test inflation of
    4.0%)

------------------------------------------------------------------------

## 📁 Dataset

The dataset `pakistan_inflation_data.csv` contains **110 monthly
observations** with the following features:

-   Date (index)
-   Inflation_YoY (target variable)
-   Oil_Price_USD_Barrel
-   Exchange_Rate_PKR_USD
-   Interest_Rate
-   Money_Supply_M2_Billion

------------------------------------------------------------------------

## 🚀 How to Use

Ensure you have the required libraries installed:

``` bash
pip install pandas numpy matplotlib scikit-learn
```

Steps to run: 1. Place the `pakistan_inflation_data.csv` file in the
appropriate directory.\
2. Open and run the Jupyter notebook **InflationPrediction.ipynb** to: -
Load and preprocess the data\
- Train the Random Forest model\
- Generate predictions\
- Evaluate model performance\
- Visualize results

------------------------------------------------------------------------

## 📋 Key Features

-   Time-based train-test split (last 12 months for testing)\
-   Feature importance analysis\
-   Detailed performance metrics\
-   Visualization of actual vs predicted values\
-   Error analysis

------------------------------------------------------------------------

## 🔮 Future Improvements

-   Incorporate additional economic indicators\
-   Experiment with other machine learning algorithms\
-   Implement time series-specific models (ARIMA, LSTM)\
-   Add hyperparameter tuning\
-   Develop a deployment pipeline for real-time predictions

------------------------------------------------------------------------

## 📝 Note

The model shows good predictive capability but has higher error rates in
periods of significant economic change. Future iterations should focus
on improving prediction accuracy during volatile economic periods.
