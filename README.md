# Stock-Market-Prediction-using-Time-Series-Analysis

This research project aims to forecast the short-term stock prices of Microsoft, Apple, and Amazon using one year of historical closing price data* (01-01-2024 to 30-04-2025). The study applies and compares multiple time series forecasting techniques to evaluate their effectiveness in modeling short-term stock price behavior.

 🎯 Objectives

* Forecast short-term stock prices of Microsoft, Apple, and Amazon.
* Apply different statistical and machine learning models to the same dataset.
* Evaluate model performance using RMSE, MAPE, and AIC.
* Identify the best-fitting model for stock market prediction.
* Provide data-driven insights for investors without relying on external factors such as macroeconomic news or events.

📂 Repository Structure

* ARIMA_model.ipynb→ Implementation of the ARIMA model for stock forecasting.
* exponential_code.ipynb → Exponential Smoothing & Moving Average approaches for trend forecasting.
* NNAR_model.ipynb → Neural Network AutoRegressive (NNAR) model for capturing non-linear dependencies.
* stock_data_complete.xlsx → Pre-processed dataset of Microsoft, Apple, and Amazon closing prices (01-01-2024 to 30-04-2025).

🔍 Forecasting Models Used

* 📈Moving Averages & Rolling Forecasts– baseline trend detection.
* 🔄Exponential Smoothing – smoothing trends and seasonality.
* 📊ARIMA (AutoRegressive Integrated Moving Average) – statistical time series forecasting.
* 🤖NNAR (Neural Network AutoRegressive) – machine learning-based approach for nonlinear patterns.
* 🧠LSTM (Long Short-Term Memory networks) – deep learning model designed for sequential data.

 📊 Evaluation Metrics

Each model is assessed independently using the following metrics:

* Root Mean Squared Error (RMSE) – measures prediction accuracy.
* Mean Absolute Percentage Error (MAPE) – evaluates relative forecast error.
* Akaike Information Criterion (AIC) – helps in model selection.

🚀 Outcome

The comparative analysis highlights which forecasting model best captures short-term stock price movements for Microsoft, Apple, and Amazon. The results are intended to support investors and analysts in making informed decisions based purely on historical patterns.

