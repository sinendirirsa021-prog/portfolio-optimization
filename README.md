# Portfolio Optimization and Forecasting

## Project Overview

This project analyzes historical financial market data for Tesla (TSLA), Vanguard Total Bond Market ETF (BND), and SPDR S&P 500 ETF (SPY). The objective is to explore the data, understand market behavior, and build a time series forecasting model that can be used as a foundation for portfolio optimization.

## Objectives

* Collect historical financial market data.
* Perform data cleaning and preprocessing.
* Conduct Exploratory Data Analysis (EDA).
* Calculate daily returns and rolling statistics.
* Analyze risk using Value at Risk (VaR) and the Sharpe Ratio.
* Test for stationarity using the Augmented Dickey-Fuller (ADF) test.
* Build and evaluate an ARIMA forecasting model.

## Dataset

Historical daily stock prices were downloaded using the `yfinance` Python library.

Assets included:

* Tesla (TSLA)
* Vanguard Total Bond Market ETF (BND)
* SPDR S&P 500 ETF (SPY)

Data covers the period from **2015-01-01** to **2026-07-01**.

## Project Structure

```text
portfolio-optimization/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── eda.ipynb
│   └── modeling.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Exploratory Data Analysis

The following analyses were completed:

* Data inspection
* Missing value handling
* Summary statistics
* Closing price visualization
* Daily return calculation
* Rolling mean and rolling volatility
* Outlier detection
* Stationarity testing using the ADF test

## Forecasting Model

An ARIMA model was developed for forecasting Tesla closing prices.

The best model selected using Auto ARIMA was:

**ARIMA(0,1,0)**

## Model Evaluation

The forecasting model achieved the following performance:

* Mean Absolute Error (MAE): **150.38**
* Root Mean Squared Error (RMSE): **176.51**
* Mean Absolute Percentage Error (MAPE): **40.87%**

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Statsmodels
* pmdarima
* yfinance
* Jupyter Notebook

## How to Run the Project

1. Clone the repository.
2. Create a virtual environment.
3. Install the required packages:

```bash
pip install -r requirements.txt
```

4. Run the notebooks in the following order:

* `eda.ipynb`
* `modeling.ipynb`

## Author

SINEN
