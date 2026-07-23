# 📈 Bitcoin Market Sentiment vs Trader Performance Analysis

## 📌 Project Overview

This project analyzes the relationship between **Bitcoin Market Sentiment (Fear & Greed Index)** and **trader performance** using historical trading data. By combining trader activity with daily market sentiment, the analysis explores how emotions such as **Extreme Fear**, **Fear**, **Neutral**, **Greed**, and **Extreme Greed** influence profitability, trading behavior, and overall market activity.

The project covers data cleaning, preprocessing, exploratory data analysis (EDA), visualization, and business insights using Python.

---

## 📂 Dataset

The project uses two datasets:

### 1. Historical Trading Data (`historical_data.csv`)
Contains information about executed trades, including:
- Account
- Coin
- Side (BUY/SELL)
- Trade Size (USD)
- Fee
- Closed Profit & Loss (PnL)
- Execution Time

### 2. Fear & Greed Index (`fear_greed_index.csv`)
Contains the daily Bitcoin market sentiment:
- Date
- Fear & Greed Index Value
- Market Classification
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

---

## 🎯 Objectives

- Clean and preprocess both datasets.
- Merge trader data with daily market sentiment.
- Analyze the impact of market sentiment on trader profitability.
- Compare BUY and SELL behavior across sentiment categories.
- Identify profitable traders and coins.
- Study monthly trading trends.
- Generate actionable business insights.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📋 Data Preprocessing

The following preprocessing steps were performed:

- Loaded datasets using Pandas.
- Checked dataset dimensions and data types.
- Handled missing values.
- Converted timestamps to datetime format.
- Extracted trading dates.
- Merged both datasets using the date column.
- Removed unmatched records with missing sentiment information.
- Verified data consistency before analysis.

---

## 📊 Exploratory Data Analysis

### Dataset Exploration
- Dataset shape
- Data types
- Missing value analysis
- Descriptive statistics

### Market Sentiment Analysis
- Distribution of sentiment categories
- Average Closed PnL by sentiment
- Total profit across sentiments
- Profit distribution using boxplots

### Trading Behavior
- BUY vs SELL analysis
- Trading volume by sentiment
- Average trade size

### Performance Analysis
- Most traded cryptocurrencies
- Most profitable cryptocurrencies
- Top-performing traders
- Lowest-performing traders

### Trend Analysis
- Monthly Closed PnL trend
- Correlation heatmap of numerical features

---

## 📈 Visualizations

The notebook includes visualizations such as:

- Fear & Greed Distribution
- Average Closed PnL by Market Sentiment
- Closed PnL Boxplot
- BUY vs SELL Comparison
- Correlation Heatmap
- Monthly Profit Trend
- Trading Volume Analysis

---

## 🔍 Key Insights

- Trader profitability varies significantly across different market sentiments.
- Greed and Extreme Greed periods generally exhibit higher trading activity.
- Some traders consistently outperform others regardless of market conditions.
- Certain cryptocurrencies generate higher overall profits.
- Market sentiment influences both trading decisions and profitability.

---

## ✅ Conclusion

This analysis demonstrates how combining **Bitcoin Fear & Greed Index** data with historical trading records provides valuable insights into trader behavior and market dynamics. Understanding the relationship between market sentiment and trading performance can help investors make more informed decisions and improve trading strategies.

---

## 📁 Project Structure

```
Bitcoin-Market-Sentiment-Analysis/
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── analysis.ipynb
├── README.md
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Bitcoin-Market-Sentiment-Analysis.git
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook analysis.ipynb
```

Run all cells to reproduce the complete analysis.

---

## 👨‍💻 Author

**Puneet Kumar**

Aspiring Data Scientist | Data Analyst | Machine Learning Enthusiast
# Bitcoin_Sentiment_Analysis
