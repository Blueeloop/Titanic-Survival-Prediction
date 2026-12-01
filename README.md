# Titanic Survival Prediction

## Current status

This repository is an initial scaffold only. `README.md` and `requirement.txt` are empty, and no data, notebook or model code is committed yet.

## Data source

Download `train.csv` and `test.csv` from the [Kaggle Titanic competition](https://www.kaggle.com/c/titanic/data) and place them under `data/raw/`. Do not commit the downloaded files.

## Getting started

Fill `requirement.txt` with the core dependencies, then install them:

```bash
pip install -r requirement.txt
```

The filename is singular (`requirement.txt`), matching the existing file.

## Planned structure

The next PRs will add:

- `data/raw/` for the Kaggle files, ignored by Git.
- `notebooks/eda.ipynb` for exploration.
- `src/train.py` for model training.
- `reports/` for validation accuracy and a confusion matrix.

This structure is planned, not delivered.
