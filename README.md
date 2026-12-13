# Machine Learning Methods in Mixed-Frequency Data Models

Code and data for a master's thesis. The thesis nowcasts quarterly US real GDP growth from monthly FRED-MD indicators. Ridge regression, random forest and gradient boosting are compared with an AR(2) benchmark and U-MIDAS. Monthly predictors enter the models either blocked (one column per month of the quarter) or averaged.

## Data

- GDP growth: 100 · Δlog(GDPC1) from FRED-QD, quarter on quarter
- Predictors: FRED-MD (McCracken & Ng, 2016), 115 monthly series after removing 11 series
- Vintage 2026-03 for both datasets, sample 1959Q2–2025Q4

The original CSV files are in `data/00_original_dataset/`.

## How to run

Python 3.13.

```
pip install -r requirements.txt
```

Run the notebooks from the `notebooks/` folder in this order. Each one reads the files saved by the previous one.

1. `01_get_dataset.ipynb` – transformations, alignment of monthly and quarterly data
2. `02_feature_selection.ipynb` – train/test split (train 1959Q2–2012Q2, test 2012Q3–2025Q4), predictor selection by correlation, LASSO and elastic net on the training set
3. `03_modelling.ipynb` – blocking and averaging, hyperparameter tuning by time-series CV, pseudo out-of-sample nowcasts (expanding and rolling window), RMSE, MAE, Diebold–Mariano tests vs AR(2)
4. `04_results.ipynb` – tables and figures used in the thesis

Random forest and gradient boosting use `random_state = 42`.

## Structure

```
data/
  00_original_dataset/        FRED-MD and FRED-QD, vintage 2026-03
  01_get_dataset/             transformed data, GDP growth
  02_feature_selection/       selected predictors, train/test split
  03_modelling/               model inputs, CV results, nowcasts, metrics, DM tests
figures/                      figures (PNG)
notebooks/
  01_get_dataset.ipynb        data transformations, GDP growth
  02_feature_selection.ipynb  train/test split, predictor selection
  03_modelling.ipynb          models, CV, nowcasts, metrics, DM tests
  04_results.ipynb            tables and figures for the thesis
tables/                       LaTeX tables
```

Some outputs are not used in the thesis: `tables/tab_cv.tex`, `figures/obr_dulezitost.png` and `figures/obr_ar_rezidua.png`.

## Note

The data are revised data from one vintage. All three months of the quarter are treated as known, so the evaluation is pseudo real-time, not real-time.
