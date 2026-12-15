---
title: "Cloud Logging Log Storage Cost on Your Google Cloud Bill: What It Is and How to Reduce It"
description: "Cloud Logging log volume is billed as Log Storage cost: $0.50 per GiB streamed into log buckets, list price, after 50 GiB free per project. Noisy app logs drive it; exclusion filters cut it."
permalink: /gcp-bill-cloud-logging-volume/
date: 2026-12-15
---

# Cloud Logging Log Storage Cost on Your Google Cloud Bill: What It Is and How to Reduce It

The Cloud Logging line on a Google Cloud bill is the charge for log volume streamed into log buckets: $0.50 per GiB at list price, after the first 50 GiB per project per month, with 30 days of storage included. It shows up in billing as the SKU `Log Storage cost`, and people also search for it as log volume, log ingestion or "Log Storage Volume". When people ask why Cloud Logging is so expensive, the usual answer is a few chatty sources: application debug logs, load balancer or request logs, Data Access audit logs and VPC Flow Logs, all landing in the `_Default` bucket of every project.

*Published 15 December 2026.*

## The short version

- Line item: Service `Cloud Logging` (`5490-F7B7-8DF6`), SKU `Log Storage cost` (`143F-A1B0-E0BE`), often searched as "Log Volume" or "Log Storage Volume". Next to it: `Vended Logs Storage` (`376D-A4B0-82E4`) and `Log Retention cost` (`F4AE-5A52-ACE3`). One price everywhere, so no region in the name.
- Price: $0.50 per GiB streamed into log buckets, list price, first 50 GiB per project per month free, 30 days of storage included. Vended network logs: $0.25 per GiB. Retention past 30 days: $0.01 per GiB per month.
- Usually caused by: verbose application and GKE container logs, request logs, Data Access audit logs and VPC Flow Logs stored in `_Default`, sometimes twice.
- Biggest fix: exclusion filters on the `_Default` sink for logs nobody reads, and sampling for logs you only need a slice of.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Cloud Logging Log Storage Cost on Your Google Cloud Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/gcp-bill-cloud-logging-volume.html).

## Sources

- [Google Cloud Observability pricing (Cloud Logging)](https://cloud.google.com/products/observability/pricing)
- [SKU Groups: Cloud Logging](https://cloud.google.com/skus/sku-groups/cloud-logging)
- [Estimate your bills](https://docs.cloud.google.com/stackdriver/estimating-bills)
- [Optimize and monitor Google Cloud Observability costs](https://docs.cloud.google.com/stackdriver/docs/observability/pricing-optimize-and-monitor)
- [Analyze log volume with Log Analytics](https://docs.cloud.google.com/logging/docs/analyze/log-volume)
- [Route log entries (sinks, _Required and _Default)](https://docs.cloud.google.com/logging/docs/routing/overview)
- [Configure log buckets](https://docs.cloud.google.com/logging/docs/buckets)
- [Logging query language (sample function)](https://docs.cloud.google.com/logging/docs/view/logging-query-language)
- [Configure Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access)
- [VPC Flow Logs](https://docs.cloud.google.com/vpc/docs/using-flow-logs)
- [gcloud logging sinks update](https://docs.cloud.google.com/sdk/gcloud/reference/logging/sinks/update)
- [gcloud logging buckets list](https://docs.cloud.google.com/sdk/gcloud/reference/logging/buckets/list)
- [Cloud Billing export to BigQuery: detailed usage schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Terraform google_logging_project_exclusion](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/logging_project_exclusion)
- [Terraform google_logging_project_bucket_config](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/logging_project_bucket_config)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
