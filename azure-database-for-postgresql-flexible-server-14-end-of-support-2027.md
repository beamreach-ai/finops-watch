---
title: "Azure Database for PostgreSQL 14 End of Support 2027: Extended Support Cost and Upgrade"
description: "Azure Database for PostgreSQL 14 leaves standard support on 31 January 2027. Extended Support starts automatically at $0.07 per vCore-hour list price, $102.20/month for 2 vCores. Upgrade to 17 or 18."
permalink: /azure-database-for-postgresql-flexible-server-14-end-of-support-2027/
date: 2026-12-11
---

# Azure Database for PostgreSQL 14 End of Support 2027: Extended Support Cost and Upgrade

Azure Database for PostgreSQL - Flexible Server 14 reaches the end of Azure standard support on 31 January 2027. On 1 February 2027 every PostgreSQL 14 server that is still running is enrolled in Extended Support automatically and billed for it, at a list price of $0.07 per vCore per hour in East US. For a 2 vCore General Purpose server that is $102.20 a month at list price, on top of the normal compute charge. The upgrade target is PostgreSQL 17 or 18, which Azure supports as an in-place major version upgrade from 14.

*Published 11 December 2026.*

## The short version

- Deadline: 31 January 2027 is the Azure standard support end date for PostgreSQL 14. Extended Support starts, and is charged, from 1 February 2027. The one-month free grace period Microsoft gave versions 11, 12 and 13 is not listed for 14.
- Charge: $0.07 per vCore per hour list price in East US, meter "Extended Support vCore". Year 3 is twice that rate. Stopped servers are not charged.
- Who it affects: every Azure Database for PostgreSQL - Flexible Server on major version 14, including read replicas, in every subscription.
- Do now: run the Resource Graph query below across all subscriptions, then the validate-only upgrade check on each 14 server.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Azure Database for PostgreSQL 14 End of Support 2027: Extended Support Cost and Upgrade](https://beamreach.ai/docs/azure-database-for-postgresql-flexible-server-14-end-of-support-2027.html).

## Sources

- [Azure Database for PostgreSQL Extended Support](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/extended-support)
- [Azure Database for PostgreSQL version support policy](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/concepts-version-policy)
- [Azure Retail Prices API, Extended Support meter, East US](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Azure%20Database%20for%20PostgreSQL%27%20and%20armRegionName%20eq%20%27eastus%27%20and%20contains(meterName,%27Extended%27)) and [Azure Database for PostgreSQL - Flexible Server pricing](https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/)
- [Major version upgrades in Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/concepts-major-version-upgrade), [Perform a major version upgrade](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-perform-major-version-upgrade) and [Run upgrade validation checks](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/how-to-run-upgrade-validation-checks)
- [Read replicas](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-read-replicas), [Reliability in Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server) and [release notes](https://learn.microsoft.com/en-us/azure/postgresql/release-notes/release-notes)
- [az postgres flexible-server CLI reference](https://learn.microsoft.com/en-us/cli/azure/postgres/flexible-server?view=azure-cli-latest) and [az graph query](https://learn.microsoft.com/en-us/cli/azure/graph?view=azure-cli-latest)
- [Microsoft.DBforPostgreSQL/flexibleServers ARM reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.dbforpostgresql/flexibleservers)
- [Cost analysis group and filter options](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/group-filter)
- [Prepay for compute with reserved capacity](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-reserved-pricing)
- [PostgreSQL versioning policy](https://www.postgresql.org/support/versioning/), [PostgreSQL 15](https://www.postgresql.org/docs/15/release-15.html), [16](https://www.postgresql.org/docs/16/release-16.html) and [17](https://www.postgresql.org/docs/17/release-17.html) release notes
- [Terraform azurerm_postgresql_flexible_server](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/postgresql_flexible_server)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
