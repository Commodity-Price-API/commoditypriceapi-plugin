---
name: commodity-unit-conversion
description: >
  Use this skill when a commodity price or quantity has to be converted or
  valued: gold or silver per gram, kilogram or tola, a karat purity such as 22k
  or 18k, the value of jewellery, coins, bars or scrap by weight, copper per
  kilogram or per tonne, grain per tonne instead of per bushel, oil per litre or
  per gallon, gas in MWh instead of MMBtu, a price in another currency, or the
  cost of a quantity of any commodity. Also use it before comparing two
  commodities quoted in different units.
license: MIT
compatibility: >
  Needs the CommodityPriceAPI MCP server for the live price. Conversion into
  another currency needs the Standard plan or above.
metadata:
  version: "1.0.0"
  homepage: "https://commoditypriceapi.com"
---

# Commodity unit conversion

Commodity prices are quoted in trade units: troy ounces, pounds, barrels,
bushels. Users think in grams, kilograms, tonnes and litres. Most wrong answers
about commodity prices are unit mistakes.

Follow the `commoditypriceapi-platform` skill for symbols and errors.

## Method

1. **Fetch the live price** and read its unit and currency from the `metadata`
   map. Never assume the unit.
2. **Let the API convert when it can** (next section).
3. **Otherwise convert with the factors below,** using a code tool or showing
   the arithmetic.
4. **Show the working:** the source price with its unit, the factor, and the
   result. Round only at the end.
5. **Say what the result is:** a mid-market price at a stated time, not a retail
   price.

Direction check: a price per larger unit is a larger number. If per-kilogram
gold comes out lower than per-gram gold, the factor is upside down.

## What the API converts for you

- **Gold per gram, per tola, and per gram at each karat (24k down to 8k):** the
  breakdown option of `get_gold_price`.
- **Silver per gram and per tola:** the breakdown option of `get_silver_price`.
- **Another currency:** the quote currency option of the latest-rate tools, on
  the Standard plan and above. On Basic the option is ignored and the price
  stays in the default currency, so read the returned currency before stating
  it. The historical, time-series, fluctuation and intraday tools do not
  convert currency.

Prefer these to your own arithmetic. In the breakdowns, bid and ask stay per
troy ounce.

## Precious metals

| From | To | Factor |
|---|---|---|
| per troy ounce | per gram | divide by 31.1035 |
| per troy ounce | per kilogram | multiply by 32.1507 |
| per troy ounce | per tola | divide by 2.66667 (1 tola = 11.6638 g) |
| per troy ounce | per avoirdupois ounce (28.3495 g) | multiply by 0.911458 |
| 24k price | N-karat price | multiply by N / 24 |

- **A troy ounce is not a kitchen ounce.** It is 31.1035 g; the ordinary ounce
  is 28.3495 g. Metals are always in troy ounces.
- **Karat is purity:** 24k is pure, 22k is 91.67%, 18k is 75%, 14k is 58.33%.
  Millesimal fineness works the same way: 916 is 91.6%, 750 is 75%.
- **"Carat" for gemstones is a weight (0.2 g) and has nothing to do with gold
  purity.** The API's gold breakdown is by karat purity.

### Valuing an item

`value = weight in grams * purity * price of pure metal per gram`

For 50 g of 22k gold: `50 * (22 / 24) * 24k price per gram`, or use the API's
22k per-gram figure directly.

Always add that this is the metal's melt value at mid-market. A buyer pays less
(dealer margin, refining), and a jeweller charges more (making charges, tax,
premium). Do not present it as a buying or selling price.

## Weight units

| From | To | Factor |
|---|---|---|
| per pound | per kilogram | multiply by 2.20462 |
| per pound | per metric tonne | multiply by 2,204.62 |
| per hundredweight (cwt, 100 lb) | per metric tonne | multiply by 22.0462 |
| per short ton (2,000 lb) | per metric tonne | multiply by 1.10231 |
| US cents | US dollars | divide by 100 |

- **Copper is quoted per pound** on the COMEX basis. The per-tonne figure you
  derive is not the LME price; say so if the user expects LME.
- **Some symbols are quoted in US cents** (shown as "US Cent" in the currency).
  Convert to dollars before anything else. This is the most common hundredfold
  error.

## Grains: bushels to tonnes

A bushel is a volume; its weight depends on the crop.

| Crop | Pounds per bushel | Bushels per metric tonne |
|---|---|---|
| Wheat | 60 | 36.7437 |
| Soybeans | 60 | 36.7437 |
| Corn | 56 | 39.3683 |
| Oats | 32 | 68.8945 |

`price per tonne = price per bushel * bushels per tonne`

Rough rice is quoted per hundredweight, not per bushel. Confirm each symbol's
unit from `metadata`.

## Energy

| From | To | Factor |
|---|---|---|
| per barrel | per US gallon | divide by 42 |
| per barrel | per litre | divide by 158.987 |
| per US gallon | per litre | divide by 3.78541 |
| per MMBtu | per MWh | multiply by 3.41214 |
| per MWh | per MMBtu | divide by 3.41214 |
| per therm | per MMBtu | multiply by 10 |

- **Barrels to tonnes depends on the crude's density** (roughly 7.1 to 7.6
  barrels per tonne). Do not convert without a density or API gravity; ask, or
  state the assumption.
- **A crude oil price is not a pump price.** Dividing the barrel price by 159
  gives the crude cost per litre, before refining, distribution and tax.
- Gas benchmarks differ in both unit and currency: US natural gas is USD per
  MMBtu, Dutch TTF is EUR per MWh. Convert both before comparing them.

## Other

- Lumber is per thousand board feet (Mbf). One Mbf is 2.35974 cubic metres.
- For a unit not listed here, do not improvise a factor. Say which unit the
  price is in and ask, or look the factor up.

## Currency

- Use the API's quote currency option for live prices where the plan allows.
- If it is not available, convert only with an exchange rate from a named
  source and date, and label the result as converted by you. Do not use an
  exchange rate from memory.
- A past price must be converted at that date's exchange rate, not today's.
