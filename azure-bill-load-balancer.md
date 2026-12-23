---
title: "Standard Data Processed on Your Azure Bill: What It Is and How to Reduce It"
description: "Standard Data Processed and LB Rules are Azure Load Balancer charges: $0.005 per GB and $0.025 an hour for the first 5 rules, list price. Common cause: AKS services. Fix: fewer LBs, rules, GB."
permalink: /azure-bill-load-balancer/
date: 2026-12-23
---

# Standard Data Processed on Your Azure Bill: What It Is and How to Reduce It

Standard Data Processed is the Azure Load Balancer charge for every GB that passes through a Standard load balancer, at a list price of $0.005 per GB, next to an hourly rules charge of $0.025 for the first 5 rules and $0.01 per extra rule. When an Azure load balancer cost is high, the usual cause is either heavy traffic (including outbound internet traffic from AKS nodes) or many rules: one rule per port of every Kubernetes `LoadBalancer` service, and many small load balancers that each pay the first-5 charge.

*Published 23 December 2026.*

## The short version

- Line item: meter category `Load Balancer`, Meter names `Standard Data Processed`, `Standard Included LB Rules and Outbound Rules` and `Standard Overage LB Rules and Outbound Rules`. The meter names carry no region prefix; the Retail Prices API lists them under region `Global`, one price for all public regions.
- Price: list price $0.005 per GB processed, $0.025 per load balancer hour for the first 5 rules (about $18.25 a month), $0.01 per extra rule per hour.
- Usually caused by: outbound and inbound traffic of AKS clusters, one rule per service port, unused load balancers that still have rules, and internal traffic routed through an internal load balancer.
- Biggest fix: delete load balancers nobody uses, put Kubernetes services behind one ingress, and keep chatty internal traffic off the load balancer.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Standard Data Processed on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-load-balancer.html).

## Sources

- [Azure Load Balancer pricing](https://azure.microsoft.com/en-us/pricing/details/load-balancer/)
- [Azure Retail Prices API, Load Balancer meters](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Load%20Balancer%27)
- [Azure Load Balancer SKUs](https://learn.microsoft.com/en-us/azure/load-balancer/skus)
- [Azure Load Balancer components](https://learn.microsoft.com/en-us/azure/load-balancer/components)
- [Load Balancer monitoring data reference](https://learn.microsoft.com/en-us/azure/load-balancer/monitor-load-balancer-reference)
- [Use a public Standard Load Balancer in AKS](https://learn.microsoft.com/en-us/azure/aks/load-balancer-standard)
- [Use an internal load balancer with AKS](https://learn.microsoft.com/en-us/azure/aks/internal-lb)
- [Cloud Provider Azure: LoadBalancer annotations](https://cloud-provider-azure.sigs.k8s.io/topics/loadbalancer/)
- [Azure NAT Gateway pricing](https://azure.microsoft.com/en-us/pricing/details/azure-nat-gateway/)
- [az network lb address-pool CLI reference](https://learn.microsoft.com/en-us/cli/azure/network/lb/address-pool)
- [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Group and filter options in Cost analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [Run a Resource Graph query with the Azure CLI](https://learn.microsoft.com/en-us/azure/governance/resource-graph/first-query-azurecli)
- [Lock resources to prevent changes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Terraform azurerm_lb](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/lb)
- [Terraform azurerm_lb_rule](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/lb_rule)
- [Terraform azurerm_lb_outbound_rule](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/lb_outbound_rule)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
