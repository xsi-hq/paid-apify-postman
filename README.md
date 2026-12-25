# XSI-Ai paid Apify Actors — Postman collection

Public site: https://xsi-ai.com

Importable Postman Collection v2.1 for the 22 paid Apify Actors in the [XSI-Ai paid Apify catalog](https://github.com/xsi-hq/paid-apify-catalog).

Collection file: [xsi-ai-paid-apify.postman_collection.json](xsi-ai-paid-apify.postman_collection.json)

## Import

1. Download `xsi-ai-paid-apify.postman_collection.json`.
2. In Postman, choose Import and select that file.
3. Open the collection variables and replace `YOUR_APIFY_TOKEN` in `APIFY_TOKEN` with your own Apify API token.
4. Send any of the 22 requests.

Each request is a POST to `https://api.apify.com/v2/acts/xsi~<slug>/run-sync-get-dataset-items?maxTotalChargeUsd=1`. The body is that Actor's public example input. Collection authorization is a bearer token `{{APIFY_TOKEN}}`.

The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

Paused Actors are not included.
