---
title: "Application Gateway Standard Capacity Units on Your Azure Bill: How to Reduce It"
description: "Standard Capacity Units bill Application Gateway v2 by load: $0.008 per CU-hour list price (WAF_v2 $0.0144), plus Standard Fixed Cost. Common cause: a high minimum instance count. Fix: lower it."
permalink: /azure-bill-application-gateway/
date: 2026-12-24
---

# Application Gateway Standard Capacity Units on Your Azure Bill: How to Reduce It

Standard Capacity Units is the Azure Application Gateway v2 charge for capacity, at a list price of $0.008 per capacity unit per hour for Standard_v2 and $0.0144 for WAF_v2 in East US. It sits next to Standard Fixed Cost, a flat $0.20 per gateway-hour for Standard_v2 ($0.36 for WAF_v2). When Application Gateway v2 cost is high, the usual cause is a minimum instance count (or manual instance count) that reserves 10 capacity units per instance around the clock, whether or not traffic needs them.

*Published 24 December 2026.*

## The short version

- Line item: Meter category `Application Gateway`, Meter names `Standard Capacity Units` and `Standard Fixed Cost`. The product (`Application Gateway Standard v2` or `Application Gateway WAF v2`) tells you which SKU. Meter names carry no region prefix; the region is in the resource location and `armRegionName`.
- Price: list price $0.008 per capacity unit-hour (Standard_v2) or $0.0144 (WAF_v2), plus $0.20 or $0.36 per gateway-hour fixed, East US.
- Usually caused by: minimum instance count above 0 (each instance reserves 10 capacity units), manual scaling, WAF_v2 where Standard_v2 would do, and idle gateways left running.
- Biggest fix: set autoscaling with a minimum instance count that matches real traffic, and stop or delete gateways nobody uses.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Application Gateway Standard Capacity Units on Your Azure Bill: How to Reduce It](https://beamreach.ai/docs/azure-bill-application-gateway.html).

## Sources

- [Azure Application Gateway pricing](https://azure.microsoft.com/en-us/pricing/details/application-gateway/)
- [Azure Retail Prices API, Application Gateway meters in East US](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Application%20Gateway%27%20and%20armRegionName%20eq%20%27eastus%27)
- [Understanding pricing for Application Gateway and WAF](https://learn.microsoft.com/en-us/azure/application-gateway/understanding-pricing)
- [Autoscaling and zone-redundant Application Gateway v2](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-autoscaling-zone-redundant)
- [Application Gateway FAQ](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-faq)
- [Supported metrics for Microsoft.Network/applicationGateways](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-network-applicationgateways-metrics)
- [az network application-gateway CLI reference](https://learn.microsoft.com/en-us/cli/azure/network/application-gateway)
- [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Group and filter options in Cost analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [Terraform azurerm_application_gateway](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/application_gateway)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
