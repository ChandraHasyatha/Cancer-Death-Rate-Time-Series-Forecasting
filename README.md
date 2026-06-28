# Cancer Death Rate Forecasting using ARIMA (Box-Jenkins)

## Overview

This project applies the Box–Jenkins methodology to forecast annual cancer death rates using an ARIMA model.

## Dataset

- Dataset: Annual Cancer Death Rate
- Frequency: Yearly
- Type: Health Time Series

## Workflow

1. Import and preprocess data
2. Create a time series
3. Visualize the original series
4. Perform stationarity testing (ADF)
5. Apply differencing
6. Plot ACF and PACF
7. Build candidate ARIMA models
8. Compare models using AIC/BIC
9. Perform residual diagnostics
10. Forecast future values
11. Evaluate using MAE, RMSE, and MAPE

## Libraries

- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

## Best Model

**ARIMA(1,1,1)**

## Evaluation Metrics

 Metric Value
 MAE  6.62 
 RMSE  8.45 
 MAPE 2.68% 

## Project Structure


Cancer-Death-Rate-Time-Series-Forecasting
    -data
    -images
    -notebooks
    -README.md
    -requirements.txt


## Author

Chandra Hasyatha