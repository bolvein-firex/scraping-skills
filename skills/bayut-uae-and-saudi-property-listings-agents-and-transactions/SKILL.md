---
name: bayut-uae-and-saudi-property-listings-agents-and-transactions
description: "Collect Bayut property listings for sale and rent across the UAE and Saudi Arabia, with prices, specs, locations, photos, agent and agency contacts, plus agent and agency profiles and Dubai Land Department transaction and rent records. Output fields: externalID, market, purpose, title, price and more, as JSON rows. Use it for requests like \"Bayut UAE\", or a CSV/JSON export of public Bayut data."
---

# Bayut UAE & Saudi Property Listings, Agents & Transactions

Collect Bayut property listings for sale and rent across the UAE and Saudi Arabia, with prices, specs, locations, photos, agent and agency contacts, plus agent and agency profiles and Dubai Land Department transaction and rent records.

- Actor: https://apify.com/crawlyth-forge/bayut-property-listings-agents (ID `crawlyth-forge~bayut-property-listings-agents`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/bayut-uae-and-saudi-property-listings-agents-and-transactions/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Bayut UAE
- a repeatable export of public Bayut data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `externalID`: External ID
- `market`: Market
- `purpose`: Purpose
- `title`: Title
- `price`: Price
- `currency`: Currency
- `propertyType`: Property Type
- `bedrooms`: Bedrooms
- `bathrooms`: Bathrooms
- `areaSqm`: Area Sqm
- `location.city`: Location.city
- `agent.name`: Agent.name
- `agency.name`: Agency.name
- `url`: Url

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search property listings, look up listing details, collect agent or agency profiles, pull Dubai Land Department transaction or rent records, or auto-route a list of Bayut URLs. |
| `market` | string | no | uae | United Arab Emirates (bayut.com) or Saudi Arabia (bayut.sa). Dubai transaction records come from the Dubai Land Department and are always UAE. |
| `language` | string | no | en | Language for titles, location names and amenities. English covers both markets; Arabic is available for Saudi Arabia and from the Arabic fields of UAE listings. |
| `purpose` | string | no | for-sale | Property purpose for search and profile-listing modes. |
| `locations` | array | no |  | City, community or building names (for example Dubai Marina), Bayut location slugs (for example /dubai/dubai-marina) or Bayut location IDs. |
| `searchQuery` | string | no |  | Optional free-text search across listing titles, reference numbers and listing IDs. |
| `searchUrls` | array | no |  | Optional Bayut for-sale or to-rent search URLs. Their purpose, property type, community and filters are used. Combine with the filters below; explicit filters win. |
| `propertyTypes` | array | no |  | Leave empty for all types. UAE and Saudi Arabia use different slugs for land; the actor maps them automatically. |
| `priceMin` | integer | no |  | Minimum asking price in the market currency (AED or SAR). |
| `priceMax` | integer | no |  | Maximum asking price in the market currency (AED or SAR). |
| `bedsMin` | integer | no |  | Minimum number of bedrooms. Use 0 for studios. |
| `bedsMax` | integer | no |  | Maximum number of bedrooms. |
| `bathsMin` | integer | no |  | Minimum number of bathrooms. |
| `areaMin` | integer | no |  | Minimum built-up area in square metres. |

31 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "locations": [
    "Dubai"
  ],
  "maxItems": 25,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~bayut-property-listings-agents/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~bayut-property-listings-agents/runs" \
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
