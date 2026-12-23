---
name: eures-cross-border-job-search-and-vacancy-lookup
description: "Search European job vacancies on EURES across the EEA, Denmark's Jobindex and the Netherlands' Werk.nl by keyword, country, region, sector and contract type. Get salaries, working hours, benefits, deadlines, employers and contacts. Output fields: source, title, employerName, countries, salaryText and more, as JSON rows. Use it for requests like \"EURES, jobindex\", or a CSV/JSON export of public EURES, data."
---

# EURES, Jobindex & Werk.nl European Job Vacancies

Search European job vacancies on EURES across the EEA, Denmark's Jobindex and the Netherlands' Werk.nl by keyword, country, region, sector and contract type. Get salaries, working hours, benefits, deadlines, employers and contacts.

- Actor: https://apify.com/vexaloom-labs/eures-cross-border-job-search-and-vacancy-lookup (ID `vexaloom-labs~eures-cross-border-job-search-and-vacancy-lookup`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/eures-cross-border-job-search-and-vacancy-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Cross-border vacancies, ready for your hiring sheet](https://www.youtube.com/shorts/s-50u5Ehi1A)

## When to use

Use this skill when the user wants:

- EURES, jobindex
- a repeatable export of public EURES, data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `employerName`: Employer Name
- `countries`: Countries
- `locations`: Locations
- `salaryText`: Salary Text
- `publicationDate`: Publication Date

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. `search` works for every source. `byIds` accepts IDs and full vacancy URLs (EURES, Werk.nl, Arbeitnow, JobTech Dev) and auto-detects the source from pasted URLs. |
| `source` | string | no |  | Which European job board to query. EURES is the EU/EEA cross-border index; Jobindex.dk covers Denmark; Werk.nl covers the Netherlands; Arbeitnow covers Germany/Europe; JobTech Dev… |
| `searchQuery` | string | no | developer | Single keyword or phrase, for example `developer` or `verpleegkundige`. Used by every source; JobTech and Jobindex use it directly, Werk.nl and Arbeitnow also accept multiple… |
| `keywords` | array | no | [] | One or more extra search terms; each term is searched and de-duplicated. Used by Werk.nl, JobTech Dev and Arbeitnow, and added to the EURES/Jobindex term list. |
| `searchIn` | string | no | EVERYWHERE | Where EURES matches `searchQuery`: everywhere, title, description or employer name. |
| `jobIds` | array | no | [] | Vacancy identifiers or full detail-page URLs. EURES IDs/URLs, Werk.nl reference numbers/URLs, Arbeitnow job URLs and JobTech Dev ad IDs/URLs are accepted; pasted URLs are… |
| `countries` | array | no | [] | Restrict job locations to these countries. EURES accepts all 31 EEA country codes; Werk.nl sends them as its work-location country facet; other sources are filtered client-side… |
| `regionCodes` | array | no | [] | EURES NUTS region codes such as `deb` (Berlin) or `no0b`; finer codes from `nutsRegionCodes` are matched to the nearest supported parent region and combine with `countries` as a… |
| `region` | array | no | [] | Jobindex.dk region, area or municipality IDs. Required for `mode=byRegion`; optional filter on other Jobindex modes. |
| `category` | array | no | [] | Jobindex.dk job category IDs. Required for `mode=byCategory`; optional filter on other Jobindex modes. |
| `companyId` | array | no | [] | Numeric Jobindex company IDs, found in `companyProfileUrl`. Required for `mode=byCompany`; optional on other Jobindex modes. |
| `location` | string | no |  | Dutch city, region or postcode, for example `Utrecht`, `Amsterdam` or `1011AB`. Leave empty for the whole Netherlands. |
| `distanceKm` | string | no | 0 | Maximum distance around `location`. `0` means any distance; requires a location. |
| `alternatingLocation` | boolean | no | true | When a distance radius is set, also include vacancies whose work location alternates within the radius. |

36 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "source": "eures",
  "maxItems": 25,
  "maxPages": 1,
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~eures-cross-border-job-search-and-vacancy-lookup/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~eures-cross-border-job-search-and-vacancy-lookup/runs" \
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
