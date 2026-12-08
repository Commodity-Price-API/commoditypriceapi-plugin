---
name: commoditypriceapi-integration
description: >
  Use this skill when the user is writing, reviewing or debugging code that
  calls the CommodityPriceAPI REST API: adding commodity, gold, silver or oil
  prices to a website, app, backend, spreadsheet, bot or data pipeline, building
  a price widget, ticker, calculator or alert, choosing a polling interval,
  handling API errors, or asking which plan a use case needs. Covers
  authentication, endpoints, request budgeting, caching, error handling and the
  data licence terms that decide what the code is allowed to do.
license: MIT
compatibility: >
  Applies to any language. No MCP server needed. Needs a CommodityPriceAPI key
  to run the code.
metadata:
  version: "1.0.0"
  homepage: "https://commoditypriceapi.com"
---

# CommodityPriceAPI integration

Write code against the CommodityPriceAPI REST API that is correct, stays inside
the plan's quota, and does what the user's licence allows.

Endpoints, parameters and response shapes are in
[references/endpoints.md](references/endpoints.md). The maintained reference is
https://commoditypriceapi.com/docs.md; check it when something here looks out of
date.

## Basics

- Base URL: `https://api.commoditypriceapi.com/v3`. The version is in the path.
- Every endpoint is a `GET` that returns JSON.
- Authenticate with the header `x-api-key: <key>`. A query parameter `apiKey`
  also works; prefer the header, because URLs end up in logs.
- All dates and times are UTC.

## The key stays on the server

Never put the key in browser JavaScript, a mobile app bundle, or a public
repository. A price widget on a website calls the user's own backend, and the
backend calls the API.

Read the key from an environment variable or a secret manager. Do not hardcode
it, and do not print it in logs or error messages.

## Budget the requests first

Plans have a monthly request quota and no per-minute limit, so the design
question is how often to call. Work it out before writing the loop.

`calls per month = (number of symbols / symbols per request, rounded up) * calls per hour * 730`

| Plan | Requests per month | Symbols per request | One request every |
|---|---|---|---|
| Basic | 8,000 | 5 | 5.5 minutes |
| Standard | 40,000 | 10 | 66 seconds |
| Advanced | 100,000 | 20 | 27 seconds |

The last column is the fastest steady polling a single request stream can
sustain for a whole month. Two streams halve it.

- **Put every symbol in one request,** up to the plan limit. One request is one
  unit of quota whatever it carries.
- **Poll no faster than the data changes.** Only ten symbols update every
  second; most update per minute or slower, some monthly. The `updateInterval`
  field from `/symbols` says which.
- **Cache on the server and serve all users from the cache.** Never make one
  API call per page view or per user.
- Only successful responses count. Errors are not billed.
- Read the remaining quota from `/usage` and expose it in monitoring.

Plan figures change; confirm them at https://commoditypriceapi.com/pricing.md.

## Check the licence before designing storage or display

The plan decides what the code may do with the data, not only how much it can
fetch. Raise this early; it changes the architecture.

| The user wants to | Needs |
|---|---|
| Use prices internally, for research or analysis | Any plan |
| Use the data inside a commercial product and show users something derived from it | Standard or above |
| Show the prices themselves to users, redistribute or resell them | Enterprise distribution licence |
| Cache prices in memory | Any plan |
| Store prices in a permanent database | Enterprise |

So do not write code that saves responses to a database table for a user on
Basic, Standard or Advanced. Use an in-memory cache with an expiry, and tell
them why. The terms are at https://commoditypriceapi.com/terms; point the user
there for anything borderline rather than interpreting it yourself.

## Handle responses correctly

- **200 and 206 are both success.** 206 means some symbols were not returned;
  they are listed in `unresolved`. Code that treats only 200 as success throws
  away valid data.
- **Read `unresolved` on every rate response.** An entry with `resolvedTo` means
  the rate is in `rates` under a different key than the one sent. Look rates up
  by the resolved symbol.
- **Take the unit and currency from `metadata`.** Do not hardcode "USD per
  ounce". Some symbols are in US cents, EUR or other currencies.
- **A historical request can return an earlier date.** `rates.<symbol>.date` is
  the date the rate belongs to. Store and display that, not the requested date.
- **Time series omit days without data.** Do not assume consecutive dates.
- **Gated endpoints return 402** on lower plans. The `quote` parameter is
  different: on Basic it is silently ignored, so check the returned currency.

## Handle errors

The error body has `code`, `error` and `message`.

| Status | Do |
|---|---|
| 400 | Fix the request. Do not retry. Log `message`. |
| 401 | The key was not sent. Configuration bug. |
| 402 | Plan does not cover this (endpoint, symbol count, or no subscription). Do not retry. |
| 403 LIMIT_REACHED | Quota exhausted. Stop polling until the billing date; serve the cache. |
| 404 USER_NOT_FOUND | The key is invalid. Do not retry. |
| 404 SYMBOL_NOT_FOUND, QUOTE_NOT_FOUND | Fix the symbol or currency. `unresolved` holds suggestions. |
| 404 RATE_NOT_FOUND, DATA_NOT_FOUND | No data for that date or range. A normal outcome, not a failure. |
| 429 | Legacy Lite plan only. Back off for a minute. |
| 5xx, timeouts | Retry with exponential backoff, at most three times, then serve the cache. |

Retry only 5xx and network errors. Retrying a 4xx never succeeds.

Set a request timeout (10 to 15 seconds). When the API is unreachable, serve the
last cached value with its timestamp instead of failing the page.

## Larger jobs

- **Time series:** at most 365 days per request. Loop over year-long windows.
- **Intraday:** one symbol and one UTC day per request, at most 100 points. Page
  by passing `nextStartTime` back as `startTime` until it is `null`.
- **Futures curve:** list the months with `/symbols?underlying=...`, then request
  them in chunks of the plan's symbol limit.
- Run these sequentially and print the request count before starting.

## Minimal example

```python
import os
import requests

BASE = "https://api.commoditypriceapi.com/v3"
session = requests.Session()
session.headers["x-api-key"] = os.environ["COMMODITYPRICEAPI_KEY"]


def latest(symbols: list[str]) -> dict:
    resp = session.get(
        f"{BASE}/rates/latest",
        params={"symbols": ",".join(symbols)},
        timeout=15,
    )
    if resp.status_code not in (200, 206):
        body = resp.json()
        raise RuntimeError(f"{resp.status_code} {body.get('error')}: {body.get('message')}")
    data = resp.json()
    for sent, info in data.get("unresolved", {}).items():
        if "resolvedTo" not in info:
            print(f"no rate for {sent}: {info.get('message')}")
    return data


data = latest(["XAU", "BRENTOIL-SPOT"])
for symbol, rate in data["rates"].items():
    meta = data["metadata"][symbol]
    print(f"{symbol}: {rate} {meta['quote']} per {meta['unit']}")
```

Adapt it to the user's language and framework. Keep the four things it shows:
the key from the environment, a timeout, 206 treated as success, and unit and
currency read from the response.

## Testing

- Unit-test against saved responses, not the live API, so the test suite does
  not spend quota.
- Include a 206 response, a `resolvedTo` entry, a 402 and a 403 in the fixtures.
  These are the cases integrations get wrong.

## Never

- Ship the API key to a browser or commit it.
- Poll per user or per page view.
- Persist prices to a database without confirming the user has the licence for it.
- Treat 206 as a failure, or a 4xx as retryable.
- Hardcode a unit or currency.
