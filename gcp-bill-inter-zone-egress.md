---
title: "Network Inter Zone Egress on Your Google Cloud Bill: What It Is and How to Reduce It"
description: "Network Inter Zone Egress (now Inter Zone Data Transfer Out) is Compute Engine traffic between zones in one region at $0.01 per GiB list price. Cause: multi-zone clusters. Fix: keep traffic in-zone."
permalink: /gcp-bill-inter-zone-egress/
date: 2026-12-11
---

# Network Inter Zone Egress on Your Google Cloud Bill: What It Is and How to Reduce It

Network Inter Zone Egress is the Compute Engine SKU for bytes a VM sends to another VM in a different zone of the same region, at a list price of $0.01 per GiB; since December 2023 the bill calls it Network Inter Zone Data Transfer Out. Traffic between VMs in the same zone over internal IPs is free and appears as Network Intra Zone Egress, now Network Intra Zone Data Transfer Out. The line gets large when a regional GKE cluster, a replicated database or a multi-zone instance group sends most of its internal chatter across zones.

*Published 11 December 2026.*

## The short version

- Line item: Service `Compute Engine`, SKU `Network Inter Zone Data Transfer Out` (SKU ID `DE9E-AFBC-A15A`). Before 15 December 2023 it read `Network Inter Zone Egress`. The free companion is `Network Intra Zone Data Transfer Out` (`14F9-7705-2FD4`), formerly `Network Intra Zone Egress`.
- Price: $0.01 per GiB list price, no free allowance. Same zone over internal IPs: no charge.
- Usually caused by: regional GKE clusters whose Pods call each other across zones, an application tier in one zone and a database in another, replicated datastores, and internal load balancers that spread connections over every zone.
- Biggest fix: keep each hop inside one zone with topology aware routing and zonal affinity, and keep only the cross-zone traffic that buys availability.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Network Inter Zone Egress on Your Google Cloud Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/gcp-bill-inter-zone-egress.html).

## Sources

- [Google Cloud network pricing](https://cloud.google.com/vpc/network-pricing)
- [SKU group: Network Egress GCE](https://cloud.google.com/skus/sku-groups/network-egress-gce)
- [SKU group: Network Egress Inter Region GCE](https://cloud.google.com/skus/sku-groups/network-egress-inter-region-gce)
- [SKU group: Network Egress](https://cloud.google.com/skus/sku-groups/network-egress)
- [Renaming Egress to Data Transfer](https://docs.cloud.google.com/data-transfer/product-name-change-announce)
- [Compute Engine regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones)
- [GKE regional clusters](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/regional-clusters)
- [GKE networking best practices](https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/networking)
- [GKE LoadBalancer Services](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-load-balancer)
- [GKE internal LoadBalancer Service how-to](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/internal-load-balancing)
- [Zonal affinity for internal passthrough Network Load Balancers](https://docs.cloud.google.com/load-balancing/docs/internal/zonal-affinity)
- [Set up an internal passthrough Network Load Balancer](https://docs.cloud.google.com/load-balancing/docs/internal/setting-up-internal)
- [Kubernetes Service: traffic distribution](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Topology Aware Routing](https://kubernetes.io/docs/concepts/services-networking/topology-aware-routing/)
- [Enable VPC Flow Logs](https://docs.cloud.google.com/vpc/docs/using-flow-logs)
- [VPC Flow Logs record format](https://docs.cloud.google.com/vpc/docs/about-flow-logs-records)
- [Access VPC Flow Logs](https://docs.cloud.google.com/vpc/docs/access-flow-logs)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [Standard usage cost schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/standard-usage)
- [Detailed usage cost schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Compute Engine metrics](https://docs.cloud.google.com/monitoring/api/metrics_gcp_c)
- [Committed use discounts](https://docs.cloud.google.com/compute/docs/instances/signing-up-committed-use-discounts)
- [gcloud compute instances list](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/list)
- [Terraform google_compute_region_backend_service](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_region_backend_service)
- [Terraform google_container_node_pool](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_node_pool)
- [Terraform google_compute_region_instance_group_manager](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_region_instance_group_manager)
- [Terraform google_compute_instance](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_instance)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
