# Credit Finance EDA & Risk Analysis

Exploratory data analysis of current and historical consumer-loan applications to identify patterns associated with payment difficulties and support more informed credit-risk review.

> **Scope:** This is a descriptive EDA case study, not a trained or validated credit-scoring model. The findings are exploratory and should not be used alone to approve or reject loan applicants.

## Business problem

Lenders balance two risks: declining applicants who may be able to repay (lost business opportunity) and approving applicants who may experience payment difficulties (potential credit loss). This project explores applicant profiles, loan attributes and previous application outcomes to surface patterns worth investigating during risk assessment.

## Project objectives

- Inspect current and historical application data and assess data quality.
- Review missing values, unusual values and outliers; document feature-screening decisions.
- Measure target imbalance and compare repayers with customers recorded as having payment difficulties.
- Perform categorical, numerical, univariate, bivariate and correlation analysis.
- Join previous application history to current applications and examine historical contract outcomes.
- Translate descriptive findings into cautious business observations for further validation.

## Dataset scope

| Dataset | Rows | Original columns |
|---|---:|---:|
| Current applications | 307,511 | 122 |
| Previous applications | 1,670,214 | 37 |

The notebook's inner join on customer ID produced **1,413,701 matched history rows** across 82 columns in the recorded workflow.

### Data files are not committed

The source CSVs contain applicant-level records and are large. They are not included in this public repository because redistribution rights have not been confirmed and the files exceed GitHub's regular per-file size limit. Obtain the datasets from the authorized project source and place these files in the repository root:

- `application_data.csv`
- `previous_application.csv`

Do not upload applicant-level data unless you have confirmed that you are permitted to redistribute it. The notebook includes checks and analysis code; it expects the source files at the paths above.

## Key findings from the analysis

- Current applications: **91.93%** had no recorded payment difficulty and **8.07%** were labelled with payment difficulty (approximately **11.39:1** class imbalance).
- Current application fields were screened from **122 to 46 analytical fields** using missingness and relevance checks in the recorded workflow.
- The merged current/history dataset contained **1,413,701 matched rows**.
- The observed payment-difficulty rate was **17.15%** for the low-skill labourer occupation segment in this dataset.
- Among matched rows with a previous **Refused** contract status, **88.00%** were in the no-payment-difficulty segment for the current target.
- Correlation patterns were compared separately for the repayer and payment-difficulty segments.

These figures are dataset-specific descriptive statistics, not causal findings or model performance measures. Segment sizes and class imbalance should be considered when interpreting rates.

## Workflow

1. Load and inspect the two application datasets.
2. Profile missingness, data types and distributions.
3. Screen high-missingness and low-relevance columns.
4. Impute selected fields where the analysis calls for it; inspect outliers and date-like fields.
5. Explore target imbalance and categorical/numerical segments.
6. Compare correlation matrices between the two target groups.
7. Join previous application history and analyze contract status against current repayment outcome.
8. Summarize insights and potential follow-up questions for risk review.

## Tools

- Python 3
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn

## Run locally

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/Credit_Finance_EDA.ipynb` after placing both CSV files in the repository root.

## Repository structure

```text
credit-finance-eda/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md
│   └── core_field_dictionary.csv
├── docs/
│   └── findings.md
└── notebooks/
    └── Credit_Finance_EDA.ipynb
```

## Responsible-use notes

- No predictive model was trained or validated in this project.
- Correlation does not imply causation.
- Small segments can produce unstable percentages; review denominators before drawing conclusions.
- Lending decisions require independent model validation, fairness assessment, explainability, privacy safeguards and regulatory review.
