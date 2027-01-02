---
name: imdb-release-calendar-and-user-list-exporter
description: "Export upcoming movie, TV and episode releases by country, public IMDb custom lists and watchlists, and public user ratings. Filter the calendar by genre, popularity and date, monitor new or re-dated releases across runs, and get title or person details for every entry. Output fields: title, name, releaseDate, rating, userRating and more, as JSON rows. Use it for requests like \"IMDb release calendar\", or a CSV/JSON export of public IMDb data."
---

# IMDb Release Calendar & User List Exporter

Export upcoming movie, TV and episode releases by country, public IMDb custom lists and watchlists, and public user ratings. Filter the calendar by genre, popularity and date, monitor new or re-dated releases across runs, and get title or person details for every entry.

- Actor: https://apify.com/crawlyth-forge/imdb-release-calendar-user-lists (ID `crawlyth-forge~imdb-release-calendar-user-lists`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/imdb-release-calendar-and-user-list-exporter/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- IMDb release calendar
- a repeatable export of public IMDb data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `imdbId`: Imdb Id
- `title`: Title
- `name`: Name
- `releaseDate`: Release Date
- `releaseDateCountry`: Release Date Country
- `daysUntilRelease`: Days Until Release
- `titleType`: Title Type
- `rating`: Rating
- `voteCount`: Vote Count
- `popularityRank`: Popularity Rank
- `listName`: List Name
- `userRating`: User Rating
- `changeType`: Change Type

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | releaseCalendar | Choose the IMDb surface: upcoming releases, a change monitor for the calendar, public custom lists, public watchlists, or public user ratings. |
| `maxItems` | integer | no | 500 | Stop after this many dataset rows. The daily test uses 1; raise it for complete lists or calendars. |
| `region` | string | no | US | Country whose release dates and calendar order IMDb should use (calendar modes only). |
| `releaseDateFrom` | string | no |  | Earliest release date in the selected region (YYYY-MM-DD). Leave empty to start from today. |
| `releaseDateTo` | string | no |  | Optional latest release date (YYYY-MM-DD). Leave empty for no end date. An inverted range returns no rows. |
| `comingSoonType` | string | no | MOVIE | Movie releases, TV series and mini-series, or individual TV episodes. |
| `genres` | array | no |  | Keep titles that have all selected genres (calendar modes only). Leave empty for every genre. |
| `maxPopularityRank` | integer | no |  | Keep titles at or better than this IMDb popularity rank (lower is more popular; calendar modes only). Titles without a rank are skipped when set. |
| `minVotes` | integer | no |  | Keep titles with at least this many IMDb votes (calendar modes only). Titles without votes are skipped when set. |
| `sortBy` | string | no | RELEASE_DATE | Order the release calendar by region release date or IMDb popularity. |
| `sortOrder` | string | no | ASC | Ascending or descending order for the calendar sort. |
| `emitNewOnFirstRun` | boolean | no | true | Calendar monitor: on the first run for this filter set, emit every current release as new. Turn off to only save a baseline. |
| `listIds` | array | no |  | IMDb custom list IDs (ls...) or list URLs for lists mode. |
| `userIds` | array | no |  | IMDb user IDs (ur...) or profile URLs for watchlist and userRatings modes. |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~imdb-release-calendar-user-lists/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~imdb-release-calendar-user-lists/runs" \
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
