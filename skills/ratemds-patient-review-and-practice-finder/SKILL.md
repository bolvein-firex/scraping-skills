---
name: ratemds-patient-review-and-practice-finder
description: "Find doctors and therapists on RateMDs, Healthgrades, Psychology Today, BetterHelp, Talkspace, NPPES NPI Registry, Open Path Collective and Mental Health Match by specialty, location or name: ratings, reviews, credentials, specialties, languages and contacts. Output fields: source, name, providerName, rating, reviewCount and more, as JSON rows. Use it for requests like \"RateMDs, healthgrades\", or a CSV/JSON export of public RateMDs, data."
---

# RateMDs, Healthgrades & Therapist Directory Review Finder

Find doctors and therapists on RateMDs, Healthgrades, Psychology Today, BetterHelp, Talkspace, NPPES NPI Registry, Open Path Collective and Mental Health Match by specialty, location or name: ratings, reviews, credentials, specialties, languages and contacts.

- Actor: https://apify.com/dataspryva/ratemds-patient-review-and-practice-finder (ID `dataspryva~ratemds-patient-review-and-practice-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/ratemds-patient-review-and-practice-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your cardiologist review sheet, ready to sort](https://www.youtube.com/shorts/wLv0kE08pBI)

## When to use

Use this skill when the user wants:

- RateMDs, healthgrades
- a repeatable export of public RateMDs, data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `entityId`: Entity Id
- `name`: Name
- `providerName`: Provider Name
- `practiceName`: Practice Name
- `specialty`: Specialty
- `city`: City
- `state`: State
- `rating`: Rating
- `reviewCount`: Review Count
- `url`: Url
- `profileUrl`: Profile Url

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Pick the directory to scrape, or leave on Auto to detect it from pasted profile URLs (defaults to RateMDs). Legacy `platform` inputs are mapped automatically. |
| `mode` | string | no | search | What to fetch. `search` and `bySpecialty` work across directories; `doctorProfile`/`byUrl` fetch profiles or listing URLs; `practiceSearch`/`practiceProfile` are RateMDs-only. |
| `searchQuery` | string | no |  | Name, keyword, condition or NPI number for sources that support text search (RateMDs, NPI, Open Path). Leave empty for location/category browsing. |
| `specialty` | string | no |  | Medical specialty or mental-health issue to browse or filter. Options cover RateMDs, Zocdoc/Healthgrades, BetterHelp, Talkspace and NPPES taxonomies. |
| `category` | string | no | therapists | Which Psychology Today directory to crawl: therapists, psychiatrists, group practices or treatment/rehab centers. |
| `states` | array | no | [] | US state slugs to crawl (used by Psychology Today; the first state is used by Mental Health Match). Leave empty to default to New York. |
| `location` | string | no |  | Legacy location such as 'New York' or 'Toronto, ON'. Structured state/city take precedence. |
| `state` | string | no |  | Two-letter code or full name, e.g. 'ny', 'ca', 'New York'. |
| `city` | string | no |  | City name or slug, e.g. 'New York' or 'new-york'. |
| `postalCode` | string | no |  | ZIP/postal code (used by NPPES NPI Registry searches). |
| `country` | string | no |  | Country filter for doctor or practice searches. |
| `gender` | string | no | any | Filter by provider gender where the source publishes it (RateMDs, Zocdoc, Healthgrades, Talkspace, NPI). |
| `language` | string | no | any | Keep providers who speak this language (ISO 639-1 code). Supported by Zocdoc, Healthgrades, Talkspace, Open Path and Mental Health Match. |
| `verified` | boolean | no | false | Only return doctors marked as verified by RateMDs. |

17 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "cardiologist",
  "maxItems": 3,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~ratemds-patient-review-and-practice-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~ratemds-patient-review-and-practice-finder/runs" \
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
