---
title: "Storage PD Capacity on Your Google Cloud Bill: What It Is and How to Reduce It"
description: "Storage PD Capacity, Balanced PD Capacity and SSD backed PD Capacity bill provisioned disk at $0.04, $0.10 and $0.17 per GiB-month, list price. Usual cause: oversized or unattached disks."
permalink: /gcp-bill-persistent-disk/
date: 2026-12-18
---

# Storage PD Capacity on Your Google Cloud Bill: What It Is and How to Reduce It

Storage PD Capacity, Balanced PD Capacity and SSD backed PD Capacity are the Compute Engine SKUs for Persistent Disk space: standard (`pd-standard`), balanced (`pd-balanced`) and SSD (`pd-ssd`) disks, billed per GiB provisioned per month whether you use the space or not. In us-central1 the list price is $0.04, $0.10 and $0.17 per GiB-month. When people ask why their GCP persistent disk cost is so high, the usual answer is disks that are bigger than they need to be, disks left behind after their VM or GKE cluster was deleted, and pd-ssd where pd-balanced would do.

*Published 18 December 2026.*

## The short version

- Line item: Service `Compute Engine`, SKUs `Storage PD Capacity` (`D973-5D65-BAB2`), `Balanced PD Capacity` (`6AE1-525F-8B80`) and `SSD backed PD Capacity` (`B188-61DD-52E4`). Outside the base regions the SKU gets a city suffix, such as `Balanced PD Capacity in Frankfurt` or `SSD backed PD Capacity in Virginia`. Regional disks bill as `Regional Balanced PD Capacity` and so on.
- Price: $0.04 (standard), $0.10 (balanced) and $0.17 (SSD) per GiB-month, list price, in us-central1. The first 30 GiB-month of standard disk is free in the Free Tier regions.
- Usually caused by: provisioned size, not used size. Unattached disks, disks of stopped VMs, oversized boot disks (GKE nodes default to 100 GB), and pd-ssd chosen by habit.
- Biggest fix: delete unattached disks after a snapshot, then move pd-ssd to pd-balanced and shrink oversized disks by copying to a smaller one.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Storage PD Capacity on Your Google Cloud Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/gcp-bill-persistent-disk.html).

## Sources

- [Disk and image pricing](https://cloud.google.com/compute/disks-image-pricing)
- [SKU catalogue: Storage PD Capacity](https://cloud.google.com/skus?filter=Storage%20PD%20Capacity&currency=USD)
- [SKU catalogue: Balanced PD Capacity](https://cloud.google.com/skus?filter=Balanced%20PD%20Capacity&currency=USD)
- [SKU catalogue: SSD backed PD Capacity](https://cloud.google.com/skus?filter=SSD%20backed%20PD%20Capacity&currency=USD)
- [Google Cloud Free Tier](https://cloud.google.com/free/docs/free-cloud-features)
- [Persistent Disk performance](https://docs.cloud.google.com/compute/docs/disks/performance)
- [About Persistent Disk](https://docs.cloud.google.com/compute/docs/disks/persistent-disks)
- [Hyperdisk](https://docs.cloud.google.com/compute/docs/disks/hyperdisks)
- [Instance lifecycle and billing](https://docs.cloud.google.com/compute/docs/instances/instance-lifecycle)
- [Modify a Persistent Disk (change type)](https://docs.cloud.google.com/compute/docs/disks/modify-persistent-disk)
- [Resize a Persistent Disk](https://docs.cloud.google.com/compute/docs/disks/resize-persistent-disk)
- [Idle resource recommendations](https://docs.cloud.google.com/compute/docs/disks/viewing-and-applying-idle-pd-recommendations)
- [gcloud compute disks list](https://docs.cloud.google.com/sdk/gcloud/reference/compute/disks/list)
- [gcloud recommender recommendations list](https://docs.cloud.google.com/sdk/gcloud/reference/recommender/recommendations/list)
- [gcloud container node-pools create](https://docs.cloud.google.com/sdk/gcloud/reference/container/node-pools/create)
- [GKE persistent volumes](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/persistent-volumes)
- [Ops Agent metrics](https://docs.cloud.google.com/monitoring/api/metrics_opsagent)
- [Cloud Billing export to BigQuery: detailed usage schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [Committed use discounts](https://docs.cloud.google.com/compute/docs/instances/committed-use-discounts-overview)
- [Terraform google_compute_disk](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_disk)
- [Terraform google_container_node_pool](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_node_pool)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
