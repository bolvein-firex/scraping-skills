---
name: meta-political-ad-spend-report-exporter
description: "Export Meta Ad Library Report totals, advertiser spending, regional spend and top search keywords for political and issue ads, without login. Output fields: countryCode, pageName, regionName, amountSpent, numberOfAds and more, as JSON rows. Use it for requests like \"Meta political ad spend report exporter\", or a CSV/JSON export of public Meta data."
---

# Meta Political Ad Spend Report Exporter

Export Meta Ad Library Report totals, advertiser spending, regional spend and top search keywords for political and issue ads, without login.

- Actor: https://apify.com/xyrelith-data/fb-ad-library-spend-report (ID `xyrelith-data~fb-ad-library-spend-report`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/meta-political-ad-spend-report-exporter/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Meta political ad spend report exporter
- a repeatable export of public Meta data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `countryCode`: Country Code
- `pageName`: Page Name
- `regionName`: Region Name
- `amountSpent`: Amount Spent
- `currency`: Currency
- `numberOfAds`: Number Of Ads
- `reportDate`: Report Date

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | report | `report` returns the sections you select. `totals` returns only lifetime spend and ad totals, `advertisers` the spending leaderboard, `regions` spending by state/region with… |
| `countries` | array | no | ["US"] | One or more countries Meta publishes the Ad Library Report for. Each country returns its own totals, advertisers, regions and keywords. |
| `timeWindow` | string | no | last_day | Reporting window ending on the latest published day. Some EU countries publish only `all_dates`; the actor then uses that longer window and marks the row with `windowFallback`. |
| `reportEndDate` | string | no |  | Optional `YYYY-MM-DD` end date. Meta keeps only the seven most recent report dates; leave blank for the latest published date. |
| `sections` | array | no | ["totals","advertisers","regions","regionSpenders","keywords"] | Which report sections to return. Ignored by the focused modes, except that `regions` can add top spenders through `includeRegionSpenders`. |
| `advertiserFilter` | string | no |  | Only return advertisers whose Page name or disclaimer contains this text. Applies to advertiser and region-spender rows; leave blank for all advertisers. |
| `sortBy` | string | no | spend | Order of the advertiser leaderboard. `spend` uses Meta's amount spent, `ads` its number of ads in the Library. |
| `sortOrder` | string | no | desc | Descending puts the biggest spenders first; ascending reverses the order. |
| `maxItems` | integer | no | 5000 | Hard cap for each section in each country. Meta publishes about 2,800 US advertisers for a single day and tens of thousands for all dates, so pagination stops at this cap. |
| `regionSpenderLimit` | integer | no | 10 | How many of each region's highest-spending advertisers to return when the `regionSpenders` section is enabled. |
| `includeDeletedAdvertisers` | boolean | no | true | Keep advertisers whose Facebook Page has been deleted. The `isDeletedPage` field marks them. |
| `includeRegionSpenders` | boolean | no | true | When mode is `regions`, also return the highest-spending advertisers in each region. |
| `advertiserPageIds` | array | no | [] | Page IDs, Page URLs or Ad Library URLs to compare. Each row returns the advertiser's spend for the selected tracker window. |
| `spendTrackerWindow` | string | no | last_90_days | Comparison window used by the report's spending tracker. |

Example (`references/example-input.json`):

```json
{
  "sections": [
    "totals"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~fb-ad-library-spend-report/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~fb-ad-library-spend-report/runs" \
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
