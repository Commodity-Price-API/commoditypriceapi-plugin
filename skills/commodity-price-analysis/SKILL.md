---
name: commodity-price-analysis
description: >
  Use this skill when the user wants analysis of commodity prices over time
  rather than a single price: a trend, a chart, highs and lows, volatility,
  drawdown, moving averages, seasonality, year-over-year change, correlation
  between commodities, or a ratio or spread such as the gold-silver ratio, the
  Brent-WTI spread or a crack spread. Also use it when the user asks to export
  or backfill price history to CSV. Covers fetching history from
  CommodityPriceAPI with the fewest requests and computing the numbers
  correctly.
license: MIT
compatibility: >
  Needs the CommodityPriceAPI MCP server. Daily history across a range needs the
  Standard plan or above; minute and hourly data needs Advanced. Calculations
  need a code execution tool for anything beyond a few rows.
metadata:
  version: "1.0.0"
  homepage: "https://commoditypriceapi.com"
---

# Commodity price analysis

Turn price history into a correct answer. Follow the
`commoditypriceapi-platform` skill for symbols, units, plan limits and errors.

## 1. Choose the data

| Question | Data | Tool |
|---|---|---|
| Only "how much did it change" | Start and end rate | `get_fluctuation` (one call, any range) |
| Trend, chart, volatility, correlation, anything day by day | Daily open/high/low/close | `get_time_series` |
| Moves within a day | Points at 1 minute to 12 hours | `get_intraday_rates` |
| A handful of specific dates | Open/high/low/close per date | `get_historical_rates` |

Do not fetch a time series when the fluctuation tool answers the question.

**Spot or futures.** For long history and smooth charts use the `-SPOT` symbol
where one exists. A continuous `-FUT` symbol follows the front month and jumps
when the contract rolls; those jumps are not market moves. Say which you used.

## 2. Fetch with the fewest requests

- **One call carries several symbols,** up to the plan limit of 5, 10 or 20.
  Never call once per symbol.
- **A time series covers at most 365 days.** For longer history, call once per
  year-long window and join the results. Ten years of five symbols is ten calls,
  not fifty.
- **Intraday returns at most 100 points per call, for one symbol and one UTC
  day.** Pick the widest interval that answers the question. At 15 minutes or
  wider, a whole day fits in one call. At 1 minute, a full day is 15 calls.
- **Without the Standard plan,** history is one call per date through
  `get_historical_rates`. A daily series this way is expensive: use weekly or
  monthly sample dates, and tell the user the request count first.

Before any job over about 20 calls, state the number of calls and check it
against `get_usage`.

Keep the raw results. Compute from them rather than fetching again.

## 3. Prepare the series

- Use `close` as the daily price unless the user asks otherwise.
- **Dates without data are simply absent.** Do not fill them with zeros. For a
  single series, use the days that exist.
- **Before combining two symbols, keep only the dates both have.** Markets have
  different holidays; a ratio or correlation across mismatched dates is wrong.
- **Monthly symbols** have one value per month and a close only. Do not compute
  daily volatility on them, and do not mix them with daily symbols without
  resampling the daily one to month end.
- Intraday points are observations at a mark, not bars. There is no intraday
  high or low unless you take it from the points.
- All dates are UTC.

## 4. Compute

Use a code execution tool for anything beyond a few rows. Do not do series
arithmetic in your head.

- **Change:** `(end / start - 1) * 100`. State both dates.
- **High and low:** from `high` and `low`, not from `close`. Give the dates.
- **Daily returns:** `close[t] / close[t-1] - 1`. Use log returns for
  volatility.
- **Volatility:** standard deviation of daily log returns, times the square root
  of 252 to annualise. Say "annualised" and say the window.
- **Moving average:** the mean of the last N closes. It is undefined for the
  first N-1 days; leave those empty.
- **Maximum drawdown:** the largest fall from a running peak, as a percentage,
  with the peak and trough dates.
- **Year over year:** compare with the same date one year earlier, using the
  date the historical tool returns if that day had no trading.
- **Correlation:** on daily returns over common dates, never on price levels.
  Give the number of observations. Under about 30 it means little.

## Ratios and spreads

A ratio or spread is only valid when both legs are in the same unit and
currency. Read `metadata` for both.

- **Gold-silver ratio:** XAU divided by XAG. Both are USD per troy ounce.
- **Brent-WTI spread:** Brent minus WTI, both USD per barrel. Use the same kind
  on both legs: both `-SPOT` or both `-FUT`.
- **Platinum-gold, gold-copper and similar ratios:** check the units. Copper is
  per pound, gold per troy ounce; the ratio is still used, but say what it is a
  ratio of.
- **Crack spread (3:2:1):** refined products are usually quoted per gallon and
  crude per barrel. Convert the products to per barrel first (multiply by 42),
  then `(2 * gasoline + 1 * heating oil - 3 * crude) / 3`.
- **Anything across different units:** convert first with the
  `commodity-unit-conversion` skill.

## 5. Present

- Lead with the answer in one sentence, then the numbers.
- Every number carries its unit, currency and date range.
- Charts: a labelled time axis in UTC, the unit on the price axis. To compare
  commodities on one chart, index each to 100 at the start date.
- State the limits: mid-market derived prices, not exchange settlements; which
  days were missing; continuous-futures roll jumps if any.
- Describe what happened. Do not explain why unless the user supplied the cause
  or you looked it up, and do not forecast.

## Exports

- One row per date and symbol: date, symbol, open, high, low, close, unit,
  currency. Mark missing days as absent, not zero.
- **Check the licence before saving history for the user.** Basic, Standard and
  Advanced allow in-memory caching only; keeping the data in a permanent
  database or file store needs an Enterprise plan. A one-off analysis file is
  the user's call, but say so when they ask to build a stored dataset. Details:
  https://commoditypriceapi.com/terms.
