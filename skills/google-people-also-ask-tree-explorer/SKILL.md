---
name: google-people-also-ask-tree-explorer
description: "Expand Google's People Also Ask box into a recursive question tree. Enter seed keywords and get every question, parent, depth, answer snippet and answering domain per level, plus a nested tree and per-seed clusters for SEO and content research. Output fields: seed, question, depth, parentQuestion, answerSourceDomain and more, as JSON rows. Use it for requests like \"Google people also ask tree explorer\", or a CSV/JSON export of public Google data."
---

# Google People Also Ask Tree Explorer

Expand Google's People Also Ask box into a recursive question tree. Enter seed keywords and get every question, parent, depth, answer snippet and answering domain per level, plus a nested tree and per-seed clusters for SEO and content research.

- Actor: https://apify.com/crawlyth-forge/google-paa-tree (ID `crawlyth-forge~google-paa-tree`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-people-also-ask-tree-explorer/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google people also ask tree explorer
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `seed`: Seed
- `question`: Question
- `depth`: Depth
- `parentQuestion`: Parent Question
- `answerSourceDomain`: Answer Source Domain

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `seedKeywords` | array | yes |  | Topics or questions to start each tree from, e.g. "what is seo", "best crm for small business". One tree is built per seed. |
| `country` | string | no | us | Market to search from. People Also Ask questions and answers vary by country. |
| `language` | string | no | en | Interface and result language. Match the language of your seed keywords for the richest boxes. |
| `device` | string | no | desktop | Desktop and mobile can show different questions and orderings. Pick the one your audience uses. |
| `depth` | integer | no | 2 | How many question layers to expand below each seed. 1 keeps only the first People Also Ask questions; 4 follows the tree four levels deep. |
| `maxQuestionsPerSeed` | integer | no | 30 | Stop expanding a seed after this many unique questions. Keeps large or ambiguous topics from running away. |
| `includeAnswers` | boolean | no | true | Add the best available answer snippet, source title, source URL and domain for every question. Uses the same search request, so it does not add cost. |
| `includeRelatedSearches` | boolean | no | true | Add Google's related searches to each seed's tree record. Uses the same search request. |

Example (`references/example-input.json`):

```json
{
  "seedKeywords": [
    "what is seo"
  ],
  "depth": 1,
  "maxQuestionsPerSeed": 2,
  "includeRelatedSearches": false
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-paa-tree/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-paa-tree/runs" \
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
