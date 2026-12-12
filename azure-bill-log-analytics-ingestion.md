---
title: "Pay-as-you-go Data Ingestion on Your Azure Bill: What It Is and How to Reduce It"
description: "Pay-as-you-go Data Ingestion is Azure Log Analytics billing per GB of logs, $2.30 list price in East US. Usual cause: container and diagnostic logs. Fix: filter, Basic Logs, commitment tier."
permalink: /azure-bill-log-analytics-ingestion/
date: 2026-12-12
---

# Pay-as-you-go Data Ingestion on Your Azure Bill: What It Is and How to Reduce It

Pay-as-you-go Data Ingestion is the Azure Monitor charge for every GB of log data written to Analytics tables in a Log Analytics workspace, at a list price of $2.30 per GB in East US after the first 5 GB a month per billing account. When people ask why Log Analytics is so expensive, the answer is usually volume: AKS container logs, diagnostic settings sending every log category, and chatty Application Insights telemetry, all billed at the same per-GB rate.

*Published 12 December 2026.*

## The short version

- Line item: Meter category `Log Analytics`, Meter name `Pay-as-you-go Data Ingestion`, renamed `Analytics Logs Pay-as-you-go Data Ingestion`; the Azure Retail Prices API lists it as `Analytics Logs Data Ingestion`. Each Azure region has its own meter (its own `MeterId`), so the region shows in Meter region, not in the name.
- Price: list price $2.30 per GB in East US and West US 2, $2.99 in West Europe, $3.34 in Australia East. The first 5 GB a month per billing account are free.
- Usually caused by: AKS Container insights logs (`ContainerLogV2`), diagnostic settings with all log categories, Application Insights traces and dependencies, verbose Windows events, Syslog or custom logs.
- Biggest fix: find the top tables in the `Usage` table, stop or filter what nobody queries, move debug-grade tables to Basic Logs ($0.50 per GB list price), and above about 85 GB a day use a commitment tier.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Pay-as-you-go Data Ingestion on Your Azure Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/azure-bill-log-analytics-ingestion.html).

## Sources

- [Azure Monitor pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/)
- [Azure Retail Prices API, Analytics Logs Data Ingestion](https://prices.azure.com/api/retail/prices?$filter=meterName%20eq%20%27Analytics%20Logs%20Data%20Ingestion%27)
- [Azure Monitor billing meters](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/cost-meters)
- [Azure Monitor Logs cost calculations and options](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs)
- [Analyze usage in a Log Analytics workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/analyze-usage)
- [Monitor usage and estimated costs in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/cost-usage)
- [Set daily cap on Log Analytics workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/daily-cap)
- [Select a table plan](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-table-plans)
- [Query data in Basic and Auxiliary tables](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/basic-logs-query)
- [Transformations in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-transformations)
- [Diagnostic settings in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings)
- [Optimize costs in Container insights](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-cost)
- [Sampling in Azure Monitor Application Insights with OpenTelemetry](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-sampling)
- [Microsoft Sentinel billing](https://learn.microsoft.com/en-us/azure/sentinel/billing)
- [Usage table reference](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/usage)
- [Cost Management REST API: Query - Usage](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- [Understand usage details fields](https://learn.microsoft.com/en-us/azure/cost-management-billing/automate/understand-usage-details-fields)
- [Azure CLI: az monitor log-analytics](https://learn.microsoft.com/en-us/cli/azure/monitor/log-analytics?view=azure-cli-latest)
- [Azure CLI: az monitor log-analytics workspace table](https://learn.microsoft.com/en-us/cli/azure/monitor/log-analytics/workspace/table?view=azure-cli-latest)
- [Azure CLI: az monitor diagnostic-settings](https://learn.microsoft.com/en-us/cli/azure/monitor/diagnostic-settings?view=azure-cli-latest)
- [Terraform azurerm_log_analytics_workspace](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/log_analytics_workspace)
- [Terraform azurerm_log_analytics_workspace_table](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/log_analytics_workspace_table)
- [Terraform azurerm_monitor_diagnostic_setting](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_diagnostic_setting)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
