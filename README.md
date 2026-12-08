# Can global uncertainty forecast gold returns? (2000–2024)

Does rising economic-policy or world uncertainty predict next month's gold return? This project tests that with **24 years of monthly data**, comparing econometric models (OLS with lags and sub-periods) against machine-learning regressors on a strict time-ordered train/test split.

![Gold price with GEPU and WUI uncertainty indices, 2000–2024](figures/gold-and-uncertainty.png)

## Question and data

| | |
|---|---|
| **Target** | Monthly log return of gold (USD/oz) |
| **Predictors** | Global Economic Policy Uncertainty (**GEPU**) and World Uncertainty Index (**WUI**), current and 1-month lagged |
| **Period** | Sep 2000 – Oct 2024, 290 monthly observations |
| **Sources** | Gold price from Yahoo Finance; GEPU and WUI from FRED (via `pandas-datareader`); Bloomberg Education |

## Approach

1. **Exploration:** price and index trends, crisis markers (2008, 2020), correlations, return distribution.
2. **Econometrics (statsmodels):** OLS of gold return on GEPU and WUI; a lagged specification; separate pre-2008 and post-2008 fits to test whether the relationship changed after the financial crisis; Ljung–Box residual diagnostics.
3. **Machine learning (scikit-learn):** Linear Regression, Support Vector Regression, Random Forest and Gradient Boosting, trained on 2000–2019 and tested on 2020–2024 **without shuffling**, so the model never sees the future.

## Results

**Uncertainty explains almost none of the month-to-month movement in gold returns.**

| Model (test set 2020–2024) | R² | RMSE | MAE |
|---|---:|---:|---:|
| Linear Regression | −0.01 | 0.0396 | 0.0331 |
| Support Vector Regression | −0.06 | 0.0404 | 0.0330 |
| Random Forest | −0.25 | 0.0439 | 0.0371 |
| Gradient Boosting | −0.60 | 0.0497 | 0.0437 |

- **In-sample OLS:** R² = 0.014; the model is not jointly significant (F-test p = 0.14). WUI has a small, borderline-significant negative coefficient (p ≈ 0.05); GEPU is not significant. Lagging the indices by a month weakens the fit further (R² = 0.010).
- **Out of sample:** every model has **negative R²**, meaning none beats simply predicting the average return. The more flexible the model, the worse it does: Gradient Boosting and Random Forest overfit noise in the training years.
- **Residuals** show no remaining autocorrelation (Ljung–Box p = 0.67 at lag 10), so the weak fit is not a model-specification problem: the signal just isn't there at a monthly horizon.
- **Sub-periods:** fitting pre- and post-2008 separately suggests gold became more sensitive to policy uncertainty after the financial crisis, but neither period gives a usable forecast.

![Actual vs predicted gold returns, 2020–2024](figures/actual-vs-predicted.png)

### What this means

Headline uncertainty indices are useful for **explaining** gold's long-run trend and crisis behaviour, but not for **forecasting** next month's return. A trading or hedging decision built on them would rely on noise. **Next steps:** test stronger drivers (real interest rates, the US dollar index, ETF flows) at a weekly horizon.

## Tech stack

Python · pandas · NumPy · statsmodels · scikit-learn · Matplotlib / seaborn · yfinance · pandas-datareader · Jupyter

## Run it

```bash
pip install -r requirements.txt
cd analysis
jupyter notebook forecasting_gold_returns.ipynb
```

## Files

```
analysis/
  forecasting_gold_returns.ipynb          full workflow: data → EDA → OLS → ML → diagnostics
  gold_uncertainty_dataset_monthly.csv    aligned monthly panel (gold, GEPU, WUI, return)
  gold_uncertainty_dataset_lagged.csv     same with 1-month lagged predictors
report/gold-returns-forecasting-report.pdf   written report
figures/                                   charts used above
```

*MSc FinTech with Business Analytics, University of Westminster: Predictive Analysis for Decision-Making (coursework 2, 2025).*
