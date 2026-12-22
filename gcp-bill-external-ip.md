---
title: "External IP Charge on a Standard VM on Your Google Cloud Bill: How to Reduce It"
description: "Compute Engine bills $0.005 an hour per external IPv4 on a VM and $0.01 an hour per reserved static IP left unused, list price. Most comes from VMs and GKE nodes that never needed a public IP."
permalink: /gcp-bill-external-ip/
date: 2026-12-22
---

# External IP Charge on a Standard VM on Your Google Cloud Bill: How to Reduce It

External IP Charge on a Standard VM is the Compute Engine fee for every external IPv4 address attached to a VM, at a list price of $0.005 per hour ($3.65 a month). Static Ip Charge is the higher fee, $0.01 per hour in us-central1, for a reserved static IP that is not attached to anything. When people ask why their Google Cloud IP address cost is high, the usual answer is VMs and GKE nodes created with a public IP they never needed, plus static IPs left behind after a VM was deleted.

*Published 22 December 2026.*

## The short version

- Line item: Service `Compute Engine`, SKU `External IP Charge on a Standard VM` (`C054-7F72-A02E`, global, no region in the name) and SKU `Static Ip Charge` (`66A2-68EA-56BE`) or a regional variant such as `Static Ip Charge in Virginia` or `Static Ip Charge in Frankfurt`.
- Price: $0.005 per hour per in-use external IPv4 on a standard VM; $0.0025 on Spot and preemptible VMs; $0.01 per hour per unused static IP in us-central1, up to $0.016 in other regions. List prices.
- Usually caused by: every VM and GKE node getting a public IP by default, and reserved static IPs nobody released.
- Biggest fix: release unused static IPs, then remove external IPs from VMs that only need outbound access or SSH.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [External IP Charge on a Standard VM on Your Google Cloud Bill: How to Reduce It](https://beamreach.ai/docs/gcp-bill-external-ip.html).

## Sources

- [Network pricing: external IP address pricing](https://cloud.google.com/vpc/network-pricing)
- [External IP pricing changes, February 2024](https://cloud.google.com/vpc/pricing-announce-external-ips)
- [Google Cloud SKU catalogue](https://cloud.google.com/skus)
- [SKU Groups: Networking](https://cloud.google.com/skus/sku-groups/networking)
- [Cloud NAT pricing](https://cloud.google.com/nat/pricing)
- [IP addresses in Compute Engine](https://docs.cloud.google.com/compute/docs/ip-addresses)
- [Configure static external IP addresses](https://docs.cloud.google.com/compute/docs/ip-addresses/configure-static-external-ip-address)
- [View and apply idle resources recommendations](https://docs.cloud.google.com/compute/docs/viewing-and-applying-idle-resources-recommendations)
- [gcloud compute addresses list](https://docs.cloud.google.com/sdk/gcloud/reference/compute/addresses/list)
- [gcloud compute instances list](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/list)
- [gcloud compute instances delete-access-config](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/delete-access-config)
- [gcloud recommender recommendations list](https://docs.cloud.google.com/sdk/gcloud/reference/recommender/recommendations/list)
- [IAP TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)
- [Cloud NAT overview](https://docs.cloud.google.com/nat/docs/overview)
- [Organization policy constraints](https://docs.cloud.google.com/organization-policy/reference/org-policy-constraints)
- [Cloud Billing export to BigQuery: detailed usage schema](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
- [Terraform google_compute_address](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_address)
- [Terraform google_compute_instance](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_instance)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
