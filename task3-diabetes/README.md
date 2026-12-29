# Task 3: Diabetes Prediction

Status: Completed

## Objective
Predict whether a patient is likely to have diabetes from 8 diagnostic measurements. **This is not a medical diagnosis.**

## Dataset
Pima Indians Diabetes: 768 records, 34.9% with diabetes.

## Approach
Impossible zeros were treated as missing, filled with the median and scaled. Class weights handled the imbalance.

## Results (cross-validation)

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression (selected) | 0.635 | 0.701 | 0.665 | 0.842 |
| Random Forest | 0.629 | 0.715 | 0.668 | 0.821 |
| Gradient Boosting | 0.601 | 0.631 | 0.615 | 0.794 |

**Test set:** recall 0.704, precision 0.603, ROC-AUC 0.813.

## How to Run
1. Install the libraries: `pip install -r requirements.txt`
2. Keep `diabetes.csv` in this folder
3. Open `diabetes_prediction.ipynb` and click Kernel, then Restart Kernel and Run All Cells

## What I Learned
- A zero can hide missing data.
- Accuracy alone is misleading when classes are imbalanced, so recall matters.
- Tuning does not always improve results.