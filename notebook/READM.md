# Bitcoin Market Sentiment vs Trader Performance Analysis

## Project Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using historical trading data from Hyperliquid and the Bitcoin Fear & Greed Index.

The objective is to uncover hidden patterns between market sentiment and trading behavior to generate meaningful insights that could support smarter trading strategies.

---

## Datasets Used

### 1. Bitcoin Fear & Greed Index

Columns include:

* Date
* Classification (Fear, Greed, Extreme Fear, Extreme Greed, Neutral)

### 2. Historical Trader Data (Hyperliquid)

Columns include:

* Account
* Coin
* Execution Price
* Size USD
* Side
* Closed PnL
* Timestamp
* Trade Direction

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

---

## Project Workflow

### 1. Data Cleaning

* Converted timestamp columns to datetime format
* Handled date formatting
* Prepared datasets for merging

### 2. Data Merging

* Combined trading data with sentiment data using date

### 3. Data Analysis

Performed analysis on:

* Average Profitability by Sentiment
* Trading Activity by Sentiment
* Profit Distribution
* Average Trade Size

---

## Key Findings

### 1. Extreme Greed had the highest average profitability

Traders achieved the strongest average returns during periods of extreme market greed.

### 2. Fear had the highest trading activity

Trading activity exceeded 60,000 trades during fear periods, suggesting increased participation during uncertainty.

### 3. Greed showed higher volatility

Profit distributions during greed periods showed larger spreads, indicating higher volatility.

### 4. Fear had the highest average trade size

Traders took larger positions during fear sentiment, with average trade sizes around $8,000.

---

## Project Structure

bitcoin-sentiment-analysis/

├── data/
├── notebooks/
├── visuals/
├── README.md
└── requirements.txt

---

## How to Run

1. Clone the repository
2. Install required libraries

pip install -r requirements.txt

3. Run the notebook:

notebooks/analysis.ipynb

---

## Conclusion

This analysis suggests that market sentiment strongly influences trader behavior, profitability, and risk-taking patterns.
