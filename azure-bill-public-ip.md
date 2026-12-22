---
title: "Standard IPv4 Static Public IP on Your Azure Bill: What It Is and How to Reduce It"
description: "Standard IPv4 Static Public IP is Azure's hourly charge for each public IPv4 address, $0.005 an hour list price in East US. Common cause: unattached IPs. Fix: delete them, share one IP."
permalink: /azure-bill-public-ip/
date: 2026-12-22
---

# Standard IPv4 Static Public IP on Your Azure Bill: What It Is and How to Reduce It

Standard IPv4 Static Public IP is the Azure charge for keeping a Standard SKU public IPv4 address, billed per address per hour at a list price of $0.005 in East US, about $3.65 a month each. When an Azure public IP cost is high, the usual cause is many addresses: IPs left behind after the VM or load balancer was deleted, a public IP on every VM or scale set instance, and one IP per Kubernetes service.

*Published 22 December 2026.*

## The short version

- Line item: service (meter category) `Virtual Network`, product `IP Addresses`, Meter name `Standard IPv4 Static Public IP`. Older resources show `Basic IPv4 Dynamic Public IP` or `Basic IPv4 Static Public IP`. The meter names carry no region prefix; the region is in the Meter region / `armRegionName` column.
- Price: list price $0.005 per IP per hour in East US for Standard (about $3.65 a month), $0.004 for Basic dynamic, $0.0036 for Basic static.
- Usually caused by: unattached IPs that are never deleted, a public IP on every VM, one public IP per AKS `LoadBalancer` service, and Public IP prefixes that are billed in full from creation.
- Biggest fix: delete unattached IPs, and put VMs behind one shared entry and exit point instead of one IP each.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Standard IPv4 Static Public IP on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-public-ip.html).

## Sources

- [Azure IP addresses pricing](https://azure.microsoft.com/en-us/pricing/details/ip-addresses/)
- [Azure Retail Prices API, IP Addresses in East US](https://prices.azure.com/api/retail/prices?$filter=productName%20eq%20%27IP%20Addresses%27%20and%20armRegionName%20eq%20%27eastus%27)
- [Public IP addresses in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)
- [Upgrade Basic public IP addresses to Standard SKU](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-basic-upgrade-guidance)
- [Use a public Standard Load Balancer in AKS](https://learn.microsoft.com/en-us/azure/aks/load-balancer-standard)
- [Use an internal load balancer with AKS](https://learn.microsoft.com/en-us/azure/aks/internal-lb)
- [Use instance-level public IPs in AKS](https://learn.microsoft.com/en-us/azure/aks/use-node-public-ips)
- [Azure NAT Gateway pricing](https://azure.microsoft.com/en-us/pricing/details/azure-nat-gateway/)
- [az network public-ip CLI reference](https://learn.microsoft.com/en-us/cli/azure/network/public-ip)
- [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Group and filter options in Cost analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [Run a Resource Graph query with the Azure CLI](https://learn.microsoft.com/en-us/azure/governance/resource-graph/first-query-azurecli)
- [Lock resources to prevent changes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Terraform azurerm_public_ip](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/public_ip)
- [Terraform azurerm_public_ip_prefix](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/public_ip_prefix)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
