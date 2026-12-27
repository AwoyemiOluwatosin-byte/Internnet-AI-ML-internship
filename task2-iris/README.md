# Task 2: Iris Flower Classification

Status: Completed

## Objective
Predict the species of an iris flower (setosa, versicolor or virginica) from four measurements.

## Dataset
Iris, from scikit-learn: 150 flowers, 50 of each species, no missing values.

## Results

| Model | Test accuracy | Cross-validation accuracy |
|---|---|---|
| K-Nearest Neighbours | 0.933 | 0.967 |
| Decision Tree | 0.933 | Below 0.967 |
| SVM (before tuning) | 0.967 | 0.967 |
| SVM (tuned, final) | 0.933 | 0.975 |

## Why I Chose SVM
SVM and KNN tied in cross-validation, with the same mean and standard deviation. I chose SVM because it got the most test flowers correct before tuning (29 of 30). After tuning (linear kernel, C = 0.1), it got 28 of 30.

## How to Run
1. Install the libraries: `pip install -r requirements.txt`
2. Open `iris_classification.ipynb` in JupyterLab
3. Click Kernel, then Restart Kernel and Run All Cells

## What I Learned
- Stratifying the split keeps the same mix of species in the training and test sets.
- Cross-validation tests a model on several splits, which is more reliable than one small test set.
- Tuning improved the cross-validation score but did not improve test accuracy.