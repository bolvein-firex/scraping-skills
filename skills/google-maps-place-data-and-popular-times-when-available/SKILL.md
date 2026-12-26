---
name: google-maps-place-data-and-popular-times-when-available
description: "Scrape Google Maps places by URL, Place ID or query: address, phone, rating, hours, Plus Code, photos and review summary. Popular Times and live busyness appear only when Google serves them; limited view places return honest basic records. Output fields: businessName, cid, phone, rating, reviewCount and more, as JSON rows. Use it for requests like \"Google Maps place data\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Place Data & Popular Times (When Available)

Scrape Google Maps places by URL, Place ID or query: address, phone, rating, hours, Plus Code, photos and review summary. Popular Times and live busyness appear only when Google serves them; limited view places return honest basic records.

- Actor: https://apify.com/nimbryxo-studio/google-maps-popular-times-and-live-busyness (ID `nimbryxo-studio~google-maps-popular-times-and-live-busyness`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-place-data-and-popular-times-when-available/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Maps place data
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `businessName`: Business name
- `placeId`: Place ID
- `featureId`: Feature ID
- `cid`: CID
- `category`: Category
- `address`: Address
- `latitude`: Latitude
- `longitude`: Longitude
- `timezone`: Time zone
- `phone`: Phone
- `website`: Website
- `plusCode`: Plus Code
- `profileImageUrl`: Photo
- `photos`: Photos
- `rating`: Rating
- `reviewCount`: Reviews
- `reviewSummary`: Review summary
- `businessStatus`: Listing status
- `isOpenNow`: Open now
- `openStatusText`: Open status

All 51 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `placeUrls` | array | no |  | Google Maps place URLs — copy the full URL from the address bar while viewing a place (short maps.app.goo.gl links also work). |
| `placeIds` | array | no |  | Google Place IDs beginning with ChIJ (for example ChIJaXQRs6lZwokRY6EFpJnhNNE). Recommended for monitoring fixed lists: each ID always points to the same place. |
| `searchQueries` | array | no |  | Google Maps search terms, for example "McDonald's Times Square New York" or "coffee shop Vancouver". |
| `language` | string | no | en | Language of the Google Maps pages; text fields such as the live label and open status are returned in this language. |
| `maxConcurrency` | integer | no | 3 | How many places are scraped at the same time. Higher values finish large lists faster and need more run memory (about 1 GB per parallel place; the actor lowers this automatically… |
| `maxAttemptsPerPlace` | integer | no | 8 | Maximum number of fresh attempts for one place before it is reported as unavailable. Lower values cap time and cost for hard-to-reach places; higher values maximise coverage. |
| `placeTimeoutSecs` | integer | no | 240 | Hard time limit for one place across all of its attempts. |
| `includeFailedPlaces` | boolean | no | false | Also output one record per place (or search query) for which no place data could be resolved, with the reason and number of attempts. |
| `includeOpeningHours` | boolean | no | true | Return the week's opening hours as structured day-by-day entries. The actor opens Google's "See more hours" panel when needed and reads only the hours Google publishes; closed… |
| `includePhotos` | boolean | no | false | Return absolute URLs of the place photos Google shows, including its gallery when available. Photos are omitted by default to keep records compact. |
| `maxPhotos` | integer | no | 10 | How many photo URLs to return per place when photos are included. |
| `includeLatestReviews` | boolean | no | false | Also return each place's newest Google reviews (exact date, rating, text) and flag reviews that mention the place closing, such as "final weekend", "it was closed" or "permanently… |
| `latestReviewsCount` | integer | no | 10 | How many of the newest reviews to return and check for closure mentions (used when newest reviews are included). |
| `monitoringKey` | string | no |  | Name for a monitoring list, for example "vancouver-restaurants". When set, each place's readings are kept in your account between runs and every record gets a monitoring summary… |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "placeUrls": [
    "https://www.google.com/maps/place/McDonald%27s/@40.7577297,-73.9853627,17z/data=!3m1!4b1!4m6!3m5!1s0x89c2597777397641:0x4387a82ee10d3e3b!8m2!3d40.7577297!4d-73.9853627!16s%2Fg%2F11fld77pvs"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-maps-popular-times-and-live-busyness/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-maps-popular-times-and-live-busyness/runs" \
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
