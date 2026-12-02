---
title: "GKE 1.34 End of Support 2027: Extended Support Cost and How to Upgrade"
description: "GKE 1.34 leaves standard support on 25 January 2027. Extended channel clusters then pay $0.60 per cluster per hour, $438 a month at list price; others are auto-upgraded. Upgrade to 1.36 or 1.37."
permalink: /google-kubernetes-engine-gke-1-34-end-of-support-2027/
date: 2026-12-02
---

# GKE 1.34 End of Support 2027: Extended Support Cost and How to Upgrade

Google Kubernetes Engine (GKE) 1.34 reaches its estimated end of standard support on 25 January 2027. Clusters in the Rapid, Regular, Stable or no channel are auto-upgraded to 1.35 by Google at no extra charge. Clusters in the Extended channel stay on 1.34 and the cluster management fee rises from $0.10 to $0.60 per cluster per hour, which is $438.00 a month per cluster at list price instead of $73.00. Upgrading to 1.36 or 1.37, one minor version at a time, stops the extended period fee.

*Published 2 December 2026.*

## The short version

- Deadline: 25 January 2027, the estimated end of standard support for GKE 1.34. Google calls every date on its schedule a best-effort prediction.
- Charge: $0.50 per cluster per hour extended period fee on top of the $0.10 cluster management fee, $0.60 in total at list price, Extended channel clusters only. The pricing page publishes one rate with no region.
- Who it affects: Standard clusters in the Extended channel whose control plane reports 1.34. Autopilot clusters cannot join the Extended channel and are auto-upgraded instead.
- Do now: list every cluster with its version and release channel across projects (command below), then upgrade Extended channel clusters to 1.37 before the fee starts.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [GKE 1.34 End of Support 2027: Extended Support Cost and How to Upgrade](https://beamreach.ai/docs/google-kubernetes-engine-gke-1-34-end-of-support-2027.html).

## Sources

- [GKE release schedule](https://docs.cloud.google.com/kubernetes-engine/docs/release-schedule)
- [GKE pricing](https://cloud.google.com/kubernetes-engine/pricing)
- [GKE versioning and support](https://docs.cloud.google.com/kubernetes-engine/versioning)
- [About release channels](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/release-channels)
- [Enroll a cluster in a release channel](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/release-channels)
- [Manually upgrading a cluster or node pool](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/upgrading-a-cluster)
- [Node pool upgrade strategies](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/node-pool-upgrade-strategies)
- [About maintenance windows and exclusions](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/maintenance-windows-and-exclusions)
- [GKE release notes](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes)
- [Migrate to cgroup v2](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/migrate-cgroupv2)
- [Identity Service for GKE deprecation](https://docs.cloud.google.com/kubernetes-engine/docs/deprecations/identity-service)
- [GKE committed use discounts](https://docs.cloud.google.com/kubernetes-engine/cud)
- [Cloud Billing Reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [gcloud container clusters list](https://docs.cloud.google.com/sdk/gcloud/reference/container/clusters/list) and [gcloud container clusters upgrade](https://docs.cloud.google.com/sdk/gcloud/reference/container/clusters/upgrade)
- [GKE REST API Cluster resource](https://docs.cloud.google.com/kubernetes-engine/docs/reference/rest/v1/projects.locations.clusters)
- [Terraform google_container_cluster](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_cluster) and [google_container_node_pool](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_node_pool)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
