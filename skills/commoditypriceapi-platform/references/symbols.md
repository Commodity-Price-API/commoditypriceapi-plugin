# Common symbols

A starting point, not the catalogue. The live list comes from `list_symbols`,
and is published at https://commoditypriceapi.com/symbols. Always confirm the
unit and currency from the `metadata` map of a result.

## Precious metals (USD per troy ounce)

| Commodity | Symbol |
|---|---|
| Gold | XAU |
| Silver | XAG |
| Platinum | XPT |
| Palladium | XPD |

## Energy

| Commodity | Symbol |
|---|---|
| WTI crude oil | WTIOIL-SPOT, WTIOIL-FUT |
| Brent crude oil | BRENTOIL-SPOT, BRENTOIL-FUT |
| Dubai crude | DBLC1 |
| Urals crude | URAL-OIL |
| Natural gas, US (USD per MMBtu) | NG-SPOT, NG-FUT |
| Natural gas, Dutch TTF (EUR per MWh) | TTF-GAS |
| Natural gas, UK | UK-GAS |
| LNG, Japan | LNG |
| Heating oil futures | HO-FUT |
| RBOB gasoline futures | RB-FUT |

## Industrial metals

| Commodity | Symbol |
|---|---|
| Copper (USD per pound, COMEX basis, not LME) | XCU-SPOT, XCU-FUT |
| Aluminium | AL-SPOT |
| Zinc | ZINC |
| Nickel | NICKEL-FUT |
| Tin | TIN |
| Lead | LEAD-SPOT |
| Iron ore | TIOC |

## Agriculture

| Commodity | Symbol |
|---|---|
| Wheat | ZW-SPOT, ZW-FUT |
| Corn | CORN |
| Soybeans | SOYBEAN-FUT |
| Oats | OAT-FUT |
| Rough rice | RR-FUT |
| Coffee, arabica | CA |
| Cocoa | CC |
| Sugar | LS |
| Cotton | CT |
| Palm oil | PO |
| Lumber | LB-FUT |

## Names that need a question first

- "Oil": WTI or Brent, spot or futures.
- "Gas": natural gas (which region) or gasoline.
- "Wheat", "copper": spot or futures.
- Anything not in this file: call `list_symbols`.

## The ten per-second symbols

These update every second and can return bid and ask: XAU, XAG, XPT, XPD,
XCU-SPOT, XCU-FUT, WTIOIL-SPOT, WTIOIL-FUT, BRENTOIL-SPOT, BRENTOIL-FUT. Every
other symbol updates as often as its market publishes, from every minute down to
monthly; the `updateInterval` field in `list_symbols` says which.

## Renamed symbols

Copper was renamed from HG to XCU. Old codes such as PL (platinum) resolve to the
current symbol and are reported in `unresolved` with `resolvedTo`.
