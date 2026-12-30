---
name: rozee-pk-jobs-search-city-category-and-company
description: "Scrape Rozee.pk jobs by keyword, city, category, company or URL. Filter by experience, career level, salary, job type and date; get full descriptions, skills, education, employer and apply links. Output fields: title, companyName, city, salaryText, experienceText and more, as JSON rows. Use it for requests like \"Rozee.pk jobs\", or a CSV/JSON export of public Rozee.pk data."
---

# Rozee.pk Jobs: Search, City, Category & Company

Scrape Rozee.pk jobs by keyword, city, category, company or URL. Filter by experience, career level, salary, job type and date; get full descriptions, skills, education, employer and apply links.

- Actor: https://apify.com/xyrelith-data/rozee-pk-jobs-search-full-details (ID `xyrelith-data~rozee-pk-jobs-search-full-details`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/rozee-pk-jobs-search-city-category-and-company/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your job market sheet needs a refresh](https://www.youtube.com/shorts/3_rjYChQsM4)

## When to use

Use this skill when the user wants:

- Rozee.pk jobs
- a repeatable export of public Rozee.pk data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `companyName`: Company Name
- `city`: City
- `salaryText`: Salary Text
- `experienceText`: Experience Text
- `careerLevel`: Career Level
- `postedDate`: Posted Date
- `jobUrl`: Job Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | keywordSearch | What to scrape. keywordSearch searches job titles/skills, citySearch browses a city, categorySearch browses Rozee's functional-area pages, companySearch browses one or more… |
| `searchQueries` | array | no |  | Keywords for keywordSearch (required there): job titles, skills or employer names such as 'python developer' or 'accountant'. Each keyword is searched separately. |
| `cities` | array | no |  | City names or Rozee city IDs (e.g. Lahore, Karachi, Islamabad, 1185). Required for citySearch; in keywordSearch, categorySearch and companySearch every entry is applied as a city… |
| `categories` | array | no |  | Category labels for categorySearch, e.g. Sales & Business Development, Accounts, Finance & Financial Services, Data Science, Human Resources, Marketing, Retail, Project… |
| `companies` | array | no |  | Company names or company page URLs for companySearch, e.g. Systems Limited or `https://www.rozee.pk/company/systems-limited1.` Each employer is searched separately. |
| `jobUrls` | array | no |  | Job URLs or numeric Rozee job IDs for jobDetail, e.g. `https://www.rozee.pk/backend-python-django-developer-lahore-jobs-2003158,` /job/detail/2003158, /j2003158 or 2003158. |
| `industry` | string | no |  | Keep jobs from one Rozee industry. Leave on Any industry for no industry filter. |
| `functionalArea` | string | no |  | Keep jobs from one Rozee functional area. Leave on Any functional area for no filter. |
| `careerLevel` | string | no |  | Keep jobs at one career level. Leave on Any level for no filter. |
| `experience` | string | no |  | Keep jobs that Rozee lists with this exact experience band (not a minimum). Leave on Any experience for no filter. |
| `employmentType` | string | no |  | Keep full-time/permanent or contract jobs. Leave on Any type for no filter. |
| `gender` | string | no |  | Keep jobs with this employer gender preference. Leave on Any preference for no filter. |
| `shift` | string | no |  | Keep on-site day-shift, remote or hybrid jobs. Leave on Any shift for no filter. |
| `salaryMin` | integer | no |  | Only jobs whose published monthly salary reaches this amount. Rozee hides salary on many listings; jobs without a published salary are kept. Leave empty for no salary filter. |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "python developer"
  ],
  "maxItems": 25,
  "includeJobDetails": false,
  "mode": "keywordSearch"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~rozee-pk-jobs-search-full-details/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~rozee-pk-jobs-search-full-details/runs" \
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
