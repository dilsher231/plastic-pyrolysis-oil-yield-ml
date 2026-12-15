# Data-Driven Prediction of Liquid Oil Yield from Pyrolysis of Waste Plastics

**Machine Learning course project — Stages 1, 2 and 3**
Group: Dil Sher Ahmad (2023-CH-228) · Seerat Zafar (2023-CH-252)

🌐 **Live app (Stage 3):** https://plastic-pyrolysis-oil-yield.streamlit.app

## Stage 3 – Hosted web application

A Streamlit app with a scikit-learn backend, hosted on Streamlit Community Cloud. One main dashboard contains:

1. **Introduction and features:** the pyrolysis problem, a system-boundary diagram (feed, N₂ and catalyst in; oil, gas and char out) and the tool's capabilities.
2. **Process inputs with units:** feed composition (wt %), temperature (°C), heating rate (°C/min), particle size (mm), feed mass (g), catalyst and reactor type.
3. **Live prediction:** oil yield (wt %) from the tuned Gradient Boosting model, with an uncertainty range, kg of oil per tonne, a baseline-model comparison and applicability-domain warnings.
4. **Engineering analysis:** temperature sensitivity, polymer effect, operating-parameter sweeps, parity and residual plots, feature importance and limitations, each with a chemical-engineering interpretation.

| File | Role |
|---|---|
| `app.py` | Frontend (Streamlit dashboard) |
| `backend.py` | Backend: data loading, model training (Stage 2 hyper-parameters), prediction and sensitivity analysis |
| `data/pyrolysis_clean.csv` | Cleaned dataset from Stage 2 (263 experiments) |
| `requirements.txt` | Python dependencies |

Run locally: `pip install -r requirements.txt` then `streamlit run app.py`

## Problem

The project predicts the **liquid oil yield (wt % of feed)** from thermal and catalytic pyrolysis of waste plastics. This is a supervised **regression** task.

- **Inputs:**
  - feed composition: HDPE, LDPE, PP, PS, PVC, PET (wt %)
  - temperature, heating rate, particle size, feed mass
  - catalyst (yes/no) and reactor type
- **Data:** 315 experiments compiled from 36 published studies. After cleaning, 263 experiments from 33 studies remain.

## Stage 2 – ML pipeline

1. **Cleaning:** text entries are converted to numbers (ranges, "?", "±", "<0.1"), and reactor names are grouped into 6 classes.
2. **Missing values:** columns with more than 50 % missing are dropped; the rest are filled with the median plus a missing-indicator flag.
3. **Outliers:** runs that fail the mass balance (oil + gas + char outside 90–110 %) are removed. Real extreme operating conditions are kept.
4. **Features:** feed mass and particle size are log-transformed, inputs are standardised, and reactor type is one-hot encoded.
5. **Split:** 80/20, stratified on oil yield, with 5-fold cross-validation on the training set.
6. **Models:** Ridge (reference), default Random Forest (**baseline**), and tuned Random Forest and Gradient Boosting (RandomizedSearchCV).
7. **Evaluation:** R², RMSE and MAE, physical interpretation, and a leave-papers-out generalisation test.

## Results

| Model | Test R² | Test RMSE (wt %) | Test MAE (wt %) |
|---|---|---|---|
| Ridge regression (reference) | 0.42 | 15.3 | 11.1 |
| Random Forest, default (baseline) | 0.60 | 12.7 | 8.3 |
| Random Forest, tuned | 0.63 | 12.1 | 8.3 |
| **Gradient Boosting, tuned (selected)** | 0.60 | 12.6 | 8.8 |

The selected model has the lowest cross-validation error. Tuning lowered the CV RMSE from 13.7 to 13.0 wt % and reduced overfitting.

The model also reproduces known pyrolysis behaviour:
- PS gives the most oil (≈94 %) and PET the least.
- Oil yield falls above ≈700 °C because of secondary cracking into gas.

The parity plot, residuals, feature importance and temperature-sensitivity graphs are shown live in the app.
