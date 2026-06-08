# Rheinmetall AG — Financial Market Analysis

A quantitative risk and performance analysis of Rheinmetall AG (RHM.DE) against the DAX benchmark over the 2022–2024 period, built in Python using yfinance, pandas, and matplotlib.

---

## What This Project Does

- Fetches historical price data via yfinance
- Computes key risk and return metrics
- Visualizes portfolio performance, drawdown, and rolling volatility

---

## Key Metrics

| Metric | Rheinmetall (RHM.DE) | DAX (^GDAXI) |
|---|---|---|
| Total Return | 658% | 24% |
| Annualized Volatility | 41.1% | 16.9% |
| Sharpe Ratio | 1.76 | 0.36 |
| Max Drawdown | -35.5% | -26.4% |

---

## Visualizations

- Share price over time
- Normalized performance vs. DAX benchmark
- Drawdown chart
- 30-day rolling volatility

---

## Libraries

- `yfinance` — market data retrieval
- `pandas` — data manipulation
- `matplotlib` / `seaborn` — visualization

---

## Context

The analysis covers a period defined by the Russia-Ukraine war and the subsequent European rearmament cycle. Rheinmetall's 658% return vs. 24% for the DAX — with a Sharpe Ratio of 1.76 — reflects its position as the primary listed beneficiary of structural defense spending growth in Europe.