---
name: google-books-storytel-and-libro-fm-book-and-audiobook-catalog
description: "Search books, ebooks, audiobooks and magazines across Google Books, Storytel, Libro.fm, Issuu, PressReader, Open Library, Gutenberg, Internet Archive, Standard Ebooks, LibriVox, Apple Books and OverDrive—prices, ratings, narrators, categories. Output fields: source, title, authors, averageRating, playStorePrice and more, as JSON rows. Use it for requests like \"Google books, storytel\", or a CSV/JSON export of public Google data."
---

# Google Books, Storytel & Libro.fm Book & Audiobook Catalog

Search books, ebooks, audiobooks and magazines across Google Books, Storytel, Libro.fm, Issuu, PressReader, Open Library, Gutenberg, Internet Archive, Standard Ebooks, LibriVox, Apple Books and OverDrive—prices, ratings, narrators, categories.

- Actor: https://apify.com/xyrelith-data/google-books-scraper (ID `xyrelith-data~google-books-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-books-storytel-and-libro-fm-book-and-audiobook-catalog/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google books, storytel
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `authors`: Authors
- `publishedDate`: Published Date
- `language`: Language
- `averageRating`: Average Rating
- `playStorePrice`: Play Store Price
- `googleBooksUrl`: Google Books Url

All 32 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: keyword search, category/trending browse, exact lookup by URL/ID/ISBN, author or subject scan, Play Books prices, or Ngram trends. |
| `source` | string | no | google | Which book catalog to query. Pick `auto` to detect the source from a pasted URL. |
| `searchQuery` | string | no | the lord of the rings | Keywords for `search` mode, or the query for `playStoreSearch`. Google Books operators such as `intitle:`, `inauthor:`, `subject:` and `isbn:` also work. |
| `urls` | array | no | [] | URLs or IDs for lookup modes: Google Books/Play URLs or volume IDs, Storytel/Libro.fm book URLs, Issuu document URLs or paths, PressReader publication URLs/cids, Open Library… |
| `isbns` | array | no | [] | ISBN-10 or ISBN-13 values, with or without hyphens. Exact ISBN lookup is available on Google Books and Open Library; other sources fall back to a keyword lookup. |
| `authorNames` | array | no | [] | Author names for `byAuthor` mode, e.g. `Frank Herbert`. |
| `subjects` | array | no | [] | Subject or category names for `bySubject` and category browse modes, e.g. `Science Fiction`. |
| `ngramPhrases` | array | no | [] | Words or phrases to compare in `ngrams` mode, e.g. `dune`, `foundation`. |
| `username` | string | no |  | Issuu publisher username or profile URL for `browseByUser` mode. |
| `searchBy` | string | no | all | Which Libro.fm field to search: all fields, titles, authors, narrators, series, keyword or genres. |
| `searchFor` | string | no | books | Search Storytel books, series, authors or narrators. |
| `genre` | string | no | any | Genre for `browseByCategory` mode on Libro.fm. |
| `storytelCategory` | string | no | Fiction | Category to browse on Storytel (`browseByCategory` mode). |
| `issuuCategory` | string | no | art-and-design | Industry category for Issuu (`browseByCategory` mode). |

28 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "includeFullDetails": false,
  "includePlayStoreDetails": false,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-books-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-books-scraper/runs" \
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
