---
name: amazon-prime-video-catalog-rental-prices-and-episode-guide
description: "Structured Prime Video catalog data: search titles, browse storefront collections and Top 10 charts, open Prime Video title URLs or IDs and resolve IMDb IDs. Returns ratings, cast, genres, availability, rent/buy prices per quality, bundles, seasons and episodes across nine markets. Output fields: title, releaseYear, imdbRating, amazonRating, minRentPrice and more, as JSON rows. Use it for requests like \"Amazon prime video catalog, rental prices\", or a CSV/JSON export of public Amazon data."
---

# Amazon Prime Video Catalog, Rental Prices & Episode Guide

Structured Prime Video catalog data: search titles, browse storefront collections and Top 10 charts, open Prime Video title URLs or IDs and resolve IMDb IDs. Returns ratings, cast, genres, availability, rent/buy prices per quality, bundles, seasons and episodes across nine markets.

- Actor: https://apify.com/crawlyth-forge/amazon-prime-video-catalog (ID `crawlyth-forge~amazon-prime-video-catalog`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-prime-video-catalog-rental-prices-and-episode-guide/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your Prime Video catalog checks in one sheet](https://www.youtube.com/shorts/J8Ni6HzER2k)

## When to use

Use this skill when the user wants:

- Amazon prime video catalog, rental prices
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `titleType`: Type
- `title`: Title
- `releaseYear`: Year
- `imdbRating`: IMDb
- `amazonRating`: Amazon
- `availability`: Availability
- `minRentPrice`: Rent from
- `minBuyPrice`: Buy from
- `url`: URL

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | titles | What to scrape. Search keywords, browse collections, look up exact titles, or resolve IMDb IDs. |
| `searchQueries` | array | no | [] | One or more keywords or title names (mode=search). Each query returns up to about 60 Prime Video matches, then duplicates are removed. |
| `collectionUrls` | array | no | [] | Shortcuts or URLs (mode=collections). Shortcuts: home, movies, tv, top10, rent-or-buy, channel:paramountplus. URLs: any Prime Video storefront, browse, /channel/ or Top 10 page. |
| `titleIds` | array | no | [] | Prime Video title URLs, 10-character Amazon IDs (e.g. B07K6XX8TB) or global title IDs (amzn1.dv.gti...). Season IDs, series IDs and bundle IDs are accepted. |
| `imdbIds` | array | no | [] | IMDb title IDs such as tt2709692 (mode=imdbIds). Each ID is resolved to its title and year, then matched to Prime Video. |
| `market` | string | no | US | Prime Video storefront market. Prices, availability, Top 10 charts and language metadata follow this market. |
| `contentTypes` | array | no | [] | Keep only these record types (empty = any). 'series' is a whole TV show; 'season' is a single season row. Episode rows follow their series/season and are not filtered separately. |
| `availability` | array | no | [] | Keep titles with at least one of these offers (empty = any). Read from Prime's own storefront messages and buy box. |
| `genre` | string | no | any | Keep titles in this Prime Video genre. Matched against Prime's genre IDs and labels, so it works across localized storefronts. |
| `yearFrom` | integer | no |  | Drop titles released before this year. |
| `yearTo` | integer | no |  | Drop titles released after this year. |
| `minImdbRating` | number | no |  | Drop titles below this IMDb score. Titles without an IMDb score are dropped when this is set. |
| `maturityRatings` | array | no | [] | Keep titles with any of these ratings (empty = any). US, UK, German FSK and Japanese equivalents are matched. |
| `audioLanguage` | string | no | any | Keep titles with this audio language (empty = any). |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "titleIds": [
    "B07K6XX8TB"
  ],
  "includeEpisodes": false,
  "maxEpisodesPerTitle": 10,
  "expandCollections": false,
  "maxItems": 25,
  "mode": "titles"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~amazon-prime-video-catalog/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~amazon-prime-video-catalog/runs" \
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
