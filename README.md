# Smart Beta Factor Investing with Machine Learning

**Harvard CSCI S-278 | Applied Quantitative Finance & Machine Learning**

A quantitative equity strategy that combines classical factor investing with machine learning to construct a market-neutral portfolio from the S&P 500 universe.

---

## Overview

This project builds and backtests a **Smart Beta** strategy using a LightGBM classifier trained on momentum, volatility, and fundamental factors. The strategy aims to generate alpha by systematically identifying outperforming and underperforming stocks each month, independent of broad market movements.

---

## Methodology

**Universe:** S&P 500 constituents (large-cap U.S. equities)

**Features engineered:**
- Momentum factors: 1, 3, 6, 12-month price momentum
- Volatility factor: 3-month realized volatility (annualized)
- Fundamental factors: P/E, P/B, market cap, dividend yield

**Dimensionality reduction:** PCA retaining 95% of variance

**Model:** LightGBM classifier — predicts top/bottom quintile stocks each month

**Backtesting:** Walk-forward methodology (36-month rolling train window, 1-month test) to prevent lookahead bias

**Portfolio construction:** Long top quintile, short bottom quintile (beta-hedged, market-neutral)

**Evaluation metrics:** Annualized return, Sharpe ratio, maximum drawdown, alpha (CAPM)

---

## Results

The strategy was evaluated on historical S&P 500 data (2018–present) using walk-forward backtesting. Performance metrics including Sharpe ratio, cumulative returns, and CAPM alpha are reported in the notebook.

---

## Limitations

- **Lookahead bias in fundamentals:** Fundamental data is sourced at current values rather than point-in-time historical values. In a production system, a point-in-time database (e.g., Compustat) would be required.
- **Transaction costs:** The backtest does not account for bid-ask spreads or market impact.
- **Survivorship bias:** The S&P 500 constituent list reflects current membership, not historical composition.

---

## Stack

```
Python 3.x | pandas | numpy | yfinance | lightgbm | scikit-learn | matplotlib | seaborn
```

---

## Author

**Johnathan Park**  
B.A. Mathematics & Actuarial Science — University of Minnesota Twin Cities  
Undergraduate Researcher, S&P 500 Buy-Write Strategy (UROP)
