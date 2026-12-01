# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective

I compared ARIMA and Prophet forecasts of U.S. CPI and checked how ARIMA performed against a naive forecast.

## Methodology

- I downloaded monthly U.S. CPI (CPIAUCSL) from FRED from January 1990 through July 2026. I filled the missing October 2025 observation by interpolation and took the log of CPI.
- I held out the last 24 months, used `auto_arima` to select an ARIMA model on the training data, and fitted Prophet on the same data.
- I used the Ljung–Box test to check the ARIMA residuals at lags 6, 12, 18, and 24. I compared the two models’ forecasts using MASE.
- I wrote `expanding_mae()` to refit ARIMA before each test month and compare its one-month-ahead MAE with a forecast that uses the previous month’s value.
- For the Challenge, I applied the same forecasting approach to U.S. unemployment (UNRATE), first letting `auto_arima` choose the differencing order and then setting it to zero.

## Key Findings

- The selected CPI model was ARIMA(0, 1, 2) with an intercept and an AIC of −3821.21.
- The Ljung–Box p-values were 0.580278, 0.003352, 0.001321, and 0.002197 at lags 6, 12, 18, and 24, respectively. The results showed evidence of remaining autocorrelation by lag 12.
- For the 24-month CPI forecast, ARIMA had a MASE of 1.2564 and Prophet had a MASE of 1.9529.
- In the one-month-ahead comparison over the same 24 test months, ARIMA had an MAE of 0.00140 and the naive forecast had an MAE of 0.00283.
- For unemployment, ARIMA(0, 1, 0) without an intercept had the lowest MASE at 0.6643. ARIMA(2, 0, 1) with an intercept had a MASE of 4.0728, and Prophet had a MASE of 5.3815 in both runs.
