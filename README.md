## Project Overview

This project investigates household electricity consumption using statistical forecasting, machine learning, and a time-series foundation model.

The objective is to forecast electricity demand for the next 24 hours and compare different forecasting methods using common evaluation metrics.

## Dataset

**Source:** [UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)

The dataset contains minute-level household electricity measurements collected between December 2006 and November 2010.

The target variable is `Global_active_power`, measured in kilowatts (kW). The data is resampled into hourly averages.

## Evaluation

The final 14 days (336 hours) are reserved for testing, using repeated 24-hour forecasts.

Models are compared using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and forecast bias.

### Selected Results

| Model | MAE | RMSE |
|---|---:|---:|
| Chronos | 0.4430 | 0.6518 |
| SARIMA | 0.4504 | 0.6469 |
| Random Forest | 0.4507 | 0.6382 |
| SARIMAX | 0.4524 | 0.6510 |
| Weekly Seasonal Naive | 0.5690 | 0.8275 |

Chronos achieved the lowest MAE, while Random Forest achieved the lowest RMSE.

## How to Run

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `24158060.ipynb`.
3. Select **Runtime → Run all**.
4. The notebook downloads the required dataset automatically.
5. Review the generated figures, forecasts, and evaluation results.

## Requirements

- Python 3
- NumPy
- Pandas
- Matplotlib
- SciPy
- Statsmodels
- Scikit-learn
- PyTorch
- Chronos Forecasting



UCI Machine Learning Repository: [Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)
