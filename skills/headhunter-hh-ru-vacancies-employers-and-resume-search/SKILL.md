---
name: headhunter-hh-ru-vacancies-employers-and-resume-search
description: "HeadHunter (hh.ru) vacancy search with salary, experience, schedule and region filters, full vacancy pages, employer profiles with ratings and jobs, and public resume catalogues across Russia and the CIS. No account or proxy needed. Output fields: title, employerName, salaryFrom, salaryTo, salaryCurrency and more, as JSON rows. Use it for requests like \"HeadHunter (hh.ru) vacancies, employers & resume search\", or a CSV/JSON export of public HeadHunter data."
---

# HeadHunter (hh.ru) Vacancies, Employers & Resume Search

HeadHunter (hh.ru) vacancy search with salary, experience, schedule and region filters, full vacancy pages, employer profiles with ratings and jobs, and public resume catalogues across Russia and the CIS. No account or proxy needed.

- Actor: https://apify.com/crawlyth-forge/headhunter-vacancies-employers-resumes (ID `crawlyth-forge~headhunter-vacancies-employers-resumes`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/headhunter-hh-ru-vacancies-employers-and-resume-search/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- HeadHunter (hh.ru) vacancies, employers & resume search
- a repeatable export of public HeadHunter data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `employerName`: Employer Name
- `salaryFrom`: Salary From
- `salaryTo`: Salary To
- `salaryCurrency`: Salary Currency
- `areaName`: Area Name
- `experience`: Experience
- `workFormats`: Work Formats
- `publishedAt`: Published At
- `url`: Url

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | vacancySearch | What to scrape: vacancy search, full vacancy pages, employer profiles with open jobs, or public resume catalogues. |
| `market` | string | no | russia | Country market. Sets the default area and, where possible, the local HeadHunter domain. |
| `area` | string | no | Москва | One or more area names or HeadHunter area IDs, comma-separated. Examples: `Москва`, `Алматы`, `113` (all Russia), `40` (Kazakhstan). Empty = the market's default area. |
| `searchQueries` | array | no | ["python"] | One or more keyword queries. Each query is paginated and, when it exceeds 2,000 results, split by sub-area automatically. |
| `salaryFrom` | integer | no |  | Only vacancies paying at least this amount (vacancy search). In resume mode it is the candidate's minimum expected salary. |
| `salaryTo` | integer | no |  | Resume catalogue mode only: maximum expected salary. hh.ru's vacancy search exposes a minimum salary filter only. |
| `currency` | string | no | RUR | Currency used by the salary filters and stored in salaryCurrency (RUR is normalised to RUB). |
| `onlyWithSalary` | boolean | no | false | Exclude vacancy cards that do not show a salary. |
| `experience` | array | no | [] | Keep vacancies with any of these experience levels. Empty = all levels. |
| `employmentForm` | array | no | [] | Keep vacancies with any of these employment forms. Empty = all forms. |
| `workFormat` | array | no | [] | Keep vacancies with any of these workplace formats. Empty = all formats. |
| `workSchedule` | array | no | [] | Keep vacancies with any of these schedules. Empty = all schedules. |
| `professionalRoles` | array | no | [] | Role names (Russian or English) or numeric hh.ru role IDs. Names are resolved from hh.ru's role tree. |
| `industries` | array | no | [] | Industry names (Russian or English) or numeric hh.ru industry IDs. |

18 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "area": "1",
  "splitSearch": false,
  "includeDetails": false,
  "maxItems": 25,
  "mode": "vacancySearch"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~headhunter-vacancies-employers-resumes/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~headhunter-vacancies-employers-resumes/runs" \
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
