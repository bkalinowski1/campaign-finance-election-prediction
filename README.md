# Predicting Election Outcomes from Campaign Contribution Patterns

Predicts a candidate's win ratio using real U.S. federal campaign finance data — contributor
sector, geography, and contributor type — comparing four model families to identify which
best captures the relationship between *where money comes from* and *who wins*. The same
approach (mapping funding/spend patterns to an outcome) generalizes directly to competitive
intelligence, marketing-spend attribution, and revenue-signal modeling.

## What this shows
- Cleaned and encoded a real-world, high-cardinality categorical dataset (sector, city,
  state, contributor type) for modeling, including building a consistent train/test label
  mapping to avoid leakage.
- Trained and compared **Random Forest, XGBoost, Extra Trees, and KNN** regressors, evaluating
  which algorithm generalized best on held-out data — a practical model-selection exercise
  rather than a single default choice.
- Produced a final scored submission as part of a class-wide Kaggle competition.

## Repo structure
```
notebook.ipynb            # data cleaning, encoding, model training & comparison
model_outputs/             # predictions from each model family, for side-by-side comparison
```

## Tech stack
Python, Pandas, scikit-learn, XGBoost

## Running it
```bash
pip install pandas scikit-learn xgboost jupyter
jupyter notebook notebook.ipynb
```

## Note on data
Raw campaign contribution and election data (~50MB) is omitted from this repo to keep it
lightweight. The dataset is the "Campaign Contributions and Elections in the US" Kaggle
dataset; `notebook.ipynb` documents the exact loading and preprocessing steps.

---
*Originally developed for a graduate statistical learning course (University of Rochester,
DSCC 265) as a class Kaggle competition entry.*
