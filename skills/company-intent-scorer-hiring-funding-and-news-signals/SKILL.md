---
name: company-intent-scorer-hiring-funding-and-news-signals
description: "Grade a list of companies A-D on real buying-readiness signals - hiring activity, funding events, and news momentum - with a plain-English reason behind every score for sales prioritization. Output fields: companyName, domain, grade, score, priorityFlag and more, as JSON rows. Use it for requests like \"Company intent scorer\", or a CSV/JSON export of public Company data."
---

# Company Intent Scorer: Hiring, Funding & News Signals

Grade a list of companies A-D on real buying-readiness signals - hiring activity, funding events, and news momentum - with a plain-English reason behind every score for sales prioritization.

- Actor: https://apify.com/dataspryva/company-intent-scorer-hiring-funding-and-news (ID `dataspryva~company-intent-scorer-hiring-funding-and-news`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/company-intent-scorer-hiring-funding-and-news-signals/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find which companies are worth a recruiting call](https://www.youtube.com/shorts/ToA7X4D2VeM)

## When to use

Use this skill when the user wants:

- Company intent scorer
- a repeatable export of public Company data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `companyName`: Company
- `domain`: Domain
- `grade`: Grade
- `score`: Score
- `priorityFlag`: Priority
- `topSignal`: Top Signal
- `rationale`: Rationale

All 17 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | score | Score every company, or compare this run with the previous run for the same monitor key. |
| `companiesText` | string | no |  | Paste company names, one per line. Domains and careers URLs are accepted in the advanced list below. |
| `companies` | array | no |  | Advanced list. Each item can include companyName (or name), domain, careersUrl, ats, atsToken and disambiguator. Plain strings are also accepted. |
| `signals` | array | no | ["hiring","funding","news","execChanges","layoffs","techStack"] | Buying signals to check. Disabling a scored signal normalizes the remaining weights to 100. |
| `lookbackDays` | integer | no | 90 | Funding, news and executive-change window. News trend counts also cover 7, 30 and 90 days. |
| `minScore` | integer | no | 0 | Drop scored companies below this intent score. Error records are always kept. |
| `targetTechnology` | string | no |  | Optional technology to check on the company homepage, e.g. HubSpot or Marketo. The gap result does not change the intent score. |
| `includeRawSignals` | boolean | no | false | In full output, add sample job titles and the top news headlines for auditing. |
| `outputFormat` | string | no | compact | compact returns ranking fields plus top signals. full adds the score breakdown and per-signal detail. |
| `maxCompanies` | integer | no | 100 | Hard cap on companies processed per run. |
| `maxConcurrency` | integer | no | 3 | How many companies to process in parallel. Lower values are gentler on public sources. |
| `monitorKey` | string | no |  | (mode=monitor) Name of the tracking history. Use the same key each run to compare against the previous snapshot. |
| `emitUnchanged` | boolean | no | false | (mode=monitor) Include companies with no new or resolved signals and no score change. |

Example (`references/example-input.json`):

```json
{
  "companiesText": "Figma\nNotion\nLinear",
  "maxCompanies": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxCompanies` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~company-intent-scorer-hiring-funding-and-news/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~company-intent-scorer-hiring-funding-and-news/runs" \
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
