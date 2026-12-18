# Portfolio Optimization for Indian Equities Using Modern Portfolio Theory

A Python-based portfolio optimization project applying Modern Portfolio Theory (MPT) to Indian equities, exploring the relationship between portfolio risk and expected returns.

## 1. Project Overview

This project implements portfolio optimization techniques using historical stock market data for four Indian equities.

Using Modern Portfolio Theory, 5,000 random portfolios are generated with different asset weight allocations to study the risk-return tradeoff and identify optimal portfolio allocations.

The analysis is conducted over two different time horizons:
- Last 50 trading days.
- Last 5 years.

The objective is to understand how portfolio allocation and investment time horizons influence risk-adjusted returns.

## 2. Methodology

### Random Portfolio Generation

- Selected four Indian equities for portfolio construction.
- Generated 5,000 random portfolios using randomly assigned asset weights.
- Ensured portfolio weights sum to 1.
- Calculated expected portfolio returns and volatility for each allocation.

### Risk-Return Analysis

Evaluated portfolios based on:
- Expected Returns.
- Portfolio Volatility.
- Sharpe Ratio.

### Portfolio Optimization

Used the Sharpe Ratio to identify the optimal portfolio allocation among the generated portfolios.

The risk-return tradeoff was visualized using Matplotlib to compare different portfolio allocations.

## 3. Time Horizon Comparison

The analysis was performed over two different periods:

| Time Horizon | Objective |
|---|---|
| Last 50 trading days | Examine short-term portfolio behaviour |
| Last 5 years | Examine longer-term portfolio behaviour |

Comparing these periods helps investigate how the selected time horizon affects portfolio optimization and asset allocation.

## 4. Technologies Used

- **Python** – Implementation and analysis.
- **NumPy** – Numerical computations and portfolio weight generation.
- **Pandas** – Historical financial data manipulation.
- **Matplotlib** – Risk-return visualization.
- **yfinance** – Historical stock market data retrieval.

## 5. Visualizations

The project visualizes the risk-return tradeoff across 5,000 randomly generated portfolios.

The visualizations help identify:
- Portfolios with different risk-return characteristics.
- The portfolio with the highest Sharpe Ratio.
- Differences in portfolio optimization across time horizons.

## 6. How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
4. Run the notebook cells sequentially to reproduce the analysis.

## 7. Limitations

- Historical returns and volatility may not accurately predict future performance.
- Results depend on the selected stocks and observation period.
- Random portfolio generation explores possible allocations but does not guarantee finding the globally optimal portfolio.
- The analysis does not necessarily account for transaction costs, taxes or market liquidity.

## 8. Results and Visualizations

### Efficient Frontier – Risk vs Return

The scatter plot illustrates the risk-return tradeoff across 5,000 randomly generated portfolios. Each point represents a different portfolio allocation.

![Efficient Frontier](results/efficient_frontier.png)

## 9. Author

**Garvit Ahuja**

[LinkedIn](https://www.linkedin.com/in/garvit-ahuja-787a98381/)
