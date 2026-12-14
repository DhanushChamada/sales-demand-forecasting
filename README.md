# Sales & Demand Forecasting for Businesses

## Project Overview
This project focuses on analyzing historical retail sales data and developing a Machine Learning model to predict daily sales.

The project uses the Kaggle Store Sales – Time Series Forecasting dataset.

## Objectives
- Analyze historical sales data.
- Perform Exploratory Data Analysis (EDA).
- Identify sales trends and patterns.
- Engineer time-based and historical sales features.
- Build a Random Forest Regression model.
- Evaluate and compare model performance.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Machine Learning Algorithm
Random Forest Regression.

Two models were developed:
1. Baseline model using calendar features.
2. Improved model using calendar and historical sales features.

## Model Performance

| Metric | Baseline Model | Improved Model |
|---|---:|---:|
| MAE | 99,063.32 | 82,703.98 |
| RMSE | 137,530.19 | 129,864.25 |
| R² Score | 0.449283 | 0.508966 |

The improved model achieved a lower MAE and RMSE and a higher R² score.

## Important Features
- lag_7
- lag_1
- rolling_mean_7
- day_of_week
- day
- lag_30
- month
- year

The most important feature was lag_7, with an importance score of approximately 61.51%.

## Dataset
Source: [Kaggle – Store Sales Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting)

## Project Scope
The model forecasts aggregate daily sales across stores and product families. It is an educational baseline and requires further validation for multi-day forecasting and real-world deployment.

## Author
Dhanush Chamada

## Conclusion
This project provided practical experience in data preprocessing, exploratory data analysis, feature engineering, machine learning, and model evaluation using Python.
