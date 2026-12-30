---
name: imovirtual-portugal-rent-and-sale-listing-scraper
description: "Scrape Imovirtual rent and sale listings across Portugal: apartments, houses, land, garages, commercial space, offices, warehouses, rooms and developments, filtered by location, price, area, typology and features, with photos and agency details. Output fields: title, price, area, bedrooms, typology and more, as JSON rows. Use it for requests like \"Imovirtual portugal rent scraper\", or a CSV/JSON export of public Imovirtual data."
---

# Imovirtual Portugal Rent & Sale Listing Scraper

Scrape Imovirtual rent and sale listings across Portugal: apartments, houses, land, garages, commercial space, offices, warehouses, rooms and developments, filtered by location, price, area, typology and features, with photos and agency details.

- Actor: https://apify.com/crawlyth-forge/imovirtual-portugal-rent-and-sale-listing-scraper (ID `crawlyth-forge~imovirtual-portugal-rent-and-sale-listing-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/imovirtual-portugal-rent-and-sale-listing-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Imovirtual portugal rent scraper
- a repeatable export of public Imovirtual data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `price`: Price
- `currency`: Currency
- `area`: Area
- `bedrooms`: Bedrooms
- `typology`: Typology
- `rooms`: Rooms
- `propertyType`: Property Type
- `transactionType`: Transaction Type
- `city`: City
- `parish`: Parish
- `agencyName`: Agency Name
- `dateCreated`: Date Created
- `listingUrl`: Listing Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | forRent | How to find listings. Browse rent or sale listings, search by keyword, or paste Imovirtual URLs. |
| `propertyType` | string | no | apartment | Property category. Any type searches every category one by one. |
| `transactionType` | string | no | rent | Rent or sale for mode=search. The For rent and For sale modes set this automatically. |
| `location` | string | no | Lisboa | City, district, council or parish. Examples: Lisboa, Porto, Faro, lisboa/sintra, lisboa/lisboa/benfica. Leave empty for all Portugal. |
| `searchQuery` | string | no |  | Optional words to find in listing descriptions, e.g. piscina, varanda, garagem. Also used by mode=search. |
| `minPrice` | integer | no |  | Minimum monthly rent or total sale price in euros. |
| `maxPrice` | integer | no |  | Maximum monthly rent or total sale price in euros. |
| `minArea` | integer | no |  | Minimum usable floor area in square metres. |
| `maxArea` | integer | no |  | Maximum usable floor area in square metres. |
| `rooms` | array | no | [] | One or more Portuguese typologies: T0 is a studio, T3 has three bedrooms. Matches any selected value. |
| `extras` | array | no | [] | Only return listings with any of these features. |
| `privateOwnerOnly` | boolean | no | false | Skip agency listings and keep only properties posted by private owners. |
| `daysSinceCreated` | string | no | any | Only include listings first published within this period. |
| `buildYearMin` | integer | no |  | Minimum construction year. |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "forRent",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~imovirtual-portugal-rent-and-sale-listing-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~imovirtual-portugal-rent-and-sale-listing-scraper/runs" \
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
