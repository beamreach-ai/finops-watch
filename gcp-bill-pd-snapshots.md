---
title: "Storage PD Snapshot on Your Google Cloud Bill: What It Is and How to Reduce It"
description: "Storage PD Snapshot bills Compute Engine disk snapshots: $0.05 per GiB-month list price in us-central1, $0.065 in the US multi-region. Usual cause: snapshots kept forever. Fix: retention."
permalink: /gcp-bill-pd-snapshots/
date: 2026-12-19
---

# Storage PD Snapshot on Your Google Cloud Bill: What It Is and How to Reduce It

Storage PD Snapshot is the Compute Engine charge for storing standard snapshots of your Persistent Disk and Hyperdisk volumes, billed per GiB of compressed snapshot data per month. The list price is $0.05 per GiB-month for snapshots stored in us-central1, and $0.065 for `Storage PD Snapshot in US`, the US multi-region where Google stores snapshots by default. When people ask why their GCP snapshot cost is so high, the usual answer is snapshot schedules with no retention limit, and snapshots that outlived the disks they came from.

*Published 19 December 2026.*

## The short version

- Line item: Service `Compute Engine`, SKU `Storage PD Snapshot` (`817F-F5A3-514E`) for snapshots stored in us-central1, us-east1, us-west1, europe-west1 and asia-east1. Elsewhere the SKU gets a location suffix: `Storage PD Snapshot in US` (US multi-region), `Storage PD Snapshot in European Union`, `Storage PD Snapshot in Frankfurt`, `Storage PD Snapshot in Virginia`.
- Price: $0.05 per GiB-month list price in us-central1, $0.065 in the US multi-region, prorated by the second with a one-hour minimum.
- Usually caused by: daily snapshot schedules that keep every snapshot, snapshots left behind after their disk was deleted, and the default multi-region storage location.
- Biggest fix: set a retention limit on every snapshot schedule, delete snapshots nobody will restore, and store new snapshots in the disk's own region.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Storage PD Snapshot on Your Google Cloud Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/gcp-bill-pd-snapshots.html).

## Sources

- [Disk and image pricing](https://cloud.google.com/compute/disks-image-pricing)
- [SKU catalogue: Storage PD Snapshot](https://cloud.google.com/skus?filter=Storage%20PD%20Snapshot&currency=USD)
- [SKU catalogue: Archive Snapshot](https://cloud.google.com/skus?filter=Archive%20Snapshot&currency=USD)
- [About archive and standard disk snapshots](https://docs.cloud.google.com/compute/docs/disks/snapshots)
- [Snapshot settings](https://docs.cloud.google.com/compute/docs/disks/snapshot-settings)
- [Create schedules for disk snapshots](https://docs.cloud.google.com/compute/docs/disks/scheduled-snapshots)
- [Snapshot best practices](https://docs.cloud.google.com/compute/docs/disks/snapshot-best-practices)
- [Snapshot REST resource](https://docs.cloud.google.com/compute/docs/reference/rest/v1/snapshots)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [Cloud Billing export to BigQuery: detailed usage schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Terraform google_compute_resource_policy](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_resource_policy)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
