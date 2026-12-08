---
name: commodity-market-report
description: >
  Use this skill when the user asks for a commodity market report, briefing,
  summary, snapshot, wrap-up or overview: a daily or weekly update, "how are
  commodities doing", "what moved in metals or energy this week", a watchlist
  or portfolio update, or a recurring report on a fixed set of commodities over
  a period. Produces a short factual briefing from live CommodityPriceAPI data.
license: MIT
compatibility: >
  Needs the CommodityPriceAPI MCP server. Works on every plan; the Basic plan
  uses more requests per report.
metadata:
  version: "1.0.0"
  homepage: "https://commoditypriceapi.com"
---

# Commodity market report

Produce a short, factual briefing on a set of commodities over a period. Follow
the `commoditypriceapi-platform` skill for symbols, units, plan limits and
errors.

## 1. Settle the scope

Use what the user gave. Fill the rest with these defaults and state them at the
top of the report instead of asking:

- **Symbols.** A named sector: its main symbols. Nothing named: XAU, XAG, XPT,
  XCU-SPOT, BRENTOIL-SPOT, WTIOIL-SPOT, NG-SPOT, ZW-SPOT, CORN, CA.
- **Period.** "Daily": the latest price against the previous day's close.
  "Weekly": the last 7 days. "Monthly": the last 30 days. Year to date: from
  1 January.
- **Currency.** Each symbol's default currency.

Keep the list within the plan's symbols-per-request limit (5, 10 or 20) so each
step is a single call. If the user's list is longer, split it into the fewest
calls that fit.

## 2. Gather the data

Call `get_usage` once if you do not know the plan yet.

**Standard plan and above** (two calls for a default report):

1. `get_latest_rates` for all symbols: current price, unit, currency.
2. `get_fluctuation` for all symbols over the period: start rate, end rate,
   change and percent change.
3. Only if the report needs highs, lows or the path: `get_time_series` over the
   same period.

**Basic plan** (`get_fluctuation` is not available; it fails with a 402):

1. `get_latest_rates` for all symbols.
2. `get_historical_rates` for the start date. Compute the change yourself as
   latest minus that day's close, and the percent change against that close.

The historical tool may return an earlier date than the one requested when the
market was closed. Use the date it returns as the start of the period and show
it in the footer.

## 3. Write the report

1. **Headline.** One or two sentences: what moved most, and the overall
   direction of each sector.
2. **Table.** One row per commodity: name, price with unit and currency, change,
   percent change. Sort by percent change. Group by sector when there are more
   than six rows.
3. **Notable moves.** Two to four bullets on the largest gainers and losers,
   with the period high and low if you fetched them.
4. **Not available.** Any symbol that came back in `unresolved` or without data,
   with the reason.
5. **Footer.** The period covered with the actual start date, that times are
   UTC, when the prices were fetched, and that prices are mid-market and not
   exchange settlements.

Deliver the report in the conversation. Do not write the prices to a CSV or
other data file; storing the rates needs an Enterprise licence. For a chart,
plot percent change, not raw price.

## Rules

- **Rank and compare by percent change only.** Raw prices are in different units
  and cannot be compared.
- **Report only what the data shows.** Do not explain a move (news, weather,
  policy, supply) unless the user supplied the reason or you looked it up with
  another tool, and say which.
- **Monthly symbols** change once a month. Over a daily or weekly period they
  will show no change; say they publish monthly rather than reporting "flat".
- **No investment advice and no price predictions.**
- **Never drop a symbol silently.**

## Recurring reports

If the user wants the same report regularly, restate the fixed scope (symbols,
period, currency) at the top each time so two reports can be compared, and tell
them how many requests one report uses so they can check it against their
monthly quota.
