---
name: google-local-services-ads-provider-finder
description: "Find Google Local Services Ads providers by trade and city or ZIP. Returns ratings, review counts and histograms, years in business, hours, highlights, response times, phone numbers, stable Google IDs and profile links, with optional services, verification and review topics. Output fields: name, category, rating, reviewCount, phone and more, as JSON rows. Use it for requests like \"Google local services ads provider\", or a CSV/JSON export of public Google data."
---

# Google Local Services Ads Provider Finder

Find Google Local Services Ads providers by trade and city or ZIP. Returns ratings, review counts and histograms, years in business, hours, highlights, response times, phone numbers, stable Google IDs and profile links, with optional services, verification and review topics.

- Actor: https://apify.com/xyrelith-data/google-local-services-ads (ID `xyrelith-data~google-local-services-ads`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-local-services-ads-provider-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google local services ads provider
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `category`: Category
- `rating`: Rating
- `reviewCount`: Review Count
- `yearsInBusiness`: Years In Business
- `serviceArea`: Service Area
- `hoursSummary`: Hours Summary
- `phone`: Phone

All 16 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search by trade and location, run full queries, or fetch exact Google Local Services URLs. |
| `categories` | array | no | ["plumber"] | Google's LSA categories. Each selected category is searched in every location. |
| `services` | array | no | [] | Free-text trades added to the selected categories, e.g. 'water heater repair' or 'roof repair'. Each is searched in every location. |
| `locations` | array | no | ["Austin, TX"] | Cities, districts or ZIP codes, e.g. 'Austin, TX', 'Toronto, ON', 'London, UK' or '78701'. Include the state, province or country. |
| `searchQueries` | array | no | [] | Complete searches such as 'plumber in Austin, TX' or 'personal injury lawyer in Chicago, IL'. The country is detected from each query. |
| `startUrls` | array | no | [] | google.com/localservices/prolist or /profile URLs. Profile URLs return that single provider. |
| `countryCode` | string | no | auto | Country used for Google's market and the proxy exit. Auto detects from the location (US when unclear). |
| `language` | string | no | en | Interface language for result text. English works in every market. |
| `minRating` | string | no | any | Ask Google for providers at or above this rating. 'Any' keeps every provider. |
| `hours` | string | no | any | Only providers open now, open 24 hours, or open on a given weekday. |
| `minReviews` | integer | no | 0 | Skip providers with fewer reviews. 0 keeps all. |
| `minYearsInBusiness` | integer | no | 0 | Skip providers with fewer years in business. 0 keeps all. |
| `requirePhone` | boolean | no | false | Drop providers without a published call-tracking number. |
| `verifiedOnly` | boolean | no | false | Keep only providers whose profile says they are verified by Google. Turns on profile details automatically. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxProfileLookups": 0,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-local-services-ads/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-local-services-ads/runs" \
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
