---
name: imdb-trivia-parents-guide-and-family-age-ratings
description: "Extract IMDb trivia, goofs, quotes, filming locations, parents guide and content certificates, plus Common Sense Media, Kids-In-Mind, BBFC, MPA, ESRB and PEGI age ratings, content advice and review details for movies, TV and games. Output fields: source, title, rating, ratingAuthority, ageRating and more, as JSON rows. Use it for requests like \"IMDb trivia, parents guide\", or a CSV/JSON export of public IMDb data."
---

# IMDb Trivia, Parents Guide & Family Age Ratings

Extract IMDb trivia, goofs, quotes, filming locations, parents guide and content certificates, plus Common Sense Media, Kids-In-Mind, BBFC, MPA, ESRB and PEGI age ratings, content advice and review details for movies, TV and games.

- Actor: https://apify.com/crawlyth-forge/imdb-title-extras-trivia-goofs-quotes (ID `crawlyth-forge~imdb-title-extras-trivia-goofs-quotes`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/imdb-trivia-parents-guide-and-family-age-ratings/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- IMDb trivia, parents guide
- a repeatable export of public IMDb data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `imdbId`: Imdb Id
- `title`: Title
- `year`: Year
- `releaseYear`: Release Year
- `section`: Section
- `rating`: Rating
- `ratingAuthority`: Rating Authority
- `ageRating`: Age Rating
- `contentType`: Content Type
- `text`: Text

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no |  | Which site to scrape. IMDb exports editorial sections and content certificates; Common Sense Media reviews age and content breakdowns; Kids-In-Mind, BBFC, MPA, ESRB and PEGI… |
| `mode` | string | no | byIds | How to find records. byIds reads IMDb title IDs/URLs; search uses searchQuery for the selected source; byCategory browses Common Sense Media content types; byUrl fetches the URLs… |
| `searchQuery` | string | no |  | Free-text title search used in search mode for any source. For IMDb results, combine with the advanced title filters below. |
| `titleIds` | array | no | [] | IMDb title IDs such as tt0111161 or full IMDb title URLs. Used with source=imdb and mode=byIds. |
| `urls` | array | no | [] | One or more page URLs for the selected source (IMDb title pages, Common Sense Media reviews, Kids-In-Mind review pages, BBFC release pages, ESRB rating pages, PEGI game pages, or… |
| `sections` | array | no | [] | IMDb editorial sections to export. Each item becomes one dataset row. Leave empty to export all thirteen sections including content certificates. |
| `category` | string | no |  | Common Sense Media content type for byCategory browsing and to narrow search results. Leave All Types to search every type. |
| `minAgeRating` | integer | no |  | Common Sense Media only: keep reviews with an age recommendation greater than or equal to this value (0-18). |
| `maxAgeRating` | integer | no |  | Common Sense Media only: keep reviews with an age recommendation less than or equal to this value (0-18). |
| `goofCategories` | array | no | [] | IMDb only: keep goofs in these categories. Leave empty for all categories. |
| `connectionCategories` | array | no | [] | IMDb only: keep movie connections of these types. Leave empty for all types. |
| `parentsGuideCategories` | array | no | [] | IMDb only: keep parents guide items in these categories. Leave empty for all five. |
| `excludeSpoilers` | boolean | no | false | IMDb only: drop items flagged as spoilers by IMDb. |
| `minInterestScore` | integer | no |  | IMDb only: drop items with fewer 'interested' votes than this. Items without a vote count are kept. |

11 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "source": "imdb",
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
