# Trader-Performance-vs-Sentiment
Analysis of trader behavior using market sentiment (Fear/Greed Index)

## 📌 Overview

This project analyzes the relationship between **market sentiment (Fear/Greed Index)** and **trader behavior & performance** using Hyperliquid trading data.

The goal is to identify patterns that can help in making **better trading decisions**.

---

## 🎯 Objectives

* Understand how market sentiment affects trader performance
* Analyze behavioral changes (trade frequency, size, risk)
* Segment traders based on activity and performance
* Generate actionable trading strategies

---

## 📂 Dataset

We used two datasets:

### 1. Market Sentiment Data

* Contains daily sentiment classification (Fear / Greed)
* Columns: `date`, `classification`

### 2. Trader Data (Hyperliquid)

* Contains transaction-level trading data
* Key columns:

  * `account`
  * `execution_price`
  * `size_usd`
  * `side`
  * `timestamp_ist`
  * `closed_pnl`

---

## ⚙️ Methodology

### 🔹 Data Preparation

* Cleaned column names
* Converted timestamps to datetime
* Extracted daily date
* Merged datasets on date

### 🔹 Feature Engineering

* Daily PnL per trader
* Win/Loss classification
* Trade frequency per trader
* Trader segmentation (Frequent vs Rare)

### 🔹 Analysis

* Compared performance across sentiment phases
* Studied trade behavior changes
* Created visualizations for insights

---

## 📊 Key Insights

1. **Market sentiment impacts performance**

   * Traders take higher risks during Greed phases, leading to volatile returns

2. **Trading activity increases during Greed**

   * Higher trade frequency and position sizes observed

3. **Frequent traders perform better**

   * More consistent and stable returns compared to rare traders

4. **High risk leads to losses**

   * Majority of trades fall into loss category

---

## 🚀 Strategy Recommendations

### 1. Risk Control Strategy

* Reduce position size during Fear phases
* Avoid over-leveraging in uncertain markets

### 2. Momentum Strategy

* Increase participation during Greed phases
* Maintain strict risk management to avoid losses

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## ▶️ How to Run

1. Clone the repository
2. Place datasets in the project folder
3. Open the notebook:

```
Trader_Performance_vs_Sentiment.ipynb
```

4. Run all cells

---

## 📌 Conclusion

Market sentiment plays a crucial role in shaping trader behavior.
Incorporating sentiment signals into trading strategies can improve performance and reduce risk.

---

## 👤 Author

Shivam Yadav

