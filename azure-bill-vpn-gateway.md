---
title: "VpnGw1 on Your Azure Bill: What It Is and How to Reduce It"
description: "VpnGw1 is the hourly fee for an Azure VPN gateway: $0.19 an hour list price ($138.70 a month) in East US. Usual cause: a gateway per VNet running 24/7. Fix: delete idle ones and right-size."
permalink: /azure-bill-vpn-gateway/
date: 2026-12-26
---

# VpnGw1 on Your Azure Bill: What It Is and How to Reduce It

VpnGw1 on your Azure bill is the hourly fee for one Azure VPN gateway of the VpnGw1 size, at a list price of $0.19 per hour, or $138.70 for a 730-hour month, in East US. VpnGw2 is the next size up at $0.49 an hour. The gateway bills every hour it is provisioned, with or without traffic, so Azure VPN Gateway cost is usually high because of gateways nobody uses, one gateway per virtual network, or a bigger SKU than the traffic needs.

*Published 26 December 2026.*

## The short version

- Line item: Meter category `VPN Gateway`, Meter names `VpnGw1`, `VpnGw2`, and their zone-redundant versions `VpnGw1AZ`, `VpnGw2AZ`. Nearby: `S2S Connection`, `P2S Connection`, `Basic Gateway`. Meter names carry no region prefix; the region is in the resource location and `armRegionName`.
- Price: list price $0.19 per hour for `VpnGw1`, $0.21 for `VpnGw1AZ`, $0.49 for `VpnGw2`, $0.54 for `VpnGw2AZ`, East US, and the same in the other regions checked.
- Usually caused by: gateways left in old or test networks, a gateway in every VNet or environment, a VpnGw2 where the traffic fits a VpnGw1, and extra tunnels or VPN users above the included counts.
- Biggest fix: delete gateways with no connections, share one gateway per region, and size down to the smallest SKU your measured bandwidth fits.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [VpnGw1 on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-vpn-gateway.html).

## Sources

- [Azure VPN Gateway pricing](https://azure.microsoft.com/en-us/pricing/details/vpn-gateway/)
- [Azure Retail Prices API, VPN Gateway meters in East US](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27VPN%20Gateway%27%20and%20armRegionName%20eq%20%27eastus%27)
- [Azure Retail Prices API, public IP meters in East US](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Virtual%20Network%27%20and%20armRegionName%20eq%20%27eastus%27%20and%20productName%20eq%20%27IP%20Addresses%27)
- [About VPN Gateway SKUs](https://learn.microsoft.com/en-us/azure/vpn-gateway/about-gateway-skus)
- [VPN Gateway SKU consolidation and migration](https://learn.microsoft.com/en-us/azure/vpn-gateway/gateway-sku-consolidation)
- [Resize or change VPN gateway SKUs](https://learn.microsoft.com/en-us/azure/vpn-gateway/gateway-sku-upgrade)
- [VPN Gateway FAQ](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-vpn-faq)
- [Supported metrics for Microsoft.Network/virtualNetworkGateways](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-network-virtualnetworkgateways-metrics)
- [az network vnet-gateway CLI reference](https://learn.microsoft.com/en-us/cli/azure/network/vnet-gateway)
- [az network vpn-connection CLI reference](https://learn.microsoft.com/en-us/cli/azure/network/vpn-connection)
- [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Group and filter options in Cost analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [Virtual Network pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-network/)
- [Terraform azurerm_virtual_network_gateway](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network_gateway)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
