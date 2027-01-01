---
name: meta-ai-answer-source-and-brand-share-of-voice-tracker
description: "Ask Meta AI logged-out prompts and capture the full answer, cited sources, shopping and Marketplace cards, place picks, brand mentions and share of voice across prompts and locales. Output fields: prompt, locale, status, answerWordCount, citedDomains and more, as JSON rows. Use it for requests like \"Meta AI answer, source\", or a CSV/JSON export of public Meta data."
---

# Meta AI Answer, Source & Brand Share-of-Voice Tracker

Ask Meta AI logged-out prompts and capture the full answer, cited sources, shopping and Marketplace cards, place picks, brand mentions and share of voice across prompts and locales.

- Actor: https://apify.com/crawlyth-forge/meta-ai-brand-visibility (ID `crawlyth-forge~meta-ai-brand-visibility`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/meta-ai-answer-source-and-brand-share-of-voice-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Meta AI answer, source
- a repeatable export of public Meta data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `prompt`: Prompt
- `locale`: Locale
- `status`: Status
- `answerWordCount`: Answer Word Count
- `citedDomains`: Cited Domains
- `sourceCount`: Source Count

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | prompts | `prompts` asks each prompt in your list. `brand` builds prompts from your brand, category and competitors with the templates you provide. |
| `prompts` | array | no |  | Questions to ask Meta AI. Each prompt runs in a fresh chat. Meta AI declines many `best ` shopping prompts, so question-style prompts get answers more reliably. |
| `brand` | string | no |  | Brand to track in brand mode, for example `Brooks`. The brand is added to the tracked brands automatically. |
| `category` | string | no |  | Product or service category used to render the brand prompt templates, for example `running shoes`. |
| `competitors` | array | no | [] | Competitor names to track and to use in the `{competitor}` prompt template. `Name \| domain.com` is also accepted. |
| `trackedBrands` | array | no | [] | Brand names such as `Brooks` or domains such as `brooksrunning.com`. `Name \| domain.com` is also accepted. |
| `promptTemplates` | array | no | [] | Templates rendered with `{brand}`, `{category}` and `{competitor}`. Leave empty for the built-in question-style templates. |
| `locale` | string | no | en_US | Meta AI interface locale. It changes the interface language and the regional source mix; in prompt-locale matrices use `locales`. |
| `locales` | array | no | [] | Run every prompt once per locale in this list. When empty, the single `locale` is used. Each item is a Meta AI locale code such as `en_US`, `es_ES` or `ja_JP`. |
| `maxItems` | integer | no | 5 | Hard cap on prompt-locale answer rows. The optional summary row is extra. |
| `runLabel` | string | no |  | Optional label written to every row so repeated runs can be compared over time, for example `2026-11-28 baseline`. |
| `retryBlockedPrompts` | boolean | no | true | Meta AI declines some shopping prompts with a security-policy message. When on, the actor retries once with the same request phrased as a question and records the prompt actually… |
| `includeSummary` | boolean | no | true | Emit one aggregate row with status counts, top cited domains and brand share of voice across all answers. |
| `includeRawConversation` | boolean | no | false | Add the raw GraphQL conversation payload to each row for debugging or custom parsing. It makes rows much larger. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "prompts": [
    "Which running shoes work best for flat feet?"
  ],
  "trackedBrands": [
    "Brooks | brooksrunning.com"
  ],
  "maxItems": 25,
  "retries": 0
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~meta-ai-brand-visibility/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~meta-ai-brand-visibility/runs" \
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
