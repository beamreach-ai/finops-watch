---
title: "Vertex AI Pricing 2027: Gemini 4 Cache Writes Up 25%: New Rates from 12 January"
description: "From 12 January 2027 Vertex AI bills Gemini 4 Neon, Hydrogen, Helium and Titanium cache writes at 1.25x input. Hydrogen: $1.50 to $1.875 per 1M tokens, list price, global endpoint."
permalink: /gcp-vertex-ai-starts-charging-cache-write-pricing-for-2026-12/
date: 2026-12-26
---

# Vertex AI Pricing 2027: Gemini 4 Cache Writes Up 25%: New Rates from 12 January

From 12 January 2027, Vertex AI bills tokens written to the context cache on Gemini 4 Neon, Hydrogen, Helium and Titanium at 1.25 times the input price, instead of the plain input price. At list price on the global endpoint, standard tier, a Gemini 4 Hydrogen cache write goes from $1.50 to $1.875 per 1M tokens and a Neon cache write from $3.00 to $3.75. Cache reads, output tokens and Gemini 4 Carbon and Argon do not change.

*Published 26 December 2026.*

## The short version

- Changed: tokens written to the cache on four Gemini 4 models cost 25% more than normal input tokens. Before, they cost the same as input.
- Effective: 12 January 2027.
- Who it affects: Vertex AI users of Gemini 4 Neon, Hydrogen, Helium or Titanium who cache prompts, in standard, priority and batch tiers.
- Worth: $0.375 more per 1M cache-write tokens on Hydrogen and $0.75 more on Neon, at list price, global endpoint, standard tier.
- Do now: pull 30 days of Gemini 4 spend by SKU from your billing export, so you have a baseline before 12 January.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Vertex AI Pricing 2027: Gemini 4 Cache Writes Up 25%: New Rates from 12 January](https://beamreach.ai/docs/gcp-vertex-ai-starts-charging-cache-write-pricing-for-2026-12.html).

## Sources

- [Google Cloud: Gemini platform model pricing (cache write column and footnote)](https://cloud.google.com/model-garden/pricing)
- [Google Cloud: Context caching overview](https://docs.cloud.google.com/gemini/platform/models/capabilities/context-caching)
- [Google Cloud: Standard usage cost data schema for billing export](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/standard-usage)
- [Google Cloud: Get Google Cloud pricing information (Cloud Billing Catalog API)](https://docs.cloud.google.com/billing/docs/how-to/get-pricing-information-api)
- [Google Cloud: services.skus.list reference](https://docs.cloud.google.com/billing/docs/reference/rest/v1/services.skus/list)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
