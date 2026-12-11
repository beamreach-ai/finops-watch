---
title: "GKE 1.32 End of Support 2027: Extended Support Cost and How to Upgrade"
description: "GKE 1.32 extended support ends 11 February 2027. Extended channel clusters pay $0.60 per cluster per hour ($438 a month at list price) until upgraded, and 1.33 carries the same fee. Upgrade to 1.37."
permalink: /google-kubernetes-engine-gke-1-32-end-of-support-2027/
date: 2026-12-11
---

# GKE 1.32 End of Support 2027: Extended Support Cost and How to Upgrade

Google Kubernetes Engine (GKE) 1.32 reaches its estimated end of extended support on 11 February 2027, when Google upgrades every remaining 1.32 cluster to 1.33. Only Extended channel clusters can still be on 1.32, and they have paid the extended period fee since standard support ended on 27 April 2026: $0.60 per cluster per hour, or $438.00 a month per cluster at list price instead of $73.00. The forced upgrade does not stop the fee, because 1.33 left standard support on 12 August 2026 and 1.34 leaves it on 25 January 2027. Upgrading one minor version at a time to 1.37 ends the charge.

*Published 11 December 2026.*

## The short version

- Deadline: 11 February 2027, the estimated end of extended support for GKE 1.32. GKE upgrades all clusters still on 1.32 to 1.33, regardless of blocking issues. Google calls every date on its schedule a best-effort prediction.
- Charge: $0.50 per cluster per hour extended period fee on top of the $0.10 cluster management fee, $0.60 in total at list price, Extended channel clusters only, running since 27 April 2026. The pricing page publishes one rate with no region.
- Who it affects: Standard clusters in the Extended channel whose control plane reports 1.32. Clusters in the other channels left 1.32 from autumn 2025, and no later than 27 April 2026: Regular moved to 1.33 from 9 September 2025 and Stable from 14 October 2025. Autopilot clusters cannot join the Extended channel.
- Do now: list every Extended channel cluster across projects (command below) and upgrade each one to 1.37, because 1.33 and 1.34 also bill the fee.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [GKE 1.32 End of Support 2027: Extended Support Cost and How to Upgrade](https://beamreach.ai/docs/google-kubernetes-engine-gke-1-32-end-of-support-2027.html).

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
- [Migrate nodes to containerd 2](https://docs.cloud.google.com/kubernetes-engine/docs/deprecations/migrate-containerd-2)
- [Migrate to cgroup v2](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/migrate-cgroupv2) and [Customize node system configuration](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/node-system-config)
- [GKE deprecations](https://docs.cloud.google.com/kubernetes-engine/docs/deprecations)
- [GKE committed use discounts](https://docs.cloud.google.com/kubernetes-engine/cud)
- [Announcing GKE extended support](https://cloud.google.com/blog/products/containers-kubernetes/announcing-gke-extended-support)
- [Cloud Billing Reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [gcloud container clusters list](https://docs.cloud.google.com/sdk/gcloud/reference/container/clusters/list), [gcloud container clusters upgrade](https://docs.cloud.google.com/sdk/gcloud/reference/container/clusters/upgrade) and [gcloud container node-pools describe](https://docs.cloud.google.com/sdk/gcloud/reference/container/node-pools/describe)
- [Kubernetes v1.33 release](https://kubernetes.io/blog/2025/04/23/kubernetes-v1-33-release/) and [Endpoints API deprecation](https://kubernetes.io/blog/2025/04/24/endpoints-deprecation/)
- [Terraform google_container_cluster](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_cluster) and [google_container_node_pool](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/container_node_pool)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
