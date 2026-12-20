# Semiconductor Stock Return Prediction
Financial modelling and next-day stock return prediction for 10 semiconductor companies using Python, OLS, LASSO, Ridge and Post-LASSO regression.

## Project Overview

This project investigates the predictability of next-day stock returns for 10 publicly traded semiconductor companies using financial market data and company fundamentals.

The study applies econometric and regularised regression techniques to examine whether historical market information, technical indicators and firm-level characteristics provide useful predictive information about future stock returns.

The project was developed as part of the FIN4465 Big Data and Financial Modelling coursework.

## Research Objectives

- Construct a multi-company financial panel dataset combining daily market information and annual company fundamentals.
- Engineer financial predictors capturing momentum, volatility, trading activity, technical indicators and firm characteristics.
- Investigate relationships between financial predictors and next-day stock returns.
- Compare the predictive performance of alternative regression models.
- Evaluate whether the models outperform a simple zero-return benchmark.

## Dataset

The analysis covers 10 semiconductor companies:

AMD, AMAT, AVGO, INTC, KLAC, LRCX, MU, NVDA, QCOM and TXN.

**Data sources:**
- Yahoo Finance: daily stock-market data and NASDAQ Composite benchmark data.
- S&P Capital IQ Pro: annual company financial fundamentals.

The final panel dataset contains 14,755 observations and 75 columns, covering April 2020 to October 2026.

## Methodology

Four regression approaches were implemented:

1. **Ordinary Least Squares (OLS):** baseline linear regression model.
2. **LASSO Regression:** L1 regularisation for predictor selection and coefficient shrinkage.
3. **Ridge Regression:** L2 regularisation to reduce coefficient magnitude and address multicollinearity.
4. **Post-LASSO OLS:** OLS regression estimated using predictors selected by LASSO.

A chronological training and testing strategy was used to preserve the temporal ordering of financial observations and avoid random train-test splitting.

Model performance was evaluated using:

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- Out-of-Sample R-squared
- Comparison against a zero-return benchmark
- Block bootstrap inference for the LASSO versus benchmark comparison

## Key Findings

- LASSO achieved the lowest out-of-sample RMSE among the four regression models.
- LASSO retained two predictors: April and November monthly indicators.
- All four regression models produced negative out-of-sample R-squared values.
- LASSO's improvement over the zero-return benchmark was very small and not statistically significant.
- Overall, the findings indicate limited out-of-sample predictability of next-day semiconductor stock returns using the selected predictors and modelling approaches.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
semiconductor-stock-return-prediction/
│
├── README.md
├── analysis.ipynb
├── final_panel.csv
├── figures/
│   ├── fig1_correlation_matrix.png
│   ├── fig_2_return_distribution.png
│   ├── fig3_rolling_volatility.png
│   └── fig4_lasso_alpha_selection.png

## Conclusion

The project demonstrates the application of financial data preparation, feature engineering, econometric modelling and out-of-sample evaluation to a real-world financial prediction problem. Although the models showed limited predictive performance, the analysis highlights the challenges of forecasting short-term equity returns and the importance of rigorous model evaluation.
