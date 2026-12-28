---
name: google-x-ray-lead-finder-linkedin-and-github-leads
description: "Build Google x-ray queries for LinkedIn people and companies, GitHub developers and German-style Impressum pages, then parse each hit into a lead row with name, headline, company, location, profile URL and snippet. Output fields: mode, name, headline, company, followerCount and more, as JSON rows. Use it for requests like \"Google X-Ray lead\", or a CSV/JSON export of public LinkedIn data."
---

# Google X-Ray Lead Finder: LinkedIn & GitHub Leads

Build Google x-ray queries for LinkedIn people and companies, GitHub developers and German-style Impressum pages, then parse each hit into a lead row with name, headline, company, location, profile URL and snippet.

- Actor: https://apify.com/xyrelith-data/google-xray-lead-finder (ID `xyrelith-data~google-xray-lead-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-x-ray-lead-finder-linkedin-and-github-leads/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google X-Ray lead
- a repeatable export of public LinkedIn data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `mode`: Mode
- `name`: Name
- `headline`: Headline
- `company`: Company
- `location`: Location
- `profileUrl`: Profile Url
- `platform`: Platform
- `jobTitle`: Job Title
- `seniority`: Seniority
- `jobFunction`: Job Function
- `followerCount`: Follower Count

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | linkedinPeople | Choose a ready-made x-ray target or write your own Google query. |
| `maxResultsPerQuery` | integer | no | 25 | How many Google hits to read per query. Google exposes roughly 300 results per query, so values above 300 are not useful. |
| `maxItems` | integer | no | 100 | Stop after this many lead rows across all generated queries. |
| `countryCode` | string | no | us | Google domain and country signal for the search. LinkedIn and GitHub results are global, but this changes ranking and language of the results page. |
| `languageCode` | string | no |  | Language of the Google results page. Leave empty to use English. This does not filter the language of the profile itself. |
| `dedupe` | boolean | no | true | Keep one row per profile or Impressum URL when several queries find the same lead. |
| `enrichProfiles` | boolean | no | false | Optional. Opens each public LinkedIn profile page (no login or cookies) and adds structured experience, education, public skills, follower count and connections. |
| `maxProfilesToEnrich` | integer | no | 25 | How many lead rows to enrich when the option above is on. Only used when public profile enrichment is enabled. |
| `jobTitle` | string | no |  | LinkedIn people mode: the role you are looking for, e.g. machine learning engineer or head of sales. Keep it short; Google matches the words on the public profile. |
| `company` | string | no |  | LinkedIn people mode: only profiles that mention this company, e.g. Stripe. For several companies, separate them with commas. |
| `keywords` | string | no |  | LinkedIn people, LinkedIn companies and GitHub mode: comma-separated words or phrases that should appear in the result, e.g. fintech, python. |
| `location` | string | no |  | LinkedIn people, LinkedIn companies and GitHub mode: a city, region or country, e.g. Berlin or Greater London. |
| `seniority` | string | no |  | LinkedIn people mode: add common synonyms for this level to the query. The actor does not discard results that omit the word. |
| `companySize` | string | no |  | LinkedIn companies mode: a size band to include in the query. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxResultsPerQuery": 3,
  "maxItems": 25,
  "countryCode": "de",
  "maxProfilesToEnrich": 3,
  "jobTitle": "machine learning engineer",
  "location": "Berlin",
  "mode": "linkedinPeople"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-xray-lead-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-xray-lead-finder/runs" \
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
