---
title: "Cloud NAT Uptime and Data Processing on Your Google Cloud Bill: How to Reduce It"
description: "Cloud NAT bills gateway uptime (up to $0.044 an hour) and $0.045 per GiB processed, list price. Big lines come from image pulls and downloads through NAT. Fix: move heavy flows off the gateway."
permalink: /gcp-bill-cloud-nat/
date: 2026-12-12
---

# Cloud NAT Uptime and Data Processing on Your Google Cloud Bill: How to Reduce It

Cloud NAT Gateway Uptime and Cloud NAT Data Processing are the two Networking SKUs a Public NAT gateway bills: an hourly charge of $0.0014 per VM using the gateway, capped at $0.044 an hour, and $0.045 per GiB processed in both directions, at list price in every region. The uptime part is small. When people ask why Cloud NAT is so expensive, the answer is almost always data processing: private GKE nodes and VMs pulling container images, packages, backups or API data from the internet through the gateway.

*Published 12 December 2026.*

## The short version

- Line item: Service `Networking`, SKUs `Networking Cloud Nat Gateway Uptime` (`32E2-4EFC-EF9F`, searched as "Cloud NAT Gateway Uptime") and `Networking Cloud Nat Data Processing` (`015F-5732-FFF0`), plus `Networking Cloud NAT IP Usage` (`8515-9425-D2CE`) for NAT IPs. Global SKUs: no region prefix.
- Price: $0.0014 per VM per hour up to 32 VMs, then $0.044 per hour per gateway; $0.045 per GiB processed, inbound and outbound; $0.005 per NAT IP per hour. List prices, all regions.
- Usually caused by: downloads through the gateway (public registries, package mirrors, other clouds) and idle gateways across projects.
- Biggest fix: move heavy flows off the gateway, then delete gateways nobody uses.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Cloud NAT Uptime and Data Processing on Your Google Cloud Bill: How to Reduce It](https://beamreach.ai/docs/gcp-bill-cloud-nat.html).

## Sources

- [Cloud NAT pricing](https://cloud.google.com/nat/pricing)
- [SKU Groups: NAT Gateway](https://cloud.google.com/skus/sku-groups/nat-gateway)
- [Network pricing (external IP addresses, internet data transfer)](https://cloud.google.com/vpc/network-pricing)
- [Cloud NAT overview](https://docs.cloud.google.com/nat/docs/overview)
- [Cloud NAT product interactions (Private Google Access, GKE, Cloud Run)](https://docs.cloud.google.com/nat/docs/nat-product-interactions)
- [Cloud NAT logs and metrics](https://docs.cloud.google.com/nat/docs/monitoring)
- [gcloud compute routers nats list](https://docs.cloud.google.com/sdk/gcloud/reference/compute/routers/nats/list)
- [gcloud compute routers nats describe](https://docs.cloud.google.com/sdk/gcloud/reference/compute/routers/nats/describe)
- [gcloud compute routers nats update](https://docs.cloud.google.com/sdk/gcloud/reference/compute/routers/nats/update)
- [gcloud compute routers get-nat-mapping-info](https://docs.cloud.google.com/sdk/gcloud/reference/compute/routers/get-nat-mapping-info)
- [Cloud Run Direct VPC egress](https://docs.cloud.google.com/run/docs/configuring/vpc-direct-vpc)
- [Artifact Registry remote repositories](https://docs.cloud.google.com/artifact-registry/docs/repositories/remote-repo)
- [Cloud Billing export to BigQuery: detailed usage schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [Terraform google_compute_router_nat](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_router_nat)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
