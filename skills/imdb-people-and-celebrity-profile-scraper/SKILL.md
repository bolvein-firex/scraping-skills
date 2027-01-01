---
name: imdb-people-and-celebrity-profile-scraper
description: "Export IMDb people data cookielessly: celebrity profiles, full filmography, award history, STARmeter ranks, birthdays and cast/crew lists, with optional trivia, trademarks, quotes and salary rows. Output fields: name, title, year, category, event and more, as JSON rows. Use it for requests like \"IMDb people scraper\", or a CSV/JSON export of public IMDb data."
---

# IMDb People & Celebrity Profile Scraper

Export IMDb people data cookielessly: celebrity profiles, full filmography, award history, STARmeter ranks, birthdays and cast/crew lists, with optional trivia, trademarks, quotes and salary rows.

- Actor: https://apify.com/crawlyth-forge/imdb-people-scraper (ID `crawlyth-forge~imdb-people-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/imdb-people-and-celebrity-profile-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- IMDb people scraper
- a repeatable export of public IMDb data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `imdbId`: Imdb Id
- `name`: Name
- `title`: Title
- `year`: Year
- `category`: Category
- `event`: Event
- `isWinner`: Is Winner
- `text`: Text
- `imdbUrl`: Imdb Url

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | byIds | Choose people by IMDb name ID, search by name, expand a title's cast and crew, read the Most Popular Celebs chart, or list people born on a day. |
| `nameIds` | array | no | ["nm0000138"] | Name IDs such as nm0000138, or full IMDb name URLs. Deduplicated. Used in byIds mode. |
| `searchQuery` | string | no |  | Free-text name search, for example 'leonardo dicaprio' or 'meryl streep'. Used in search mode. |
| `titleIds` | array | no | ["tt0111161"] | Title IDs such as tt0111161, or full IMDb title URLs, whose full cast and crew are expanded into people. Used in titleCredits mode. |
| `monthDay` | string | no | 11-11 | Birthday to list in bornToday mode: MM-DD, --MM-DD or YYYY-MM-DD. Leave empty to use today's date (UTC). |
| `sections` | array | no | ["profile"] | Rows to export. Profile is one row per person; the other sections add one row per filmography credit, award, trivia item, trademark, quote or salary record. |
| `profession` | array | no |  | Keep only people whose IMDb professions match at least one selected value. Applied after profile fetch. |
| `birthYearFrom` | integer | no |  | Earliest birth year (inclusive). People with no known birth date are excluded when either bound is set. |
| `birthYearTo` | integer | no |  | Latest birth year (inclusive). People with no known birth date are excluded when either bound is set. |
| `lifeStatus` | string | no | any | Filter by whether IMDb lists a death date. |
| `minCredits` | integer | no | 0 | Keep people with at least this many total filmography credits. 0 disables the filter. |
| `hasAwards` | boolean | no | false | Keep only people with at least one award nomination or win. |
| `filmographyCategories` | array | no |  | Filmography and title cast/crew categories to fetch. Leave empty for every category. |
| `awardsFilter` | string | no | all | Export every award nomination, only wins, or only nominations that did not win. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~imdb-people-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~imdb-people-scraper/runs" \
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
