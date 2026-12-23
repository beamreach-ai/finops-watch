---
title: "RDS for PostgreSQL 12 End of Support 2027: Extended Support Doubles, How to Upgrade"
description: "RDS for PostgreSQL 12 Extended Support year 3 pricing starts 1 March 2027: list price doubles to $0.200 per vCPU-hour, $292.00 a month for a 2-vCPU instance in us-east-1. Upgrade to 17."
permalink: /rds-for-postgresql-12-end-of-support-2027/
date: 2026-12-23
---

# RDS for PostgreSQL 12 End of Support 2027: Extended Support Doubles, How to Upgrade

Amazon RDS for PostgreSQL 12 left standard support on 28 February 2025, and on 1 March 2027 its RDS Extended Support charge doubles from $0.100 to $0.200 per vCPU-hour at list price in us-east-1. Nothing else changes: instances keep running and RDS bills the new rate automatically. At list price, a 2-vCPU instance goes from $146.00 to $292.00 a month in Extended Support alone. The upgrade target is PostgreSQL 17, which every 12.22 build upgrades to directly.

*Published 23 December 2026.*

## The short version

- Deadline: 1 March 2027 is when RDS Extended Support year 3 pricing starts for PostgreSQL 12. Extended Support ends on 29 February 2028.
- Charge: list price in us-east-1 is $0.200 per vCPU-hour from 1 March 2027, up from $0.100. Multi-AZ standbys and read replicas are billed too.
- Who it affects: every RDS for PostgreSQL DB instance or Multi-AZ DB cluster whose engine version starts with `12.`, in any region or account. They have been paying the year 1 rate since 1 March 2025.
- Do now: list every PostgreSQL 12 instance across regions (commands below) and rehearse the upgrade to 17 on a restored copy of the least important one.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [RDS for PostgreSQL 12 End of Support 2027: Extended Support Doubles, How to Upgrade](https://beamreach.ai/docs/rds-for-postgresql-12-end-of-support-2027.html).

## Sources

- [RDS for PostgreSQL release calendar](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-release-calendar.html)
- [Amazon RDS for PostgreSQL pricing](https://aws.amazon.com/rds/postgresql/pricing/) and the [AWS Price List for Amazon RDS in us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.csv), publication of 18 December 2026
- [RDS Extended Support overview](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-overview.html) and [charges](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-charges.html)
- [Choosing a major version for an RDS for PostgreSQL upgrade](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.html) and [the major version upgrade process](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.Process.html)
- [Blue/Green Deployments overview](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-overview.html), [creating](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-creating.html) and [limitations](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-considerations.html)
- AWS CLI: [describe-db-instances](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-instances.html), [describe-db-major-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-major-engine-versions.html) and [ce get-dimension-values](https://docs.aws.amazon.com/cli/latest/reference/ce/get-dimension-values.html)
- [Terraform aws_db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
