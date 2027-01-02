---
name: google-workspace-marketplace-app-review-extractor-by-app-id
description: "Extract public reviews from Google Workspace, Atlassian, monday.com, Shopify, Chrome, Wix, Xero, Zoho, Sage and WordPress.org apps by ID or URL: stars, text, dates, reviewers, helpful votes, hosting, replies, app context and filters. Output fields: source, appName, rating, reviewTitle, reviewText and more, as JSON rows. Use it for requests like \"Google workspace, atlassian, monday scraper\", or a CSV/JSON export of public Google data."
---

# Google Workspace, Atlassian, Monday & More App Review Extractor

Extract public reviews from Google Workspace, Atlassian, monday.com, Shopify, Chrome, Wix, Xero, Zoho, Sage and WordPress.org apps by ID or URL: stars, text, dates, reviewers, helpful votes, hosting, replies, app context and filters.

- Actor: https://apify.com/nimbryxo-studio/google-workspace-marketplace-app-review-extractor (ID `nimbryxo-studio~google-workspace-marketplace-app-review-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-workspace-marketplace-app-review-extractor-by-app-id/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Read reviews before choosing your inventory app](https://www.youtube.com/shorts/HsSSxfYWOAk)

## When to use

Use this skill when the user wants:

- Google workspace, atlassian, monday scraper
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `reviewId`: Review ID
- `appName`: App
- `appId`: App ID
- `rating`: Stars
- `reviewTitle`: Title
- `reviewText`: Review
- `reviewDate`: Date
- `reviewerName`: Reviewer
- `reviewerNameInitials`: Reviewer initials
- `helpfulCount`: Helpful
- `hosting`: Hosting
- `hasDeveloperReply`: Reply
- `reviewLanguage`: Language

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `appIds` | array | no |  | One or more Google Workspace Marketplace apps. Paste numeric App IDs (e.g. 539341275670) or full app URLs. Duplicate IDs are removed automatically. |
| `sortBy` | string | no | MostRelevant | Most relevant and Most helpful use Google's helpful ranking. Newest uses the date ranking. Highest rated and Lowest rated sort the fetched reviews in the actor; increase Max… |
| `reviewLanguage` | string | no | en | The Marketplace serves reviews one language at a time. Pick a language for a complete slice, or All languages for the mixed stream the site shows under 'All languages'. |
| `minRating` | integer | no |  | Only include reviews with this rating or higher (1-5). Leave empty for all ratings. |
| `maxRating` | integer | no |  | Only include reviews with this rating or lower (1-5). Use 2 to collect complaints only. Leave empty for all ratings. |
| `sinceDate` | string | no |  | Only reviews posted on or after this date. Use an ISO date (2026-01-01), an ISO datetime, or a relative period such as '30 days', '2 weeks' or '6 months'. |
| `untilDate` | string | no |  | Only reviews posted on or before this date. Use an ISO date (2026-12-31) or an ISO datetime. A bare date includes the whole day. |
| `reviewKeyword` | string | no |  | Case-insensitive text that must appear in the review. Useful for complaints, feature names or product terms. Leave empty for all reviews. |
| `maxItems` | integer | no | 100 | Maximum number of reviews to save across all apps. |
| `maxReviewsPerApp` | integer | no | 2000 | Maximum reviews to save for any single app. Raise this to scan deeper for sparse filters or rating sorts. |

Example (`references/example-input.json`):

```json
{
  "appIds": [
    "539341275670"
  ],
  "maxItems": 25,
  "maxReviewsPerApp": 3
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-workspace-marketplace-app-review-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~google-workspace-marketplace-app-review-extractor/runs" \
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
