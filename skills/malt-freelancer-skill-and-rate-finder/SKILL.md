---
name: malt-freelancer-skill-and-rate-finder
description: "Find freelancers by skill, role, rate and country on Malt, Toptal, PeoplePerHour, Codeable and SoundBetter, with hourly rates, skills, ratings, availability, completed projects, languages, services and job listings. Output fields: source, name, headline, avgRating, reviewCount and more, as JSON rows. Use it for requests like \"Freelancer rates\", or a CSV/JSON export of public Freelancer data."
---

# Freelancer Rates & Profiles: Malt, Toptal, PeoplePerHour

Find freelancers by skill, role, rate and country on Malt, Toptal, PeoplePerHour, Codeable and SoundBetter, with hourly rates, skills, ratings, availability, completed projects, languages, services and job listings.

- Actor: https://apify.com/dataspryva/malt-freelancer-skill-and-rate-finder (ID `dataspryva~malt-freelancer-skill-and-rate-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/malt-freelancer-skill-and-rate-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Compare freelancer rates before you hire](https://www.youtube.com/shorts/jCNSmoFHv4s)

## When to use

Use this skill when the user wants:

- Freelancer rates
- a repeatable export of public Freelancer data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `profileId`: Profile Id
- `name`: Name
- `headline`: Headline
- `dailyRateEur`: Daily Rate Eur
- `currency`: Currency
- `avgRating`: Avg Rating
- `reviewCount`: Review Count
- `experienceLevel`: Experience Level
- `experienceYears`: Experience Years
- `location`: Location
- `country`: Country
- `languages`: Languages
- `skills`: Skills
- `availabilityStatus`: Availability Status
- `verified`: Verified
- `market`: Market
- `profileUrl`: Profile Url

All 19 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchFreelancers | What to search or fetch. Canonical modes are shared across sources; legacy source mode names (browseDevelopers, developerProfile, searchDevelopers, browseBySkill, byProfiles… |
| `source` | string | no | auto | Which marketplace to query. `auto` detects the site from pasted URLs and otherwise uses Malt (keeping old saved tasks unchanged). |
| `searchQuery` | string | no |  | Skill, role or keyword to search for, e.g. `react`, `python developer`, `logo design`, `vocalist`. Used in search modes. |
| `searchQueries` | array | no | [] | Optional list of extra queries searched after `searchQuery`. Each query is searched separately and results are de-duplicated, e.g. ["react", "typescript", "node.js"]. |
| `location` | string | no |  | Only keep records matching this city, region, country or timezone, e.g. `Paris`, `Berlin`, `Spain`, `Europe`. |
| `profileUrls` | array | no | [] | Profile, job, project or resume URLs, slugs or IDs from any supported source. The source is auto-detected from the host when `source=auto`. |
| `country` | string | no |  | Only include freelancers, services or jobs located in / matching this country. Values are ISO 3166-1 alpha-2 codes. Leave empty for all countries. |
| `market` | string | no | de | Which Malt marketplace to search (Malt only). This also sets the profile URL domain and the search API country filter. |
| `minRate` | number | no |  | Only include records whose primary rate/price is at or above this amount. Malt uses the daily rate in EUR; profile sources use the hourly rate, pricing rate or daily rate… |
| `maxRate` | number | no |  | Only include records whose primary rate/price is at or below this amount. Same units as `minRate`. Records without a rate field are not excluded. |
| `minRating` | number | no |  | Only include freelancers with an average client rating at or above this value (0-5). Leave empty to include all; freelancers without a rating are not excluded. |
| `minReviews` | integer | no |  | Only include freelancers with at least this many client reviews. Leave empty to include all; freelancers without reviews are not excluded. |
| `minCompletedProjects` | integer | no |  | Only include freelancers with at least this many completed projects / jobs (Codeable completed projects, PeoplePerHour completed projects, Upwork/Freelancermap when available). |
| `experienceLevel` | string | no | ANY | Malt experience band filter; for Upwork job search the same field maps to Upwork experience level (ENTRY -> entry, INTERMEDIATE -> intermediate, EXPERT/EXPERT_PLUS -> expert). |

33 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "python developer",
  "location": "Berlin",
  "maxItems": 25,
  "maxPages": 1,
  "mode": "searchFreelancers"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~malt-freelancer-skill-and-rate-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~malt-freelancer-skill-and-rate-finder/runs" \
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
