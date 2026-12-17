---
title: "E2 Instance Core and Ram on Your Google Cloud Bill: What It Is and How to Reduce It"
description: "E2 Instance Core running in Americas bills $0.02181159 per vCPU-hour and Ram $0.00292353 per GiB-hour, list price. Big lines come from oversized or always-on VMs. Fix: rightsize, schedule, commit."
permalink: /gcp-bill-e2-instance-core/
date: 2026-12-17
---

# E2 Instance Core and Ram on Your Google Cloud Bill: What It Is and How to Reduce It

E2 Instance Core running in Americas and E2 Instance Ram running in Americas are the Compute Engine charges for the vCPUs and memory of running E2 VMs in us-central1, us-east1 and us-west1: $0.02181159 per vCPU-hour and $0.00292353 per GiB-hour at list price. When people ask why their E2 instance cost is high, the answer is almost always VMs that are bigger than their load, or that run all month when they are only needed in working hours. GKE Standard nodes count too, because they are E2 VMs.

*Published 17 December 2026.*

## The short version

- Line item: Service `Compute Engine`, SKUs `E2 Instance Core running in Americas` (`CF4E-A0C7-E3BF`) and `E2 Instance Ram running in Americas` (`F449-33EC-A5EF`). Other regions swap the last words: `running in Virginia`, `running in EMEA`, `running in Singapore`.
- Price: $0.02181159 per vCPU per hour and $0.00292353 per GiB per hour, list price, us-central1, us-east1 and us-west1.
- Usually caused by: oversized VMs and GKE nodes, dev and test VMs running 24/7, forgotten VMs.
- Biggest fix: apply the machine type and idle VM recommendations, then schedule non-production VMs off at night.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [E2 Instance Core and Ram on Your Google Cloud Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/gcp-bill-e2-instance-core.html).

## Sources

- [VM instance pricing](https://cloud.google.com/compute/vm-instance-pricing)
- [General-purpose machine type pricing (E2 and shared-core)](https://cloud.google.com/products/compute/pricing/general-purpose)
- [SKU catalogue: E2 Instance Core running in Americas](https://cloud.google.com/skus?filter=E2%20Instance%20Core%20running%20in%20Americas&currency=USD)
- [SKU catalogue: E2 Instance Ram running in Americas](https://cloud.google.com/skus?filter=E2%20Instance%20Ram%20running%20in%20Americas&currency=USD)
- [SKU Groups: On-demand VMs](https://cloud.google.com/skus/sku-groups/on-demand-vms)
- [General-purpose machine family (E2)](https://docs.cloud.google.com/compute/docs/general-purpose-machines)
- [Sustained use discounts](https://docs.cloud.google.com/compute/docs/sustained-use-discounts)
- [Committed use discounts overview](https://docs.cloud.google.com/compute/docs/instances/committed-use-discounts-overview)
- [Free tier](https://docs.cloud.google.com/free/docs/free-cloud-features)
- [GKE pricing](https://cloud.google.com/kubernetes-engine/pricing)
- [Machine type recommendations](https://docs.cloud.google.com/compute/docs/instances/apply-machine-type-recommendations-for-instances)
- [Idle VM recommendations](https://docs.cloud.google.com/compute/docs/instances/viewing-and-applying-idle-vm-recommendations)
- [Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot)
- [Schedule a VM to start and stop](https://docs.cloud.google.com/compute/docs/instances/schedule-instance-start-stop)
- [Stop and start a VM](https://docs.cloud.google.com/compute/docs/instances/stop-start-instance)
- [Cloud Billing export to BigQuery: detailed usage schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [gcloud compute instances list](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/list)
- [gcloud recommender recommendations list](https://docs.cloud.google.com/sdk/gcloud/reference/recommender/recommendations/list)
- [Google Cloud metrics (compute)](https://docs.cloud.google.com/monitoring/api/metrics_gcp_c)
- [Terraform google_compute_instance](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_instance)
- [Terraform google_compute_resource_policy](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_resource_policy)
- [Terraform google_container_node_pool](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_node_pool)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
