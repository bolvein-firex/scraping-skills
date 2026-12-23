---
name: decrypt-crypto-news-finder-by-category-and-keyword
description: "Search crypto and Web3 news from Decrypt, CryptoSlate, Cointelegraph, Bitcoin Magazine and more by keyword, category, tag, coin or author. Get full text, authors, images, dates, coins and CryptoSlate's live coin table. Output fields: title, authors, category, publishedAt, readingTimeMinutes and more, as JSON rows. Use it for requests like \"Crypto news\", or a CSV/JSON export of public Crypto data."
---

# Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets

Search crypto and Web3 news from Decrypt, CryptoSlate, Cointelegraph, Bitcoin Magazine and more by keyword, category, tag, coin or author. Get full text, authors, images, dates, coins and CryptoSlate's live coin table.

- Actor: https://apify.com/dataspryva/decrypt-crypto-news-finder-by-category-and-keyword (ID `dataspryva~decrypt-crypto-news-finder-by-category-and-keyword`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/decrypt-crypto-news-finder-by-category-and-keyword/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Turn ticker news into a market brief](https://www.youtube.com/shorts/9wMkmbVIg3U)

## When to use

Use this skill when the user wants:

- Crypto news
- a repeatable export of public Crypto data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `authors`: Authors
- `category`: Category
- `publishedAt`: Published At
- `readingTimeMinutes`: Reading Time Minutes
- `wordCount`: Word Count
- `source`: Source
- `url`: Url

All 9 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch for the selected source. Decrypt supports all article modes; CryptoSlate adds coins and article URL lookup; RSS outlets support latest, search… |
| `source` | string | no |  | Outlet to read. Leave the default Auto to use Decrypt, or detect CryptoSlate automatically for legacy CryptoSlate modes/inputs; choose a source explicitly to force it. |
| `searchQuery` | string | no |  | Keyword or phrase matched against titles, excerpts and bodies (mode=search). E.g. bitcoin, ethereum, NFT. On non-Decrypt sources an empty query returns the latest articles. |
| `category` | string | no |  | One category or topic slug (mode=browseByCategory and as a filter in other modes). Decrypt uses its 47 validated categories; extra topic slugs (bitcoin, ethereum, altcoins… |
| `categories` | array | no | [] | Filter by several category or topic slugs at once. Applies to the selected source; unknown slugs for a source simply match nothing. |
| `tagSlugs` | array | no | [] | Filter by tag slugs, e.g. bitcoin, ethereum, regulation. Decrypt tags are native; WordPress outlets resolve tags natively and RSS feeds filter their current items. |
| `coinSlugs` | array | no | [] | Filter by coin slugs, names or ticker symbols, e.g. bitcoin, ethereum, SOL. Decrypt uses its native coin relation (and can return rows whose article omits coins); other sources… |
| `authorSlugs` | array | no | [] | Filter by author slugs, e.g. jose, waynej. Decrypt uses native author slugs (returned in each record); other outlets map bylines to slugs. |
| `articleIds` | array | no | [] | Article IDs or URLs (mode=byId or articleDetails). Accepts Decrypt IDs and localized URLs, or article URLs/slugs from the selected source. Legacy articleUrl is also accepted. |
| `locale` | string | no |  | Article language. Decrypt supports en, es, fr, ar and zh-hans; other sources publish English content (selecting another locale with a non-Decrypt source returns a clear message). |
| `dateRangeFrom` | string | no |  | Only articles published on or after this date (YYYY-MM-DD). Server-side on Decrypt and WordPress sources; filtered on the recent feed window for RSS-only outlets. |
| `dateRangeTo` | string | no |  | Only articles published on or before this date (YYYY-MM-DD). Server-side on Decrypt and WordPress sources; filtered on the recent feed window for RSS-only outlets. |
| `sortBy` | string | no | newest | Newest first, oldest first, or best match. Best match needs a search query (on RSS feeds it ranks by keyword occurrences); otherwise newest is used. |
| `includeContent` | boolean | no | true | Include full HTML and plain-text article bodies, word count and reading time. Turn off for a lighter dataset. Modes without a full body still return titles, summaries and metadata. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "source": "decrypt",
  "searchQuery": "bitcoin",
  "category": "news",
  "articleIds": [
    "375656"
  ],
  "locale": "en",
  "maxItems": 25,
  "proxyConfiguration": {
    "useApifyProxy": false
  },
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~decrypt-crypto-news-finder-by-category-and-keyword/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~decrypt-crypto-news-finder-by-category-and-keyword/runs" \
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
