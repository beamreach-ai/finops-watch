---
title: "Network Inter Region Egress on Your Google Cloud Bill: What It Is and How to Reduce It"
description: "Network Inter Region Egress (now Inter Region Data Transfer Out) is VM traffic between Google Cloud regions: $0.02 per GiB list price inside North America. Fix: keep callers next to their data."
permalink: /gcp-bill-inter-region-egress/
date: 2026-12-11
---

# Network Inter Region Egress on Your Google Cloud Bill: What It Is and How to Reduce It

Network Inter Region Egress is the Compute Engine SKU for bytes a VM or GKE node sends to a VM or Google Cloud service in a different region, at a list price of $0.02 per GiB when both regions are in North America and $0.05 per GiB from North America to Europe. Since 15 December 2023 the bill calls it Network Inter Region Data Transfer Out. The GCP inter region egress cost is usually large because an application runs in one region while its database, cache or replica sits in another, so every query and every write crosses regions.

*Published 11 December 2026.*

## The short version

- Line item: Service `Compute Engine`, SKU `Network Inter Region Data Transfer Out from Americas to Americas` (SKU ID `C8EA-1A86-3D28`) or `... from Americas to EMEA` (`D011-1819-740D`). Before 15 December 2023 they read `Network Inter Region Egress from Americas to Americas` and `Network Inter Region Egress from Americas to EMEA`. Other pairs follow the same `from <source> to <destination>` pattern.
- Price: $0.02 per GiB list price between North American regions, $0.05 per GiB North America to Europe, up to $0.14 per GiB to South America. No free allowance.
- Usually caused by: an app tier and its data in different regions, cross-region replication and backup copies, and internal load balancers with global access that let clients in other regions connect.
- Biggest fix: put each caller in the same region as the data it reads most, and keep only the cross-region traffic that buys disaster recovery.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Network Inter Region Egress on Your Google Cloud Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/gcp-bill-inter-region-egress.html).

## Sources

- [Google Cloud network pricing](https://cloud.google.com/vpc/network-pricing)
- [SKU group: Network Egress Inter Region GCE](https://cloud.google.com/skus/sku-groups/network-egress-inter-region-gce)
- [Renaming Egress to Data Transfer](https://docs.cloud.google.com/data-transfer/product-name-change-announce)
- [Cloud SQL pricing](https://cloud.google.com/sql/pricing)
- [Cloud Storage pricing](https://cloud.google.com/storage/pricing)
- [Cloud SQL cross-region read replicas](https://docs.cloud.google.com/sql/docs/mysql/replication/cross-region-replicas)
- [Internal passthrough Network Load Balancer overview](https://docs.cloud.google.com/load-balancing/docs/internal)
- [Compute Engine regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [Standard usage cost schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/standard-usage)
- [Detailed usage cost schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Enable VPC Flow Logs](https://docs.cloud.google.com/vpc/docs/using-flow-logs)
- [VPC Flow Logs record format](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records)
- [gcloud compute instances list](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/list)
- [gcloud sql instances list](https://docs.cloud.google.com/sdk/gcloud/reference/sql/instances/list)
- [Committed use discounts](https://docs.cloud.google.com/compute/docs/instances/signing-up-committed-use-discounts)
- [Terraform google_container_cluster](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_cluster)
- [Terraform google_sql_database_instance](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/sql_database_instance)
- [Terraform google_compute_subnetwork](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_subnetwork)
- [Terraform google_compute_forwarding_rule](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_forwarding_rule)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
