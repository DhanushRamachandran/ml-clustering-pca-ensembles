# Assignment 5 - Cluster-wise Regression from Scratch (German Credit)

## Objective
Implement **cluster-wise linear regression** (`clustreg`): jointly partition the observations into
*k* groups and fit a separate linear regression in each, so that heterogeneous sub-populations get
their own slopes. Apply it to predict **credit amount** in the German Credit data.

## Approach
- **Target:** `Amount`. **Predictors:** `Duration`, `InstallmentRatePercentage`, `ResidenceDuration`, `Age`, `NumberExistingCredits`, `NumberPeopleMaintenance`.
- 70/30 train/test split.
- **Algorithm (hard-EM style):**
  1. Randomly assign every observation to one of *k* clusters.
  2. Fit an OLS model per cluster.
  3. Re-assign each observation to the cluster whose model gives the smallest squared error.
  4. Repeat until assignments stop changing (max 20 iterations).
- Evaluated k = 1-4 with train/test R^2, plus an **elbow plot** of total SSE for k = 1-5.

## Results

| k | Train R^2 | Test R^2 |
|---|---|---|
| 1 (plain OLS) | 0.506 | 0.446 |
| 2 | 0.833 | 0.750 |
| 3 | 0.891 | 0.828 |
| 4 | 0.936 | 0.881 |

Moving from one global regression to two or three local regressions raises explained variance sharply,
which shows clear heterogeneity in how loan duration and other terms relate to credit amount. The SSE
elbow flattens after k = 3.

> **Caveat:** test-set predictions assign each test point to the cluster model with the lowest error
> *using its observed target* (the standard clustreg validation shortcut noted in the code). This makes
> test R^2 optimistic; a deployable model would first predict cluster membership with a classifier.

| R^2 vs. k | Elbow (SSE) |
|---|---|
| ![R2](figures/r2_vs_k.png) | ![Elbow](figures/elbow_sse.png) |

## How to run
```bash
jupyter notebook clusterwise_regression_german_credit.ipynb   # reads ../data/GermanCredit.csv
```
(Missing imports in the original first cell were added: `numpy`, `LinearRegression`, `r2_score`, `train_test_split`.)
