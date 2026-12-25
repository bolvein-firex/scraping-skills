---
name: trip-com-hotel-search-and-nightly-price-finder
description: "Scrape Trip.com hotels by city and stay dates, or by hotel ID, with nightly prices, star class, guest scores, amenities and booking links. Output fields: name, address, starRating, rating, pricePerNight and more, as JSON rows. Use it for requests like \"Trip.com hotel search\", or a CSV/JSON export of public Trip.com data."
---

# Trip.com Hotel Search & Nightly Price Finder

Scrape Trip.com hotels by city and stay dates, or by hotel ID, with nightly prices, star class, guest scores, amenities and booking links.

- Actor: https://apify.com/dataspryva/trip-com-hotel-search-and-nightly-price-finder (ID `dataspryva~trip-com-hotel-search-and-nightly-price-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/trip-com-hotel-search-and-nightly-price-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Compare hotel rates for the same stay](https://www.youtube.com/shorts/L7Fxc14pbkU)

## When to use

Use this skill when the user wants:

- Trip.com hotel search
- a repeatable export of public Trip.com data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `address`: Address
- `starRating`: Star Rating
- `rating`: Rating
- `pricePerNight`: Price Per Night
- `currency`: Currency
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | searchHotels | Choose 'Search hotels' to browse a city, or 'Hotel details by ID' to fetch specific properties. |
| `cityName` | string | no | London | City to search, e.g. London, Paris, Tokyo, Bangkok, Dubai. Country names also work: 'Paris, France'. |
| `cityId` | integer | no |  | Exact Trip.com geo code, if you already know it (London = 338). Overrides the city name. |
| `checkIn` | string | no |  | YYYY-MM-DD. Leave blank for tomorrow. |
| `checkOut` | string | no |  | YYYY-MM-DD. Leave blank for the night after check-in. |
| `adults` | integer | no | 2 | Number of adults per room (1-8). |
| `rooms` | integer | no | 1 | Number of rooms (1-5). |
| `minStars` | integer | no |  | Lowest official star class to include (1-5). |
| `maxStars` | integer | no |  | Highest official star class to include (1-5). |
| `minRating` | number | no |  | Trip.com guest score on a 0-10 scale, e.g. 8 for 'Very good'. |
| `maxPrice` | number | no |  | Highest nightly room price in the selected currency, before taxes. |
| `breakfastIncluded` | boolean | no | false | Only return rooms whose rate includes breakfast. |
| `freeCancellation` | boolean | no | false | Only return rooms with a free-cancellation policy. |
| `payAtHotel` | boolean | no | false | Only return rooms that can be paid for at the property. |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~trip-com-hotel-search-and-nightly-price-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~trip-com-hotel-search-and-nightly-price-finder/runs" \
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
