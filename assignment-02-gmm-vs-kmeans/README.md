# Assignment 2 - Gaussian Mixture Models vs. K-Means (Ames Housing)

## Objective
Segment Ames, Iowa homes into interpretable market segments with a **Gaussian Mixture Model (GMM)**,
choose the number of mixture components with information criteria, and compare the result with
**K-Means** on the same standardised features.

## Approach
- **Features (6):** `Gr Liv Area`, `Total Bsmt SF`, `Year Built`, `Full Bath`, `Garage Cars`, `Overall Qual`;
  rows with missing values dropped, then `StandardScaler` (so year built and bathroom counts are on the same scale).
- **GMM:** `sklearn.mixture.GaussianMixture` for K = 3, 4, 5 with `n_init=50`, compared on **BIC / AIC**.
- **Model choice:** K = 4 chosen for interpretability (BIC keeps decreasing with K, so the criterion alone does not give a clear elbow).
- **K-Means:** `KMeans(n_clusters=4, n_init=100)` on the same scaled matrix; cluster centres inverse-transformed for comparison.

## Results

| K | BIC | AIC |
|---|---|---|
| 3 | 4,158.88 | 3,662.37 |
| 4 | -8,052.65 | -8,716.66 |
| 5 | -14,047.28 | -14,878.79 |

GMM (K = 4) component means, original units:

| Segment | Gr Liv Area | Total Bsmt SF | Year Built | Full Bath | Garage Cars | Overall Qual |
|---|---|---|---|---|---|---|
| 0 - mid-size 1980s homes | 1,659 | 1,100 | 1987 | 2.0 | 2.0 | 6.6 |
| 1 - older, smaller homes | 1,173 | 889 | 1954 | 1.0 | 1.4 | 5.3 |
| 2 - large 1970s homes | 2,044 | 1,146 | 1972 | 2.1 | 2.0 | 6.7 |
| 3 - new, high-quality homes | 1,801 | 1,787 | 2005 | 2.0 | 3.0 | 8.2 |

The segments separate cleanly by **age and quality**: a post-2000 premium segment (3-car garages,
quality ~8.2) versus a 1950s entry-level segment (one full bath, quality ~5.3).

> Note: the K-Means comparison cell was not executed in the saved notebook. In this copy, a column-list
> bug in that cell (`features` with 5 names vs. 6 cluster dimensions) was corrected to `gmm_features` so it runs.

## How to run
```bash
pip install -r ../requirements.txt
jupyter notebook gmm_vs_kmeans_ames_housing.ipynb   # reads ../data/AmesHousing.csv
```
