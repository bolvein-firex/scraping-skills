---
name: inmuebles24-and-vivanuncios-mexico-property-scraper
description: "Search Inmuebles24 and Vivanuncios by state, city, operation and filters, or paste search and listing URLs. Get price and currency, areas, rooms, coordinates, photos, agency and development data, cross-portal de-duplication, and an agency directory. Output fields: source, operation, priceAmount, priceCurrency, bedrooms and more, as JSON rows. Use it for requests like \"Inmuebles24 & vivanuncios mexico property scraper\", or a CSV/JSON export of public Inmuebles24 data."
---

# Inmuebles24 & Vivanuncios Mexico Property Scraper

Search Inmuebles24 and Vivanuncios by state, city, operation and filters, or paste search and listing URLs. Get price and currency, areas, rooms, coordinates, photos, agency and development data, cross-portal de-duplication, and an agency directory.

- Actor: https://apify.com/crawlyth-forge/mexico-real-estate-scraper (ID `crawlyth-forge~mexico-real-estate-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/inmuebles24-and-vivanuncios-mexico-property-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Inmuebles24 & vivanuncios mexico property scraper
- a repeatable export of public Inmuebles24 data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `listingId`: Listing Id
- `operation`: Operation
- `propertyType`: Property Type
- `priceAmount`: Price Amount
- `priceCurrency`: Price Currency
- `bedrooms`: Bedrooms
- `bathrooms`: Bathrooms
- `builtAreaM2`: Built Area M2
- `colonia`: Colonia
- `city`: City
- `state`: State
- `agencyName`: Agency Name
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search by filters, resolve pasted search URLs, resolve pasted listing URLs, or collect agencies. |
| `source` | string | no | vivanuncios | Which portal to search. Inmuebles24 and Vivanuncios share one schema and are de-duplicated across portals by default. |
| `state` | string | no | ciudad-de-mexico | Mexican state. City below narrows it further. |
| `city` | string | no |  | Curated city key, e.g. guadalajara, monterrey, cancun, queretaro, puebla, tijuana, merida, leon, cuernavaca, morelia. |
| `operation` | string | no | sale | Sale, rent or transfer (traspaso). |
| `propertyType` | string | no | all | Property category. Developments include pre-sale projects. |
| `minPrice` | integer | no |  | Lower bound in the currency below. Leave empty for no minimum. |
| `maxPrice` | integer | no |  | Upper bound in the currency below. Leave empty for no maximum. |
| `currency` | string | no | any | Price currency. Any keeps both MXN and USD listings; choose MXN or USD to restrict and to send the price range to the portal. |
| `bedroomsMin` | integer | no | 0 | 0 means no minimum. |
| `bathroomsMin` | integer | no | 0 | 0 means no minimum. |
| `parkingMin` | integer | no | 0 | 0 means no minimum. |
| `minBuiltArea` | integer | no |  | Lower bound on built (covered) area in square metres. |
| `maxBuiltArea` | integer | no |  | Upper bound on built (covered) area in square metres. |

14 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "propertyType": "apartment",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~mexico-real-estate-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~mexico-real-estate-scraper/runs" \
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
