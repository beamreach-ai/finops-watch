---
title: "LRS Snapshots on Your Azure Bill: What It Is and How to Reduce It"
description: "LRS Snapshots bills Azure managed disk snapshots per GB of used data a month, $0.05 list price in East US. Common cause: old snapshots nobody deletes. Fix: delete orphans, go incremental."
permalink: /azure-bill-disk-snapshots/
date: 2026-12-19
---

# LRS Snapshots on Your Azure Bill: What It Is and How to Reduce It

LRS Snapshots (and its twin ZRS Snapshots) is the Azure charge for storing managed disk snapshots, billed per GB of used data per month at a list price of $0.05 in East US on Standard storage. When Azure snapshot cost is high, the usual cause is snapshots that outlive their purpose: manual or scripted copies nobody deletes, full snapshots taken every day instead of incremental ones, and snapshots left behind after the disk or VM is gone.

*Published 19 December 2026.*

## The short version

- Line item: Meter category `Storage`, Meter names `LRS Snapshots` and `ZRS Snapshots` (people often search the singular, "LRS Snapshot"). The Meter subcategory names the storage the snapshot sits on: `Standard HDD Managed Disks` for incremental and standard full snapshots, `Premium SSD Managed Disks` for full snapshots kept on Premium storage. The region is in the Meter region column, not in the name.
- Price: list price per GB per month in East US: $0.05 for `LRS Snapshots` and `ZRS Snapshots` on Standard storage; $0.132 (LRS) and $0.198 (ZRS) for full snapshots on Premium storage.
- Usually caused by: snapshots kept long after they were needed, daily full snapshots, snapshots of deleted disks, and Azure Backup instant restore snapshots.
- Biggest fix: delete snapshots that no longer have an owner or a source, and take incremental snapshots with a retention rule.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [LRS Snapshots on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-disk-snapshots.html).

## Sources

- [Azure managed disks pricing](https://azure.microsoft.com/en-us/pricing/details/managed-disks/)
- [Azure Retail Prices API, LRS Snapshots and ZRS Snapshots](https://prices.azure.com/api/retail/prices?$filter=meterName%20eq%20%27LRS%20Snapshots%27%20or%20meterName%20eq%20%27ZRS%20Snapshots%27)
- [Create an incremental snapshot for managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-incremental-snapshots)
- [Azure Backup instant restore capability](https://learn.microsoft.com/en-us/azure/backup/backup-instant-restore-capability)
- [Overview of Azure Disk Backup](https://learn.microsoft.com/en-us/azure/backup/disk-backup-overview)
- [az snapshot CLI reference](https://learn.microsoft.com/en-us/cli/azure/snapshot)
- [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Group and filter options in Cost analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [Run a Resource Graph query with the Azure CLI](https://learn.microsoft.com/en-us/azure/governance/resource-graph/first-query-azurecli)
- [Lock resources to prevent changes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Azure Disk Storage reservations](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-reserved-capacity)
- [Terraform azurerm_snapshot](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/snapshot)
- [Terraform azurerm_backup_policy_vm](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/backup_policy_vm)
- [Terraform azurerm_data_protection_backup_policy_disk](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/data_protection_backup_policy_disk)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
