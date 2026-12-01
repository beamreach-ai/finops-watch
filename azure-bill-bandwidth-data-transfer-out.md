---
title: "Standard Data Transfer Out on Your Azure Bill: What It Is and How to Reduce It"
description: "Standard Data Transfer Out is the Azure internet egress meter: $0.087 per GB list price in East US after 100 GB free a month. Usual cause: VMs, storage and AKS serving data to the internet. Fix: send fewer bytes."
permalink: /azure-bill-bandwidth-data-transfer-out/
date: 2026-12-01
---

# Standard Data Transfer Out on Your Azure Bill: What It Is and How to Reduce It

Standard Data Transfer Out is the Azure charge for data leaving an Azure region to the internet, billed per GB under Meter category Bandwidth. The list price in East US is $0.087 per GB for the first 10 TB in a month after 100 GB free, falling in tiers to $0.05 per GB above 150 TB. It is large when virtual machines, storage accounts, AKS clusters or load balancers serve files, video, backups or API responses to users or other clouds. Searches for "azure data transfer out cost" or "azure egress pricing" usually mean this line.

*Published 1 December 2026.*

## The short version

- Line item: Meter category `Bandwidth`, Meter subcategory `Rtn Preference: MGN`, Meter name `Standard Data Transfer Out`, with the region in Meter region. The same meter name under subcategory `Bandwidth - Routing Preference: Internet` is the cheaper ISP-routed variant.
- Price: list price in East US per GB: first 100 GB a month free, next 10 TB $0.087, next 40 TB $0.083, next 100 TB $0.07, next 350 TB $0.05. Inbound is free. Asia regions start at $0.12, Brazil South at $0.181.
- Usually caused by: public web and API traffic from VMs and AKS, downloads from storage accounts, backups and replication to on-premises or another cloud, telemetry shipped to SaaS vendors.
- Biggest fix: send fewer bytes (compression, caching, keeping traffic inside Azure), then Internet routing preference where the Microsoft backbone is not needed.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Standard Data Transfer Out on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-bandwidth-data-transfer-out.html).

## Sources

- [Azure bandwidth pricing](https://azure.microsoft.com/en-us/pricing/details/bandwidth/)
- [Azure Retail Prices API, Standard Data Transfer Out in East US](https://prices.azure.com/api/retail/prices?%24filter=meterName%20eq%20%27Standard%20Data%20Transfer%20Out%27%20and%20armRegionName%20eq%20%27eastus%27)
- [What is routing preference?](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/routing-preference-overview)
- [Configure routing preference for AKS with the Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/routing-preference-azure-kubernetes-service-cli)
- [Network routing preference for Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/network-routing-preference)
- [Plan and manage costs for Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-plan-manage-costs)
- [A guide to Azure data transfer pricing (Azure Networking Blog)](https://techcommunity.microsoft.com/blog/azurenetworkingblog/a-guide-to-azure-data-transfer-pricing/4374538)
- [Group and filter options in Cost analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [FOCUS cost and usage details schema](https://learn.microsoft.com/en-us/azure/cost-management-billing/dataset-schema/cost-usage-details-focus)
- [Cost Management REST API: Query - Usage](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Cost Management REST API: Dimensions - List](https://learn.microsoft.com/en-us/rest/api/cost-management/dimensions/list)
- [Azure CLI: az monitor metrics list](https://learn.microsoft.com/en-us/cli/azure/monitor/metrics?view=azure-cli-latest)
- [Azure CLI: az storage account](https://learn.microsoft.com/en-us/cli/azure/storage/account?view=azure-cli-latest)
- [Public IP address metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-network-publicipaddresses-metrics)
- [Optimize data costs (Azure Well-Architected Framework)](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/optimize-data-costs)
- [Azure CDN billing](https://learn.microsoft.com/en-us/azure/cdn/cdn-billing)
- [Azure Front Door pricing](https://azure.microsoft.com/en-us/pricing/details/frontdoor/)
- [Terraform azurerm_public_ip](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/public_ip)
- [Terraform azurerm_storage_account](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_account)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
