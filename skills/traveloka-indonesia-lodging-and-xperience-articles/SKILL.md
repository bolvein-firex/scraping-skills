---
name: traveloka-indonesia-lodging-and-xperience-articles
description: "Get Indonesian and Southeast Asian hotel listings from Traveloka, RedDoorz, tiket.com and OYO with nightly prices, ratings, facilities, coordinates and reviews, plus Traveloka Xperience travel articles with authors, dates and full text. Output fields: source, name, starRating, userRating, rating and more, as JSON rows. Use it for requests like \"Traveloka & RedDoorz hotel rates, reviews & travel guides\", or a CSV/JSON export of public Traveloka data."
---

# Traveloka & RedDoorz Hotel Rates, Reviews & Travel Guides

Get Indonesian and Southeast Asian hotel listings from Traveloka, RedDoorz, tiket.com and OYO with nightly prices, ratings, facilities, coordinates and reviews, plus Traveloka Xperience travel articles with authors, dates and full text.

- Actor: https://apify.com/nimbryxo-studio/traveloka-indonesia-lodging-and-xperience-articles (ID `nimbryxo-studio~traveloka-indonesia-lodging-and-xperience-articles`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/traveloka-indonesia-lodging-and-xperience-articles/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Stop copying hostel ratings; compare listings](https://www.youtube.com/shorts/dIzPWENXIU0)

## When to use

Use this skill when the user wants:

- Traveloka & RedDoorz hotel rates, reviews & travel guides
- a repeatable export of public Traveloka data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `title`: Title
- `hotelCode`: Hotel Code
- `hotelId`: Hotel Id
- `city`: City
- `location`: Location
- `starRating`: Star Rating
- `userRating`: User Rating
- `rating`: Rating
- `reviewScore`: Review Score
- `numReviews`: Num Reviews
- `guestReviewsCount`: Guest Reviews Count
- `reviewCount`: Review Count
- `price`: Price
- `pricePerNight`: Price Per Night
- `priceFrom`: Price From
- `finalPrice`: Final Price
- `priceCurrency`: Price Currency
- `currency`: Currency

All 22 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | yogyakarta | City, area, or travel keyword (mode=search), e.g. `yogyakarta`, `bali`, `hotel bali`, `train`. |
| `citySlug` | string | no |  | Traveloka accommodation listing page to scrape (mode=browseByCity). All pages are paginated automatically up to `maxPages`. |
| `startUrls` | array | no | [] | Traveloka URLs to scrape (mode=byUrl): accommodation listing pages, explore category pages, or explore article pages. Listing pages are paginated automatically. |
| `locale` | string | no | en-id | Traveloka store locale. The locale also sets the price currency shown on listing pages (e.g. `en-sg` → SGD). |
| `exploreCategory` | string | no | activities | Traveloka Explore category to page through (mode=browseExplore). |
| `exploreSubcategory` | string | no |  | Optional Activities sub-category filter (mode=browseExplore with `exploreCategory=activities`). |
| `minRating` | integer | no |  | Only hotels with a guest score of at least this (Traveloka uses a 0–10 scale). |
| `minStarRating` | integer | no |  | Only hotels with at least this many stars. |
| `minReviewCount` | integer | no |  | Only hotels with at least this many guest reviews. |
| `minPrice` | integer | no |  | Only hotels whose listed starting price is at least this amount, in the locale's currency (see `locale`). |
| `maxPrice` | integer | no |  | Only hotels whose listed starting price is at most this amount, in the locale's currency (see `locale`). |
| `containsKeyword` | string | no |  | Only emit hotels whose name contains this text (case-insensitive). |
| `sortBy` | string | no | relevance | Applied to the fetched hotel records before the output cap. `relevance` keeps Traveloka's own popularity order. |

15 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "browseExplore",
  "maxPages": 1,
  "maxItems": 25,
  "proxyConfiguration": {
    "useApifyProxy": false
  },
  "location": "New York, NY",
  "keyword": "coffee shop",
  "maxResults": 50,
  "limit": 50
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~traveloka-indonesia-lodging-and-xperience-articles/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~traveloka-indonesia-lodging-and-xperience-articles/runs" \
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
