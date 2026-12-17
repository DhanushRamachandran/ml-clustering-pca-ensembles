# Assignment 4 - Hospital Readmission: Linear, Tree and Boosting Classifiers


## Objective
Predict whether a diabetic inpatient is **readmitted** (any readmission, `<30` or `>30` days) from the
*Diabetes 130-US Hospitals* encounter data, compare linear classifiers with tree-based ensembles,
and reflect on how much generative-AI assistance helps (or hurts) the workflow.

## Approach
**Preprocessing (Python notebook)**
- Ordinal encoding for lab results (`max_glu_serum`, `A1Cresult`) and the 23 medication columns (`No < Down < Steady < Up`); binary flags for `change`, `diabetesMed`.
- ICD-9 codes `diag_1..3` grouped into 9 clinical categories (circulatory, respiratory, digestive, diabetes, injury, musculoskeletal, neoplasms, ...).
- One-hot encoding of age band, gender, race, admission type/source and discharge disposition -> 90 features; 70/30 split (29,416 test encounters). The split is saved for reuse in Assignment 6.

**Models**
1. *Linear:* Logistic Regression, LDA, Linear SVM (5,000-row subsample); an optimised logistic model using **RFE** (10 features). The R version uses `glm` + `stepAIC`.
2. *Trees / ensembles:* Random Forest (50/100/200 trees, depth 20), Gradient Boosting (learning rate 0.1/0.2/0.5).
3. *Boosting libraries:* XGBoost, LightGBM and CatBoost tuned with 3-fold `GridSearchCV`.
4. *Gen-AI comparison:* an "AI-only" pipeline vs. an expert-prompted pipeline, with commentary on where domain knowledge was needed.

## Results (test set, n = 29,416)

| Model | Train acc. | Test acc. | Recall (readmitted) |
|---|---|---|---|
| Logistic Regression | - | 0.630 | 0.49 |
| LDA | - | 0.627 | 0.48 |
| Linear SVM (5k sample) | - | 0.615 | 0.42 |
| Logistic + RFE (10 features) | - | 0.621 | 0.44 |
| Random Forest (200 trees) | 0.827 | 0.636 | 0.51 |
| Gradient Boosting (lr = 0.5) | 0.658 | 0.637 | - |
| XGBoost (tuned) | 0.646 | 0.636 | 0.51 |
| LightGBM (tuned) | 0.671 | 0.637 | 0.54 |
| **CatBoost (tuned)** | 0.662 | **0.640** | 0.52 |

**Takeaways**
- All models plateau around **63-64% accuracy**: the available administrative features carry limited signal for readmission.
- Random Forest overfits heavily (train-test gap ~0.19), while boosted models generalise far better (gap 0.01-0.03).
- Linear models favour specificity over sensitivity: they miss about half of the readmitted patients.
- The AI-only pipeline failed outright (NaNs passed to LDA). Expert prompting with explicit encoding, validation and bias-variance requirements was needed to get a sound workflow.

| Logistic Regression | Random Forest |
|---|---|
| ![LR](figures/cm_logistic_regression.png) | ![RF](figures/cm_random_forest.png) |

> The single-decision-tree depth sweep was interrupted in the saved run and has no outputs. The R Markdown
> file has no rendered output in this repository; its library list was completed (`MASS`, `e1071`) and its
> data path made relative.

## How to run
```bash
# 1. Place the dataset at ../data/diabetes_data.csv (see ../data/README.md)
jupyter notebook readmission_classification.ipynb
# R part
Rscript -e "rmarkdown::render('readmission_linear_models.Rmd')"
```
R packages: `dplyr`, `readr`, `tidyverse`, `janitor`, `ggplot2`, `caret`, `poLCA`, `MASS`, `e1071`, `rmarkdown`.
