# Errors

Every error has an HTTP status, a machine-readable `error` code and a `message`.
Through the MCP server it arrives as a tool error containing the same three
things. Failed calls are not counted against the quota.

| Status | Code | What it means | What to do |
|---|---|---|---|
| 400 | VALIDATION_ERROR | A parameter is missing or invalid: symbols, date format, date range, interval, start time, breakdown option | Fix the input and call again. The message names the parameter. |
| 400 | BAD_REQUEST | The symbol has no intraday data (it updates less often than every 10 minutes) | Use daily data instead. |
| 401 | UNAUTHORIZED | No API key was sent | Help the user connect or sign in. Do not retry. |
| 402 | PAYMENT_REQUIRED | One of: the trial ended or there is no active subscription; too many symbols for the plan; the endpoint is not on the plan | Read the message to see which. Split the symbols, or offer an alternative tool, or tell the user which plan includes it. Do not retry unchanged. |
| 403 | LIMIT_REACHED | The monthly request quota is used up | Call `get_usage`, tell the user, and stop. The quota resets on the billing date. |
| 404 | USER_NOT_FOUND | The API key is invalid or was regenerated | Ask the user to reconnect with the current key from the dashboard. Do not retry. |
| 404 | SYMBOL_NOT_FOUND | None of the requested symbols resolved | Read `unresolved` for suggestions, or call `list_symbols`. |
| 404 | QUOTE_NOT_FOUND | The quote currency is not supported | See https://commoditypriceapi.com/currency for the list. |
| 404 | RATE_NOT_FOUND, DATA_NOT_FOUND | The symbols are valid but have no data for that date or range | Try an earlier date or a wider range. Contract-month history begins in October 2026. |
| 429 | TOO_MANY_REQUESTS | Per-minute limit, on the legacy Lite plan only | Wait a minute, then continue one call at a time. |
| 500 | SERVER_ERROR | Internal error | Retry once after a short pause. If it repeats, report it. |

## Partial results are not errors

A call where some symbols resolved and others did not succeeds, and lists the
missing ones in `unresolved`. Use the rates that came back and say which symbols
are missing and why.

## Session errors from the hosted MCP server

- "Your CommodityPriceAPI key was reset" or "session has ended": the user must
  re-authenticate the server in their client, then retry.
- A timeout or "unreachable" result: the API did not answer in time. Retry once.

## Still stuck

Support: https://commoditypriceapi.com/support. Full error reference:
https://commoditypriceapi.com/docs#errors-and-codes.
