---
name: property-finder-mena-listings-and-agent-contact-extractor
description: "Scrape Property Finder listings across the UAE, Saudi Arabia, Qatar, Bahrain and Egypt — prices, size, amenities, permits, photos, and public broker and listing contact details. Output fields: title, purpose, price, priceCurrency, brokerPhone and more, as JSON rows. Use it for requests like \"Property MENA listings\", or a CSV/JSON export of public Property Finder data."
---

# Property Finder MENA Listings & Brokerage Contacts

Scrape Property Finder listings across the UAE, Saudi Arabia, Qatar, Bahrain and Egypt — prices, size, amenities, permits, photos, and public broker and listing contact details.

- Actor: https://apify.com/dataspryva/property-finder-mena-listings-and-agent-contact (ID `dataspryva~property-finder-mena-listings-and-agent-contact`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/property-finder-mena-listings-and-agent-contact-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your Dubai listing sheet is already stale](https://www.youtube.com/shorts/ExDie33zpoE)

## When to use

Use this skill when the user wants:

- Property MENA listings
- a repeatable export of public Property Finder data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `purpose`: Purpose
- `price`: Price
- `priceCurrency`: Currency
- `propertyType`: Type
- `bedrooms`: Beds
- `bathrooms`: Baths
- `city`: City
- `community`: Community
- `brokerName`: Brokerage
- `brokerPhone`: Broker phone
- `isVerified`: Verified
- `url`: URL

All 36 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to scrape. Search listings by filters, scrape specific listing URLs, or collect agent/broker profiles. |
| `country` | string | no | ae | Market to search or the country used for bare agent/broker ids. |
| `city` | string | no | dubai | City, province or governorate to search. Choose All cities for a country-wide search. |
| `purpose` | string | no | buy | Buy, rent, or the commercial equivalents. |
| `propertyType` | string | no | any | Residential types: apartment, villa, townhouse, penthouse, duplex, compound, land, whole building, half floor. Commercial types: office, shop, warehouse, factory, showroom. |
| `bedrooms` | string | no | any | Bedroom filter for residential searches. Studio is supported for apartments and mixed-type searches. |
| `priceMin` | integer | no |  | Minimum asking price in the market's local currency (AED, SAR, QAR, BHD or EGP). |
| `priceMax` | integer | no |  | Maximum asking price in the market's local currency. |
| `furnishing` | string | no | any | Furnished or unfurnished. Leave on Any furnishing to include both. |
| `completionStatus` | string | no | any | Ready or off-plan. Applies to residential for-sale searches; ignored for rentals and commercial searches. |
| `maxItems` | integer | no | 100 | Maximum number of listings or profiles to return. |
| `includeDetails` | boolean | no | true | Open each listing page to add the full photo gallery, permit validation link, licences, floor plans and agent ratings. Turn off for a faster, lighter dataset. |
| `startUrls` | array | no |  | Property Finder landing, search, listing or short URLs. Used with mode=listings. Sitemap and sitemap-index URLs are also accepted. |
| `agentUrls` | array | no |  | Property Finder agent profile URLs, or bare numeric agent IDs. Used with mode=agents. |

1 more optional field on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "propertyType": "apartment",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~property-finder-mena-listings-and-agent-contact/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~property-finder-mena-listings-and-agent-contact/runs" \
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
