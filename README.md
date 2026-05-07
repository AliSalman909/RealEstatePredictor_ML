# Real Estate Price Prediction

This project is a complete machine learning notebook for predicting real estate prices using regression models. It includes data loading, exploratory data analysis, data cleaning, preprocessing, model training, evaluation, prediction, and model interpretation.

## Project Overview

The goal of this project is to predict house or real estate prices based on property-related features such as house age, distance to transportation, number of convenience stores, location, transaction date, and other available dataset columns.

The notebook is designed to run in Google Colab and supports both CSV and Excel datasets.

## Features

- Upload CSV or Excel dataset in Google Colab
- Basic dataset inspection
- Missing value handling
- Duplicate detection
- Column name cleaning
- Automatic target column detection
- Descriptive statistics
- Distribution plots
- Boxplots and outlier detection
- Outlier capping using IQR
- Correlation analysis
- Scatterplots against target price
- Hypothesis testing
- Feature engineering from transaction date
- Train-test split
- Numeric and categorical preprocessing
- Multiple regression models
- Model evaluation using MAE, MSE, RMSE, and R² Score
- Best model selection
- Test data predictions
- Residual analysis
- Feature importance and coefficient interpretation
- Export predictions to CSV

## Models Used

The notebook trains and compares the following models:

- Linear Regression
- Ridge Regression
- Random Forest Regressor
- Gradient Boosting Regressor

The best model is selected automatically based on the lowest RMSE value.

## Evaluation Metrics

The models are evaluated using:

- **MAE**: Mean Absolute Error
- **MSE**: Mean Squared Error
- **RMSE**: Root Mean Squared Error
- **R² Score**: Measures how much variation in price is explained by the model

## Output

The notebook generates:

- EDA charts
- Model evaluation results
- Actual vs predicted price plot
- Residual plots
- Feature importance or coefficients
- A CSV file containing actual prices, predicted prices, and prediction errors

Output file:

```text
real_estate_predictions.csv
