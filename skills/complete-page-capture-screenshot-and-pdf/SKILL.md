---
name: complete-page-capture-screenshot-and-pdf
description: "Capture complete full-page screenshots or PDFs of any URL list. Scrolls lazy content, waits for images and fonts, removes fixed headers and consent overlays, emulates real devices, and reports blocks and truncation instead of returning a broken image. Output fields: startUrl, url, pageTitle, status, httpStatus and more, as JSON rows. Use it for requests like \"Complete page capture\", or a CSV/JSON export of public Complete data."
---

# Complete Page Capture - Screenshot & PDF

Capture complete full-page screenshots or PDFs of any URL list. Scrolls lazy content, waits for images and fonts, removes fixed headers and consent overlays, emulates real devices, and reports blocks and truncation instead of returning a broken image.

- Actor: https://apify.com/nimbryxo-studio/full-page-website-screenshot-and-pdf-capture (ID `nimbryxo-studio~full-page-website-screenshot-and-pdf-capture`)
- n8n workflow for the same Actor: https://github.com/bolvein-firex/scraping-n8n-workflows/blob/main/docs/complete-page-capture-screenshot-and-pdf.md
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Complete page capture
- a repeatable export of public Complete data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `startUrl`: Input URL
- `url`: Final URL
- `pageTitle`: Page title
- `status`: Status
- `httpStatus`: HTTP
- `blocked`: Blocked
- `format`: Format
- `imageWidth`: Width
- `imageHeight`: Height
- `fileSizeBytes`: Bytes
- `screenshotUrl`: Screenshot
- `timestamp`: Timestamp

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `urls` | array | yes |  | Web pages to capture. Each item can be a URL object or a plain URL string. Bare domains such as example.com are accepted and use https. |
| `format` | string | no | png | PNG is lossless, JPEG and WebP are smaller, PDF produces a printable document. WebP conversion uses Pillow after the browser capture. |
| `quality` | integer | no | 85 | Quality for JPEG and WebP output (1-100). Ignored for PNG and PDF. |
| `fullPage` | boolean | no | true | Capture the full scrollable page. Turn off to capture only the visible viewport. A selector overrides this option. |
| `selector` | string | no |  | Optional CSS selector. When set, captures only that element and ignores fullPage. Example: main, #pricing, article. |
| `device` | string | no | custom | Device preset. Custom uses the viewport width, height and scale factor below. Presets emulate a real mobile or desktop browser. |
| `viewportWidth` | integer | no | 1280 | Browser viewport width in pixels when Device is Custom. |
| `viewportHeight` | integer | no | 1080 | Browser viewport height in pixels when Device is Custom. |
| `deviceScaleFactor` | integer | no | 1 | Pixel density for Device=Custom: 1 is standard, 2 is retina, 3 is high-DPI mobile. Device presets use their own scale factor. |
| `colorScheme` | string | no | no-preference | Request the site's light or dark theme through prefers-color-scheme where the site supports it. |
| `locale` | string | no | en-US | Locale used for navigator.language and localized pages. |
| `waitUntil` | string | no | load | Navigation readiness. DOM content loaded is the fastest reliable default; network idle can stall on analytics-heavy sites. |
| `waitForSelector` | string | no |  | Optional CSS selector to wait for before capture. Useful for single-page apps. Fails the URL if the element never becomes visible. |
| `waitForImages` | boolean | no | true | Wait up to 5 seconds for images to finish loading after scrolling. Incomplete images are reported in warnings. |

21 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "urls": [
    {
      "url": "https://www.apify.com/"
    }
  ],
  "waitUntil": "domcontentloaded",
  "waitForImages": false,
  "scrollToBottom": false,
  "delayAfterScrolling": 0,
  "waitUntilNetworkIdleAfterScrollTimeout": 1000,
  "maxRetries": 0
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~full-page-website-screenshot-and-pdf-capture/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~full-page-website-screenshot-and-pdf-capture/runs" \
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
