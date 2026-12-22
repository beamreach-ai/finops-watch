---
title: "Aurora PostgreSQL 12 End of Support 2027: Extended Support Doubles, How to Upgrade"
description: "Aurora PostgreSQL 12 Extended Support doubles on 1 March 2027 to $0.200 per vCPU-hour list price: $584.00 a month for a db.r6g.large writer and reader in us-east-1. Upgrade to 17."
permalink: /aurora-postgresql-12-end-of-support-2027/
date: 2026-12-22
---

# Aurora PostgreSQL 12 End of Support 2027: Extended Support Doubles, How to Upgrade

On 1 March 2027 the RDS Extended Support charge for Amazon Aurora PostgreSQL 12 doubles, from $0.100 to $0.200 per vCPU-hour at list price, with no action from AWS or from you. Aurora PostgreSQL 12 left standard support on 28 February 2025, so every cluster still on 12 is already enrolled and billed. At list price in us-east-1, a db.r6g.large writer and reader go from $292.00 to $584.00 a month. The upgrade target is Aurora PostgreSQL 17, supported until 28 February 2030.

*Published 22 December 2026.*

## The short version

- Deadline: 1 March 2027 is the start of RDS Extended Support year 3 pricing for Aurora PostgreSQL 12. Extended Support ends on 29 February 2028.
- Charge: list price in us-east-1 is $0.10 per vCPU-hour in years 1 and 2 and $0.20 per vCPU-hour in year 3, on every provisioned instance in the cluster.
- Who it affects: every Aurora PostgreSQL cluster on an engine version starting with 12, in any region or account. Serverless v2 does not run 12, so this is provisioned instances only.
- Do now: list every Aurora PostgreSQL 12 cluster across regions (commands below), then rehearse the upgrade to 17 on a clone of the least important one.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Aurora PostgreSQL 12 End of Support 2027: Extended Support Doubles, How to Upgrade](https://beamreach.ai/docs/aurora-postgresql-12-end-of-support-2027.html).

## Sources

- [Aurora PostgreSQL release calendar](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraPostgreSQLReleaseNotes/aurorapostgresql-release-calendar.html)
- [Amazon Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/) and the [AWS Price List for Amazon RDS in us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.csv), publication of 18 December 2026
- [Amazon RDS Extended Support with Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support.html), [overview](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support-overview.html), [charges](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support-charges.html) and [viewing support dates](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support-viewing-support-dates.html)
- [Performing a major version upgrade](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.html) and [Aurora PostgreSQL upgrade targets](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.PostgreSQL.UpgradeVersion.html)
- [Aurora Blue/Green Deployments overview](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments-overview.html), [supported versions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.Aurora_Fea_Regions_DB-eng.Feature.BlueGreenDeployments.html), [creating](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments-creating.html) and [limitations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments-considerations.html)
- [Aurora serverless supported versions](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.Aurora_Fea_Regions_DB-eng.Feature.ServerlessV2.html) and [DB instance class hardware specifications](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.DBInstanceClass.Summary.html)
- [Aurora reserved DB instances](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithReservedDBInstances.html) and [Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing/)
- AWS CLI: [describe-db-clusters](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-clusters.html), [describe-db-major-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-major-engine-versions.html), [describe-pending-maintenance-actions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-pending-maintenance-actions.html), [modify-db-cluster](https://docs.aws.amazon.com/cli/latest/reference/rds/modify-db-cluster.html), [create-blue-green-deployment](https://docs.aws.amazon.com/cli/latest/reference/rds/create-blue-green-deployment.html) and [ce get-dimension-values](https://docs.aws.amazon.com/cli/latest/reference/ce/get-dimension-values.html)
- [Terraform aws_rds_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/rds_cluster)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
