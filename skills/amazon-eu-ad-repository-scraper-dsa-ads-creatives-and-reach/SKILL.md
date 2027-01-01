---
name: amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach
description: "Query Amazon's EU Digital Services Act ad repository across nine storefronts: keyword or ad-id lookup, restricted-ad browse, advertiser and payer filters, per-country reach bands and creatives saved to storage. Output fields: advertiserName, advertisementPurpose, firstShown, impressionsText and more, as JSON rows. Use it for requests like \"Amazon EU ad repository — DSA ads, creatives scraper\", or a CSV/JSON export of public Amazon data."
---

# Amazon EU Ad Repository Scraper — DSA Ads, Creatives & Reach

Query Amazon's EU Digital Services Act ad repository across nine storefronts: keyword or ad-id lookup, restricted-ad browse, advertiser and payer filters, per-country reach bands and creatives saved to storage.

- Actor: https://apify.com/xyrelith-data/amazon-ad-library (ID `xyrelith-data~amazon-ad-library`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Amazon EU ad repository — DSA ads, creatives scraper
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `adId`: Ad Id
- `advertiserName`: Advertiser Name
- `advertisementPurpose`: Advertisement Purpose
- `firstShown`: First Shown
- `impressionsText`: Impressions Text

All 6 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: keyword/browse search, exact ad-id lookup, or the restricted-ads catalogue. |
| `searchTerms` | array | no | [] | Brand, advertiser, creator, product or content words (mode=search). Empty = browse all ads in the country/date window. |
| `adIds` | array | no | [] | Amazon ad ids (hex or amzn1.*) or full ad-library detail URLs. |
| `country` | string | no | All | Only ads delivered in this country (Amazon's location filter). Use All for every EU country. |
| `marketplace` | string | no | amazon.de | EU storefront used for requests and detail links. All nine serve the same EU-wide repository; the Country field is the real filter. |
| `dateRange` | string | no | last30days | Window in which the ad was delivered. Custom uses Start/End; All includes the oldest rows Amazon serves. |
| `startDate` | string | no |  | First delivery day, YYYY-MM-DD. Only used when dateRange=custom. |
| `endDate` | string | no |  | Last delivery day, YYYY-MM-DD. Only used when dateRange=custom. |
| `restrictedAds` | string | no | exclude | Exclude restricted ads, merge them after normal results, or browse only the restricted catalogue. Amazon has no text search for restricted ads. |
| `contentType` | string | no | all | All rows, sponsored ads only, or affiliate/influencer marketing content only. |
| `advertiserNames` | array | no | [] | Keep ads whose advertiser name matches any of these (client-side; match type below). Leave empty for all. |
| `payerNames` | array | no | [] | Keep ads whose payer name matches any of these (client-side). Amazon cannot search payers. Leave empty for all. |
| `nameMatchType` | string | no | contains | How advertiser and payer names are compared. |
| `asins` | array | no | [] | Keep ads whose landing page contains one of these ASINs or product URLs. Leave empty for all. |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "country": "Germany",
  "dateRange": "all",
  "mediaMode": "none",
  "maxMediaFiles": 0,
  "maxItems": 25,
  "maxPagesPerSearch": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~amazon-ad-library/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~amazon-ad-library/runs" \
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
