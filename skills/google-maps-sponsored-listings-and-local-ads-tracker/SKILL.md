---
name: google-maps-sponsored-listings-and-local-ads-tracker
description: "Track who advertises on Google Maps. Find sponsored cards for any keyword and market, with the advertiser, ad copy, call to action, place ID/CID, rating, address, landing domain and organic rank. Output fields: advertiserName, location, adPosition, rating, reviewCount and more, as JSON rows. Use it for requests like \"Google Maps sponsored listings\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Sponsored Listings & Local Ads Tracker

Track who advertises on Google Maps. Find sponsored cards for any keyword and market, with the advertiser, ad copy, call to action, place ID/CID, rating, address, landing domain and organic rank.

- Actor: https://apify.com/crawlyth-forge/google-maps-sponsored-listings (ID `crawlyth-forge~google-maps-sponsored-listings`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-sponsored-listings-and-local-ads-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Maps sponsored listings
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `advertiserName`: Advertiser Name
- `location`: Location
- `adPosition`: Ad Position
- `callToAction`: Call To Action
- `displayUrl`: Display Url
- `rating`: Rating
- `reviewCount`: Review Count
- `organicRank`: Organic Rank
- `placeId`: Place Id

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchQueries` | array | yes |  | Commercial keywords or trades, e.g. "personal injury lawyer", "plumber", "hair salon manhattan". One search runs per keyword x location. |
| `mode` | string | no | search | search returns every sponsored card/provider found in this run. monitor remembers advertisers per query and market in a persistent store and returns only new ones. |
| `adSource` | string | no | auto | Google Maps sponsored cards are auction-based and rotate, so some searches return none. Auto falls back to Google Local Services Ads providers for that query. |
| `locations` | array | no |  | Optional city, address, or "lat,lng" (e.g. 40.758,-73.9855). Text locations are appended to the keyword; coordinates are used as the map camera. |
| `language` | string | no | en | Interface and result language. Local Services Ads supports English, French, German, Italian, Spanish and Dutch; other languages fall back to English for that source. |
| `countryCode` | string | no | US | Market/country for the search. Local Services Ads supports US, CA, GB, IE, DE, FR, IT, ES, AT, BE and CH; other countries fall back to the US for that source. |
| `repeats` | integer | no | 3 | How many times to request each Maps search when looking for sponsored cards. Three repeats catch most rotating slots; raise it for high-value campaigns. |
| `zoom` | integer | no | 13 | Zoom level for coordinate locations. 13 is a city-level view; higher values narrow the search area. |
| `minRating` | string | no | any | Keep advertisers at or above this rating. Records without a rating pass through. Also sent to Local Services Ads as its rating filter. |
| `minReviews` | integer | no | 0 | Keep advertisers with at least this many reviews. 0 disables the filter. |
| `minYearsInBusiness` | integer | no | 0 | Local Services Ads only: keep providers with at least this many years in business. 0 disables the filter. |
| `hours` | string | no | any | Local Services Ads only: apply Google's opening-hours filter to providers. |
| `requirePhone` | boolean | no | false | Drop advertisers without a phone number. |
| `includeProfileDetails` | boolean | no | false | Open each Local Services provider profile to add services offered, service-area details and Google verification badges. Adds one request per provider. |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "adSource": "localServices",
  "searchQueries": [
    "plumber in austin tx"
  ],
  "repeats": 1,
  "maxProfileLookups": 0,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-maps-sponsored-listings/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-maps-sponsored-listings/runs" \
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
