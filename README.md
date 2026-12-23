# Restart with Practice

A 7-part practice notebook to revise Python and Machine Learning basics after a 4-month break.

## Contents

| Day | Topic | What is covered |
|---|---|---|
| 1 | Classification metrics | Accuracy, precision, recall, F1; Logistic Regression on the Breast Cancer dataset; threshold tuning |
| 2 | Pandas basics | DataFrame, missing values, filtering |
| 3 | Grouping and sorting | groupby, agg, sort_values |
| 4 | Visualization | Bar chart, histogram, scatter plot |
| 5 | Linear Regression | MAE, MSE, RMSE, prediction, extrapolation |
| 6 | K-Nearest Neighbors | Distance calculation, effect of K, confusion matrix |
| 7 | Mini project | Titanic survival prediction |

## Mini Project: Titanic Survival Prediction

**Goal:** Predict whether a passenger survived.

**Features used:** pclass, sex, age, fare

**Steps**
1. Checked the data (891 rows, 177 missing values in age)
2. Encoded sex (male = 0, female = 1)
3. Visualized survival rate by sex and class
4. Split data into 70% train and 30% test
5. Filled missing age with the training median
6. Trained a Logistic Regression model

**Results**

| Metric | Value |
|---|---|
| Accuracy | 79.5% |
| Baseline (predict all as not survived) | 58.6% |
| Recall (survived) | 71% |
| Precision (survived) | 77% |

**Conclusion**
- Female and first class passengers had a higher survival rate.
- The model is 20.9 percentage points better than the baseline.
- It is weaker at finding survivors: 32 of 111 were missed.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
jupyter notebook restart_with_practice.ipynb
```

## Author

Meet Tailor
