::: {align="center"}
# 🌍 Global Stock Intelligence Platform

### Explore global markets. Analyze stock performance. Discover market trends.

An interactive global stock analytics dashboard built with **Python,
Streamlit, Pandas, and Plotly**. Explore stocks across 20 countries,
compare market performance, and turn historical market data into
meaningful insights.

[🚀 Live
Demo](https://global-stock-intelligence-platform-h8t3hwf3arqdge3qnvqhlp.streamlit.app/)
· [💻 GitHub
Repository](https://github.com/shrutikasawarkar21/Global-Stock-Intelligence-Platform)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive_Charts-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?style=for-the-badge&logo=numpy&logoColor=white)
:::

------------------------------------------------------------------------

## 📌 Overview

The **Global Stock Intelligence Platform** is an interactive financial
analytics dashboard designed to make stock market data easier to explore
and understand.

Financial markets generate large volumes of data every day. This
platform brings stock information together in an accessible dashboard,
helping users explore market movements, compare stocks across countries,
identify top performers, and study historical trends.

The project focuses on transforming stock market data into clear visual
insights through interactive charts, filters, and analytical views.

## ✨ Key Features

### 📊 Interactive Stock Analytics

-   Explore stock performance through interactive visualizations.
-   Filter data by country, stock, and date range.
-   Analyze historical stock performance.
-   Examine OHLC (Open, High, Low, Close) values and trading volume.
-   Explore candlestick charts and market trends.

### 🌎 Global Market Coverage

Explore stock market data across 20 countries and markets:

-   🇺🇸 United States
-   🇮🇳 India
-   🇬🇧 United Kingdom
-   🇨🇦 Canada
-   🇯🇵 Japan
-   🇩🇪 Germany
-   🇫🇷 France
-   🇨🇳 China
-   🇭🇰 Hong Kong
-   🇸🇬 Singapore
-   🇰🇷 South Korea
-   🇸🇦 Saudi Arabia
-   🇦🇺 Australia
-   🇧🇷 Brazil
-   🇹🇼 Taiwan
-   🇳🇱 Netherlands
-   🇨🇭 Switzerland
-   🇸🇪 Sweden
-   🇮🇹 Italy
-   🇪🇸 Spain

### 📈 Market Insights

-   Identify top-performing stocks and biggest losers.
-   Explore trading-volume patterns.
-   Compare stock performance across markets.
-   Review historical price movements.
-   Understand market trends through visual analysis.

### 🎨 Dashboard Experience

-   Dark-themed dashboard interface.
-   Interactive KPI cards and charts.
-   Dynamic filters for easier exploration.
-   Financial data presented in a clear, user-friendly format.

## 💡 Questions This Platform Helps Explore

-   Which stocks are performing well over a selected period?
-   Which stocks have experienced the largest declines?
-   Which companies have higher trading volumes?
-   How does stock performance vary across countries?
-   What historical trends can be observed for a selected stock?
-   How do different stocks compare over the same period?

## 🧰 Technology Stack

  Technology         Purpose
  ------------------ ---------------------------------------
  Python             Core application development
  Streamlit          Interactive web dashboard
  Pandas             Data cleaning and manipulation
  NumPy              Numerical operations
  Plotly             Interactive charts and visualizations
  yfinance           Stock market data collection
  Jupyter Notebook   Data exploration and analysis
  CSS                Dashboard styling and customization

## 🗂️ Project Structure

``` text
Global-Stock-Intelligence-Platform/
│
├── data/
│   ├── AUSTRALIA_Final.csv
│   ├── Brazil_Final.csv
│   ├── CANADA_Final.csv
│   ├── China_Final.csv
│   └── ... (country-wise datasets)
│
├── notebook/
│   └── stocks.ipynb
│
├── app.py
├── final_data.csv
├── requirements.txt
└── README.md
```

*The structure above reflects the main files and folders documented for
this project. The exact contents of the `data/` directory may vary.*

## 📚 Dataset Information

  -----------------------------------------------------------------------
  Attribute                           Details
  ----------------------------------- -----------------------------------
  Countries covered                   20

  Data source                         Yahoo Finance

  Data format                         CSV

  Data type                           Historical stock market data

  Market fields                       OHLCV and stock metadata

  Main columns                        Date, Open, High, Low, Close,
                                      Volume, Stock_Name, Ticker, Country
  -----------------------------------------------------------------------

**OHLCV** represents Open, High, Low, Close, and Volume.

## ⚙️ Getting Started

Follow these steps to run the dashboard locally.

### 1. Clone the repository

``` bash
git clone https://github.com/shrutikasawarkar21/Global-Stock-Intelligence-Platform.git
```

### 2. Open the project folder

``` bash
cd Global-Stock-Intelligence-Platform
```

### 3. Create and activate a virtual environment (recommended)

**Windows**

``` bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install dependencies

``` bash
pip install -r requirements.txt
```

### 5. Run the Streamlit application

``` bash
python -m streamlit run app.py
```

The dashboard will open in your browser. If it does not open
automatically, use the local URL displayed in your terminal (usually
`http://localhost:8501`).

## 🔮 Future Enhancements

Potential improvements for future versions include:

-   Additional risk metrics and portfolio analysis.
-   Sharpe ratio calculation.
-   Stock price forecasting models.
-   Financial news and sentiment analysis.
-   More frequent or real-time market data integration.
-   Custom stock price alerts and notifications.

## ⚠️ Disclaimer

This project is intended for educational, analytical, and informational
purposes only. It is not financial advice and should not be used as the
sole basis for investment decisions. Market data may be delayed,
incomplete, or subject to provider limitations.

## 👩‍💻 Project

Built to make global stock market data easier to explore, compare, and
understand.

**Explore the live platform:**\
https://global-stock-intelligence-platform-h8t3hwf3arqdge3qnvqhlp.streamlit.app/

**View the source code:**\
https://github.com/shrutikasawarkar21/Global-Stock-Intelligence-Platform
