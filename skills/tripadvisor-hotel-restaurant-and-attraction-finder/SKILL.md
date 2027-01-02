---
name: tripadvisor-hotel-restaurant-and-attraction-finder
description: "Search Tripadvisor hotels, restaurants and attractions with full reviews, discover Atlas Obscura offbeat places, find DogTrekker pet-friendly lodging, trails and parks, and pull OpenStreetMap POIs plus MICHELIN Guide restaurants with awards, cuisines, hours and booking links. Output fields: source, name, title, rating, reviewCount and more, as JSON rows. Use it for requests like \"Tripadvisor, atlas obscura\", or a CSV/JSON export of public TripAdvisor data."
---

# Tripadvisor, Atlas Obscura & Pet-Friendly Travel Finder

Search Tripadvisor hotels, restaurants and attractions with full reviews, discover Atlas Obscura offbeat places, find DogTrekker pet-friendly lodging, trails and parks, and pull OpenStreetMap POIs plus MICHELIN Guide restaurants with awards, cuisines, hours and booking links.

- Actor: https://apify.com/nimbryxo-studio/tripadvisor-hotel-restaurant-and-attraction-finder (ID `nimbryxo-studio~tripadvisor-hotel-restaurant-and-attraction-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/tripadvisor-hotel-restaurant-and-attraction-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Build your restaurant lead list without the tabs](https://www.youtube.com/shorts/3i9W8Dz2Sf4)

## When to use

Use this skill when the user wants:

- Tripadvisor, atlas obscura
- a repeatable export of public TripAdvisor data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `title`: Title
- `rating`: Rating
- `reviewCount`: Reviews
- `ranking`: Ranking
- `address`: Address
- `author`: Author
- `date`: Date

All 25 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | search finds ranked places from a query; details reads one place per URL or ID; reviews exports review rows with optional filters. |
| `query` | string | no |  | What to search for, for example 'hotels in New York', 'restaurants Paris' or 'Eiffel Tower'. |
| `location` | string | no |  | Optional destination used with query, for example 'New York' or 'Paris'. When set, query can be just 'hotels' or 'restaurants'. |
| `startUrls` | array | no |  | Tripadvisor place URLs (Hotel_Review, Restaurant_Review or Attraction_Review) or numeric location IDs. Used by details and reviews modes. |
| `maxItems` | integer | no | 20 | Maximum search results, detail places, or review target places to process. One place can return many reviews. |
| `includeDetails` | boolean | no | true | Fetches amenities and a larger photo for place rows. HTML enrichment is used in details mode when the JSON fields are missing. |
| `maxReviews` | integer | no | 20 | Reviews to collect for each target place in reviews mode. Upstream returns 20 per request; the actor paginates until this cap. |
| `reviewSort` | string | no | MOST_RECENT | Order of the review stream. Attractions automatically use DETAILED for MOST_RECENT so product reviews do not mix into the attraction's own reviews. |
| `reviewRating` | string | no | ANY | Only return reviews with this bubble rating. |
| `reviewLanguage` | string | no | ANY | Only return reviews written in this language. |
| `reviewTripType` | string | no | ANY | Only return reviews from this traveler type. |
| `reviewMonth` | string | no | ANY | Only return reviews submitted in this month. |
| `reviewKeyword` | string | no |  | Only return reviews whose text matches this keyword, for example 'pool' or 'breakfast'. |
| `proxyConfiguration` | object | no |  | Optional. The actor tries direct access first, then the free Apify datacenter proxy, and only escalates after a real block. You do not need to configure a proxy to run it. |

Example (`references/example-input.json`):

```json
{
  "query": "Eiffel Tower",
  "maxItems": 25,
  "includeDetails": false,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~tripadvisor-hotel-restaurant-and-attraction-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~tripadvisor-hotel-restaurant-and-attraction-finder/runs" \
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
