---
name: commodity-futures-curve
description: >
  Use this skill when the user asks about commodity futures beyond the front
  month: a forward curve or term structure, contango or backwardation, a
  calendar spread, roll yield, the price of a specific delivery month (for
  example "December 2027 WTI" or "March wheat"), contract expiry dates, or the
  settlement price of a dated contract. Covers the dated contract-month symbols
  in CommodityPriceAPI for crude oil, natural gas, refined products, copper,
  grains and lumber.
license: MIT
compatibility: >
  Needs the CommodityPriceAPI MCP server. Works on every plan; lower plans carry
  fewer symbols per request, so a long curve takes more requests.
metadata:
  version: "1.0.0"
  homepage: "https://commoditypriceapi.com"
---

# Commodity futures curve

CommodityPriceAPI lists individual delivery months of futures contracts as their
own symbols. Follow the `commoditypriceapi-platform` skill for plan limits and
errors.

## The symbols

- A **continuous** symbol such as `WTIOIL-FUT` follows the front month and rolls
  at expiry.
- A **contract month** is the continuous symbol plus a three-letter month and a
  two-digit year: `WTIOIL-FUT-DEC26` is WTI for December 2026 delivery,
  `ZW-FUT-MAR27` is wheat for March 2027. Unit and currency match the
  continuous symbol.

Contract months exist for these continuous symbols:

| Commodity | Continuous symbol |
|---|---|
| WTI crude oil | WTIOIL-FUT |
| Brent crude oil | BRENTOIL-FUT |
| Natural gas | NG-FUT |
| Heating oil | HO-FUT |
| RBOB gasoline | RB-FUT |
| Copper | XCU-FUT |
| Soybeans | SOYBEAN-FUT |
| Wheat | ZW-FUT |
| Oats | OAT-FUT |
| Rough rice | RR-FUT |
| Lumber | LB-FUT |

Other commodities have no dated months. For those, say so rather than building a
curve from something else.

**Never construct a contract symbol from memory.** The listed months change
every month, and not every calendar month trades (wheat lists March, May, July,
September and December). Get them from `list_symbols`.

## Build a forward curve

1. **List the months.** Call `list_symbols` filtered to the continuous symbol
   (the "underlying" filter). Each row has `deliveryMonth` (YYYY-MM) and
   `expiresAt` (the last trading day).
2. **Sort by `deliveryMonth`.**
3. **Decide how far out.** Unless the user asks for all of it, the first 12 to
   24 months answer most questions.
4. **Fetch the prices** with `get_latest_rates`, as many months per call as the
   plan allows (5, 10 or 20). Each month counts as one symbol. Sixty months is
   3 calls on Advanced and 12 on Basic; tell the user before a long curve on a
   small plan.
5. **Handle the gaps.** The most distant months trade rarely. Some have no
   latest rate and come back in `unresolved`. Read those from
   `get_historical_rates` for the latest trading day; the `close` there is the
   exchange's daily settlement. Mark in the output which points are live quotes
   and which are settlements.

## Read the curve

- **Contango:** prices rise with later delivery.
- **Backwardation:** prices fall with later delivery.
- A curve can be both: backwardated at the front and in contango further out, or
  seasonal. Natural gas, heating oil and gasoline have strong seasonal shapes;
  compare the same month a year apart before calling the whole curve one or the
  other.
- **Calendar spread:** near month minus far month, in the contract's unit.
  Positive means backwardation between those two months.
- **Annualised roll yield** between two months:
  `(near - far) / near * 12 / months apart`. Positive in backwardation, negative
  in contango. Give it as a percentage and name both months.

Present the curve as a table of delivery month, price, change from the front
month, and source (live or settlement), plus a chart with delivery month on the
horizontal axis. State the unit, currency and time once.

## History of a contract

- `get_historical_rates`, `get_time_series` and `get_fluctuation` accept
  contract months like any other symbol and return one row per trading day.
- The `close` of a contract month is the exchange settlement price. It is
  written at preliminary settlement and updated if the final differs, so a
  same-day value can change slightly.
- **Contract-month history begins in October 2026.** For anything earlier, use
  the continuous symbol and say that it is the front month, not the specific
  contract.
- To show how the curve moved, fetch the same set of months for two dates and
  compare month by month.

## Expiry

- The day after `expiresAt`, a contract's status becomes `expired`. It leaves
  the default symbol list, and a latest-rate request reports it in `unresolved`
  with `expiredOn`.
- Its history stays available, and the symbol is never reused. Ask
  `list_symbols` to include expired contracts to find it.
- If the user asks for a month that has expired, give its final settlement from
  the historical tool and say it has expired.
- Close to expiry the front month can be thinly traded and move sharply. When
  the front month expires within a few days, mention it.

## Limits to state

- Live prices are mid-market derived prices. Only the daily `close` of a
  contract month is an exchange settlement.
- Copper follows COMEX (US dollars per pound), not the LME.
- This is market data, not trading advice. Do not recommend a position or a
  roll.
