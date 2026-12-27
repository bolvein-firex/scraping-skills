---
name: udemy-course-catalog-and-instructor-finder
description: "Scrape Udemy courses by keyword, category, topic, URL, or instructor. Get prices, discounts, ratings, subscribers, curriculum, outcomes, captions, badges, and instructor profiles. Output fields: title, primaryInstructor, avgRating, price, discountPrice and more, as JSON rows. Use it for requests like \"Udemy course catalog\", or a CSV/JSON export of public Udemy data."
---

# Udemy Course Catalog & Instructor Finder

Scrape Udemy courses by keyword, category, topic, URL, or instructor. Get prices, discounts, ratings, subscribers, curriculum, outcomes, captions, badges, and instructor profiles.

- Actor: https://apify.com/xyrelith-data/udemy-course-catalog-and-rating-finder (ID `xyrelith-data~udemy-course-catalog-and-rating-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/udemy-course-catalog-and-instructor-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Udemy course catalog
- a repeatable export of public Udemy data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `primaryInstructor`: Primary Instructor
- `avgRating`: Avg Rating
- `numSubscribers`: Num Subscribers
- `price`: Price
- `discountPrice`: Discount Price
- `level`: Level
- `contentLengthMin`: Content Length Min
- `url`: Url

All 10 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect from Udemy. |
| `searchQueries` | array | no | ["python"] | Keywords to search for (mode=search). Add several queries to widen coverage. |
| `category` | string | no | any | Top-level Udemy category to browse (mode=browse). Ignored when a subcategory is selected. |
| `subcategory` | string | no | any | Narrower subcategory to browse (mode=browse). Takes precedence over the category. |
| `topics` | array | no | [] | Topic slugs or URLs to browse, e.g. `python` or `https://www.udemy.com/topic/excel/` (mode=browse). |
| `browseUrls` | array | no | [] | Category, subcategory, or topic URLs to browse and merge (mode=browse). |
| `courseUrls` | array | no | ["complete-python-bootcamp"] | Course URLs, slugs, or numeric IDs (mode=byCourseUrls), e.g. `complete-python-bootcamp`. |
| `instructorIds` | array | no | [] | Instructor usernames, profile URLs, or numeric IDs (mode=byInstructors). |
| `level` | string | no | any | Only return courses at this difficulty level (search and browse). |
| `price` | string | no | any | Only return free or paid courses (search and browse). |
| `language` | string | no | any | Only return courses taught in this language (search and browse). |
| `minAverageRating` | number | no |  | Only return courses rated at or above this value, e.g. 4.5 (search and browse). |
| `videoLength` | string | no | any | Only return courses in this total video-length band (search and browse). |
| `mustHaveQuiz` | boolean | no | false | Only return courses that include quizzes (search and browse). |

10 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "byCourseUrls",
  "maxItems": 25,
  "includeCurriculum": false,
  "includeInstructorProfile": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~udemy-course-catalog-and-rating-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~udemy-course-catalog-and-rating-finder/runs" \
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
