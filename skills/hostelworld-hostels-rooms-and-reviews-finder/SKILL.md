---
name: hostelworld-hostels-rooms-and-reviews-finder
description: "Scrape Hostelworld city listings, full property profiles, dated dorm and private prices, room rate plans and all-language reviews. Filter by type, rating, price, distance and cancellation, with currency and language selection. Output fields: name, rating, pricePerNight, city, reviewDate and more, as JSON rows. Use it for requests like \"Hostelworld hostels, rooms\", or a CSV/JSON export of public Hostelworld data."
---

# Hostelworld Hostels, Rooms & Reviews Finder

Scrape Hostelworld city listings, full property profiles, dated dorm and private prices, room rate plans and all-language reviews. Filter by type, rating, price, distance and cancellation, with currency and language selection.

- Actor: https://apify.com/xyrelith-data/hostelworld-property-ratings-and-price-finder (ID `xyrelith-data~hostelworld-property-ratings-and-price-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/hostelworld-hostels-rooms-and-reviews-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Hostelworld hostels, rooms
- a repeatable export of public Hostelworld data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `rating`: Rating
- `pricePerNight`: Price Per Night
- `currencyCode`: Currency Code
- `city`: City
- `country`: Country
- `checkInDate`: Check In Date
- `roomName`: Room Name
- `reviewDate`: Review Date
- `hostelworldUrl`: Hostelworld Url

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect: city search, pasted URLs/IDs, a country city index, dated availability, room rate plans, or reviews. |
| `searchQueries` | array | no | [] | City or destination names for search, availability, rooms and reviews. Example: London, Paris, Bangkok. |
| `countries` | array | no | [] | Country names for topCities, or to expand a search when no city is given. Example: England, Thailand, Portugal. |
| `propertyUrls` | array | no | [] | Hostelworld property, city or search URLs. Property URLs and IDs take priority over city queries in availability, rooms and reviews. |
| `propertyIds` | array | no | [] | Numeric Hostelworld property IDs, for example 88047. |
| `dateFrom` | string | no |  | Check-in date in YYYY-MM-DD format. Required for room rows; optional for dated prices elsewhere. |
| `dateTo` | string | no |  | Check-out date in YYYY-MM-DD format. Nights are derived; maximum stay is 30 nights. |
| `daysAhead` | integer | no |  | Alternative to dateFrom for schedules: check in this many days from today. |
| `numNights` | integer | no | 2 | Stay length when only dateFrom or daysAhead is set. |
| `guests` | integer | no | 2 | Party size used for availability and room prices. |
| `currency` | string | no | EUR | Currency for every price field. Property-native price ranges are also returned in propertyPrices. |
| `language` | string | no | en | Language requested from Hostelworld for descriptions and labels. |
| `propertyType` | string | no | all | Keep only one accommodation type. |
| `minRating` | number | no |  | Only properties rated at or above this value on the 0-10 scale. |

16 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "London"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~hostelworld-property-ratings-and-price-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~hostelworld-property-ratings-and-price-finder/runs" \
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
