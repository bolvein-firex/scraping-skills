---
name: google-store-ratings-and-resellerratings-merchant-reviews
description: "Check online store reputation with Google's About this store ratings, star histograms, Top Quality Store badges and topic sentiment by domain and country, plus ResellerRatings, Trustburn and ProductReview.com.au merchant scores, categories and reviews. Output fields: source, storeName, storeDomain, storeRating, reviewCount and more, as JSON rows. Use it for requests like \"Google store ratings\", or a CSV/JSON export of public Google data."
---

# Google Store Ratings & ResellerRatings Merchant Reviews

Check online store reputation with Google's About this store ratings, star histograms, Top Quality Store badges and topic sentiment by domain and country, plus ResellerRatings, Trustburn and ProductReview.com.au merchant scores, categories and reviews.

- Actor: https://apify.com/crawlyth-forge/google-store-ratings (ID `crawlyth-forge~google-store-ratings`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-store-ratings-and-resellerratings-merchant-reviews/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google store ratings
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `storeName`: Store Name
- `storeDomain`: Store Domain
- `storeRating`: Store Rating
- `reviewCount`: Review Count
- `topQualityStore`: Top Quality Store
- `country`: Country

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which site to read. Auto detects pasted store URLs and plain domains go to Google; name searches default to ResellerRatings. |
| `mode` | string | no | auto | Lookup opens the specific stores in storeDomains or URLs. Search finds stores by name on ResellerRatings, Trustburn or ProductReview.com.au. |
| `storeDomains` | array | no | ["bestbuy.com"] | Store domains, URLs or source slugs to look up, e.g. bestbuy.com, `https://www.resellerratings.com/store/Newegg` or a ProductReview.com.au listing URL. |
| `searchQuery` | string | no |  | Store or merchant name or domain to search when mode is search. Legacy ResellerRatings searchQuery inputs use this field. |
| `country` | string | no | us | Google Shopping market used for Google store pages. It controls which country's Google store entity, rating and reviews are read; other sources use their own market. |
| `language` | string | no | en | Interface language for Google store pages. Review text is written by customers and is not translated; other sources are English or their own locale. |
| `reviewSort` | string | no | mostHelpful | Order for returned reviews. Google supports most helpful and most recent server-side; the highest and lowest rated options sort the reviews collected for each store. |
| `starRating` | string | no | all | Only return reviews with this star rating across all sources. Choose All star ratings to keep every rating. |
| `reviewPeriod` | string | no | allTime | Only return reviews written in this period across all sources. |
| `reviewTopic` | string | no | all | Google only: read reviews Google tagged with a topic. Topics are store-specific; the available ones are returned in reviewTopics. |
| `maxReviews` | integer | no | 50 | Maximum reviews to collect for each store. Set 0 to return store profiles only, without reviews. |
| `maxItems` | integer | no | 50 | Maximum output records to emit: stores or merchants in store mode, reviews in reviews mode. Also caps search results. |
| `outputMode` | string | no | store | One row per store or merchant with reviews nested, or one row per review with store fields repeated. |

Example (`references/example-input.json`):

```json
{
  "maxReviews": 25,
  "maxItems": 20,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-store-ratings/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-store-ratings/runs" \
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
