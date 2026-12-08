---
name: commoditypriceapi-platform
description: >
  Use this skill whenever a task involves CommodityPriceAPI, or needs a
  commodity price an agent cannot produce from memory: the current, past or
  intraday price of gold, silver, platinum, copper, crude oil, natural gas,
  wheat, corn, coffee, sugar or any other commodity, a comparison between
  commodities, or a change over a period. It complements the CommodityPriceAPI
  MCP server: the tools make the calls, and this skill covers what the tools
  cannot, including setup, picking the right symbol and tool, plan limits,
  request quota, reading results correctly, and recovering from failures. Use
  it even when the user does not mention CommodityPriceAPI by name.
license: MIT
compatibility: >
  Works best with the CommodityPriceAPI MCP server connected. Needs a
  CommodityPriceAPI key (7-day free trial, no card).
metadata:
  version: "1.0.0"
  homepage: "https://commoditypriceapi.com"
---

# CommodityPriceAPI platform

CommodityPriceAPI returns live and historical prices for 520+ commodity symbols:
metals, crude oil and refined products, natural gas, electricity, agriculture,
livestock, and dated futures contract months. History goes back to 1990.

The MCP server bundled with this plugin is how Claude works with it. Its tools
describe their own inputs, so this skill does not repeat them. It covers what
sits above a single call.

Never quote a commodity price from memory. Call a tool, and say what moment the
price is from.

## Before anything else: is the server connected?

This plugin connects the hosted CommodityPriceAPI MCP server at
`https://mcp.commoditypriceapi.com/mcp`. If its tools (`get_latest_rates`,
`list_symbols` and the others below) are available, go straight to the work.

If they are not, the user has not signed in yet. Ask them to open their MCP
servers or connectors list (`/mcp` in Claude Code), choose `commoditypriceapi`,
and sign in. The sign-in page asks for their CommodityPriceAPI key, so the key
never appears in a config file or in the conversation. Do not ask the user to
paste the key into the chat.

If a tool fails saying the session has ended or the key was reset, the user
needs to sign in again the same way.

Setup help: https://commoditypriceapi.com/integrations/mcp. To call the REST API
from code instead, see the `commoditypriceapi-integration` skill.

## The API key

Keys are created and regenerated in the dashboard at
https://commoditypriceapi.com/dashboard. A new account gets a 7-day trial on the
Basic plan with no card. There is no permanent free plan.

If the user pastes a key into the chat, use it for that session only, never echo
it back, never write it to a file to make it persist, and mention once that it is
now in the conversation history and can be regenerated in the dashboard.

## Pick the tool

| The user wants | Tool | Plan |
|---|---|---|
| Price now, one or several symbols | `get_latest_rates` | all |
| Gold or silver with bid/ask, or per gram / tola / karat | `get_gold_price`, `get_silver_price` | all |
| Prices within a day, or the last minutes or hours | `get_intraday_rates` | Advanced, Enterprise |
| Open/high/low/close on one past date | `get_historical_rates` | all |
| Daily open/high/low/close across a range (max 365 days) | `get_time_series` | Standard and above |
| Only the change between two dates (any range) | `get_fluctuation` | Standard and above |
| A symbol code, a unit, or the list of futures months | `list_symbols` | all |
| Plan, quota and requests used | `get_usage` | all |

## Symbols

Getting the symbol right is the most common failure. See
[references/symbols.md](references/symbols.md) for the common codes.

- **Metals use ISO-style codes:** XAU gold, XAG silver, XPT platinum, XPD
  palladium. Copper is XCU-SPOT or XCU-FUT.
- **Many commodities have a spot and a futures symbol.** `-SPOT` is a continuous
  cash price; use it for displays, conversions and long charts. `-FUT` follows
  the front-month exchange contract; use it when the number must match futures
  quotes. If the user just says "oil" or "wheat", say which one you used.
- **Dated contract months are their own symbols,** for example
  `WTIOIL-FUT-DEC26`. See the `commodity-futures-curve` skill.
