---
name: designer-portfolio-finder-99designs-behance-and-dribbble
description: "Find freelance designers on 99designs, DesignCrowd, Behance, Dribbble, Designhill and Carbonmade by keyword, category, country or profile. Get portfolio stats, ratings, contest records, followers, skills and availability. Output fields: source, name, rating, reviewRating, reviewCount and more, as JSON rows. Use it for requests like \"Designer portfolio\", or a CSV/JSON export of public 99designs data."
---

# Designer Portfolio Finder: 99designs, Behance & Dribbble

Find freelance designers on 99designs, DesignCrowd, Behance, Dribbble, Designhill and Carbonmade by keyword, category, country or profile. Get portfolio stats, ratings, contest records, followers, skills and availability.

- Actor: https://apify.com/xyrelith-data/99designs-designer-portfolio-and-stats-finder (ID `xyrelith-data~99designs-designer-portfolio-and-stats-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/designer-portfolio-finder-99designs-behance-and-dribbble/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Designer portfolio
- a repeatable export of public 99designs data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `displayName`: Display Name
- `username`: Username
- `level`: Level
- `country`: Country
- `rating`: Rating
- `reviewRating`: Review Rating
- `reviewCount`: Review Count
- `followersCount`: Followers Count
- `projectsCompleted`: Projects Completed
- `contestsWon`: Contests Won
- `earningsUsd`: Earnings Usd
- `isAvailable`: Is Available
- `url`: Url

All 16 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | browse | Search designers (browse), open exact profiles (profiles), search projects or shots (projectSearch), read exact project URLs (projectByUrl), list trending work (trendingProjects)… |
| `source` | string | no | 99designs | Choose the design platform to scrape. Existing 99designs tasks keep working with the default. Use auto to route pasted profile or project URLs to their source. |
| `searchQuery` | string | no |  | Keyword for designer or project search (browse, projectSearch, trendingProjects). Legacy query and keyword keys are mapped in code. |
| `categories` | array | no | [] | Filter by design categories. Bare values are 99designs categories; prefixed values (designcrowd:, behance:, designhill:, carbonmade:) target the matching source. |
| `tools` | array | no | [] | Filter Behance projects by the software tools used. Leave empty for all tools. |
| `tag` | string | no |  | Dribbble tag slug used by mode=byCategory on Dribbble, such as branding or web-design. Legacy dribbbleTag is mapped in code. |
| `country` | string | no | Any | Keep designers from this country. Any leaves the country filter off. |
| `designerLevels` | array | no | [] | Only include designers at these experience levels (mode=browse). Leave empty for all levels. |
| `languages` | array | no | [] | Only include designers who speak these languages (mode=browse). Leave empty for all languages. |
| `industries` | array | no | [] | Only include designers with portfolio work in these industries (mode=browse). Leave empty for every industry. |
| `certifications` | array | no | [] | Only include designers who hold these 99designs certifications (mode=browse). Leave empty for all certifications. |
| `profileUrls` | array | no | [] | Designer profile URLs, usernames, slugs or numeric IDs (mode=profiles). Legacy usernames keys are mapped in code. |
| `projectUrls` | array | no | [] | Behance gallery or Dribbble shot URLs (mode=projectByUrl). Legacy urls keys are mapped in code. |
| `sortBy` | string | no | default | Order results on sources that expose a sort parameter. Prefixed values target DesignCrowd, Behance and Designhill; legacy sortBy and behanceSort values are mapped in code. |

8 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "logo",
  "maxItems": 25,
  "mode": "browse"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~99designs-designer-portfolio-and-stats-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~99designs-designer-portfolio-and-stats-finder/runs" \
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
