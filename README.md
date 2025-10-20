# 📊 Quantitative Market Analysis using Python and Statistical Modeling

This project performs an **end-to-end financial data analytics study** using real market data for four major assets:  
**QQQ (Nasdaq ETF)**, **TLT (U.S. Treasury Bonds)**, **IBIT (Bitcoin Trust)**, and **JPM (JPMorgan Chase)**.

The goal is to analyze 5 years of daily price data to evaluate **return, risk, and correlation metrics**, assess **distributional properties**, and apply **statistical and regression modeling** for insights into asset behavior and diversification.

---

## 🧠 Objectives

- Collect and clean real market data using the `yfinance` API  
- Compute key **performance and risk metrics** — mean, standard deviation, skewness, kurtosis, and correlation  
- Examine **distributional metrics** and test normality using Shapiro–Wilk and Anderson–Darling tests  
- Evaluate **rolling volatility and correlation metrics** to study time-varying behavior  
- Construct **confidence intervals** and perform **hypothesis testing** against the SPY benchmark  
- Analyze **pairwise t-tests and variance metrics** to compare asset behavior  
- Build **simple and multiple regression models** to identify predictive relationships among assets  
- Assess **model diagnostics** (residual plots, Q-Q plots, R², and p-values) for model validity  

---

## 🧩 Tools & Libraries

- **Python** 3.x  
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `yfinance`, `scipy`, `statsmodels`  
- **Environment:** Jupyter Notebook  

---

## 📈 Methodology Overview

1. **Data Collection:**  
   Fetched 5-year daily close prices using `yfinance` for QQQ, TLT, IBIT, and JPM.

2. **Data Preparation:**  
   Calculated daily returns and cleaned missing data.

3. **Descriptive Analysis:**  
   Computed summary statistics and correlation matrices to identify inter-asset relationships.

4. **Distribution Assessment:**  
   Used skewness, kurtosis, Shapiro–Wilk, and Anderson–Darling tests to evaluate normality and tail behavior.

5. **Rolling Metrics:**  
   Measured 60-day rolling volatility and rolling correlations to examine dynamic relationships.

6. **Statistical Inference:**  
   Built 95% confidence intervals for mean returns and conducted hypothesis tests against SPY benchmark metrics.

7. **Pairwise Comparisons:**  
   Applied t-tests and F-tests to assess mean and variance differences across assets.

8. **Regression Modeling:**  
   - **Simple Regression:** TLT ~ QQQ  
   - **Multiple Regression:** Predict each asset’s return using the other three  
   - Interpreted coefficients, significance levels, and R² values.

9. **Model Diagnostics:**  
   Checked residual metrics through histograms, Q-Q plots, and residual vs. fitted/time plots.

---
