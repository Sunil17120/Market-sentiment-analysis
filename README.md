# Bitcoin Market Sentiment vs. Hyperliquid Trader Performance Analysis

An exploratory data science workflow investigating the relationship between Bitcoin market sentiment (Fear & Greed Index) and historical perpetual trader performance on Hyperliquid.

---

## 📊 Core Insights & Hidden Patterns

Through exploratory data analysis of over **104,000 realized trades**, several distinct trading asymmetries and non-linear edges were uncovered:

* **Asymmetric Sentiment Bias:** Realized trading performance does not correlate linearly with the sentiment index index value ($r \approx 0.0081$). Instead, structural edges open up at directional extremes.
* **The "Extreme Greed" Long Edge:** During periods classified as **Extreme Greed**, executing long-side positions historically yields a massive **90.6% win rate**, outperforming short positions.
* **The "Fear" Short Advantage:** When the market sentiment index shifts down to standard **Fear** phases, short positions systematically outperform long positions.
* **Capital Preservation Regimes:** Trade success metrics drop to their lowest levels across the entire sentiment spectrum during **Extreme Fear**, indicating that systematic trading strategies should automatically downsize risk parameters during these choppy market structures.

---
