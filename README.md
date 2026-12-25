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

## GitHub Actions

Each of the 22 Actors also has a public GitHub Action. The buyer uses their own Apify token and pays on Apify.

- [PDF to Markdown for AI & RAG: Tables, OCR, Chunks](https://github.com/xsi-hq/pdf-to-markdown-action)
- [Sitemap URL Extractor: All URLs, Lastmod & Status](https://github.com/xsi-hq/sitemap-url-extractor-action)
- [Career Site Jobs API: Company Job Postings Feed](https://github.com/xsi-hq/ats-jobs-api-action)
- [Tech Stack Detector: BuiltWith & Wappalyzer Alternative](https://github.com/xsi-hq/tech-stack-detector-action)
- [Domain Availability Checker: RDAP Lookup & Expiry](https://github.com/xsi-hq/domain-rdap-checker-action)
- [Website Brand Kit: Logo, Colors, Fonts & Socials](https://github.com/xsi-hq/website-brand-kit-action)
- [SaaS Pricing Page Extractor: Plans, Prices & Limits to JSON](https://github.com/xsi-hq/saas-pricing-page-extractor-action)
- [Official Company Registries: France SIRENE + GLEIF LEI](https://github.com/xsi-hq/official-company-registries-action)
- [AI Agent & AI Search Readiness Audit: llms.txt, Schema](https://github.com/xsi-hq/agent-readiness-audit-action)
- [Web Bot Auth Monitor: JWKS, Agent Card, Key Health](https://github.com/xsi-hq/web-bot-auth-identity-monitor-action)
- [MCP Conformance & Interop QA: Auth, Staging vs Prod](https://github.com/xsi-hq/mcp-remote-conformance-interop-qa-action)
- [ERC-8004 Agent Registration Validator](https://github.com/xsi-hq/erc8004-agent-registration-validator-action)
- [AGENTS.md Validator: Coding-Agent Instructions QA](https://github.com/xsi-hq/agents-md-validator-action)
- [Agent Skills Discovery: SKILL.md Index Finder](https://github.com/xsi-hq/agent-skills-discovery-action)
- [MCP Server Card Validator: .well-known/mcp.json QA](https://github.com/xsi-hq/mcp-server-card-validator-action)
- [OAuth Protected Resource Validator for MCP (RFC 9728)](https://github.com/xsi-hq/oauth-protected-resource-validator-action)
- [C2PA & AI Disclosure Validator: Credentials, IPTC, Diff](https://github.com/xsi-hq/c2pa-ai-disclosure-validator-action)
- [x402 Payment Verifier: 402, Bazaar, Expected vs Observed](https://github.com/xsi-hq/x402-payment-requirements-verifier-action)
- [Agent Tool Schema Linter: Strict, MCP, Anthropic, Gemini](https://github.com/xsi-hq/agent-tool-schema-linter-action)
- [MCP Tool Change & Agent Skills Security Monitor](https://github.com/xsi-hq/mcp-tool-change-monitor-action)
- [OpenAPI Spec Finder & Breaking-Change Diff + Agent Tools](https://github.com/xsi-hq/openapi-spec-finder-diff-action)
- [Federal Register and eCFR for AI Agents](https://github.com/xsi-hq/federal-register-ecfr-for-agents-action)
