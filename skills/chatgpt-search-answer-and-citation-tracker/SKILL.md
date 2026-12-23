---
name: chatgpt-search-answer-and-citation-tracker
description: "Ask ChatGPT prompts with live web search and get the answer, every cited source, claim-level citations, product cards, entities, brand mentions with sentiment, follow-ups and honest per-prompt statuses. Output fields: prompt, status, answerText, webSearchTriggered, citedDomains and more, as JSON rows. Use it for requests like \"ChatGPT search answer\", or a CSV/JSON export of public ChatGPT data."
---

# ChatGPT Search Answer & Citation Tracker

Ask ChatGPT prompts with live web search and get the answer, every cited source, claim-level citations, product cards, entities, brand mentions with sentiment, follow-ups and honest per-prompt statuses.

- Actor: https://apify.com/xyrelith-data/chatgpt-search-scraper (ID `xyrelith-data~chatgpt-search-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/chatgpt-search-answer-and-citation-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Keep cited security research in one sheet](https://www.youtube.com/shorts/iaan2PmjlVg)

## When to use

Use this skill when the user wants:

- ChatGPT search answer
- a repeatable export of public ChatGPT data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `prompt`: Prompt
- `status`: Status
- `answerText`: Answer Text
- `webSearchTriggered`: Web Search Triggered
- `citedDomains`: Cited Domains

All 6 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `prompts` | array | yes |  | The questions to ask ChatGPT. Each prompt is one fresh chat in answers mode, or one turn in conversation mode. |
| `mode` | string | no | answers | Ask each prompt in its own fresh chat, or keep all prompts in one conversation. |
| `followUpPrompt` | string | no |  | Optional follow-up asked in the same chat. In answers mode it is asked after every prompt; in conversation mode it is added as the last turn. |
| `maxItems` | integer | no | 3 | Maximum number of prompts (or conversation turns) to process. |
| `forceWebSearch` | boolean | no | true | Turn ChatGPT's web search on for every prompt. The row still reports whether a search actually ran. |
| `trackBrands` | array | no |  | Brand names or domains (for example HubSpot or salesforce.com). Each row reports whether each one is mentioned, how early, whether its site is cited, and a simple sentiment. |
| `language` | string | no | auto | Ask ChatGPT to answer in this language. The exact prompt sent is recorded in promptSent. |
| `marketHint` | string | no |  | Optional country or region to ask ChatGPT to use for local sources and prices (for example Germany or India). Recorded in promptSent. |
| `includeSearchResults` | boolean | no | true | Include the pages ChatGPT read, not only the pages it cited. |
| `stripUtm` | boolean | no | true | Remove utm_source=chatgpt.com from source URLs. |
| `responseTimeoutSecs` | integer | no | 120 | How long to wait for each answer before marking the row TIMEOUT. |
| `retries` | integer | no | 1 | How many times to retry a prompt that times out or returns no answer. |
| `proxyConfiguration` | object | no |  | Optional. The actor works without a proxy; provide one only if you want to route the browser yourself. |

Example (`references/example-input.json`):

```json
{
  "prompts": [
    "best running shoes for marathon training"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~chatgpt-search-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~chatgpt-search-scraper/runs" \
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
