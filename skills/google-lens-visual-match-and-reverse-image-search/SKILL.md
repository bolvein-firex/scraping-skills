---
name: google-lens-visual-match-and-reverse-image-search
description: "Search Google Lens with image URLs or key-value store images and get visual matches, exact matches, product offers, detected entities, related searches and OCR text with page links, thumbnails, dimensions and prices. Output fields: inputImageUrl, title, price, rating, reviewCount and more, as JSON rows. Use it for requests like \"Google lens visual match\", or a CSV/JSON export of public Google data."
---

# Google Lens Visual Match and Reverse Image Search

Search Google Lens with image URLs or key-value store images and get visual matches, exact matches, product offers, detected entities, related searches and OCR text with page links, thumbnails, dimensions and prices.

- Actor: https://apify.com/xyrelith-data/google-lens-scraper (ID `xyrelith-data~google-lens-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-lens-visual-match-and-reverse-image-search/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google lens visual match
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `matchType`: Match Type
- `inputImageUrl`: Input Image Url
- `title`: Title
- `source`: Source
- `domain`: Domain
- `pageUrl`: Page Url
- `price`: Price
- `currency`: Currency
- `rating`: Rating
- `reviewCount`: Review Count
- `inStock`: In Stock
- `date`: Date
- `imageUrlOriginal`: Image Url Original
- `thumbnailUrl`: Thumbnail Url

All 22 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | all | All returns visual matches with product offers, Google's AI description and follow-up searches. Visual matches returns similar pages and images. |
| `imageUrls` | array | no |  | Public direct image URLs (JPEG, PNG, WebP, GIF, AVIF). A web page URL is not an image URL. Add one or more images in the order you want them searched. |
| `imageKeys` | array | no |  | Optional. Keys in this run's key-value store that hold image files. Use this instead of image URLs when the pictures are already in Apify storage. |
| `country` | string | no | US | Country whose Google market is used for results, prices and the shopping offers. |
| `language` | string | no | en | Interface and result language. Match coverage can differ between languages; English returns the widest coverage. |
| `maxItems` | integer | no | 100 | Maximum match rows saved for each image. One Lens lookup returns up to about 60 visual matches and up to 400 exact matches, so larger values do not create more source results. |
| `includeOcr` | boolean | no | false | Also read text from each image with Google Lens OCR. The text, language and paragraph boxes are added to the image summary. Adds about one second per image. |
| `rehostImages` | boolean | no | true | Check each full-size match image and copy images whose host blocks hotlinking into this run's key-value store, returning a public URL and keeping the source URL in… |

Example (`references/example-input.json`):

```json
{
  "imageUrls": [
    "https://images.unsplash.com/photo-1502602898657-3e91760cbb34?w=640"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-lens-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-lens-scraper/runs" \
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
