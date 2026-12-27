---
name: goodreads-book-author-and-listopia-list-scraper
description: "Scrape books, authors, series, reviews and lists from Goodreads, Hardcover and Open Library, plus GradeSaver study guides. Get ratings, genres, moods, editions, quotes, reading order, synopses and covers. Output fields: title, primaryAuthor, averageRating, ratingsCount, publishedYear and more, as JSON rows. Use it for requests like \"Goodreads, hardcover\", or a CSV/JSON export of public Goodreads data."
---

# Goodreads, Hardcover & Open Library Book and Author Data

Scrape books, authors, series, reviews and lists from Goodreads, Hardcover and Open Library, plus GradeSaver study guides. Get ratings, genres, moods, editions, quotes, reading order, synopses and covers.

- Actor: https://apify.com/dataspryva/goodreads-book-author-and-listopia-list-scraper (ID `dataspryva~goodreads-book-author-and-listopia-list-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/goodreads-book-author-and-listopia-list-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Goodreads books already fit your launch sheet](https://www.youtube.com/shorts/e5x8QW7iaI4)

## When to use

Use this skill when the user wants:

- Goodreads, hardcover
- a repeatable export of public Goodreads data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `primaryAuthor`: Author
- `averageRating`: Rating
- `ratingsCount`: # Ratings
- `publishedYear`: Year
- `url`: URL
- `source`: Source

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | auto | What to scrape. `auto` runs every non-empty input for the selected source. Source-specific modes are labelled in the option titles. |
| `source` | string | no | auto | Which site to scrape. `auto` detects Hardcover, GradeSaver or Open Library links in your URLs and otherwise uses Goodreads. All sources are public and cookieless. |
| `bookUrls` | array | no | [] | Book, guide, work, or ISBN inputs. Goodreads: book URLs/IDs/ISBNs; Hardcover: book URLs/slugs; GradeSaver: guide URLs/slugs; Open Library: work/edition URLs, IDs, or ISBNs. |
| `searchQueries` | array | no | [] | Titles, authors, or keywords to search for on the selected source. (mode=search, searchGuides, auto) |
| `isbns` | array | no | [] | ISBN-10 or ISBN-13 values. Hyphens and spaces are accepted. Works for Goodreads and Open Library. (mode=isbns, auto) |
| `authorUrls` | array | no | [] | Author URLs or IDs. Goodreads author URLs/IDs; Hardcover author URLs/slugs; Open Library author URLs/IDs. (mode=authors, byAuthor) |
| `authorName` | string | no |  | Author name, URL, or slug for Hardcover modes `byAuthor` and `authorProfile` (e.g. `Rebecca Yarros` or `https://hardcover.app/authors/rebecca-yarros`). |
| `seriesUrls` | array | no | [] | Goodreads series URLs or bare series IDs. (mode=series, auto). For Hardcover use `seriesName`. |
| `seriesName` | string | no |  | Exact series name for Hardcover `bySeries` (e.g. `The Empyrean`). Combine with `sortBy: seriesOrder` for reading order. |
| `listUrls` | array | no | [] | Listopia /list/show/ URLs or bare list IDs. (mode=lists, auto) |
| `shelfNames` | array | no | [] | Popular shelf names such as mystery, fantasy, or historical-fiction. (mode=shelves, auto) |
| `genreNames` | array | no | [] | Goodreads genre slugs such as fantasy, romance, or science-fiction. (mode=genres, auto). For other sources use `genre`. |
| `genre` | string | no |  | Genre to browse for Hardcover `byGenre` or to narrow search results. (Goodreads uses `genreNames`.) |
| `mood` | string | no |  | Reader-tagged mood to browse for Hardcover `byMood` or to filter results. 14 shared moods. |

34 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "isbns",
  "bookUrls": [
    "https://www.goodreads.com/book/show/4671.The_Great_Gatsby"
  ],
  "isbns": [
    "9780743273565"
  ],
  "maxItems": 25,
  "maxReviewsPerBook": 3,
  "maxEditionsPerBook": 3,
  "quoteTags": [
    "love"
  ],
  "maxQuotesPerSource": 3,
  "maxSimilarPerBook": 5,
  "maxListsPerBook": 5
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~goodreads-book-author-and-listopia-list-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~goodreads-book-author-and-listopia-list-scraper/runs" \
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
