---
name: jobteaser-graduate-and-internship-listings-finder
description: "Search JobTeaser job and internship offers by keyword, category, location, or company, with contract type, experience level, and remote-work filters. Output fields: title, companyName, locationText, contractText, publishedDateText and more, as JSON rows. Use it for requests like \"JobTeaser graduate\", or a CSV/JSON export of public JobTeaser data."
---

# JobTeaser Graduate & Internship Listings Finder

Search JobTeaser job and internship offers by keyword, category, location, or company, with contract type, experience level, and remote-work filters.

- Actor: https://apify.com/xyrelith-data/jobteaser-graduate-and-internship-listings-finder (ID `xyrelith-data~jobteaser-graduate-and-internship-listings-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/jobteaser-graduate-and-internship-listings-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- JobTeaser graduate
- a repeatable export of public JobTeaser data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `companyName`: Company Name
- `locationText`: Location Text
- `contractText`: Contract Text
- `publishedDateText`: Published Date Text

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | developer | Free-text query matched against job title, company and keywords (mode=search). |
| `jobCategory` | string | no |  | JobTeaser position category. |
| `location` | string | no |  | City, region or country, e.g. `Paris`, `Lyon`, `Germany`. |
| `companySlug` | string | no |  | JobTeaser company slug, e.g. `capgemini`, `ey-gmbh-co-kg-wirtschaftspruefungsgesellschaft`. |
| `jobUrls` | array | no | [] | Full JobTeaser job offer URLs, e.g. `https://www.jobteaser.com/en/job-offers/23281807-bdb4-4ec1-ad4c-8d50cff7efc9-capgemini-lead-data-engineer`. |
| `searchUrls` | array | no | [] | JobTeaser search or company listing URLs in any locale, e.g. `https://www.jobteaser.com/en/job-offers?q=developer`, `https://www.jobteaser.com/fr/job-offers?q=developpeur` or… |
| `contractType` | string | no |  | Only keep offers with this contract type. |
| `contractDurationMonths` | string | no |  | Maximum contract duration bucket. |
| `jobLocale` | string | no |  | Only keep offers published in this language. |
| `workExperienceCode` | string | no |  | Only keep offers for this experience level. |
| `studyLevel` | string | no |  | Only keep offers requiring this level of study. |
| `remoteType` | string | no |  | Only keep offers with this remote policy. |
| `companySector` | string | no |  | Only keep offers from companies in this sector. |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "proxyConfiguration": {
    "useApifyProxy": true
  },
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~jobteaser-graduate-and-internship-listings-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~jobteaser-graduate-and-internship-listings-finder/runs" \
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
