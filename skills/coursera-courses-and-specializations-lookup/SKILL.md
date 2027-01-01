---
name: coursera-courses-and-specializations-lookup
description: "Browse Coursera's public catalog of individual courses or specializations and get each one's title, slug, description, workload, difficulty level, course type and direct Coursera URL. Output fields: title, slug, level, courseUrl and more, as JSON rows. Use it for requests like \"Coursera courses\", or a CSV/JSON export of public Coursera data."
---

# Coursera Courses and Specializations Lookup

Browse Coursera's public catalog of individual courses or specializations and get each one's title, slug, description, workload, difficulty level, course type and direct Coursera URL.

- Actor: https://apify.com/xyrelith-data/coursera-courses-and-specializations-lookup (ID `xyrelith-data~coursera-courses-and-specializations-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/coursera-courses-and-specializations-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Coursera courses
- a repeatable export of public Coursera data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `courseId`: Course Id
- `title`: Title
- `slug`: Slug
- `level`: Level
- `courseType`: Course Type
- `courseUrl`: Course Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | courses | Select what data to fetch from Coursera. |
| `searchQuery` | string | no |  | Optional keyword to filter results by title or description (client-side). |
| `maxItems` | integer | no | 20 | Maximum number of courses to return. |

Example (`references/example-input.json`):

```json
{
  "searchQuery": "machine learning",
  "mode": "courses"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~coursera-courses-and-specializations-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~coursera-courses-and-specializations-lookup/runs" \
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
