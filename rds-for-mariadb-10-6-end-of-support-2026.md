---
title: "Amazon RDS for MariaDB 10.6 End of Support 2026: No Extended Support, How to Upgrade"
description: "Amazon RDS for MariaDB 10.6 reaches RDS end of standard support on 31 December 2026. MariaDB has no RDS Extended Support and no new fee. The only exit is upgrading to 11.4, supported to May 2029."
permalink: /rds-for-mariadb-10-6-end-of-support-2026/
date: 2026-11-30
---

# Amazon RDS for MariaDB 10.6 End of Support 2026: No Extended Support, How to Upgrade

Amazon RDS for MariaDB 10.6 reaches RDS end of standard support on 31 December 2026, six months after the MariaDB community end of life on 6 July 2026. Unlike RDS for MySQL and PostgreSQL, MariaDB has no RDS Extended Support, so no extended support charge appears on the bill. Instead the version becomes unsupported, and AWS policy for deprecated major versions is to stop new creates and eventually upgrade remaining instances itself. The upgrade target is MariaDB 11.4, supported on RDS until May 2029, reachable in one in-place or blue/green step from 10.6.

*Published 30 November 2026.*

## The short version

- Deadline: 31 December 2026. RDS end of standard support for MariaDB 10.6 and its listed minor versions.
- Charge: no charge. AWS documents RDS Extended Support for RDS for MySQL and RDS for PostgreSQL only. There is no paid way to stay on 10.6.
- Who it affects: anyone with an RDS for MariaDB instance whose engine version starts with 10.6, in any region or account. Anyone still on 10.5 passed its date on 31 August 2026.
- Do now: list every MariaDB instance and its version across regions (command below), then upgrade the least important one to 11.4 with a blue/green deployment.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Amazon RDS for MariaDB 10.6 End of Support 2026: No Extended Support, How to Upgrade](https://beamreach.ai/docs/rds-for-mariadb-10-6-end-of-support-2026.html).

## Sources

- [MariaDB on Amazon RDS versions](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MariaDB.Concepts.VersionMgmt.html)
- [Supported versions for RDS Extended Support](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-versions.html) and [Amazon RDS Extended Support](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support.html)
- [Amazon RDS for MariaDB pricing](https://aws.amazon.com/rds/mariadb/pricing/) and [AWS pricing data for RDS for MariaDB on-demand](https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/rds/USD/current/rds-mariadb-ondemand.json), published 27 November 2026
- [Amazon RDS FAQ](https://aws.amazon.com/rds/faqs/)
- [Upgrading the MariaDB DB engine](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.MariaDB.html), [Major version upgrades for MariaDB](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.MariaDB.Major.html) and [Upgrading a DB instance engine version](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.Upgrading.html)
- [Amazon RDS Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html), [supported engines](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RDS_Fea_Regions_DB-eng.Feature.BlueGreenDeployments.html) and [creating a blue/green deployment](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-creating.html)
- [Working with reserved DB instances](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithReservedDBInstances.html)
- [AWS CLI describe-db-instances](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-instances.html) and [describe-db-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-engine-versions.html)
- [Cost Explorer filtering](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html) and [Cost Explorer API GetDimensionValues](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetDimensionValues.html)
- [MariaDB: upgrading from 10.6 to 10.11](https://mariadb.com/kb/en/upgrading-from-mariadb-10-6-to-mariadb-10-11/) and [10.11 to 11.4](https://mariadb.com/kb/en/upgrading-from-mariadb-10-11-to-mariadb-11-4/)
- [Terraform aws_db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
