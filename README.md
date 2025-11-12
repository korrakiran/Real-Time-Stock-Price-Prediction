# 📈 Real-Time Stock Price Prediction using LSTM

This project builds a **real-time stock price prediction system** using historical data from Yahoo Finance and a **Long Short-Term Memory (LSTM)** neural network.  
It demonstrates time-series forecasting, live data fetching, and visualization in **Google Colab**.

---

## 🧠 Project Overview

The goal is to predict the **next closing price** of a stock based on its recent historical prices.  
The project:
- Collects live stock data using the `yfinance` API.
- Performs **exploratory data analysis (EDA)**.
- Builds features like **moving averages, RSI, and lag values**.
- Trains an **LSTM model** to learn temporal dependencies.
- Generates **real-time predictions** using the latest stock data.

---

## 🧩 Tech Stack

- **Python**
- **Google Colab**
- **Libraries:**
  - `pandas`, `numpy`, `matplotlib`
  - `yfinance`
  - `ta` (Technical Analysis indicators)
  - `tensorflow / keras`
  - `scikit-learn`

---

## 🚀 Workflow

### 1. Data Collection
Fetches historical OHLCV (Open, High, Low, Close, Volume) data using `yfinance`.

```python
import yfinance as yf
data = yf.download('AAPL', start='2018-01-01', end='2025-11-01')
