# Assignment 7 - ARIMA Forecasting

This assignment uses monthly U.S. LNG export-volume data for South Korea, India, and China from January 2017 through December 2025.

## What I did

- Created an ARIMA model for each country using `auto.arima()`
- Explained the selected models
- Checked the residuals using `checkresiduals()`
- Forecasted the next five months
- Plotted the forecasts
- Displayed the accuracy measures for each model

## Files

- `Kathan_Patel_Assignment_7_ARIMA.Rmd` - R Markdown code and explanations
- `Kathan_Patel_Assignment_7_ARIMA.html` - knitted assignment
- `US_LNG_Export_Volumes_2017_2025.xlsx` - dataset used in the assignment

The RMD and Excel file should stay in the same folder when the RMD is knitted in RStudio.

## R packages

```r
library(readxl)
library(forecast)
```
