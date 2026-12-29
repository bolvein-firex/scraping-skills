---
name: taaft-ai-tool-directory-and-leaderboard-scraper
description: "Search There's An AI For That by keyword, or browse categories, companies, deals, leaderboards, timeline and AI characters; fetch full tool profiles with pricing, ratings, save/view counts and maker details. Output fields: name, shortDescription, category, viewsCount, averageRating and more, as JSON rows. Use it for requests like \"TAAFT AI tool directory scraper\", or a CSV/JSON export of public TAAFT data."
---

# TAAFT AI Tool Directory & Leaderboard Scraper

Search There's An AI For That by keyword, or browse categories, companies, deals, leaderboards, timeline and AI characters; fetch full tool profiles with pricing, ratings, save/view counts and maker details.

- Actor: https://apify.com/crawlyth-forge/taaft-ai-tool-directory-and-leaderboard-scraper (ID `crawlyth-forge~taaft-ai-tool-directory-and-leaderboard-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/taaft-ai-tool-directory-and-leaderboard-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- TAAFT AI tool directory scraper
- a repeatable export of public TAAFT data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `shortDescription`: Short Description
- `category`: Category
- `pricingSummary`: Pricing Summary
- `viewsCount`: Views Count
- `savesCount`: Saves Count
- `averageRating`: Average Rating
- `toolUrl`: Tool Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | category | Which listing / lookup to run. |
| `categorySlug` | string | no | writing | AI tool category/task to browse. Pick `Custom / other category slug` and fill `customCategorySlug` below to use any of the site's 1000+ granular task slugs not listed here. |
| `customCategorySlug` | string | no |  | Exact category slug from a theresanaiforthat.com URL, e.g. `text-to-speech` from `theresanaiforthat.com/task/text-to-speech/`. |
| `sortBy` | string | no | default | How to order tools within the chosen category. Only applies to mode=category. |
| `searchQuery` | string | no | image generator | Keyword or phrase to search the AI tool directory for, e.g. `image generator`, `seo`, `meeting notes`. Results are paginated automatically up to `maxItems`. |
| `searchSort` | string | no | default | How to order keyword search results. `sota` is TAAFT's state-of-the-art ranking. |
| `companySlug` | string | no | nvidia | Maker/company slug from a theresanaiforthat.com URL, e.g. `nvidia` from `theresanaiforthat.com/company/nvidia/`. |
| `listUrl` | string | no | `https://theresanaiforthat.com/@ytdescriptionextractor/saved-for-later/` | URL of a user-curated tool list/collection page, e.g. `https://theresanaiforthat.com/@ytdescriptionextractor/saved-for-later/` (a bare `@user/list-slug` path also works). |
| `leaderboardYear` | string | no | current | Which yearly cohort of the AI Tool Rankings leaderboard to fetch. `current` always tracks whatever year theresanaiforthat.com/leaderboard/ currently shows (its default). |
| `miniToolsSort` | string | no | all | Which ranking of the free, embedded Mini Tools (in-site AI generators under `/@user//`) to browse. |
| `featureSlug` | string | no | api | Cross-category feature/capability to browse, e.g. tools with an API, MCP support, or no-signup access. Cards can belong to any task category. |
| `toolSlugs` | array | no | ["canva-magic-write"] | AI tool slugs from theresanaiforthat.com/ai// URLs, e.g. `canva-magic-write`. |
| `characterCategory` | string | no | all | Quick-filter mood tab for browsing AI Characters. `all` browses every character. |
| `maxItems` | integer | no | 30 | Hard cap on emitted records (1-500; ignored for mode=toolDetail, which is capped by the number of tool slugs given). |

Example (`references/example-input.json`):

```json
{
  "mode": "category"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 30, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~taaft-ai-tool-directory-and-leaderboard-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~taaft-ai-tool-directory-and-leaderboard-scraper/runs" \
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
