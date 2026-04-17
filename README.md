# Stocks-with-the-largest-drawdown
Calculate daily returns, average market returns, and identify the stock with the worst maximum drawdown in 2017 for A-share stocks (600 prefix). Includes data visualization.
# Stock pullback analysis

This tool analyzes the daily closing prices of A-shares (starting with 600) in 2017, calculates the percentage change, the average daily percentage change, and identifies the stocks with the largest drawdowns.

## Function

1. Calculate the percentage change of each stock relative to the previous trading day.（`return`）
2. Calculate the average price change of all stocks for each trading day.
3. Calculate the maximum drawdown of each stock in 2017 (based on cumulative net asset value) and output the stock code with the most severe drawdown and its maximum drawdown.

## Data Format

The input data is a CSV file and must contain the following:
- `datetime`：Format `YYYYMMDD`（i.e. `20170103`）
- `securityId`：Stock code（如 `600892.SH`）
- `close`：Closing price (value)

Example data:
```csv
datetime,securityId,close
20170103,600892.SH,15.23
20170104,600892.SH,14.98
...
