---
name: imdb-trivia-goofs-quotes-locations-and-parents-guide
description: "Extract IMDb's editorial layers for any movie, series or episode: trivia, goofs by category, quotes with characters, filming locations, parents guide items with severity votes, soundtrack, connections, crazy credits, alternate versions, taglines, keywords and FAQs. Search or pass IDs/URLs. Output fields: title, year, section, text, interestUpVotes and more, as JSON rows. Use it for requests like \"IMDb trivia, goofs, quotes, locations\", or a CSV/JSON export of public IMDb data."
---

# IMDb Trivia, Goofs, Quotes, Locations & Parents Guide

Extract IMDb's editorial layers for any movie, series or episode: trivia, goofs by category, quotes with characters, filming locations, parents guide items with severity votes, soundtrack, connections, crazy credits, alternate versions, taglines, keywords and FAQs. Search or pass IDs/URLs.

- Actor: https://apify.com/crawlyth-forge/imdb-title-extras-trivia-goofs-quotes (ID `crawlyth-forge~imdb-title-extras-trivia-goofs-quotes`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/imdb-trivia-goofs-quotes-locations-and-parents-guide/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- IMDb trivia, goofs, quotes, locations
- a repeatable export of public IMDb data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `imdbId`: Imdb Id
- `title`: Title
- `year`: Year
- `section`: Section
- `text`: Text
- `category`: Category
- `isSpoiler`: Is Spoiler
- `interestUpVotes`: Interest Up Votes
- `imdbUrl`: Imdb Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | byIds | Fetch titles by IMDb ID/URL, or find titles with an IMDb search query and expand each match. |
| `titleIds` | array | no |  | Title IDs such as tt0111161 or full IMDb title URLs. Used in byIds mode. |
| `searchQuery` | string | no |  | Free-text title search used in search mode. Combine with the advanced filters below. |
| `sections` | array | no |  | Editorial sections to export. Each item becomes one dataset row. Leave empty to export all twelve sections. |
| `goofCategories` | array | no |  | Only keep goofs in these categories. Leave empty for all categories. |
| `connectionCategories` | array | no |  | Only keep movie connections of these types. Leave empty for all types. |
| `parentsGuideCategories` | array | no |  | Only keep parents guide items in these categories. Leave empty for all five. |
| `excludeSpoilers` | boolean | no | false | Drop items flagged as spoilers by IMDb. |
| `minInterestScore` | integer | no |  | Drop items with fewer 'interested' votes than this. Items without a vote count are kept. |
| `maxItemsPerSection` | integer | no | 50 | Maximum number of items to fetch from each section of each title. |
| `maxItems` | integer | no | 1000 | Stop after this many dataset rows across all titles and sections. |
| `maxTitles` | integer | no | 5 | In search mode, expand at most this many matched titles. |
| `titleType` | string | no | any | Search filter: only titles of this type. |
| `genres` | array | no |  | Search filter: titles must have all selected genres. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "titleIds": [
    "tt0111161"
  ],
  "sections": [
    "trivia"
  ],
  "maxItemsPerSection": 1,
  "maxItems": 25,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~imdb-title-extras-trivia-goofs-quotes/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~imdb-title-extras-trivia-goofs-quotes/runs" \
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
