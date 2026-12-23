---
title: "Standard Storage US Multi-region on Your Google Cloud Bill: What It Is, How to Cut It"
description: "Standard Storage US Multi-region and US Regional bill Cloud Storage data at $0.026 and $0.02 per GiB-month, list price. Usual cause: old data, versions and soft-deleted copies. Fix: lifecycle rules."
permalink: /gcp-bill-gcs-standard-storage/
date: 2026-12-23
---

# Standard Storage US Multi-region on Your Google Cloud Bill: What It Is, How to Cut It

Standard Storage US Multi-region and Standard Storage US Regional are the Cloud Storage SKUs for data kept in the Standard storage class, billed per GiB stored per month. The list price is $0.026 per GiB-month in the `US` multi-region and $0.02 in us-central1, us-east1 and us-west1. When people ask why their GCS storage cost is so high, the usual answer is data nobody reads any more still sitting in Standard, plus old object versions and soft-deleted copies that are billed like live data.

*Published 23 December 2026.*

## The short version

- Line item: Service `Cloud Storage`, SKU `Standard Storage US Multi-region` (`0D5D-6E23-4250`) for buckets in the `US` location, and `Standard Storage US Regional` (`E5F0-6A5D-7BAD`) for buckets in us-central1, us-east1 and us-west1. Other regions get a city name, such as `Standard Storage Northern Virginia` or `Standard Storage Frankfurt`. Autoclass buckets show `Autoclass Standard Storage US Multi-region` instead.
- Price: $0.026 per GiB-month (US multi-region) and $0.02 per GiB-month (US Regional, after a free 5 GiB-month), list price.
- Usually caused by: data that is rarely read kept in Standard, noncurrent object versions, soft-deleted objects kept for 7 days by default, and buckets in a multi-region when one region would do.
- Biggest fix: lifecycle rules that move old objects to Nearline, Coldline or Archive (or delete them) and clean up noncurrent versions.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Standard Storage US Multi-region on Your Google Cloud Bill: What It Is, How to Cut It](https://beamreach.ai/docs/gcp-bill-gcs-standard-storage.html).

## Sources

- [Cloud Storage pricing](https://cloud.google.com/storage/pricing)
- [SKU catalogue: Standard Storage US Multi-region](https://cloud.google.com/skus?filter=Standard%20Storage%20US%20Multi-region&currency=USD)
- [SKU catalogue: Standard Storage US Regional](https://cloud.google.com/skus?filter=Standard%20Storage%20US%20Regional&currency=USD)
- [SKU catalogue: Standard Storage Europe Multi-region](https://cloud.google.com/skus?filter=Standard%20Storage%20Europe%20Multi-region&currency=USD)
- [SKU catalogue: Standard Storage Frankfurt](https://cloud.google.com/skus?filter=Standard%20Storage%20Frankfurt&currency=USD)
- [SKU catalogue: Standard Storage Northern Virginia](https://cloud.google.com/skus?filter=Standard%20Storage%20Northern%20Virginia&currency=USD)
- [SKU catalogue: Standard Storage Belgium](https://cloud.google.com/skus?filter=Standard%20Storage%20Belgium&currency=USD)
- [SKU catalogue: Standard Storage Tokyo](https://cloud.google.com/skus?filter=Standard%20Storage%20Tokyo&currency=USD)
- [Soft delete](https://docs.cloud.google.com/storage/docs/soft-delete)
- [Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle)
- [Autoclass](https://docs.cloud.google.com/storage/docs/autoclass)
- [Cloud Storage metrics](https://docs.cloud.google.com/monitoring/api/metrics_gcp_p_z)
- [gcloud storage buckets list](https://docs.cloud.google.com/sdk/gcloud/reference/storage/buckets/list)
- [gcloud storage buckets describe](https://docs.cloud.google.com/sdk/gcloud/reference/storage/buckets/describe)
- [gcloud storage du](https://docs.cloud.google.com/sdk/gcloud/reference/storage/du)
- [Cloud Billing export to BigQuery: detailed usage schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [Terraform google_storage_bucket](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/storage_bucket)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
