# Stock Price Prediction using LSTM

- This project implements a **Long Short-Term Memory (LSTM)** model to predict stock prices based on historical stock data.  
- The LSTM architecture is chosen because it is well-suited for **time series forecasting** and can capture long-term dependencies.
- It’s built in Jupyter Notebook and includes data visualization and model evaluation.

# Features
- Fetch historical stock data using **Yahoo Finance (yfinance)**
- Preprocessing and scaling of stock prices
- Sliding window approach to create training sequences
- LSTM model built using **TensorFlow/Keras**
- Model evaluation using **RMSE**
- Visualization of actual vs predicted stock prices

# Tools Used
- Python
- Pandas, NumPy
- TensorFlow / Keras
- Scikit-learn
- Matplotlib
- Yahoo Finance API

## Model Performance
- **RMSE:** ~6.01  
- Visual comparison between predicted and actual stock prices:

![Stock Prediction Plot](example.png)

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/stock-price-prediction-lstm.git
   cd stock-price-prediction-lstm




