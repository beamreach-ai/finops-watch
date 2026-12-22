---
title: "Aurora PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade"
description: "Aurora PostgreSQL 14 standard support ends 28 February 2027. Clusters are auto-enrolled in RDS Extended Support: $292.00 a month at list price for two db.r6g.large in us-east-1. Upgrade to 17."
permalink: /aurora-postgresql-14-end-of-support-2027/
date: 2026-12-22
---

# Aurora PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade

Amazon Aurora PostgreSQL 14 reaches the end of standard support on 28 February 2027, and from 1 March 2027 every cluster still on 14 is automatically enrolled in RDS Extended Support and billed for it. At list price in us-east-1, a writer and one reader on db.r6g.large (4 vCPUs in total) add $292.00 a month, doubling in March 2029. The upgrade target is Aurora PostgreSQL 17, with standard support until 28 February 2030.

*Published 22 December 2026.*

## The short version

- Deadline: 28 February 2027 is the Aurora end of standard support for PostgreSQL 14. RDS Extended Support year 1 pricing starts on 1 March 2027.
- Charge: list price in us-east-1 for years 1 and 2 is $0.085 per ACU-hour (Serverless v2) or $0.100 per vCPU-hour (provisioned, the pricing page rate). Year 3 is double.
- Who it affects: every Aurora PostgreSQL cluster on an engine version starting with 14, in any region or account.
- Do now: list every Aurora PostgreSQL 14 cluster across regions (commands below), then rehearse the upgrade to 17 on a clone of the least important one.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Aurora PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade](https://beamreach.ai/docs/aurora-postgresql-14-end-of-support-2027.html).

## Sources

- [Aurora PostgreSQL release calendar](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraPostgreSQLReleaseNotes/aurorapostgresql-release-calendar.html)
- [Amazon Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/) and the [AWS Price List for Amazon RDS in us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.csv), publication of 18 December 2026
- [Amazon RDS Extended Support with Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support.html), [overview](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support-overview.html), [charges](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support-charges.html), [viewing enrolment](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support-viewing.html) and [viewing support dates](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support-viewing-support-dates.html)
- [Performing a major version upgrade](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.html) and [Aurora PostgreSQL upgrade targets](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_UpgradeDBInstance.PostgreSQL.UpgradeVersion.html)
- [Aurora Blue/Green Deployments overview](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments-overview.html), [creating](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments-creating.html) and [limitations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/blue-green-deployments-considerations.html)
- [Aurora reserved DB instances](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_WorkingWithReservedDBInstances.html) and [Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing/)
- AWS CLI: [describe-db-clusters](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-clusters.html), [describe-db-major-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-major-engine-versions.html), [modify-db-cluster](https://docs.aws.amazon.com/cli/latest/reference/rds/modify-db-cluster.html), [create-blue-green-deployment](https://docs.aws.amazon.com/cli/latest/reference/rds/create-blue-green-deployment.html) and [ce get-dimension-values](https://docs.aws.amazon.com/cli/latest/reference/ce/get-dimension-values.html)
- [Terraform aws_rds_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/rds_cluster)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
