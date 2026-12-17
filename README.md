# Clustering, PCA and Ensemble Learning

Coursework from **Machine Learning I** (Quarter 2) of the **M.S. in Applied Data Science, University of Chicago**.
The assignments move from unsupervised learning (mixture models, latent class analysis, PCA, cluster-wise regression) to
supervised classification on a real clinical dataset (hospital readmission), ending with ensembles.
Several assignments also include a structured comparison of **Gen-AI-assisted vs. expert-driven** modelling workflows.

## Assignments

| # | Topic | Techniques | Dataset | Key result |
|---|---|---|---|---|
| [2](assignment-02-gmm-vs-kmeans/) | Housing market segmentation | Gaussian Mixture Models, BIC/AIC model selection, K-Means | Ames Housing | 4 interpretable segments, from 1950s entry-level homes to post-2000 premium homes |
| [3a](assignment-03-credit-lca/) | Credit customer segmentation | Latent Class Analysis (`poLCA`), AIC model selection, 70/30 holdout test | German Credit | 4 borrower personas (lowest AIC); moderate holdout stability |
| [3b](assignment-03-pca/) | Dimensionality reduction | PCA, scree and loading plots, orthogonality checks, holdout reconstruction | Ames Housing | PC1 (size factor) explains ~21%; ~15 PCs for 80%; 5-PC holdout R^2 = 0.45 |
| [4](assignment-04-readmission-classification/) | Hospital readmission prediction | Logistic regression, LDA, linear SVM, RFE / stepAIC, Random Forest, Gradient Boosting, XGBoost, LightGBM, CatBoost, GridSearchCV | Diabetes 130-US Hospitals | Best test accuracy 0.640 (CatBoost); boosting generalises far better than RF |
| [5](assignment-05-clusterwise-regression/) | Cluster-wise regression from scratch | Custom `clustreg` (alternating OLS fits + re-assignment), elbow analysis | German Credit | Train R^2 rises from 0.51 (k = 1) to 0.94 (k = 4) |
| [6](assignment-06-ensemble-boosting-vs-random-forest/) | Ensembles | KNN, Naive Bayes, Gradient Boosting, Random Forest, hard-voting ensemble | Diabetes 130-US Hospitals | Boosting 0.636; ensemble 0.634 (precision 0.64, recall 0.49) |

> Assignment 1 is not included: only an exported HTML of it survives, not the source notebook.

## Repository structure
```
ml-clustering-pca-ensembles/
|-- README.md
|-- requirements.txt
|-- .gitignore
|-- data/
|   |-- README.md                      # dataset descriptions + download steps
|   |-- AmesHousing.csv                # included (~0.96 MB)
|   `-- GermanCredit.csv               # included (~0.14 MB)
|-- assignment-02-gmm-vs-kmeans/
|   |-- README.md
|   `-- gmm_vs_kmeans_ames_housing.ipynb
|-- assignment-03-credit-lca/
|   |-- README.md
|   |-- credit_customer_lca.Rmd            # R: latent class analysis
|   `-- figures/
|-- assignment-03-pca/
|   |-- README.md
|   |-- pca_ames_housing.ipynb
|   `-- figures/
|-- assignment-04-readmission-classification/
|   |-- README.md
|   |-- readmission_classification.ipynb   # Python: linear, tree, boosting models
|   |-- readmission_linear_models.Rmd      # R: glm / LDA / SVM / stepAIC
|   `-- figures/
|-- assignment-05-clusterwise-regression/
|   |-- README.md
|   |-- clusterwise_regression_german_credit.ipynb
|   `-- figures/
`-- assignment-06-ensemble-boosting-vs-random-forest/
    |-- README.md
    `-- ensemble_readmission.ipynb
```

## Data

| Dataset | Assignments | In repo? | Size / shape | Source |
|---|---|---|---|---|
| **Ames Housing** | 2, 3b | Yes | 2,930 sales x 82 columns, 0.96 MB | De Cock (2011), *Journal of Statistics Education*; also on Kaggle |
| **German Credit** (Statlog) | 3a, 5 | Yes | 1,000 applicants x 62 columns (dummy-coded, as in R `caret::GermanCredit`), 0.14 MB | UCI Machine Learning Repository |
| **Diabetes 130-US Hospitals (1999-2008)** | 4, 6 | **No** (~16 MB) | 98,053 encounters x 44 columns (cleaned version); target `readmitted` = NO / >30 / <30 | UCI ML Repository, dataset 296 |
| Train/test split of the diabetes data | 6 | **No** (generated, ~24 MB) | 68,637 / 29,416 rows x 90 features | Written by the Assignment 4 notebook |

Download instructions and the full schema are in [`data/README.md`](data/README.md). Large files are listed in `.gitignore`.

## Setup
```bash
git clone https://github.com/DhanushRamachandran/ml-clustering-pca-ensembles.git
cd ml-clustering-pca-ensembles
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
Notebooks read data through relative paths (`../data/...`), so launch Jupyter from the repository root or the assignment folder.
For the R Markdown files, install the R packages listed in the Assignment 3a and Assignment 4 READMEs.

## Tech stack
Python (pandas, NumPy, scikit-learn, XGBoost, LightGBM, CatBoost, matplotlib, seaborn), R (caret, poLCA, MASS, e1071, tidyverse), Jupyter, R Markdown.

## Acknowledgements
Course: *Machine Learning I*, M.S. in Applied Data Science, University of Chicago. Assignment prompts belong
to the course and are summarised here rather than reproduced. Datasets belong to their original authors (De Cock; UCI Machine Learning Repository / Strack et al., 2014).
