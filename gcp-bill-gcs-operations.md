---
title: "Multi-Region Standard Class A Operations on Your Google Cloud Bill: How to Cut It"
description: "Multi-Region Standard Class A and Class B Operations bill Cloud Storage API requests at $0.01 and $0.0004 per 1,000, list price. Usual cause: many small writes and list calls. Fix: batch and cache."
permalink: /gcp-bill-gcs-operations/
date: 2026-12-24
---

# Multi-Region Standard Class A Operations on Your Google Cloud Bill: How to Cut It

Multi-Region Standard Class A Operations and Multi-Region Standard Class B Operations are the Cloud Storage SKUs that charge per API request against Standard class objects in multi-region buckets such as `US` or `EU`. The list price is $0.01 per 1,000 Class A operations (writes, lists, copies, metadata changes) and $0.0004 per 1,000 Class B operations (reads and metadata gets). When people ask why their GCS class A operations cost is so high, the usual answer is an application writing millions of small objects or listing a bucket in a loop.

*Published 24 December 2026.*

## The short version

- Line item: Service `Cloud Storage`, SKU `Multi-Region Standard Class A Operations` (`9ADA-9AED-1B24`) and `Multi-Region Standard Class B Operations` (`8AE7-5BBD-8F38`). Single-region buckets show `Regional Standard Class A Operations`, dual-regions show `Dual-Region Standard Class A Operations`, and Autoclass or hierarchical namespace buckets get `Autoclass` or `HNS` in the name.
- Price: $0.01 per 1,000 Class A and $0.0004 per 1,000 Class B operations, list price. The SKUs are global: there is no per-region price, and no free allowance for multi-region buckets.
- Usually caused by: pipelines and loggers writing one small object per event, jobs that call `objects.list` to poll for new files, Cloud Storage FUSE mounts checking file metadata, and public files served straight from the bucket.
- Biggest fix: write fewer, larger objects, stop polling with list calls, and cache metadata and reads.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Multi-Region Standard Class A Operations on Your Google Cloud Bill: How to Cut It](https://beamreach.ai/docs/gcp-bill-gcs-operations.html).

## Sources

- [Cloud Storage pricing: operation charges, operation classes, Always Free](https://cloud.google.com/storage/pricing)
- [SKU catalogue: Multi-Region Standard Class A Operations](https://cloud.google.com/skus?filter=Multi-Region%20Standard%20Class%20A%20Operations&currency=USD)
- [SKU catalogue: Multi-Region Standard Class B Operations](https://cloud.google.com/skus?filter=Multi-Region%20Standard%20Class%20B%20Operations&currency=USD)
- [SKU catalogue: Regional and Dual-Region Standard Class A Operations](https://cloud.google.com/skus?filter=Regional%20Standard%20Class%20A%20Operations&currency=USD)
- [Detailed billing export schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Google Cloud metrics P to Z, Cloud Storage](https://docs.cloud.google.com/monitoring/api/metrics_gcp_p_z)
- [Monitoring API projects.timeSeries.list](https://docs.cloud.google.com/monitoring/api/ref_v3/rest/v3/projects.timeSeries/list)
- [Cloud Storage usage logs and storage logs](https://docs.cloud.google.com/storage/docs/access-logs)
- [Pub/Sub notifications for Cloud Storage](https://docs.cloud.google.com/storage/docs/pubsub-notifications)
- [Cloud Storage FUSE caching](https://docs.cloud.google.com/storage/docs/cloud-storage-fuse/caching)
- [Terraform google_storage_bucket](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/storage_bucket)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
