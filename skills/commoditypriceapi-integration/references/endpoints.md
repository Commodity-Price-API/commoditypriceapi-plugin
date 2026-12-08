# Endpoints (v3)

Base URL: `https://api.commoditypriceapi.com/v3`. All are `GET`, return JSON,
and need the `x-api-key` header. The maintained reference is
https://commoditypriceapi.com/docs.md.

| Endpoint | Purpose | Plan |
|---|---|---|
| `/usage` | Plan, quota, requests used | all |
| `/symbols` | Symbol catalogue | all |
| `/rates/latest` | Latest rate, one or more symbols | all |
| `/rates/latest/{symbol}` | Per-second rate with bid and ask | all |
| `/rates/historical` | Open/high/low/close on one date | all |
| `/rates/time-series` | Daily open/high/low/close over a range | Standard and above |
| `/rates/fluctuation` | Change between two dates | Standard and above |
| `/rates/intraday` | One symbol through one day | Advanced, Enterprise |

## GET /usage

```json
{ "plan": "basic", "quota": 8000, "used": 0 }
```

## GET /symbols

Optional parameters: `underlying` (contract months of one continuous futures
symbol, such as `WTIOIL-FUT`), `contract` (`futures` or `spot`),
`includeExpired` (`true` to include expired contract months).

Each symbol has `symbol`, `name`, `description`, `category`, `currency`
(`code`, `name`, `symbol`), `unit` (`symbol`, `name`), `status` (`active`,
`inactive`, `expired`) and `updateInterval` (`PER_SECOND`, `PER_MINUTE`,
`PER_10_MINUTES`, `PER_HOUR`, `PER_DAY`, `PER_WEEK`, `PER_MONTH`,
`PER_6_MONTHS`). Contract months add `contract`, `deliveryMonth` (`YYYY-MM`),
`expiresAt` (`YYYY-MM-DD`) and `underlying`.

The catalogue changes rarely. Fetch it once and cache it for a day.

## GET /rates/latest

Parameters: `symbols` (required, comma-separated, up to the plan limit),
`quote` (optional currency, Standard and above), `metadata` (`false` to omit).

```json
{
  "success": true,
  "timestamp": 1703866777,
  "rates": { "WTIOIL-FUT": 72.29, "XAU": 2066.98 },
  "metadata": {
    "XAU": { "unit": "T.oz", "quote": "USD" },
    "WTIOIL-FUT": { "unit": "Bbl", "quote": "USD" }
  }
}
```

`timestamp` is Unix seconds. A `warning` field appears when conversion to the
requested `quote` is temporarily unavailable; rates are then in default
currencies. `unresolved` may be present (see below).

## GET /rates/latest/{symbol}

Exactly one of the ten per-second symbols: XAU, XAG, XPT, XPD, XCU-SPOT,
XCU-FUT, WTIOIL-SPOT, WTIOIL-FUT, BRENTOIL-SPOT, BRENTOIL-FUT. Any other symbol
returns 400; use `/rates/latest`.

Parameters: `quote`, `metadata`, and `include`: `gram` or `tola` for XAG, XPT
and XPD; `gram`, `tola` or `carat` for XAU. Copper and oil take no `include`.

```json
{
  "success": true,
  "timestamp": 1792040400,
  "rates": {
    "XAU": {
      "rate": 4441.27,
      "bid": 4440.9,
      "ask": 4441.64,
      "carats": { "24k_per_gram": 142.79, "22k_per_gram": 130.8909, "18k_per_gram": 107.0925 }
    }
  },
  "metadata": { "XAU": { "unit": "T.oz", "quote": "USD" } }
}
```

Here `rates.<symbol>` is an object, not a number. With `include=gram` or
`include=tola` it gains a `gram` or `tola` field. `carats` holds per-gram prices
keyed `24k_per_gram` down to `8k_per_gram`. `bid` and `ask` stay per troy ounce.

## GET /rates/historical

Parameters: `symbols` (required), `date` (required, `YYYY-MM-DD`, back to
1990-01-01 for most commodities).

