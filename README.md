# CRM-CM-CW2

# Predicting Microsoft (MSFT) Next-Day Share Price

Coursework 2, Task A – 6BUIS017W, University of Westminster.

This project predicts Microsoft's next-trading-day adjusted closing price from technical indicators (MA20, EMA20, MA50, RSI-14). It compares a linear regression, a random forest and a naive "tomorrow = today" baseline.

## Key findings
- The naive baseline was hardest to beat (test MAE $4.48).
- The linear regression on MA20 and MA50 followed the trend but lagged sharp moves (MAE $11.52).
- The random forest could not predict above its highest training price ($458.57). 58.2% of 2025 test days were above that level (MAE $41.51).
- A random forest predicting next-day returns removed this ceiling and matched the baseline (MAE $4.47).

## Data
- Source: Yahoo Finance via the `yfinance` package, extracted 19 Dec 2026
- Period: 4 Jan 2021 – 31 Dec 2025 (1,255 trading days), adjusted close
- Training: 16 Mar 2021 – 31 Dec 2024 (956 rows) | Test: 2 Jan – 30 Dec 2025 (249 rows)

## Repository structure
| Path | Contents |
|---|---|
| `CRM_CW2.ipynb` | Full analysis, sections A1–A7 |
| `data/msft_2021_2025.csv` | Raw price snapshot |
| `data/msft_features.csv` | Price with indicators and target |
| `data/train.csv`, `data/test.csv` | Chronological split |
| `data/A5_metrics.csv` | Test metrics |
| `Figures/` | All charts used in the report |

## How to run
1. Open `CRM_CW2.ipynb` in Google Colab using the badge at the top of the notebook.
2. Click **Runtime → Run all**. The full run takes about 2 minutes.
3. To reproduce results exactly, load `data/msft_2021_2025.csv` instead of downloading fresh data, because Yahoo may revise historical prices.

## Environment
Python 3.13 · pandas 2.2.3 · yfinance 0.2.66 · scikit-learn 1.6.1 · matplotlib  
Random seed: 42

## Notes
Educational coursework only. This is not financial advice.
