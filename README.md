# S&P 500 SQL Analysis

Analysis of ~617,000 rows of daily S&P 500 stock data (2010–2024) using SQL.
The dataset covers 502 tickers with daily open, high, low, close, and volume.
Queries were written and run in DB Browser for SQLite.

## The Data
Source: [S&P 500 Stocks (daily updated) — Kaggle](https://www.kaggle.com/datasets/andrewmvd/sp-500-stocks)
Table: `stocks` — columns: Date, Symbol, Open, High, Low, Close, Adj Close, Volume.

The data is messy: ~67% of price rows are null (tickers padded across a shared
date range before they joined the index), and all columns import as text, which
affects sorting and comparisons. Both are handled in the queries below.

## Question 1 — Average closing price per ticker, per year
This query brings up the average price per year for every ticker. 

```sql
SELECT  Symbol, 
       strftime('%Y', Date) AS year,
       AVG(Close) AS avg_close
FROM sp500_stocks
WHERE Close IS NOT NULL
GROUP BY Symbol, year
ORDER BY Symbol, year;

```

**Takeaway:** ABBV's average yearly close rose from ~$43 (2013) to ~$177 (2024).

## Question 2 — Biggest single-day percentage moves
This query brings up the biggest single day jumps.

```sql
SELECT Symbol, Date, Close,
       LAG(Close, 1) OVER (PARTITION BY Symbol ORDER BY Date) AS prev_close,
       (Close - LAG(Close, 1) OVER (PARTITION BY Symbol ORDER BY Date))
         / LAG(Close, 1) OVER (PARTITION BY Symbol ORDER BY Date) * 100 AS Percentage_Move
FROM sp500_stocks
WHERE Close IS NOT NULL
ORDER BY Percentage_Move DESC;

```

**Takeaway:** The biggest single-day gains cluster in biotech (VRTX appears 3× in the top 7) and solar (FSLR, ENPH) sectors driven by binary news events like trial results and policy shifts.

## Question 3 — Volume spikes (days above 2× a ticker's average)
This query brings up tickers that have a spike in volume.

```sql
WITH vol AS (
  SELECT Symbol, Date,
         CAST(Volume AS REAL) AS Volume,
         AVG(CAST(Volume AS REAL)) OVER (PARTITION BY Symbol) AS avg_volume
  FROM sp500_stocks
  WHERE Volume IS NOT NULL
)
SELECT Symbol, Date, Volume, avg_volume
FROM vol
WHERE Volume > 2 * avg_volume
ORDER BY Volume DESC;

```

**Takeaway:** Highest-volume days are dominated by NVDA and cluster in 2011, but ordering by raw volume just surfaces the biggest-trading stock, not the most unusual spikes. A volume-to-average ratio would surface anomalies across all tickers more fairly.

## What I'd do next
Add a volume-to-average ratio to Question 3 so spikes surface fairly across all
tickers instead of favoring the highest-volume names.
