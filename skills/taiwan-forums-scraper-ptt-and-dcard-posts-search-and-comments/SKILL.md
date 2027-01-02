---
name: taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments
description: "Scrape Taiwan's PTT and Dcard forums: boards, keyword/author search, articles, posts, comments, pushes and profiles. Filter by board, date, author, IP, NSFW and pinned status. Output fields: platform, board, forumName, likeCount, commentCount and more, as JSON rows. Use it for requests like \"Taiwan forums scraper\", or a CSV/JSON export of public Taiwan data."
---

# Taiwan Forums Scraper: PTT & Dcard Posts, Search & Comments

Scrape Taiwan's PTT and Dcard forums: boards, keyword/author search, articles, posts, comments, pushes and profiles. Filter by board, date, author, IP, NSFW and pinned status.

- Actor: https://apify.com/xyrelith-data/taiwan-forums-ptt-dcard-scraper (ID `xyrelith-data~taiwan-forums-ptt-dcard-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Taiwan forums scraper
- a repeatable export of public Taiwan data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `platform`: Platform
- `board`: Board
- `forumName`: Forum Name
- `title`: Title
- `author`: Author
- `createdAt`: Created At
- `likeCount`: Like Count
- `commentCount`: Comment Count
- `url`: Url

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | pttBoard | What to collect. PTT modes read ptt.cc pages; Dcard modes read Dcard's public JSON API. Detail modes always return the full post and its comments. |
| `pttBoards` | array | no | ["Stock"] | Board names such as Stock, Gossiping, Tech_Job or Baseball, or full board URLs. Used by pttBoard and pttSearch. Board names are case-sensitive. |
| `pttSearchQueries` | array | no | ["台積電"] | One query per line, run inside each PTT board. Plain keywords match titles and bodies; PTT operators work too, for example author:Lime5566 or thread:[新聞]. |
| `pttPostUrls` | array | no | [] | Full ptt.cc article links, one per line (pttPost mode). Accepts www.ptt.cc and ptt.cc. |
| `dcardForums` | array | no | ["talk"] | Forum aliases such as talk, mood, relationship, 3c, stock or food, forum names such as 心情, or forum URLs, used by dcardForum. dcardFeed always reads the all-forum feed. |
| `dcardFeedSort` | string | no | popular | Popular (熱門) or latest (最新) for dcardFeed and dcardForum. |
| `dcardSearchQueries` | array | no | ["台積電"] | Keywords for Dcard post search, one per line (dcardSearch mode). Traditional Chinese keywords match best. |
| `dcardPostUrls` | array | no | [] | Dcard thread links such as `https://www.dcard.tw/f/talk/p/262559678` or numeric post IDs, one per line (dcardPost mode). |
| `dcardForumQuery` | string | no |  | Keep only Dcard forums whose alias, name or description contains this text (dcardForums mode). Leave empty for all forums. |
| `includeContent` | boolean | no | false | List, feed and search modes only look at summary rows by default. Turn this on to open each post and add its full text, media and complete engagement data. |
| `includeComments` | boolean | no | false | Add every PTT push (推/噓/→) or Dcard comment floor. For list, feed and search modes this opens each post. Detail modes always include the full comment set. |
| `commentSort` | string | no | chronological | Chronological floor order (B1, B2, ...) or Dcard's popular order. Dcard returns only its top comments in popular order (usually 3); PTT pushes always stay in floor order. |
| `maxCommentsPerPost` | integer | no | 100 | Upper bound on comments attached to one post. 0 means all (capped at 1000). PTT pushes are ordered by floor; Dcard comments follow the order selected above. |
| `dateFrom` | string | no |  | Keep posts created on or after this date. Accepts YYYY-MM-DD, a full ISO timestamp, or a relative window such as 24h, 7d or 4w. Leave empty for no lower bound. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "maxPages": 1,
  "mode": "pttBoard",
  "maxCommentsPerPost": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~taiwan-forums-ptt-dcard-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~taiwan-forums-ptt-dcard-scraper/runs" \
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
