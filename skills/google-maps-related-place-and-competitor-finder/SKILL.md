---
name: google-maps-related-place-and-competitor-finder
description: "Find places Google Maps shows as related to a business, hotel, or landmark, or discover same-category places near it. Batch URLs, Place IDs, or name queries and get ratings, reviews, contacts, images, distance, and explicit relation provenance. Output fields: relationMode, relationQuery, totalScore, reviewsCount, phone and more, as JSON rows. Use it for requests like \"Google Maps related place\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Related Place & Competitor Finder

Find places Google Maps shows as related to a business, hotel, or landmark, or discover same-category places near it. Batch URLs, Place IDs, or name queries and get ratings, reviews, contacts, images, distance, and explicit relation provenance.

- Actor: https://apify.com/dataspryva/google-maps-related-place-and-competitor-finder (ID `dataspryva~google-maps-related-place-and-competitor-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-related-place-and-competitor-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Maps related place
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `relationMode`: Relation
- `relationQuery`: Relation Query
- `relatedSectionType`: Related Section Type
- `rank`: Rank
- `name`: Related Place
- `placeId`: Place Id
- `featureId`: Feature Id
- `kgmid`: Kgmid
- `cid`: Cid
- `categoryName`: Category
- `categories`: Categories
- `totalScore`: Rating
- `reviewsCount`: Reviews
- `address`: Address
- `website`: Website
- `phone`: Phone
- `photoCount`: Photo Count
- `plusCode`: Plus Code
- `distanceMeters`: Distance (m)
- `distance`: Distance

All 37 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | byPlace | Choose how to enter the source places. |
| `placeUrls` | array | no |  | Google Maps place URLs, canonical ChIJ Place IDs, or legacy 0x…:0x… feature IDs. Mixed values are allowed (mode=byPlace). |
| `searchQueries` | array | no |  | Business, hotel, or landmark names to resolve and analyze (mode=byQuery). |
| `location` | string | no |  | City or area appended to every place name (mode=byQuery). |
| `maxItems` | integer | no | 100 | Maximum number of similar places to return across all sources. |
| `similaritySource` | string | no | auto | Auto uses Google's related carousel and falls back to same-category nearby places when the carousel has fewer than Min similar. Carousel never uses the fallback. |
| `minSimilar` | integer | no | 5 | In auto mode, use the same-category fallback when the carousel has fewer usable rows than this number and cannot already fill Max results. |
| `categoryOverride` | string | no |  | Use this category for the same-category fallback instead of the source place's own category. |
| `minRating` | number | no |  | Drop related places rated below this value. Places without a published rating are dropped when this is above zero. |
| `minReviews` | integer | no |  | Drop related places with fewer than this many reviews. |
| `maxDistanceKm` | number | no |  | Keep only related places within this straight-line distance from the source. Requires published coordinates. |
| `categoryFilter` | string | no |  | Keep only places whose category list contains this text (case-insensitive). |
| `sortBy` | string | no | recommended | Order of the returned rows. Recommended keeps Google's carousel and search order. |
| `deduplicate` | boolean | no | true | Keep one row per place, using the canonical Place ID, then the feature ID, then name and coordinates. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "placeUrls": [
    "https://www.google.com/maps/place/The+Ritz+London/@51.5070782,-0.1416273,17z/data=!3m1!4b1!4m6!3m5!1s0x48760529d30fc857:0x596135811e044014!8m2!3d51.5070782!4d-0.1416273!16zL20vMDQ3enJ2?hl=en"
  ],
  "maxItems": 25,
  "minSimilar": 1,
  "includeDetails": false,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~google-maps-related-place-and-competitor-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~google-maps-related-place-and-competitor-finder/runs" \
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
