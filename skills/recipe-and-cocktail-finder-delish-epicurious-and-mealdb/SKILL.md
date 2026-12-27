---
name: recipe-and-cocktail-finder-delish-epicurious-and-mealdb
description: "Extract recipes, cocktails, nutrition and articles from Delish, Epicurious, King Arthur Baking, Sprouts, TheMealDB, TheCocktailDB, DummyJSON, Wikibooks and food blogs. Search, browse categories, look up IDs or paste URLs; no login. Output fields: source, name, ratingValue, totalTimeMinutes, recipeYield and more, as JSON rows. Use it for requests like \"Recipe & cocktail\", or a CSV/JSON export of public Recipe data."
---

# Recipe & Cocktail Finder: Delish, Epicurious & MealDB

Extract recipes, cocktails, nutrition and articles from Delish, Epicurious, King Arthur Baking, Sprouts, TheMealDB, TheCocktailDB, DummyJSON, Wikibooks and food blogs. Search, browse categories, look up IDs or paste URLs; no login.

- Actor: https://apify.com/vexaloom-labs/multi-site-recipe-and-nutrition-data-extractor (ID `vexaloom-labs~multi-site-recipe-and-nutrition-data-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/recipe-and-cocktail-finder-delish-epicurious-and-mealdb/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Recipe & cocktail
- a repeatable export of public Recipe data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `name`: Name
- `ratingValue`: Rating Value
- `totalTimeMinutes`: Total Time Minutes
- `recipeYield`: Recipe Yield
- `url`: Url

All 7 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to find recipes. Search by keyword works across supported sites/databases; byUrls reads links you already have. |
| `searchQuery` | string | no | banana bread | What to search for, e.g. `banana bread`, `vegan dinner`, or `chicken curry`. Also used for recipe-name search on database sources. |
| `site` | string | no | all | One active supported site or recipe database, or `all` to search every active source. The database sources TheMealDB and TheCocktailDB also power byCategory, byArea, byIngredient… |
| `recipeUrls` | array | no | ["`https://www.epicurious.com/recipes/food/views/banana-bread"]` | Direct recipe/content-page URLs. Supported hosts are routed to their dedicated parser; any other food blog or recipe site with schema.org/Recipe JSON-LD or WordPress recipe markup… |
| `listingUrls` | array | no | [] | Category, tag or search-result pages. The actor extracts recipe links and follows page 2, 3, ... where the site exposes a page parameter. |
| `sitemapUrls` | array | no | [] | Sitemap.xml URLs. The actor walks sitemap indexes and keeps recipe-looking URLs. |
| `recipeIds` | array | no | [] | IDs for the selected database source: TheMealDB meal IDs (e.g. 52772), TheCocktailDB drink IDs (e.g. 11007), DummyJSON recipe IDs (e.g. 1) or Wikibooks page IDs/titles. |
| `category` | string | no |  | Source-specific category or tag. In byCategory mode this browses that category (TheMealDB/TheCocktailDB/DummyJSON/Wikibooks); in search modes it filters or narrows results. |
| `categoryText` | string | no |  | Any category or tag name not listed in the dropdown — e.g. a Sprouts category such as `Recipes` or any DummyJSON tag such as `Pesto pasta`. Overrides `category` when set. |
| `area` | string | no |  | TheMealDB cuisine/area to browse, e.g. `Italian`, `Mexican`, `Thai`. |
| `ingredient` | string | no |  | Ingredient name to browse, e.g. `chicken` (TheMealDB) or `vodka` (TheCocktailDB). |
| `alcoholic` | string | no | Alcoholic | TheCocktailDB alcoholic classification. |
| `cuisine` | string | no |  | Keep recipes matching this cuisine, e.g. `italian`, `mexican`, `thai`. |
| `dietary` | array | no | [] | Keep recipes matching every selected dietary tag (e.g. vegan, gluten-free). |

16 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "byUrls",
  "site": "epicurious",
  "fetchDetails": false,
  "maxItems": 1,
  "maxPages": 1,
  "maxTotalTimeMinutes": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxTotalTimeMinutes` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~multi-site-recipe-and-nutrition-data-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~multi-site-recipe-and-nutrition-data-extractor/runs" \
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
