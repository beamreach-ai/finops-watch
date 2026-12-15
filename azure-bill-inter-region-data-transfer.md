---
title: "Intra Continent Data Transfer Out on Your Azure Bill: What It Is and How to Reduce It"
description: "Intra Continent Data Transfer Out is the Azure inter-region data transfer meter, $0.02 per GB list price within North America or Europe. Cause: app and data in different regions. Fix: colocate."
permalink: /azure-bill-inter-region-data-transfer/
date: 2026-12-15
---

# Intra Continent Data Transfer Out on Your Azure Bill: What It Is and How to Reduce It

Intra Continent Data Transfer Out is the Azure charge for data sent from one Azure region to another, billed per GB under Meter category Bandwidth and Meter subcategory Bandwidth Inter-Region. The list price is $0.02 per GB between regions within North America or within Europe, $0.08 within Asia, Oceania or Middle East and Africa, and $0.16 within South America; crossing continents from North America or Europe is $0.05 per GB. It is large when an application in one region talks to a database or storage account in another all day, or when backups and replication copy terabytes across regions.

*Published 15 December 2026.*

## The short version

- Line item: Meter category `Bandwidth`, Meter subcategory `Bandwidth Inter-Region`, Meter name `Intra Continent Data Transfer Out` with the continent in Meter region (North America, Europe, Asia, Oceania, Middle East And Africa, South America). Cross-continent traffic bills as `Inter Continent Data Transfer Out - NAM or EU To Any` (or `- ASIA To Any`, `- MEA To Any`, `- LATAM To Any`) with Meter region Intercontinental. Some bills show the same traffic as `Standard Inter-Region Data Transfer` under subcategory `Rtn Preference: MGN`.
- Price: list price $0.02 per GB from a North America or Europe region to another region on the same continent, $0.05 per GB to another continent. Asia, Oceania and Middle East and Africa are $0.08 per GB either way; South America is $0.16. Inbound is free.
- Usually caused by: VMs or AKS in one region calling a database or storage account in another, geo-replication and cross-region backups, logs shipped to a central region, Cosmos DB multi-region accounts.
- Biggest fix: put the pieces that talk to each other in the same region, then cut the bytes of what must still cross regions.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Intra Continent Data Transfer Out on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-inter-region-data-transfer.html).

## Sources

- [Azure bandwidth pricing](https://azure.microsoft.com/en-us/pricing/details/bandwidth/)
- [Azure Retail Prices API, meters containing "Continent"](https://prices.azure.com/api/retail/prices?%24filter=contains(meterName,%20%27Continent%27))
- [Azure Retail Prices API, Standard Inter-Region Data Transfer](https://prices.azure.com/api/retail/prices?%24filter=meterName%20eq%20%27Standard%20Inter-Region%20Data%20Transfer%27)
- [Azure Virtual Network pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-network/)
- [Azure Cosmos DB network bandwidth](https://learn.microsoft.com/en-us/azure/cosmos-db/network-bandwidth)
- [Plan and manage costs for Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-plan-manage-costs)
- [Change how a storage account is replicated](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-migration)
- [Azure region pairs and nonpaired regions](https://learn.microsoft.com/en-us/azure/reliability/regions-paired)
- [Optimize data costs (Azure Well-Architected Framework)](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/optimize-data-costs)
- [Group and filter options in Cost analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [FOCUS cost and usage details schema](https://learn.microsoft.com/en-us/azure/cost-management-billing/dataset-schema/cost-usage-details-focus)
- [Cost Management REST API: Query - Usage](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Cost Management REST API: Dimensions - List](https://learn.microsoft.com/en-us/rest/api/cost-management/dimensions/list)
- [Azure CLI: az network vnet peering](https://learn.microsoft.com/en-us/cli/azure/network/vnet/peering?view=azure-cli-latest)
- [Azure CLI: az storage account](https://learn.microsoft.com/en-us/cli/azure/storage/account?view=azure-cli-latest)
- [Azure CLI: az monitor metrics list](https://learn.microsoft.com/en-us/cli/azure/monitor/metrics?view=azure-cli-latest)
- [Virtual machine metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-compute-virtualmachines-metrics)
- [Storage account metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-storage-storageaccounts-metrics)
- [Terraform azurerm_storage_account](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_account)
- [Terraform azurerm_virtual_network_peering](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network_peering)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
