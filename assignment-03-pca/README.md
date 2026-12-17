# Assignment 3 - Principal Component Analysis (Ames Housing)


## Objective
Reduce the 35 numeric attributes of the Ames Housing data with **PCA**, interpret the leading
components, verify the orthogonality properties of PCA, and check how well a low-dimensional
representation generalises to held-out data.

## Approach
1. Selected 35 numeric house attributes (areas, room counts, quality/condition scores, years, porch/pool areas, sale month/year).
2. Median imputation (`SimpleImputer`) + standardisation, then full `PCA()`.
3. **Scree plot** with an 80% cumulative-variance threshold; **loading plots** for PC1 vs PC2 ... PC5.
4. Verified orthogonality: `loadings @ loadings.T` = identity and the score covariance matrix is diagonal.
5. **Holdout test:** fit a 5-component PCA on an 80% training split, project the 20% test split, reconstruct it and compute the variance accounted for (R^2).

## Results
- Score variances (eigenvalues) of the first three PCs: **7.19, 3.16, 2.44** out of 35 standardised variables,
  so PC1 explains ~21% of the variance, about twice as much as any later component.
- About **15 components** are needed to reach 80% cumulative variance: the numeric features are diverse rather than highly collinear.
- PC1 is a **size / living-space** factor (living area, bathrooms, bedrooms, second-floor area).
- Loadings are orthonormal and scores uncorrelated (verified numerically).
- A 5-component model fitted on the training split reproduces the test data with **R^2 = 0.4523**.

| Scree plot | PC1 vs PC2 loadings |
|---|---|
| ![Scree](figures/scree_plot.png) | ![Loadings](figures/loadings_pc1_vs_pc2.png) |

## How to run
```bash
jupyter notebook pca_ames_housing.ipynb   # reads ../data/AmesHousing.csv
```
