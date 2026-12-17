# Assignment 6 - Boosting, Random Forest and a Majority-Vote Ensemble


## Objective
Extend the readmission study from Assignment 4 with additional learners (KNN, Naive Bayes, Gradient
Boosting, Random Forest), build a **hard-voting ensemble**, and judge whether combining models beats the
best single model. Also compare "Gen-AI only" prompts with data-science-informed prompts.

## Approach
- Re-uses the exact train/test split produced in Assignment 4 (`../data/processed/`).
- Six base models: Logistic Regression, LDA, KNN (k = 5), Gaussian Naive Bayes, Gradient Boosting (200 trees), Random Forest (300 trees).
- **Ensemble:** row-wise majority vote (mode) of the six predictions, on both train and test.
- Accuracy, precision and recall for the readmitted class.

## Results (test set)

| Model | Test accuracy |
|---|---|
| Logistic Regression | 0.6251 |
| LDA | 0.6273 |
| KNN (k = 5) | 0.5647 |
| Naive Bayes | 0.5037 |
| **Gradient Boosting** | **0.6361** |
| Random Forest | 0.6346 |
| **Majority-vote ensemble** | 0.6337 |

Ensemble: train accuracy 0.6923 vs. test 0.6337; precision (readmitted) **0.644**, recall **0.489**.

**Interpretation.** Boosting is the strongest single model. The ensemble matches it without beating it:
majority voting filters out weak learners like Naive Bayes (close to chance) but cannot add signal the
features do not contain. Its moderate recall means that half of the readmissions are still missed, so a
clinical deployment would need a lower decision threshold or a stricter voting rule.

> The notebook's narrative cell quotes slightly different accuracies from an earlier run (e.g. 63.31% for
> Boosting); the table above uses the outputs stored in the notebook.

## How to run
```bash
# Run ../assignment-04-readmission-classification first to create ../data/processed/*.csv
jupyter notebook ensemble_readmission.ipynb
```