```json
{
  "success": true,
  "date": "2019-01-04",
  "rates": {
    "XAU": { "date": "2019-01-04", "open": 1295.17, "high": 1298.49, "low": 1276.6, "close": 1284.81 }
  }
}
```

If a symbol has no rate on that date, the most recent earlier rate is returned
with its own `date`. Monthly commodities have `close` only.

## GET /rates/time-series

Parameters: `symbols`, `startDate`, `endDate` (all required). Maximum span 365
days.

```json
{
  "success": true,
  "startDate": "2023-12-08",
  "endDate": "2023-12-13",
  "rates": {
    "2023-12-08": { "XAU": { "open": 2027.93, "high": 2033.89, "low": 1994.49, "close": 2004.35 } },
    "2023-12-12": { "XAU": { "open": 1982.79, "high": 1996.48, "low": 1977.09, "close": 1982.44 } }
  }
}
```

Keyed by date, then symbol. Only dates with data appear.

## GET /rates/fluctuation

Parameters: `symbols`, `startDate`, `endDate` (all required). No limit on the
range.

```json
{
  "success": true,
  "startDate": "2023-12-08",
  "endDate": "2023-12-13",
  "rates": {
    "XAU": { "startRate": 2004.35, "endRate": 2032.68, "change": 28.33, "changePercent": 1.41 }
  }
}
```

Values are rounded to two decimals. For monthly commodities the change runs
between the first day of the start month and the first day of the end month.

## GET /rates/intraday

Parameters: `symbols` (required, exactly one), `interval` (required: `1m`, `5m`,
`10m`, `15m`, `30m`, `45m`, `1h`, `2h`, `4h`, `8h`, `12h`, `1d`), `date`
(required, UTC day), `startTime` (optional, `HH:mm`, must fall on a mark of the
interval), `metadata`. No `quote`.

```json
{
  "success": true,
  "symbol": "XAU",
  "date": "2026-10-14",
  "interval": "1h",
  "startTime": "18:00",
  "count": 3,
  "nextStartTime": null,
  "rates": {
    "2026-10-14T18:00:00Z": 3961.27,
    "2026-10-14T19:00:00Z": 3958.84,
    "2026-10-14T20:00:00Z": 3963.1
  },
  "metadata": { "XAU": { "unit": "T.oz", "quote": "USD" } }
}
```

At most 100 points per response. Pass `nextStartTime` as the next `startTime`
until it is `null`. Each point is the rate at that mark, not a bar. Only symbols
updated every second, minute or 10 minutes have intraday data; symbols updated
every 10 minutes accept only intervals that are multiples of 10 minutes.

## The `unresolved` object

On latest, intraday, historical, time-series and fluctuation responses, keyed by
the symbol sent:

```json
{
  "unresolved": {
    "GOLD": { "message": "...", "resolvedTo": "XAU" },
    "ZW": { "message": "Did you mean ZW-SPOT (Wheat Spot) or ZW-FUT (Wheat Futures)?", "suggestions": ["ZW-SPOT", "ZW-FUT"] }
  }
}
```

- `resolvedTo`: a single match was substituted; the rate is under that symbol.
  Status 200.
- `suggestions`: ambiguous or unknown; no rate returned for it. Status 206 if
  other symbols were returned, 404 `SYMBOL_NOT_FOUND` if none were.
- `expiredOn`: a futures contract month past its last trading day.

Symbols are case-insensitive; whitespace and duplicates are ignored.

## Error body

```json
{
  "timestamp": "2026-09-08T09:00:00.000Z",
  "path": "/rates/latest",
  "code": 404,
  "error": "SYMBOL_NOT_FOUND",
  "message": "The symbol is not supported, please visit the documentation for a list of supported symbols"
}
```

Error codes: `VALIDATION_ERROR`, `BAD_REQUEST` (400), `UNAUTHORIZED` (401),
`PAYMENT_REQUIRED` (402), `LIMIT_REACHED` (403), `USER_NOT_FOUND`,
`SYMBOL_NOT_FOUND`, `QUOTE_NOT_FOUND`, `RATE_NOT_FOUND`, `DATA_NOT_FOUND` (404),
`TOO_MANY_REQUESTS` (429), `SERVER_ERROR` (500).
