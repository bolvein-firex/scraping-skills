---
name: booking-com-guest-reviews-and-category-scores-extractor
description: "Extract every guest review from Booking.com properties by hotel URL or hotel ID, with scores, liked and disliked text, reviewer and stay details, photos, replies, category subscores, city ranges and live filter counts. Output fields: hotelName, reviewScore, reviewDate, reviewTitle, likedText and more, as JSON rows. Use it for requests like \"Booking.com guest reviews scraper\", or a CSV/JSON export of public Booking.com data."
---

# Booking.com Guest Reviews & Category Scores Extractor

Extract every guest review from Booking.com properties by hotel URL or hotel ID, with scores, liked and disliked text, reviewer and stay details, photos, replies, category subscores, city ranges and live filter counts.

- Actor: https://apify.com/xyrelith-data/booking-reviews-scraper-v2 (ID `xyrelith-data~booking-reviews-scraper-v2`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/booking-com-guest-reviews-and-category-scores-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Booking.com guest reviews scraper
- a repeatable export of public Booking.com data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `hotelName`: Hotel Name
- `reviewScore`: Review Score
- `reviewDate`: Review Date
- `reviewTitle`: Review Title
- `likedText`: Liked Text
- `reviewerCountryName`: Reviewer Country Name
- `travelerType`: Traveler Type
- `roomTypeName`: Room Type Name
- `helpfulVotes`: Helpful Votes

All 59 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | reviews | reviews = review records only; summary = one summary record per hotel; both = summary plus reviews. |
| `maxReviewsPerHotel` | integer | no | 100 | Upper bound for review records per hotel. Booking returns 25 reviews per request; the actor paginates until this limit, the end of the history, or the reviewsSince cutoff. |
| `includeTravelerTypeScores` | boolean | no | false | Add per-traveler-type score breakdowns to summary records. Costs 5 extra summary requests per hotel. |
| `hotelUrls` | array | no | ["`https://www.booking.com/hotel/it/artemide.en-gb.html"]` | Hotel pages such as `https://www.booking.com/hotel/it/artemide.en-gb.html.` Any country path and language edition is accepted. You can mix URLs and numeric IDs. |
| `hotelIds` | array | no | [] | Booking.com hotel IDs (the number in the property data, e.g. 80051). IDs are resolved to the hotel name, city and reviews. |
| `maxHotels` | integer | no | 25 | Stop after this many resolved hotels from the combined URL and ID list. |
| `sortBy` | string | no | most_relevant | Booking's own review order. |
| `scoreBand` | string | no | all | Booking's live review-score band. |
| `travelerType` | string | no | all | Who stayed: families, couples, solo travellers, groups or business travellers. |
| `reviewLanguage` | string | no | ALL | Language the guest wrote in (ISO 639-1). Live counts per language are in the summary record. |
| `timeOfYear` | string | no | all | Season of the stay, based on the review's check-in date. |
| `topicKeywords` | array | no | [] | Only reviews that Booking tags with these topics. Valid names: breakfast, location, room, clean, bar, restaurant, spa, bed, dinner, suite, view, bathroom, quiet, noise, shower… |
| `reviewSearchText` | string | no |  | Free-text search over review titles and bodies (case-insensitive, Booking's own search). |
| `reviewsSince` | string | no |  | YYYY-MM-DD cutoff applied client-side. Useful for incremental runs. Leave empty for all reviews. |

1 more optional field on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxReviewsPerHotel": 25,
  "maxHotels": 1,
  "sortBy": "newest_first"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviewsPerHotel` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~booking-reviews-scraper-v2/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~booking-reviews-scraper-v2/runs" \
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
