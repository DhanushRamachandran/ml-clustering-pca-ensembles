# Data

| File | Used by | Included? | Size | Description |
|---|---|---|---|---|
| `AmesHousing.csv` | Assignments 2, 3 | Yes | ~0.96 MB | Ames, Iowa residential sales 2006-2010 (De Cock, 2011). 2,930 rows x 82 columns (`SalePrice` + 79 house attributes + `Order`/`PID`). |
| `GermanCredit.csv` | Assignment 5 | Yes | ~0.14 MB | Statlog German Credit data in the dummy-coded layout of R `caret::GermanCredit`: 1,000 applicants x 62 columns (7 numeric fields, `Class` Good/Bad, one-hot categorical indicators). |
| `diabetes_data.csv` | Assignments 4, 6 | **No** (~16 MB) | ~16 MB | Cleaned version of the UCI *Diabetes 130-US Hospitals (1999-2008)* dataset (see below). |
| `processed/X_train.csv` ... `y_test.csv` | Assignment 6 | **No** (generated, ~24 MB) | | 70/30 train/test split written by the Assignment 4 notebook. |

## Obtaining the diabetes readmission data

1. Download *Diabetes 130-US Hospitals for Years 1999-2008* from the UCI Machine Learning Repository
   (https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008).
2. The version used here has **98,053 encounters x 44 columns**: the original 101,766 rows with
   `weight`, `payer_code`, `medical_specialty` (and a few other sparse fields) removed and rows with
   missing race/diagnosis dropped. Equivalent "cleaned" copies are available on Kaggle.
3. Save it as `data/diabetes_data.csv`.

Key columns: `encounter_id`, `patient_nbr`, demographics (`race`, `gender`, `age` band), admission
type/source/discharge IDs, utilisation counts (`time_in_hospital`, `num_lab_procedures`,
`num_medications`, `number_inpatient`, ...), ICD-9 codes `diag_1..3`, lab results (`max_glu_serum`,
`A1Cresult`), 23 diabetes-medication columns (`No`/`Down`/`Steady`/`Up`), `change`, `diabetesMed`
and the target `readmitted` (`NO`, `>30`, `<30`). Class balance: NO 52,338 / >30 34,649 / <30 11,066.

Running the Assignment 4 notebook writes `data/processed/{X,y}_{train,test}.csv`, which Assignment 6 reads.
