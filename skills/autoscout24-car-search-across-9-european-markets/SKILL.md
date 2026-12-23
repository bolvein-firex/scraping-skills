---
name: autoscout24-car-search-across-9-european-markets
description: "Search AutoScout24 car listings across eight HTML markets plus the Swiss API by make, price, mileage, fuel type and body type, fetch full detail records for listing URLs, replay search/dealer URLs, or resolve listing IDs. Output fields: title, make, priceEur, priceAmount, priceCurrency and more, as JSON rows. Use it for requests like \"AutoScout24 car search across 9 european markets\", or a CSV/JSON export of public AutoScout24 data."
---

# AutoScout24 Car Search Across 9 European Markets

Search AutoScout24 car listings across eight HTML markets plus the Swiss API by make, price, mileage, fuel type and body type, fetch full detail records for listing URLs, replay search/dealer URLs, or resolve listing IDs.

- Actor: https://apify.com/nimbryxo-studio/autoscout24-car-search-across-9-european-markets (ID `nimbryxo-studio~autoscout24-car-search-across-9-european-markets`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/autoscout24-car-search-across-9-european-markets/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Price used cars against the current market](https://www.youtube.com/shorts/1r36QCIaT5w)

## When to use

Use this skill when the user wants:

- AutoScout24 car search across 9 european markets
- a repeatable export of public AutoScout24 data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `id`: ID
- `title`: Title
- `make`: Make
- `model`: Model
- `year`: Year
- `priceEur`: Price (EUR)
- `priceAmount`: Price
- `priceCurrency`: Currency
- `mileageKm`: Mileage (km)
- `fuelType`: Fuel
- `transmission`: Transmission
- `sellerName`: Seller
- `sellerType`: Seller type
- `city`: City
- `countryCode`: Country
- `listingUrl`: Listing URL
- `createdAt`: Created

All 145 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchCars | What to do: search by filters, fetch listing URLs, replay search URLs, read dealer inventory, or resolve listing IDs. |
| `make` | string | no |  | Car brand/manufacturer to filter by (e.g. BMW, Mercedes-Benz, Volkswagen, Audi, Toyota). |
| `model` | string | no |  | Model name to filter (e.g. 3 Series, Golf, A4). Leave empty for all models. |
| `searchQuery` | string | no |  | Free-text keyword applied to the search (e.g. panoramic, quattro). |
| `yearFrom` | integer | no |  | Minimum first registration year (1900-2026). |
| `yearTo` | integer | no |  | Maximum first registration year (1900-2026). |
| `priceFrom` | integer | no |  | Minimum price in the selected market's currency (EUR everywhere except Switzerland, which uses CHF). |
| `priceTo` | integer | no |  | Maximum price in the selected market's currency. |
| `mileageMax` | integer | no |  | Maximum mileage in kilometres. |
| `fuelType` | string | no |  | Fuel type filter. 'hybrid' matches all hybrid and plug-in hybrid listings. |
| `transmission` | string | no |  | Transmission type filter. |
| `country` | string | no | de | Market to search. 'all' loops the 8 HTML markets plus Switzerland. '.com' is URL-only and is not part of 'all'. |
| `condition` | string | no |  | Vehicle condition. N=new, U=used, J=young used, O=oldtimer, D=demonstrator, S=other. Sent as `offer`, never `ustate`. |
| `bodyType` | string | no |  | Vehicle body type filter. |

36 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "make": "BMW",
  "maxItems": 25,
  "mode": "searchCars",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~autoscout24-car-search-across-9-european-markets/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~autoscout24-car-search-across-9-european-markets/runs" \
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
