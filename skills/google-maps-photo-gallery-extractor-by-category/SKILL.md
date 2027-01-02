---
name: google-maps-photo-gallery-extractor-by-category
description: "Collect public photos and videos from Google Maps places by URL, Place ID, feature ID, CID or search query. Each row carries the image and video links, dimensions, contributor, upload date, owner/visitor flag and place context. Output fields: photoIndex, photoUrl, thumbnailUrl, businessName, isStreetView and more, as JSON rows. Use it for requests like \"Google Maps photo gallery scraper\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Photo Gallery Extractor by Category

Collect public photos and videos from Google Maps places by URL, Place ID, feature ID, CID or search query. Each row carries the image and video links, dimensions, contributor, upload date, owner/visitor flag and place context.

- Actor: https://apify.com/nimbryxo-studio/google-maps-photo-gallery-extractor-by-category (ID `nimbryxo-studio~google-maps-photo-gallery-extractor-by-category`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-photo-gallery-extractor-by-category/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your restaurant photo audit in one sheet](https://www.youtube.com/shorts/Ui4kwP3ShdA)

## When to use

Use this skill when the user wants:

- Google Maps photo gallery scraper
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `photoId`: Photo ID
- `photoIndex`: Position
- `photoUrl`: Photo URL
- `thumbnailUrl`: Thumbnail
- `businessName`: Place
- `placeId`: Place ID
- `featureId`: Feature ID
- `placeUrl`: Place Url
- `category`: Category
- `mediaType`: Media
- `isVideo`: Video
- `isStreetView`: Street View
- `photosComplete`: Complete
- `stopReason`: Stop reason
- `advertisedCount`: Advertised count
- `placePhotoIndex`: Source position
- `collectedCount`: Collected
- `contributorName`: Contributor
- `contributorUrl`: Contributor URL
- `contributorId`: Contributor ID

All 42 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | place | Choose whether to read photos for specific places or to search for places first. |
| `placeUrls` | array | no | [] | Google Maps place links, share links, Place IDs (ChIJ...), feature IDs (0x...:0x...), numeric CIDs, or business names. Used when mode is place. |
| `searchQueries` | array | no | [] | Places to find, for example "coffee shops in New York". Include a city or area for precise matches. Used when mode is search. |
| `maxPlacesPerQuery` | integer | no | 20 | Maximum number of places to take from each search query (1-100). |
| `maxPhotos` | integer | no | 100 | Maximum number of photos and videos to return for each place (1-10000). The actor stops earlier when Google's public sample ends. |
| `photoCategory` | string | no | all | Choose which media to return. Owner and visitor filters read each photo's public contributor and only return media whose owner/visitor status is known. |
| `enrichDetails` | boolean | no | true | Read the contributor name and profile, exact upload date, caption, video download link and video length when Google publishes them. |
| `language` | string | no | en | Language for place names, categories and dates. |
| `imageSize` | string | no | original | Resolution for the main photo URL. Thumbnail is about 200 px, medium about 800 px, large about 1600 px, original is the largest Google serves. |
| `minWidth` | integer | no | 0 | Drop media narrower than this. Set to 0 to keep every width. |
| `minHeight` | integer | no | 0 | Drop media shorter than this. Set to 0 to keep every height. |

Example (`references/example-input.json`):

```json
{
  "placeUrls": [
    "https://www.google.com/maps/place/Empire+State+Building/@40.7484405,-73.9878584,17z/data=!3m1!4b1!4m6!3m5!1s0x89c259a9b3117469:0xd134e199a405a163!8m2!3d40.7484405!4d-73.9878584!16zL20vMDJfMjg2"
  ],
  "maxPlacesPerQuery": 25,
  "maxPhotos": 1,
  "enrichDetails": false,
  "mode": "place"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPlacesPerQuery` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-maps-photo-gallery-extractor-by-category/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-maps-photo-gallery-extractor-by-category/runs" \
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
