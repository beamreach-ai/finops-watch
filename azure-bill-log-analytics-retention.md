---
title: "Analytics Logs Data Retention on Your Azure Bill: What It Is and How to Reduce It"
description: "Analytics Logs Data Retention bills each GB a Log Analytics workspace keeps past its free 31 days, $0.10 per GB a month list price in East US. Cause: long retention. Fix: shorten it or use long-term."
permalink: /azure-bill-log-analytics-retention/
date: 2026-12-15
---

# Analytics Logs Data Retention on Your Azure Bill: What It Is and How to Reduce It

Analytics Logs Data Retention is the Azure Monitor charge for keeping log data in a Log Analytics workspace longer than the period included with ingestion, which is 31 days (90 days with Microsoft Sentinel or for Application Insights data). The list price is $0.10 per GB per month in East US, billed daily. When the Log Analytics retention cost is high, it is almost always because a workspace or its busiest tables are set to keep searchable data for a year or two.

*Published 15 December 2026.*

## The short version

- Line item: Meter category `Log Analytics`, Meter name `Analytics Logs Data Retention` (Retail Prices API), also shown as `Pay-as-you-go Data Retention`, `Analytics Logs Retention` or plain `Data Retention` (classic Application Insights). It is a regional meter, so the region is in the Meter region column, not in the name. Long-term retention bills separately as `Data Archive`, now `Long-term Retention`.
- Price: list price $0.10 per GB per month in East US and West US 2, $0.13 in West Europe and UK South, $0.20 in Brazil South. Long-term retention is $0.02 per GB per month in East US.
- Usually caused by: workspace retention raised to 365 or 730 days "for compliance", applied to every table, including noisy ones nobody queries after a week.
- Biggest fix: keep 31 or 90 days of analytics retention and move the rest of the required period to long-term retention, table by table.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Analytics Logs Data Retention on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-log-analytics-retention.html).

## Sources

- [Azure Monitor pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/)
- [Azure Retail Prices API, Analytics Logs Data Retention](https://prices.azure.com/api/retail/prices?$filter=meterName%20eq%20%27Analytics%20Logs%20Data%20Retention%27%20and%20serviceName%20eq%20%27Log%20Analytics%27)
- [Azure Retail Prices API, Data Archive](https://prices.azure.com/api/retail/prices?$filter=meterName%20eq%20%27Data%20Archive%27%20and%20serviceName%20eq%20%27Azure%20Monitor%27)
- [Azure Retail Prices API, Log Analytics meters in East US](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Log%20Analytics%27%20and%20armRegionName%20eq%20%27eastus%27)
- [Azure Monitor billing meter names](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/cost-meters)
- [Azure Monitor Logs cost calculations and options](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs)
- [Manage data retention in a Log Analytics workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure)
- [Analyze usage in a Log Analytics workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/analyze-usage)
- [Group and filter options in Cost analysis](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [Cost Management REST API: Query - Usage](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Cost Management REST API: Dimensions - List](https://learn.microsoft.com/en-us/rest/api/cost-management/dimensions/list)
- [Azure CLI: az monitor log-analytics workspace](https://learn.microsoft.com/en-us/cli/azure/monitor/log-analytics/workspace?view=azure-cli-latest)
- [Azure CLI: az monitor log-analytics workspace table](https://learn.microsoft.com/en-us/cli/azure/monitor/log-analytics/workspace/table?view=azure-cli-latest)
- [Azure CLI: az monitor log-analytics query](https://learn.microsoft.com/en-us/cli/azure/monitor/log-analytics?view=azure-cli-latest)
- [Terraform azurerm_log_analytics_workspace_table](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/log_analytics_workspace_table)
- [Terraform azurerm_log_analytics_workspace](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/log_analytics_workspace)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
