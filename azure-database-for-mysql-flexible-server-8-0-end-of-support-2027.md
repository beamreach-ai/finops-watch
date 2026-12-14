---
title: "Azure Database for MySQL 8.0 End of Support 2027: Extended Support Cost, How to Upgrade"
description: "Azure Database for MySQL 8.0 leaves standard support on 31 January 2027. Extended Support then starts automatically at $0.07 per vCore-hour list price, $102.20 a month for 2 vCores. Upgrade to 8.4."
permalink: /azure-database-for-mysql-flexible-server-8-0-end-of-support-2027/
date: 2026-12-14
---

# Azure Database for MySQL 8.0 End of Support 2027: Extended Support Cost, How to Upgrade

Azure Database for MySQL - Flexible Server 8.0 reaches the end of Azure standard support on 31 January 2027. On 1 February 2027 every 8.0 server that is still running is enrolled in Extended Support automatically and billed for it, at a list price of $0.07 per vCore per hour in East US. For a 2 vCore General Purpose server that is $102.20 a month at list price, on top of the normal compute charge. The upgrade target is MySQL 8.4, which Azure supports as an in-place major version upgrade from 8.0.

*Published 14 December 2026.*

## The short version

- Deadline: 31 January 2027 is the Azure standard support end date for MySQL 8.0. Extended Support starts and is charged from 1 February 2027.
- Charge: $0.07 per vCore per hour list price in East US, meter "Extended Support vCore". Year 3 is twice that rate. Stopped servers are not charged.
- Who it affects: every Azure Database for MySQL - Flexible Server on version 8.0 (shown as 8.0.21 by the API), including read replicas and HA standbys, in every subscription.
- Do now: run the Resource Graph query below across all subscriptions, then upgrade the least important 8.0 server to 8.4 and test your clients against it.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Azure Database for MySQL 8.0 End of Support 2027: Extended Support Cost, How to Upgrade](https://beamreach.ai/docs/azure-database-for-mysql-flexible-server-8-0-end-of-support-2027.html).

## Sources

- [Azure Database for MySQL version support policy](https://learn.microsoft.com/en-us/azure/mysql/concepts-version-policy)
- [Azure Retail Prices API: Azure Database for MySQL Extended Support meter, East US](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Azure%20Database%20for%20MySQL%27%20and%20armRegionName%20eq%20%27eastus%27%20and%20contains(meterName,%27Extended%27)) and [Azure Database for MySQL - Flexible Server pricing](https://azure.microsoft.com/en-us/pricing/details/mysql/flexible-server/)
- [Major version upgrade in Azure Database for MySQL - Flexible Server](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/how-to-upgrade) and [September 2025 release notes](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/release-notes/september-2025)
- [az mysql flexible-server CLI reference](https://learn.microsoft.com/en-us/cli/azure/mysql/flexible-server?view=azure-cli-latest) and [az graph query](https://learn.microsoft.com/en-us/cli/azure/graph?view=azure-cli-latest)
- [Microsoft.DBforMySQL/flexibleServers ARM reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.dbformysql/flexibleservers)
- [Cost analysis group and filter options](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Prepay for Azure Database for MySQL - Flexible Server compute with reserved capacity](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concept-reserved-pricing)
- [What is new in MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html)
- [Terraform azurerm_mysql_flexible_server](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/mysql_flexible_server)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
