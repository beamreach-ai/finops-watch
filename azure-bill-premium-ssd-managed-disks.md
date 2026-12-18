---
title: "P10 LRS Disk on Your Azure Bill: What It Is and How to Reduce It"
description: "P10 LRS Disk is a 128 GiB Premium SSD managed disk at $19.71 a month list price in East US, billed by size, not use. Cause: unattached or oversized disks. Fix: delete, resize or use Standard SSD."
permalink: /azure-bill-premium-ssd-managed-disks/
date: 2026-12-18
---

# P10 LRS Disk on Your Azure Bill: What It Is and How to Reduce It

P10 LRS Disk is the monthly charge for one 128 GiB Premium SSD managed disk with locally redundant storage, at a list price of $19.71 a month in East US. Azure bills the provisioned size, not the data on it, prorated by the hour. When Azure managed disk cost is high, the usual reasons are disks left behind after VMs were deleted, disks on stopped VMs, and Premium SSD used where Standard SSD would do.

*Published 18 December 2026.*

## The short version

- Line item: Meter category `Storage`, Meter subcategory `Premium SSD Managed Disks`, Meter names such as `P10 LRS Disk` and `P30 LRS Disk`. The Standard SSD equivalent is `E10 LRS Disk` under `Standard SSD Managed Disks`. The region is in the Meter region column, not the name; zone-redundant disks show as `P10 ZRS Disk`.
- Price: list price per disk per month in East US: $19.71 for `P10 LRS Disk` (128 GiB), $135.17 for `P30 LRS Disk` (1,024 GiB), $9.60 for `E10 LRS Disk` (128 GiB) plus transactions.
- Usually caused by: unattached disks, disks on deallocated VMs, disks sized larger than the data, and Premium SSD on dev or quiet workloads.
- Biggest fix: delete unattached disks after a snapshot, then move quiet disks to Standard SSD.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [P10 LRS Disk on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-premium-ssd-managed-disks.html).

## Sources

- [Azure managed disks pricing](https://azure.microsoft.com/en-us/pricing/details/managed-disks/)
- [Azure Retail Prices API, P10 LRS Disk](https://prices.azure.com/api/retail/prices?$filter=meterName%20eq%20%27P10%20LRS%20Disk%27%20and%20priceType%20eq%20%27Consumption%27)
- [Azure Retail Prices API, P30 LRS Disk](https://prices.azure.com/api/retail/prices?$filter=meterName%20eq%20%27P30%20LRS%20Disk%27)
- [Azure Retail Prices API, E10 LRS Disk](https://prices.azure.com/api/retail/prices?$filter=meterName%20eq%20%27E10%20LRS%20Disk%27%20and%20priceType%20eq%20%27Consumption%27)
- [Azure Retail Prices API, Premium SSD v2 in East US](https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27eastus%27%20and%20productName%20eq%20%27Azure%20Premium%20SSD%20v2%27)
- [Understand Azure Disk Storage billing](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-understand-billing)
- [Azure managed disk types](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types)
- [Performance tiers for managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-change-performance)
- [Change the performance tier of a disk](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-performance-tiers)
- [Change the disk type of a managed disk](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-convert-types)
- [Expand virtual hard disks on a Linux VM](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/expand-disks)
- [Find and delete unattached managed disks with the Azure CLI](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/find-unattached-disks)
- [Find unattached disks in the Azure portal](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-find-unattached-portal)
- [Azure Disk Storage reservations](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-reserved-capacity)
- [Virtual machine states and billing](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
- [Supported metrics for Microsoft.Compute/disks](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-compute-disks-metrics)
- [Supported metrics for Microsoft.Compute/virtualMachines](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-compute-virtualmachines-metrics)
- [az disk reference](https://learn.microsoft.com/en-us/cli/azure/disk)
- [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Cost Management Dimensions API](https://learn.microsoft.com/en-us/rest/api/cost-management/dimensions/list)
- [Cost analysis group and filter options](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [Terraform azurerm_managed_disk](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/managed_disk)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
