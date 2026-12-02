# Apple Stock Price Forecasting using LSTM

A Long Short-Term Memory (LSTM) model trained on about 8 years of AAPL daily closing prices to forecast the next day's close. This project uses Yahoo Finance API for data acquisition.

## 📊 Results
- Daily AAPL closing prices, 2016-01-04 to 2024-04-26 (2,093 trading days), 5-day lag windows
- Chronological 80/20 train/test split, prices scaled to [-1, 1]
- Default model: 3 LSTM layers, 64 units, dropout 0.3, Adam (lr 0.001), batch 64, 200 epochs
- Sensitivity study: each of six hyperparameters varied one at a time (15 trained configurations), scored by MSE, MAE and RMSE on scaled train and test data (shown as plots in the notebook)

## 🧰 Tools & Libraries
- Keras
- yfinance
- NumPy
- Matplotlib

## 🧠 Approach
- Time-series windowing of daily closing prices
- Normalization and supervised sequence transformation
- Sequential LSTM model with Dense output

## 🔍 Goals
- Report test error in dollars and add a directional-accuracy metric
- Compare with baseline methods (e.g., moving average)
