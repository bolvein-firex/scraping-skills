---
name: tiktok-keyword-suggestion-and-hashtag-demand-research
description: "Research TikTok search demand from seed keywords: autocomplete suggestions with A-Z, 0-9 and question expansion, the 'Others searched for' related queries, and real hashtag video and view counts for every phrase. Output fields: keyword, source, language, ecomIntent, hashtagViewCount and more, as JSON rows. Use it for requests like \"TikTok keyword suggestion\", or a CSV/JSON export of public TikTok data."
---

# TikTok Keyword Suggestion & Hashtag Demand Research

Research TikTok search demand from seed keywords: autocomplete suggestions with A-Z, 0-9 and question expansion, the 'Others searched for' related queries, and real hashtag video and view counts for every phrase.

- Actor: https://apify.com/xyrelith-data/tiktok-keyword-suggestion-research (ID `xyrelith-data~tiktok-keyword-suggestion-research`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/tiktok-keyword-suggestion-and-hashtag-demand-research/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- TikTok keyword suggestion
- a repeatable export of public TikTok data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `keyword`: Keyword
- `source`: Source
- `language`: Language
- `ecomIntent`: Ecom Intent
- `hotLevel`: Hot Level
- `hashtagVideoCount`: Hashtag Video Count
- `hashtagViewCount`: Hashtag View Count

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `seeds` | array | yes | ["skincare"] | One or more seed keywords to research. A leading # is ignored. Up to 50 seeds per run. |
| `mode` | string | no | autocomplete | Autocomplete returns the phrases TikTok suggests while typing. Related returns the 'Others searched for' queries. Hashtags returns public hashtag totals for each seed. |
| `expansionMode` | string | no | none | Add modifier queries for each seed: a-z suffixes, 0-9 suffixes, how/what/why/best prefixes, or all of them. |
| `expansionDepth` | integer | no | 0 | Feed discovered suggestions back as new queries. 0 fetches only the seed and modifier queries; 1 adds one recursive level; 2 adds two. |
| `region` | string | no | US | TikTok market code sent with every request. TikTok's public feed may still return globally popular phrases for some seeds. |
| `language` | string | no | all | Keep suggestions in this language (unknown-language rows are kept). Also sent to TikTok as the interface language. Choose Any language to keep every suggestion. |
| `maxKeywords` | integer | no | 100 | Hard cap on saved rows after cross-seed and cross-query de-duplication. |
| `maxSuggestionsPerQuery` | integer | no | 10 | Cap the suggestions kept from each autocomplete or related-search request (TikTok returns at most about 10). |
| `includeSeedKeyword` | boolean | no | false | Keep a row when TikTok echoes the seed keyword back as a suggestion. Off by default so output is new ideas only. |
| `includeHashtagStats` | boolean | no | true | For each suggestion, look up TikTok's public hashtag totals (tag id, video count and view count). Off keeps the run fast and cheap. |
| `minEcommerceIntent` | integer | no | 0 | Keep only suggestions whose TikTok ecom_intent is at least this value: 0 any, 1 some commerce intent, 2 strong commerce intent. |

Example (`references/example-input.json`):

```json
{
  "maxKeywords": 3,
  "maxSuggestionsPerQuery": 10,
  "includeHashtagStats": false,
  "seeds": [
    "skincare"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxSuggestionsPerQuery` = 10, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~tiktok-keyword-suggestion-research/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~tiktok-keyword-suggestion-research/runs" \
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
