---
name: google-business-profile-audit-and-local-rival-benchmark
description: "Audit a Google Business Profile against the live local results for a keyword. Scores profile, media, review and visibility gaps, measures 30/90-day review velocity and owner replies, and returns peer benchmarks and prioritised fixes. Cookieless, no browser, no API key. Output fields: name, primaryKeyword, score, rating, reviewsCount and more, as JSON rows. Use it for requests like \"Google business profile audit\", or a CSV/JSON export of public Google data."
---

# Google Business Profile Audit & Local Rival Benchmark

Audit a Google Business Profile against the live local results for a keyword. Scores profile, media, review and visibility gaps, measures 30/90-day review velocity and owner replies, and returns peer benchmarks and prioritised fixes. Cookieless, no browser, no API key.

- Actor: https://apify.com/crawlyth-forge/google-business-profile-audit (ID `crawlyth-forge~google-business-profile-audit`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-business-profile-audit-and-local-rival-benchmark/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google business profile audit
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Business
- `primaryKeyword`: Keyword
- `keywordRank`: Rank
- `score`: Score
- `grade`: Grade
- `coverage`: Coverage
- `rating`: Rating
- `reviewsCount`: Reviews
- `reviewVelocity30d`: Reviews / 30d
- `ownerReplyRate`: Reply rate
- `photoCount`: Photos
- `latestPostAt`: Latest Post At
- `benchmark.competitorMedianScore`: Peer median score
- `mapsUrl`: Maps URL

All 20 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | business | Find the business by name + city, or audit exact Google Maps place links/IDs. |
| `businessName` | string | no | Joe's Pizza | Exact business name to find (mode=business). Example: Joe's Pizza. |
| `city` | string | no | New York | City, neighbourhood or address used to find the business (mode=business). |
| `placeUrls` | array | no | [] | Maps place URLs, Place IDs (ChIJ...), feature IDs (0x...:0x...), CIDs, or maps.app.goo.gl share links (mode=place). |
| `primaryKeyword` | string | no | pizza | The search a customer would use near the business (e.g. pizza, emergency plumber, dentist). Empty uses the primary category. |
| `competitorCount` | integer | no | 5 | Top N live Google Maps results for the keyword near the business, excluding the business itself and other branches of the same brand. 0 disables competitor discovery. |
| `includeCompetitors` | boolean | no | true | Run the keyword search and benchmark against the live local results. |
| `includeCompetitorRecords` | boolean | no | true | When on, each benchmarked competitor is a separate dataset row with its own checklist and score. Off keeps only the audit row with the benchmark table. |
| `includeClosedCompetitors` | boolean | no | false | Keep places Google marks permanently closed in the benchmark. |
| `maxReviewsPerBusiness` | integer | no | 180 | Newest-first review sample per business. The walk stops at this cap or once the 90-day window is covered, whichever comes first. More reviews improve velocity and reply accuracy. |
| `includePosts` | boolean | no | true | Read the visible owner updates, offers and events and score the latest post date. |
| `maxPostsPerBusiness` | integer | no | 3 | How many recent owner posts to include per business in the row. |
| `includeMediaBreakdown` | boolean | no | true | Read a small public gallery sample to split owner vs customer photos and detect video. Adds one request per sampled item. |
| `photoSampleSize` | integer | no | 10 | Public gallery items read per business for the owner/customer split and video presence. |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "competitorCount": 1,
  "maxReviewsPerBusiness": 50,
  "maxPostsPerBusiness": 2,
  "includeMediaBreakdown": false,
  "includePhotoOwnerSplit": false,
  "maxItems": 25,
  "mode": "business"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-business-profile-audit/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-business-profile-audit/runs" \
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
