# OKCupid Date-A-Scientist

This machine-learning portfolio project investigates whether health-related
OKCupid profile attributes can predict a user's relationship status.

## Research question

How accurately can attributes such as body type, diet, drinking, smoking,
and drug use predict relationship status?

## Results

The dataset is strongly imbalanced: more than 92% of users report being
single. A majority-class baseline achieved high overall accuracy but only
25% balanced accuracy.

Logistic regression improved balanced accuracy to approximately 35%, but
its low precision and macro F1-score showed that health-related attributes
alone cannot reliably predict relationship status. Logistic regression
performed better than the evaluated random forest, although neither model
was sufficiently reliable for practical prediction.

## Repository contents

- `date-a-scientist.ipynb` — complete analysis and model development
- `Date-A-Scientist-Presentation.pptx` — project presentation
- `DATE-A-SCIENTIST/` — exported presentation slides
- `*.jpg` — exploratory-analysis visualizations

## Dataset

The analysis uses `profiles.csv`, containing anonymized historical OKCupid
profile records.

The dataset is not stored directly in the Git repository because its size
exceeds GitHub's 100 MiB limit.

[Download profiles.csv from the latest GitHub release](https://github.com/MT-0606/DS_ML_Projects/releases/latest/download/profiles.csv)

After downloading, place the file in the repository root:

    DS_ML_Projects/
    ├── profiles.csv
    ├── date-a-scientist.ipynb
    └── ...

> Important: Before redistributing the dataset, verify that its original
> license and terms permit republication. The records represent real user
> profiles and should be used only for educational and research purposes.

## Running the project

1. Clone the repository.
2. Download `profiles.csv` using the link above.
3. Place it beside `date-a-scientist.ipynb`.
4. Install the notebook's Python dependencies.
5. Open and run the notebook in Jupyter.

## Methods

- Data cleaning and missing-value treatment
- Exploratory data analysis
- One-hot encoding
- Stratified train/test splitting
- Majority-class baseline
- Multiclass logistic regression
- Random forest classification
- Cross-validation and hyperparameter tuning
- Balanced accuracy, precision, recall, and F1 evaluation

## Conclusion

Health-related profile attributes alone are weak predictors of relationship
status. Future work could incorporate age, education, location, children,
sexual orientation, and natural-language features extracted from profile
essays.
