---
name: trading-economics-market-indicator-and-calendar-scraper
description: "Collect commodity, currency, bond and index quotes, economic indicators, forecasts and calendar events from Trading Economics, plus FRED mortgage, rate and inflation series and daily scrap metal prices from iScrap App. Output fields: source, name, indicatorName, metalName, priceValue and more, as JSON rows. Use it for requests like \"Trading economics, FRED\", or a CSV/JSON export of public Trading Economics data."
---

# Trading Economics, FRED & Scrap Metal Price Data

Collect commodity, currency, bond and index quotes, economic indicators, forecasts and calendar events from Trading Economics, plus FRED mortgage, rate and inflation series and daily scrap metal prices from iScrap App.

- Actor: https://apify.com/dataspryva/trading-economics-market-indicator-and-calendar (ID `dataspryva~trading-economics-market-indicator-and-calendar`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/trading-economics-market-indicator-and-calendar-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your crypto quote sheet can refresh](https://www.youtube.com/shorts/RkCCLYJi_8Y)

## When to use

Use this skill when the user wants:

- Trading economics, FRED
- a repeatable export of public Trading Economics data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `indicatorName`: Indicator Name
- `metalName`: Metal Name
- `country`: Country
- `category`: Category
- `last`: Last
- `priceValue`: Price Value
- `value`: Value
- `changePercent`: Change Percent
- `unit`: Unit
- `referenceDate`: Reference Date
- `date`: Date

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | markets | Which surface/mode to collect. Source-specific modes are listed after the 14 Trading Economics modes; legacy mode names (getMortgageRates, topPrices, metalDetail, etc.) are… |
| `source` | string | no | tradingEconomics | Which upstream data source to query. If omitted, the source is inferred from source-specific modes (for example FRED bundles/legacy modes or iScrap modes) and pasted URLs… |
| `marketType` | string | no | commodities | (mode=markets, source=tradingEconomics) Which live market table to collect. |
| `category` | string | no |  | (mode=markets, source=tradingEconomics) Restrict the market table to one category or region. |
| `countries` | array | no | [] | One or more countries. TE country modes use the country slugs below (required for countryIndicators, countryForecast, creditRatingHistory and bondYields; optional for calendar… |
| `indicatorCategory` | string | no |  | (mode=countryIndicators, countryForecast) Restrict country indicators or forecasts to one category. |
| `rankingIndicators` | array | no | ["interest-rate"] | (mode=indicatorRanking, source=tradingEconomics) One or more indicators to rank across every country. |
| `indicatorHistoryUrls` | array | no | [] | (mode=indicatorHistory) Trading Economics indicator pages as full URLs or `country/indicator-slug`, e.g. `united-states/inflation-cpi`. |
| `marketSymbols` | array | no | [] | (mode=marketHistory) Symbols such as `CL1:COM`, `AAPL:US`, `USGG10YR:IND` or full Trading Economics market URLs. Up to 100 symbols. |
| `forecastAssetClass` | string | no | commodity | Which public forecast table to collect. |
| `searchQuery` | string | no |  | (mode=search, source=tradingEconomics) Keyword used to resolve indicators and markets, e.g. `gold`, `inflation`, `EURUSD`. Required for mode=search. |
| `historySpan` | string | no | 5y | (history modes) How far back to fetch historical series. `max` returns the full available history. |
| `marketInterval` | string | no | auto | (mode=marketHistory) Intraday or daily interval for market history. Leave on `auto` to use the span's natural frequency. |
| `fredSeriesIds` | array | no | [] | (source=fred, mode=fredSeries) FRED series IDs such as MORTGAGE30US, FEDFUNDS, CPIAUCSL, UNRATE or full `https://fred.stlouisfed.org/series/` URLs. |

19 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "gold",
  "historySpan": "1y",
  "maxItems": 25,
  "mode": "markets"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~trading-economics-market-indicator-and-calendar/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~trading-economics-market-indicator-and-calendar/runs" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d @references/example-input.json)
RUN_ID=$(echo "$RUN" | jq -r '.data.id'); DATASET=$(echo "$RUN" | jq -r '.data.defaultDatasetId')
curl -s "https://api.apify.com/v2/actor-runs/$RUN_ID?waitForFinish=60" -H "Authorization: Bearer $APIFY_TOKEN" | jq -r '.data.status'
curl -s "https://api.apify.com/v2/datasets/$DATASET/items?format=json" -H "Authorization: Bearer $APIFY_TOKEN" > output.json
```

## Cost and limits

- Apify bills the Actor's usage on your account; the Actor's Pricing tab shows the current price.
- Keep the limit in the input small for a first run.

## Guardrails

- Public data only. Do not pass cookies, sessions or private account data.
- Do not use the output for spam, harassment or unlawful discrimination.
- Check the target site's terms and local law before running at scale.
