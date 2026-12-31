---
name: google-ai-mode-answer-and-citation-scraper
description: "Run prompts through Google AI Mode (udm=50) in any country and language and export each answer as text and markdown with its cited sources, inline citation groups, product and place cards, follow-up questions and brand or domain visibility scores. Output fields: prompt, countryCode, languageCode, answerText, citations and more, as JSON rows. Use it for requests like \"Google AI mode answer scraper\", or a CSV/JSON export of public Google data."
---

# Google AI Mode Answer & Citation Scraper

Run prompts through Google AI Mode (udm=50) in any country and language and export each answer as text and markdown with its cited sources, inline citation groups, product and place cards, follow-up questions and brand or domain visibility scores.

- Actor: https://apify.com/xyrelith-data/google-ai-mode-scraper (ID `xyrelith-data~google-ai-mode-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-ai-mode-answer-and-citation-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google AI mode answer scraper
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `prompt`: Prompt
- `countryCode`: Country
- `languageCode`: Language
- `answerText`: Answer
- `citations`: Citations
- `citationGroups`: Citation groups
- `products`: Product cards
- `followUpQuestions`: Follow-ups

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `prompts` | array | yes |  | Questions or search prompts to ask Google AI Mode. Each prompt is asked once per selected country. |
| `countries` | array | no | ["us"] | Countries whose Google market (gl) the answers should reflect. Select one or more; each prompt is asked once per country. |
| `languageCode` | string | no | en | Language of the Google interface and of the AI Mode answer (hl). Pick the language your prompts are written in. |
| `brands` | array | no | [] | Optional brand names. For each one the actor reports whether the AI Mode answer mentions it, how many times, where it first appears and whether it is cited as a source. |
| `domains` | array | no | [] | Optional website domains (for example example.com). For each one the actor reports whether the answer mentions it and whether it appears among the cited sources. |
| `includeProductCards` | boolean | no | true | Extract the product cards Google shows inside the answer (name, price, merchant, rating, review count and key specs). |
| `includePlaceCards` | boolean | no | true | Extract local place cards when Google shows them in the answer. |
| `includeFollowUpQuestions` | boolean | no | true | Extract the follow-up questions Google suggests below the answer. |
| `includeMarkdown` | boolean | no | true | Also save the answer as markdown, keeping headings, lists, tables and inline citation markers. |
| `maxItems` | integer | no | 100 | Stop after this many answers. Each prompt and country pair produces one answer. |

Example (`references/example-input.json`):

```json
{
  "prompts": [
    "best running shoes for flat feet"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-ai-mode-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-ai-mode-scraper/runs" \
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
