# House Price Prediction with Regression

This project predicts house sale prices using the House Prices Kaggle dataset.

The goal is to build a regression model that estimates sale price from housing features and compare a simple linear model with a stronger tree-based model.

## Business Problem

House price prediction is useful for real estate platforms, buyers, sellers, and analysts. A model can help estimate the expected selling price based on property characteristics.

In this project, I focused on:

- understanding the housing data,
- handling missing values,
- selecting numerical features,
- comparing regression models,
- evaluating performance with R2 score and RMSE.

## Dataset

Source: [House Prices - Advanced Regression Techniques on Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

The dataset is not included in this repository because it should be downloaded directly from Kaggle.

Main file used:

- `train.csv`

## Workflow

1. Load the dataset.
2. Check the first rows, shape, and missing values.
3. Select numeric columns for a clean baseline.
4. Fill missing values with median values.
5. Separate features and target.
6. Train a `LinearRegression` model.
7. Train a `RandomForestRegressor` model.
8. Compare model results with R2 score and RMSE.

## Model

The final model uses:

- `RandomForestRegressor`
- numeric housing features
- median missing value handling

## Results

The random forest model improved the result compared with the linear regression baseline.

| Model | R2 Score | RMSE |
|---|---:|---:|
| Linear Regression | 0.82 | 36837 |
| Random Forest Regressor | 0.89 | 29624 |

## Key Takeaway

The random forest model performed better because house prices are affected by non-linear relationships between many property features.

## What I Learned

This project helped me understand how to build a clean regression workflow from EDA to model evaluation. I also saw why comparing a simple baseline model with a stronger model is useful.

## Files

- `house-price-prediction-regression.ipynb` - full notebook
- `README.md` - project summary
- `requirements.txt` - required Python libraries

## Tools

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Possible Improvements

- Add categorical feature processing.
- Try log transformation on sale price.
- Compare more regression models.
- Create a simple price prediction app.
