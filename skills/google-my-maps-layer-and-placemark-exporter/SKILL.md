---
name: google-my-maps-layer-and-placemark-exporter
description: "Export any public Google My Maps map without a login: layer list, placemark names and descriptions, points, routes, polygons, full coordinates, centroids, icons and colours, custom fields, embedded media and Google Maps links. Optional GeoJSON and KML files. Output fields: status, mapTitle, name, layer, coordinateCount and more, as JSON rows. Use it for requests like \"Google my Maps layer\", or a CSV/JSON export of public Google Maps data."
---

# Google My Maps Layer & Placemark Exporter

Export any public Google My Maps map without a login: layer list, placemark names and descriptions, points, routes, polygons, full coordinates, centroids, icons and colours, custom fields, embedded media and Google Maps links. Optional GeoJSON and KML files.

- Actor: https://apify.com/crawlyth-forge/google-my-maps-exporter (ID `crawlyth-forge~google-my-maps-exporter`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-my-maps-layer-and-placemark-exporter/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google my Maps layer
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `status`: Status
- `mapTitle`: Map Title
- `name`: Name
- `layer`: Layer
- `geometryType`: Geometry Type
- `coordinateCount`: Coordinate Count
- `googleMapsUrl`: Google Maps Url

All 20 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mapUrls` | array | yes | ["1DpJu2DbYssvxH0XsK6f6iXV6BN4"] | Viewer, edit or embed URLs from a map shared with "Anyone with the link", or the bare mid value. Share URLs with mid=, Drive open?id= links and old msid values are accepted. |
| `maxItems` | integer | no | 10000 | Hard cap on rows written to the dataset, including one map summary row per map. The run stops fetching new maps when it is reached. |
| `includeMapRecords` | boolean | no | true | Write one summary row per map (title, description, layer list, placemark and geometry counts) before its placemark rows. Turn off for placemark-only datasets. |
| `includeGeoJson` | boolean | no | false | Write one GeoJSON file per map plus my-maps-all.geojson (all filtered features) to the run's key-value store. |
| `includeKml` | boolean | no | false | Write the KML that Google served for each map to the run's key-value store as map-.kml. KMZ archives are unpacked to their KML document. |
| `layers` | array | no | [] | Keep only features whose layer name or full layer path contains any of these values (case-insensitive). Leave empty for every layer. |
| `geometryTypes` | array | no | [] | Keep only these feature types. A MultiGeometry row matches when any of its parts matches. Leave empty for every type. |
| `keyword` | string | no |  | Keep features whose name, description, layer, address, phone or custom-field value contains this text (case-insensitive). |
| `proxyConfiguration` | object | no |  | Optional. The actor reads the public KML endpoint directly and falls back to Apify's datacenter proxy by itself. Set this only to force a specific proxy group or country. |

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mapUrls": [
    "1DpJu2DbYssvxH0XsK6f6iXV6BN4"
  ],
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-my-maps-exporter/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-my-maps-exporter/runs" \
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
