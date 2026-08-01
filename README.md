# Stock Price Forecasting using ARIMA

Simple time series project where I tried to forecast stock prices using only
past price data.

## What I used
- Stock: BHEL (BHEL.NS)
- Data: last 3 years, daily closing price (pulled using yfinance)
- Tools: Python, statsmodels, pandas, matplotlib (done in Google Colab)

## What I did
1. Checked if the price data was stationary using the ADF test
2. Since it wasn't, I took the first difference to make it stationary
3. Compared different ARIMA(p,1,q) models using AIC and BIC to pick the best one
4. Fit the model and checked the residuals (Ljung-Box test, Jarque-Bera test)
5. Forecasted the last 30 days and compared it to what actually happened
6. Compared the model's error (RMSE) to a naive baseline (just guessing "tomorrow = today")

## Results
- ADF test on raw price: p-value = 0.799 → non-stationary
- ADF test after differencing: p-value ≈ 0 → stationary
- Best model by BIC: ARIMA(0,1,0) — basically a random walk
- Used ARIMA(1,1,0) as the working model, but its AR(1) coefficient
  (0.0081) was not statistically significant (p = 0.793)
- Forecast RMSE: 26.37
- Naive baseline RMSE: 26.35

## Conclusion
The model didn't really beat the naive "tomorrow = today" guess. This makes
sense — it lines up with the idea that stock prices already reflect all
known information (Efficient Market Hypothesis), so past prices alone don't
give you much of an edge in predicting future prices.

This project wasn't about getting a perfect forecast — it was about doing
the process correctly (checking stationarity, picking the model properly,
validating it) and reporting the result honestly, even when it's a "no
strong pattern" result.

## How to run
Open the notebook in Google Colab and run the cells top to bottom. First
cell installs the required libraries.
