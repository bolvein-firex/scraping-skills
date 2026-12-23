---
name: google-translate-bulk-text-dataset-and-language-detection
description: "Translate text lists or fields in any Apify dataset into up to 249 languages, with automatic language detection, confidence, alternatives, transliteration and HTML/Markdown preservation. No API key required. Output fields: sourceText, sourceLanguage, targetLanguage, translatedText, detectionConfidence and more, as JSON rows. Use it for requests like \"Google translate bulk\", or a CSV/JSON export of public Google data."
---

# Google Translate Bulk: Text, Dataset & Language Detection

Translate text lists or fields in any Apify dataset into up to 249 languages, with automatic language detection, confidence, alternatives, transliteration and HTML/Markdown preservation. No API key required.

- Actor: https://apify.com/xyrelith-data/google-translate-bulk (ID `xyrelith-data~google-translate-bulk`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-translate-bulk-text-dataset-and-language-detection/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Translate public drug research in batches](https://www.youtube.com/shorts/butstUaTw4I)

## When to use

Use this skill when the user wants:

- Google translate bulk
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `sourceText`: Source Text
- `sourceLanguage`: Source Language
- `targetLanguage`: Target Language
- `translatedText`: Translated Text
- `detectionConfidence`: Detection Confidence

All 16 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | translateTexts | Pick what the actor should do. Translate text lists, translate fields in an existing Apify dataset, or detect languages only. Each mode reads its own input block below. |
| `texts` | array | no | ["Hello world"] | One string per item. Each text is translated into every selected target language. The default prefill translates one short text into German. |
| `textsText` | string | no |  | Optional textarea alternative to `texts`. Each non-empty line is treated as one text and appended after the `texts` array. |
| `datasetIds` | array | no | [] | Pick one or more Apify datasets. The actor needs access to the selected datasets, which can come from other actor runs or any dataset you can access. |
| `sourceFields` | array | no | [] | Field names to translate, e.g. `title`, `text`, `author.bio` or `comments.0`. Dot paths and list indexes are supported. Only string values are translated; other values are skipped. |
| `idField` | string | no |  | Optional field name whose value is copied to `itemId` on each output row, so you can join translations back to your own records. Empty uses the item index. |
| `outputMode` | string | no | newRows | `newRows` returns one row per dataset item, field and target language. `enrichOriginal` returns the original row with `translations` and `detectedLanguages` added, keeping every… |
| `includeSourceItem` | boolean | no | false | When on and outputMode=newRows, each output row carries `sourceItem` with the full original dataset item for easy joins. |
| `targetLanguages` | array | no | ["de"] | One or more languages to translate into. All 249 languages exposed by Google Translate are listed; the prefill uses German. |
| `sourceLanguage` | string | no | auto | `auto` detects each text separately. Set a language when you know it, especially for very short texts where detection can be ambiguous. |
| `translationEngine` | string | no | auto | `auto` uses the detailed Google endpoint for small jobs (confidence, alternatives, transliteration) and a batched endpoint for large jobs. `detailed` forces the detailed path. |
| `detailedPairLimit` | integer | no | 400 | In auto mode, the maximum number of text × target pairs that use the detailed endpoint. Larger jobs use batched translations; set engine=detailed to force details for every pair. |
| `includeAlternatives` | boolean | no | true | Add up to a few alternative translations for short texts (for example “Hello world” → “Hello the world”). Alternatives are only meaningful for short phrases. |
| `includeTransliteration` | boolean | no | true | Add romanized target and source text where Google provides it (for example Chinese → English). Empty for language pairs that do not need it. |

8 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-translate-bulk/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-translate-bulk/runs" \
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
