---
name: vivareal-colombia-real-estate-listings-by-city-and-price
description: "Scrape VivaReal Brazil by city and neighborhood for sale or rent. Get BRL prices, condo fee, IPTU, areas, rooms, coordinates, amenities, all photos, advertiser contacts, WhatsApp, and listing URLs. Look up listings by URL or ID for full details. Output fields: title, price, condoFee, area, totalArea and more, as JSON rows. Use it for requests like \"VivaReal brazil real estate listings\", or a CSV/JSON export of public VivaReal data."
---

# VivaReal Brazil Real Estate Listings by City & Price

Scrape VivaReal Brazil by city and neighborhood for sale or rent. Get BRL prices, condo fee, IPTU, areas, rooms, coordinates, amenities, all photos, advertiser contacts, WhatsApp, and listing URLs. Look up listings by URL or ID for full details.

- Actor: https://apify.com/dataspryva/vivareal-colombia-real-estate-listings-by-city (ID `dataspryva~vivareal-colombia-real-estate-listings-by-city`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/vivareal-colombia-real-estate-listings-by-city-and-price/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put apartment prices in one sheet](https://www.youtube.com/shorts/F1klh4jCh3Q)

## When to use

Use this skill when the user wants:

- VivaReal brazil real estate listings
- a repeatable export of public VivaReal data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `price`: Price
- `currency`: Currency
- `condoFee`: Condo Fee
- `area`: Area
- `totalArea`: Total Area
- `bedrooms`: Bedrooms
- `bathrooms`: Bathrooms
- `parkingSpaces`: Parking Spaces
- `city`: City
- `neighborhood`: Neighborhood
- `propertyType`: Property Type
- `listingUrl`: Listing Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | sale | Search a Brazilian city for sale/rent listings, or fetch specific listings by URL or ID. |
| `city` | string | no | São Paulo | Brazilian city to search, for example São Paulo, Rio de Janeiro, or Belo Horizonte. Use with State. |
| `state` | string | no | SP | Brazilian state (UF) that contains the city. |
| `neighborhood` | string | no |  | Optional neighborhood within the city, for example Pinheiros or Copacabana. |
| `propertyType` | string | no | ANY | Filter by property type. Legacy values TERRAIN and COMMERCIAL still work. |
| `usageType` | string | no | ANY | Residential, commercial, or any usage. |
| `listingType` | string | no | USED | Used resale listings, new-development listings, or both. |
| `priceMin` | integer | no |  | Minimum price in Brazilian reais. Not Colombian pesos. |
| `priceMax` | integer | no |  | Maximum price in Brazilian reais. Not Colombian pesos. |
| `bedroomsMin` | integer | no |  | Minimum number of bedrooms. |
| `bedroomsMax` | integer | no |  | Maximum number of bedrooms. |
| `bathroomsMin` | integer | no |  | Minimum number of bathrooms. |
| `bathroomsMax` | integer | no |  | Maximum number of bathrooms. |
| `parkingMin` | integer | no |  | Minimum number of parking spaces. |

5 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "sale"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~vivareal-colombia-real-estate-listings-by-city/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~vivareal-colombia-real-estate-listings-by-city/runs" \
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
