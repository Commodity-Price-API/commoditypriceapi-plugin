# CommodityPriceAPI plugin for Claude

Live, intraday and historical prices for 520+ commodity symbols in Claude:
precious and industrial metals, crude oil and refined products, natural gas,
agriculture, and dated futures contract months. Data comes from
[CommodityPriceAPI](https://commoditypriceapi.com), with history back to 1990.

Ask Claude for a price, a market report, a trend analysis, a futures curve or a
unit conversion, and it answers from live data instead of from memory.

## What's included

**MCP server.** The plugin connects Claude to the hosted CommodityPriceAPI
server at `https://mcp.commoditypriceapi.com/mcp`. It provides nine read-only
tools: latest rates, gold and silver prices with bid and ask, intraday rates,
historical rates, time series, fluctuation, the symbol list, and account usage.

**Skills.** Six skills teach Claude how to use those tools well:

| Skill | Use it for |
|---|---|
| `commoditypriceapi-platform` | Any price lookup: picking the right symbol and tool, plan limits, request quota, reading results, handling errors. |
| `commodity-market-report` | Daily, weekly or monthly briefings on a set of commodities. |
| `commodity-price-analysis` | Trends, volatility, drawdown, correlation, ratios and spreads, CSV exports. |
| `commodity-futures-curve` | Forward curves, contango and backwardation, calendar spreads, contract months and expiry. |
| `commodity-unit-conversion` | Prices per gram, tola, karat, kilogram, tonne or litre; valuing gold and silver by weight; currency. |
| `commoditypriceapi-integration` | Writing code against the REST API: authentication, request budgeting, caching, errors, licence terms. |

## Setup

1. Install the plugin in Claude Code:

   ```
   /plugin install commoditypriceapi --marketplace Commodity-Price-API/commoditypriceapi-plugin
   ```
2. Open your MCP servers list (`/mcp` in Claude Code), choose
   `commoditypriceapi`, and sign in.
3. Enter your CommodityPriceAPI key on the sign-in page.

You need a CommodityPriceAPI account. New accounts get a 7-day trial on the
Basic plan with no card: [sign up](https://commoditypriceapi.com/auth/signup).
Some tools need a higher plan: time series, fluctuation and currency conversion
need Standard, and intraday rates need Advanced. See
[pricing](https://commoditypriceapi.com/pricing).

## Examples

- "What is 22 karat gold per gram right now?"
- "Give me a weekly commodities report for metals and energy."
- "Chart the gold-silver ratio over the last two years."
- "Show the WTI forward curve for the next 24 months. Is it in contango?"
- "Wheat is quoted per bushel. What is that per metric tonne?"
- "Add a gold price ticker to my Next.js site. I am on the Basic plan."

## What this plugin does and sends

- It contains only Markdown skill files, a manifest and an icon. It has no
  hooks, no scripts, no commands and no executable code.
- The only network connection is to `https://mcp.commoditypriceapi.com`, the
  MCP server operated by CommodityPriceAPI. Tool calls send the symbols, dates
  and options of the request, and nothing from your files or conversation
  beyond that.
- Sign-in uses OAuth. Your API key is entered on the CommodityPriceAPI sign-in
  page, is not stored in any plugin file, and is not shown to Claude.
- All tools are read-only. The plugin cannot change anything in your account.
- Each successful tool call counts as one request against your plan's monthly
  quota.

Prices are mid-market derived prices, not official exchange settlements, and
are informational only, not financial advice.

## Links

- Documentation: <https://commoditypriceapi.com/docs>
- MCP setup guide: <https://commoditypriceapi.com/integrations/mcp>
- Support: <https://commoditypriceapi.com/support>
- Privacy policy: <https://commoditypriceapi.com/privacy-policy>
- Terms: <https://commoditypriceapi.com/terms>

## License

[MIT](LICENSE)
