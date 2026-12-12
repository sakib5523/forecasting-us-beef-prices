# Forecasting U.S. Beef Prices: A LASSO vs. SVR Comparison (2014–2022)

## Project Overview

This project examines whether cattle supply and production-cost variables can forecast year-over-year changes in U.S. ground beef prices. The analysis compares a linear machine learning model (LASSO) with a nonlinear machine learning model (Support Vector Regression, or SVR) across multiple forecast horizons.

The study evaluates whether supply-side and cost-related indicators provide meaningful forecasting information beyond simple benchmark forecasts. A key goal is to determine whether the additional flexibility of SVR improves forecasting performance relative to LASSO.

---

## Dataset

The dataset contains 108 monthly observations covering January 2014 through December 2022.

Target Variable:

- Year-over-year % change in the retail price of ground beef

Predictors:

- Total cattle inventory
- Cattle on feed
- Commercial beef production
- Corn prices
- Diesel prices

Data Sources:

- Bureau of Labor Statistics (BLS)
- Federal Reserve Economic Data (FRED)
- USDA Economic Research Service (ERS)
- USDA National Agricultural Statistics Service (NASS)

Additional data from 2012–2013 were used only for lag construction and year-over-year calculations.

---

## Project Workflow

1. Collect and merge data from BLS, FRED, and USDA sources
2. Clean and inspect the dataset
3. Create year-over-year percentage changes
4. Generate lagged predictor variables (3-, 6-, and 12-month lags)
5. Conduct exploratory data analysis
6. Examine feature relationships and correlations
7. Standardize predictors using training data
8. Split data into:
   - Training set (2014–2020)
   - Test set (2021–2022)
9. Train LASSO models
10. Train SVR models
11. Evaluate against benchmark forecasts
12. Perform robustness checks
13. Compare forecasting accuracy across horizons

---

## Models Used

### Benchmark Models

- Persistence Forecast
- Training-Average Forecast

### Machine Learning Models

- LASSO Regression
- Support Vector Regression (SVR)

---

## Forecast Horizons

Models were evaluated at:

- 1 month ahead
- 3 months ahead
- 6 months ahead
- 12 months ahead

Each horizon uses only information available at the time the forecast would have been made.

---

## Evaluation Metrics

Forecast performance was evaluated using:

### Regression Metrics

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

Lower values indicate better forecasting performance.

---

## Key Results

- Persistence produced the most accurate forecasts at the 1- and 3-month horizons.
- SVR achieved the lowest RMSE at the 6- and 12-month horizons in the primary train-test split.
- LASSO did not outperform either benchmark at any forecast horizon.
- Total cattle inventory showed the strongest and most consistent relationship with future beef-price changes.
- Diesel prices showed some evidence of a positive relationship with future beef-price changes at longer horizons.
- Corn prices did not exhibit the expected positive relationship with beef prices.
- Robustness checks showed that SVR's long-horizon advantage weakened under alternative train-test splits and tuning specifications.

---

## Main Takeaways

- Cattle inventory was the strongest signal in the dataset.
- Simple benchmark forecasts remained difficult to beat.
- Supply and cost variables provided only modest forecasting improvements.
- Economically meaningful relationships do not always translate into large out-of-sample forecasting gains.

---

## Repository Contents

```text
README.md
Final_Paper.pdf
Presentation.pdf
Beef_LASSO_SVR_Horizons_v2.ipynb
data/
figures/
```

---

## Software

Python libraries used:

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
