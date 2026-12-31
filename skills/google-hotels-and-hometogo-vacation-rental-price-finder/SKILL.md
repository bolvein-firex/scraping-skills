---
name: google-hotels-and-hometogo-vacation-rental-price-finder
description: "Compare hotel and vacation rental prices from Google Hotels, HomeToGo, CozyCozy, Sonder, Trip.com and Trivago by destination and dates, with prices, star class, guest ratings, amenities, coordinates and provider offers. Output fields: source, name, guestRating, nightlyPrice, priceCurrency and more, as JSON rows. Use it for requests like \"Google hotels\", or a CSV/JSON export of public Google data."
---

# Google Hotels & HomeToGo Vacation Rental Price Finder

Compare hotel and vacation rental prices from Google Hotels, HomeToGo, CozyCozy, Sonder, Trip.com and Trivago by destination and dates, with prices, star class, guest ratings, amenities, coordinates and provider offers.

- Actor: https://apify.com/xyrelith-data/google-hotels-scraper (ID `xyrelith-data~google-hotels-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-hotels-and-hometogo-vacation-rental-price-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google hotels
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `propertyType`: Property Type
- `guestRating`: Guest Rating
- `nightlyPrice`: Nightly Price
- `priceCurrency`: Price Currency

All 7 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Search/browse modes take destinations; URL/ID modes take `urls`. Each source maps its supported modes (see the README table). |
| `source` | string | no | auto | Which site to query. Auto detects the site from pasted URLs and otherwise uses Google Hotels, so existing Google tasks keep working. |
| `destinations` | array | no | ["Paris"] | One or more cities, areas, landmarks or hotel names. Used by search/browse modes. Plain names get 'hotels in ' or 'vacation rentals in ' for Google. |
| `urls` | array | no | [] | Property, catalog, hotel-detail or destination URLs (or bare IDs) for URL/ID modes. Works across all sources. |
| `locationId` | string | no |  | A HomeToGo destination/location ID or search URL (mode=searchByLocationId). |
| `city` | string | no |  | Sonder city for mode=browseByCity. |
| `cityId` | integer | no |  | Exact Trip.com geo code. Overrides the destination name for Trip.com searches. |
| `checkInDate` | string | no |  | YYYY-MM-DD. Empty defaults to tomorrow (Google/Trip.com/Trivago); HomeToGo can search without dates. |
| `checkOutDate` | string | no |  | YYYY-MM-DD. Empty defaults to check-in + 2 nights (Google/Trivago) or + 1 night (Trip.com). |
| `nights` | integer | no |  | Length of stay when check-out is empty (HomeToGo defaults to 7; Trip.com 1). |
| `adults` | integer | no | 2 | Adults per room (or total guests for vacation-rental sources). |
| `children` | integer | no | 0 | Number of children (Google occupancy). |
| `childrenAges` | array | no | [] | Ages for the children (0-17), one per child. Missing ages default to 10. |
| `rooms` | integer | no | 1 | Number of rooms (Trip.com and Trivago). |

28 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "propertyType": "hotels",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-hotels-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-hotels-scraper/runs" \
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
