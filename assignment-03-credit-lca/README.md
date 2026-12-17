# Assignment 3 (Part 1) - Credit Customer Segmentation with Latent Class Analysis

## Objective
Segment the 1,000 applicants in the German Credit data into behavioural groups with **Latent Class
Analysis (LCA)**, choose the number of classes with AIC, and test whether the segments hold up on a
holdout sample.

## Approach
1. Selected 7 binary indicators covering wealth (checking status, savings), stability (employment over 7 years, home ownership), intent (business or education loan) and reliability (critical credit history).
2. Fitted `poLCA` models with **2 to 5 classes**, using 10 random starts each to avoid local optima.
3. Chose the class count with the lowest **AIC**.
4. **Holdout test:** 70/30 split, with the training class profiles used as starting values on the test sample.

## Results

| Classes | AIC |
|---|---|
| 2 | 7204.3 |
| 3 | 7187.9 |
| **4** | **7171.4** |
| 5 | 7173.0 |

| Persona | Share | Main traits |
|---|---|---|
| Established Homeowners | 44.5% | High home ownership and job tenure |
| Unbanked Students | 28.6% | No checking account, education loans |
| Risky Entrepreneurs | 13.8% | Critical credit history, business loans |
| Vulnerable Borrowers | 13.2% | Low savings, critical credit history |

![Four-class LCA profiles](figures/lca_4_class_profiles.png)

> **Caveat:** stability is only moderate. Class shares were 10.1 / 12.6 / 33.1 / 44.2% in training and
> 24.3 / 6.9 / 40.5 / 28.3% in the holdout sample, and the AIC gap between 4 and 5 classes is small (1.6).
> Read the personas as a useful description of the sample, not as fixed customer types.

## How to run
```bash
Rscript -e "rmarkdown::render('credit_customer_lca.Rmd')"
```
The data loads from the `caret` package, so no download is needed. R packages: `dplyr`, `readr`,
`tidyverse`, `janitor`, `ggplot2`, `caret`, `poLCA`, `rmarkdown`.

(The `.Rmd` was rebuilt from the saved HTML report. The code is unchanged and the results above are from that report.)

The second part of this assignment, PCA on housing data, is in [`../assignment-03-pca`](../assignment-03-pca/).
