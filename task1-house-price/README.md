# Task 1: House Price Prediction

Status: Completed

## Objective
Predict the median house value of an area in California from 8 features.

## Dataset
California Housing, loaded with scikit-learn (20,640 rows, no missing values).

## Approach
1. Explored the data with charts
2. Split the data 80/20 (random_state=42)
3. Capped outliers and scaled features using the training data only
4. Compared three models and saved the best one

## Results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 0.498 | 0.680 | 0.647 |
| Random Forest (selected) | 0.329 | 0.507 | 0.804 |
| Gradient Boosting | 0.370 | 0.539 | 0.778 |

MAE and RMSE are in units of 100,000 USD.

## How to Run
1. Install the libraries: `pip install -r requirements.txt`
2. Open `house_price_prediction.ipynb` in JupyterLab
3. Click Kernel, then Restart Kernel and Run All Cells

## What I Learned
- I checked for missing data before preparing it, and found none.
- We cannot train a model on all the data. Some must be kept aside to test how well it performs.
- Capping limits very large outliers so they have less influence.
- Random Forest performed best, with the highest R² and lowest errors, likely because it captures patterns that are not straight lines.