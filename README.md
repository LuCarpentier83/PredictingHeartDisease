# Predicting Heart Disease

Code for the Kaggle competition [Playground Series S6E2](https://www.kaggle.com/competitions/playground-series-s6e2).

## Data

Download the competition files into `data/` (not tracked by Git):

```
kaggle competitions download -c playground-series-s6e2 -p data
```

## Notebooks

- `01_problem_and_metric.ipynb` — the problem and the metric (ROC AUC)
- `02_data_exploration.ipynb` — data exploration
- `03_validation.ipynb` — honest validation (holdout, cross-validation, out-of-fold predictions)
- `04_logistic_regression.ipynb` — logistic regression baseline
- `05_decision_tree_by_hand.ipynb` — a decision tree built by hand
- `submission_logistic_regression.ipynb` — Kaggle submission of the logistic regression baseline
