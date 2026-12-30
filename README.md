# Clinic Operations Performance and Predictive Analysis

This repository contains five runnable Jupyter notebooks for an end-to-end analysis of the Kaggle Medical Appointment No-Shows dataset.

> The source data is healthcare appointment data, not CNH manufacturing, warranty, service, or telematics data. The project demonstrates transferable analytical methods.

## Notebooks (run in this order)

1. `01_eda.ipynb` — data profiling, quality checks, cleaning policy, feature engineering, descriptive analysis; exports `data/processed/appointments_clean.csv`.
2. `02_hypothesis_testing.ipynb` — chi-square, Mann–Whitney, two-proportion test, adjusted logistic regression and multiple-testing correction.
3. `03_ml_pipeline.ipynb` — leakage-aware preprocessing, chronological train/validation/test split, model comparison, threshold selection; exports model and test predictions.
4. `04_model_evaluation.ipynb` — frozen test-set metrics, confusion matrix, ROC/PR, calibration and error analysis.
5. `05_visualization_and_reporting.ipynb` — executive KPIs, monthly trend, Pareto and segment visuals; exports figures and reporting tables.

## Setup

1. Download `KaggleV2-May-2016.csv` from [Kaggle](https://www.kaggle.com/datasets/joniarroba/noshowappointments).
2. Put it at `data/raw/KaggleV2-May-2016.csv`.
3. Create an environment and install dependencies:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Run notebooks from the repository root, in the order above. Each notebook also attempts to resolve the repository root when launched from `notebooks/`.

## Important methodological choices

- Target is mapped explicitly: `Yes` = no-show (1), `No` = attended (0).
- Dates are parsed consistently; waiting days use normalized calendar dates.
- Negative waiting periods and invalid ages are reported and excluded from the primary analysis rather than silently ignored.
- Patient and appointment IDs are not model features.
- The ML split is chronological to simulate predicting later appointments.
- The baseline model assumes SMS receipt status is known at scoring time. Remove `sms_received` if the intended prediction happens at booking time.
- SMS comparisons are observational and do not establish causal impact.
- Test metrics are evaluated only after model and threshold selection on training/validation data.

## Outputs

- `data/processed/appointments_clean.csv`
- `artifacts/best_model.joblib`
- `artifacts/model_metadata.json`
- `artifacts/test_predictions.csv`
- `reports/executive_kpis.csv`
- `reports/*.csv`
- `reports/figures/*.png`

## Dataset attribution

Joni Hoppen, Medical Appointment No-Shows dataset, Kaggle:
https://www.kaggle.com/datasets/joniarroba/noshowappointments