- **Never guess a code.** If you are not sure, call `list_symbols`. It returns
  the whole catalogue, so call it once and reuse the result.

### The `unresolved` map

Rate results may carry an `unresolved` map keyed by the symbol you sent. Read it
every time:

- An entry with `resolvedTo` means the name had exactly one match (GOLD became
  XAU) and its rate is in the result under that code. This is not a failure.
- An entry with `suggestions` means the code was ambiguous or unknown and **no
  rate was returned for it**. The other symbols are still there. Pick the right
  suggestion and call again, or ask the user which they meant.
- An entry with `expiredOn` is a futures month past its last trading day. Its
  history is still available from the historical tools.

## Plan limits

- **Symbols per request:** 5 on Basic, 10 on Standard, 20 on Advanced. Sending
  more fails. Split a long list across calls.
- **Gated tools:** a tool the plan does not include fails with 402
  PAYMENT_REQUIRED, and that failed call is not counted. Do not retry it. Offer
  what the plan does allow: `get_historical_rates` on two dates gives a change
  without `get_fluctuation`.
- **Currency conversion** (the quote currency option) works on Standard and
  above, on latest rates only. On Basic it is silently ignored and the price
  stays in the symbol's default currency, so always read the returned currency
  before stating one.

When a plan question comes up, call `get_usage` rather than assuming. Current
plans and prices: https://commoditypriceapi.com/pricing.md.

## Request quota

Each plan has a monthly request quota and no per-minute limit.

- Every successful response counts as one request, however many symbols it
  holds. So **put several symbols in one call** instead of one call per symbol.
- A partial result (some symbols unresolved) still counts as one request.
- Failed calls are not counted.
- Before a job that needs many calls (a multi-year history, a long futures
  curve, minute data for several days), work out the number of calls, compare it
  with what `get_usage` shows as remaining, and tell the user.

## Reading results correctly

- **State the unit and currency with every price.** Units differ by symbol: troy
  ounce, pound, barrel, bushel, metric ton, MMBtu, MWh and others. Both are in
  the `metadata` map of the result. Some symbols are quoted in US cents, EUR,
  CNY, MYR or INR, not USD.
- **Never compare raw prices across units.** Compare percent changes, or convert
  first with the `commodity-unit-conversion` skill.
- **All dates and times are UTC.**
- **A past date may come back as an earlier date.** When a symbol has no rate on
  the requested date (weekend, holiday), the historical tool returns the most
  recent earlier rate and that rate's own date. Report the date returned.
- **Time series skip days without data.** Missing dates are normal, not an error.
- **Some symbols publish monthly** (for example World Bank series). They have a
  close only, no open/high/low, and no intraday data.
- **Intraday points are not bars.** Each is the rate at that mark. A call
  returns at most 100 points, and only symbols that update every second, minute
  or 10 minutes have intraday data.
- **Gold and silver per gram, tola or karat** come from the breakdown option of
  the gold and silver tools. Bid and ask stay per troy ounce.
- **Deprecated symbols** (status `inactive`) have no latest rate, but their
  history up to the deprecation date remains available.

## What the data is

Prices are mid-market prices derived from a regulated broker's real-time feed
and exchange-traded futures. They are not an official exchange settlement or
benchmark price, with one exception: the daily `close` of a dated futures month
is the exchange settlement. The data is informational, not financial advice. Say
so if the user is about to settle a contract or trade on the number.

## When something fails

Errors carry a code and a message. Read the message and surface it as written.
The handling for each code is in [references/errors.md](references/errors.md).

## Never

- Quote a price from memory or without its unit, currency and time.
- Guess a symbol code, or drop an `unresolved` symbol without telling the user.
- Call once per symbol when one call can carry several.
- Retry a 401, 402, 403 or 404.
- Tell the user they may store or republish the data without checking the
  licence (see `commoditypriceapi-integration`).
- Echo, hardcode or persist an API key.
