---
name: our-world-in-data-chart-and-article-extractor
description: "Search Our World in Data articles and charts and download full chart datasets, plus CDC WONDER US mortality and natality statistics, Carbon Monitor daily CO2 emissions, and World Bank, Eurostat, WHO and IMF indicator series. Output fields: title, authors, publishedAt, articleUrl, chartSlug and more, as JSON rows. Use it for requests like \"Our world in data charts, CDC WONDER\", or a CSV/JSON export of public Our data."
---

# Our World in Data Charts, CDC WONDER & CO2 Data

Search Our World in Data articles and charts and download full chart datasets, plus CDC WONDER US mortality and natality statistics, Carbon Monitor daily CO2 emissions, and World Bank, Eurostat, WHO and IMF indicator series.

- Actor: https://apify.com/nimbryxo-studio/our-world-in-data-chart-and-article-extractor (ID `nimbryxo-studio~our-world-in-data-chart-and-article-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/our-world-in-data-chart-and-article-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your country research brief, sourced in one sheet](https://www.youtube.com/shorts/xuD__9J05do)

## When to use

Use this skill when the user wants:

- Our world in data charts, CDC WONDER
- a repeatable export of public Our data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `authors`: Authors
- `publishedAt`: Published At
- `articleUrl`: Article Url
- `chartSlug`: Chart Slug
- `countryName`: Country Name
- `source`: Source
- `indicatorId`: Indicator Id
- `indicatorCode`: Indicator Code
- `country`: Country
- `sector`: Sector
- `value`: Value
- `date`: Date
- `year`: Year

All 27 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | articles | Choose what to collect. |
| `searchQuery` | string | no |  | Keyword search. Used by articles mode and chart catalog mode, and as a country-name search in countries mode when no country list is set. |
| `topic` | string | no |  | Restrict articles (and chart catalog results) to one OWID topic tag. |
| `author` | string | no |  | Restrict articles to one OWID author. |
| `articleType` | string | no | editorial | Which page types articles mode may return. 'Editorial' covers articles, data insights, announcements and topic pages; 'All' also includes profiles and featured visualizations. |
| `sortBy` | string | no | newest | Order of article records. |
| `dateFrom` | string | no |  | Only articles published on or after this date (YYYY-MM-DD). |
| `dateTo` | string | no |  | Only articles published on or before this date (YYYY-MM-DD). |
| `includeContent` | boolean | no | false | Add OWID's full text to each article record (larger output). |
| `includeArticleDetails` | boolean | no | false | Visit each selected article page to fill related charts and any missing page metadata. Slower; off by default. |
| `chartSlug` | string | no |  | A Grapher slug or full URL, e.g. 'life-expectancy' or the URL of that chart. |
| `chartSlugs` | array | no | [] | Several chart slugs/URLs for chartDataBulk mode. |
| `entities` | array | no | [] | Keep chart data rows for these entities only. Names ('Germany'), OWID/ISO codes ('DEU'), two-letter codes ('DE') and slugs all work. Empty means all entities. |
| `columns` | array | no | [] | Keep only these data columns. Match by CSV header, short name, titleLong, display title or OWID variable ID. Empty means every column. |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "climate change",
  "chartSlug": "life-expectancy",
  "mode": "articles",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~our-world-in-data-chart-and-article-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~our-world-in-data-chart-and-article-extractor/runs" \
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
