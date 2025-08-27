# Stock Portfolio Prediction

- Developed an end-to-end Python pipeline to predict next-day 1-day 95% VaR for an equal-weighted stock portfolio using:
  yfinance, pandas, numpy, scikit-learn, XGBoost, and matplotlib.
- Engineered risk-focused features (EWMA volatility, realized volatility over 21/63-day windows, skewness, kurtosis, 5/20-day momentum, and average pairwise correlation) to          capture volatility clustering and tail behavior.
- Trained gradient-boosted tree models with time-series cross-validation and per-fold hyperparameter selection; used out-of-fold predictions for robust model assessment.
- Achieved cross-validated performance: 
  RMSE = 0.0050, MAE = 0.0025, R² = 0.742 (predicting next-day VaR), and 
  calibrated risk: observed breach 4.2% vs expected 5% (coverage ratio 0.843).
- Validated and interpreted the model using VaR backtesting (breach frequency / coverage) and feature-importance plots to explain key drivers of portfolio risk.

