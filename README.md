# Stock Performance & Risk Analysis (2019–2024)

## Overview
A quantitative comparison of 5 major stocks — AAPL, MSFT, GOOGL, AMZN, 
and JPM — across a 5-year period (2019–2024) using annualized return, 
volatility, Sharpe ratio, and correlation analysis to evaluate which 
offered the best risk-adjusted performance.

## Business Questions
- Which stock delivered the best return relative to the risk taken?
- Does brand recognition or revenue size predict investment performance?
- How correlated are these stocks, and what does that mean for 
  diversification?

## Dataset
- **Source:** Yahoo Finance via yfinance Python library
- **Period:** January 2019 – January 2024 (1,258 trading days)
- **Stocks:** AAPL, MSFT, GOOGL, AMZN, JPM

## Methodology
- Daily returns calculated using percentage change in closing prices
- Annualized return: mean daily return × 252 trading days
- Annualized volatility: std dev of daily returns × √252
- Sharpe ratio: (annualized return − 4% risk-free rate) / 
  annualized volatility
- Correlation matrix computed on daily returns

## Key Findings

| Ticker | Ann. Return | Ann. Volatility | Sharpe Ratio | $1 Grew To |
|--------|------------|-----------------|--------------|------------|
| AAPL   | 37.8%      | 32.2%           | 1.05         | $5.08      |
| MSFT   | 32.0%      | 30.5%           | 0.92         | $3.92      |
| GOOGL  | 24.6%      | 31.8%           | 0.65         | $2.65      |
| JPM    | 18.9%      | 31.9%           | 0.47         | $1.99      |
| AMZN   | 19.8%      | 35.2%           | 0.45         | $2.00      |

**1. AAPL was the only stock to exceed a Sharpe ratio of 1.0.**
It delivered 37.8% annualized return with middle-of-the-pack volatility 
— the most efficient risk-adjusted performer in the group by a clear margin.

**2. AMZN was the worst risk-adjusted investment despite its reputation.**
AMZN took on the highest volatility (35.2%) while delivering one of the 
lowest returns (19.8%), resulting in the lowest Sharpe ratio (0.45). 
Brand recognition and revenue size do not predict risk-adjusted returns.

**3. MSFT is the most attractive for risk-averse investors.**
With the lowest volatility (30.5%) and the second-highest return (32%), 
MSFT sits in the upper-left of the risk-return scatter — high reward 
for relatively low risk.

**4. JPM provides the only meaningful diversification in this group.**
Tech stocks are highly correlated with each other (0.62–0.76), meaning 
they tend to fall together in downturns. JPM's correlation with tech 
stocks is significantly lower (0.28–0.45), driven by different 
macroeconomic factors like interest rates and credit markets. In a 
tech-heavy portfolio, JPM adds genuine diversification value.

**5. The COVID crash is visible across all stocks in March 2020.**
All five stocks dipped below or near break-even in March 2020 before 
recovering. AAPL and MSFT recovered fastest and most aggressively.

## Recommendations
For a growth-oriented portfolio: AAPL and MSFT offer the best 
risk-adjusted returns over this period. For diversification: adding JPM 
reduces overall portfolio correlation without sacrificing reasonable 
returns. AMZN's poor Sharpe ratio suggests it underperformed relative 
to the risk it required during this window.

## Disclaimer
This analysis is for educational purposes only and does not constitute 
financial advice. Past performance does not guarantee future results.

## Tools Used
- Python 3, Jupyter Notebook
- pandas, numpy, matplotlib, seaborn, yfinance

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook stock_analysis.ipynb
```

## Project Structure
```
project-3-stock-analysis/
├── README.md
├── stock_analysis.ipynb
├── requirements.txt
└── charts/
    ├── cumulative_returns.png
    ├── risk_vs_return.png
    └── correlation_heatmap.png
```