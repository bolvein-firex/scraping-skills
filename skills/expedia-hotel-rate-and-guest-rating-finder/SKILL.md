---
name: expedia-hotel-rate-and-guest-rating-finder
description: "Search Expedia hotels by destination or URL for live nightly and total rates, exact star class, guest ratings, review counts, address, amenities, optional guest reviews, and room rates with cancellation policies. Output fields: name, starRating, guestRating, guestReviewCount, pricePerNight and more, as JSON rows. Use it for requests like \"Expedia hotel rate\", or a CSV/JSON export of public Expedia data."
---

# Expedia Hotel Rate & Guest Rating Finder

Search Expedia hotels by destination or URL for live nightly and total rates, exact star class, guest ratings, review counts, address, amenities, optional guest reviews, and room rates with cancellation policies.

- Actor: https://apify.com/dataspryva/expedia-hotel-rate-and-guest-rating-finder (ID `dataspryva~expedia-hotel-rate-and-guest-rating-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/expedia-hotel-rate-and-guest-rating-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Compare hotel rates and ratings in one sheet](https://www.youtube.com/shorts/SR9749Rg_YE)

## When to use

Use this skill when the user wants:

- Expedia hotel rate
- a repeatable export of public Expedia data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Hotel
- `starRating`: Stars
- `guestRating`: Guest rating
- `guestReviewCount`: Reviews
- `pricePerNight`: Per night
- `priceTotal`: Total
- `priceCurrency`: Currency
- `neighborhood`: Area
- `url`: URL
- `dataSource`: Data Source
- `reviewSummary`: Review Summary

All 54 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search by destination, or scrape Expedia hotel and search URLs/IDs. |
| `destination` | string | no |  | City, area, landmark, airport, or hotel name to search (mode=search). Examples: New York, London, Tokyo, Times Square. |
| `destinationId` | string | no |  | Optional Expedia region ID to skip destination lookup (mode=search). Use only if you already know the region ID. |
| `startUrls` | array | no | [] | Expedia hotel pages, Hotel-Search links, share links, or bare hotel IDs such as h17117062 or 17117062 (mode=urls). |
| `checkIn` | string | no |  | YYYY-MM-DD. Leave empty to use 30 days from today. |
| `checkOut` | string | no |  | YYYY-MM-DD. Leave empty to use 2 nights after check-in. |
| `adults` | integer | no | 2 | Adult guests per room (1-14). |
| `childrenAges` | array | no | [] | One age (0-17) per child. Leave empty for no children. |
| `rooms` | integer | no | 1 | Number of rooms (1-8). |
| `maxItems` | integer | no | 20 | Hard cap on hotel records (1-1000). Expedia returns up to 500 per request; larger caps use nextSubSet pagination. |
| `sortBy` | string | no | recommended | Order of the hotel search results. |
| `starRatings` | array | no | [] | Only these star classes (1-5). Leave empty for all stars. |
| `minGuestRating` | string | no | any | Minimum guest review score on Expedia's 10-point scale. |
| `minPrice` | number | no |  | Minimum nightly price in USD. Hotels without a nightly price are skipped when a price limit is set. |

11 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "destination": "New York",
  "maxItems": 25,
  "includePropertyDetails": false,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~expedia-hotel-rate-and-guest-rating-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~expedia-hotel-rate-and-guest-rating-finder/runs" \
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
