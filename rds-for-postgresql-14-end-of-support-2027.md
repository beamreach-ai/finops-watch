---
title: "RDS for PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade"
description: "RDS for PostgreSQL 14 standard support ends 28 February 2027. Instances are auto-enrolled in Extended Support: $146.00 a month at list price for a 2-vCPU instance in us-east-1. Upgrade to 17."
permalink: /rds-for-postgresql-14-end-of-support-2027/
date: 2026-12-22
---

# RDS for PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade

Amazon RDS for PostgreSQL 14 reaches the end of standard support on 28 February 2027, and from 1 March 2027 every instance still on 14 is automatically enrolled in RDS Extended Support and billed per vCPU-hour. At list price in us-east-1, a 2-vCPU db.m6g.large pays $146.00 a month in Extended Support, more than the $116.07 the instance itself costs. The upgrade target is PostgreSQL 17, with standard support until 28 February 2030.

*Published 22 December 2026.*

## The short version

- Deadline: 28 February 2027 is the RDS end of standard support for PostgreSQL 14. Extended Support year 1 pricing starts on 1 March 2027.
- Charge: list price in us-east-1 is $0.100 per vCPU-hour in years 1 and 2 and $0.200 in year 3 (the rate the pricing page shows; a PostgreSQL 14 entry is not published yet). Multi-AZ standbys and read replicas are billed too.
- Who it affects: every RDS for PostgreSQL DB instance or Multi-AZ DB cluster whose engine version starts with `14.`, in any region or account, including snapshots you restore after the date.
- Do now: list every PostgreSQL 14 instance across regions (commands below), then rehearse the upgrade to 17 on a restored copy of the least important one.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [RDS for PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade](https://beamreach.ai/docs/rds-for-postgresql-14-end-of-support-2027.html).

## Sources

- [RDS for PostgreSQL release calendar](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-release-calendar.html)
- [Amazon RDS for PostgreSQL pricing](https://aws.amazon.com/rds/postgresql/pricing/), its [rate data](https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/rds/USD/current/rds-postgresql-ondemand.json), and the [AWS Price List for Amazon RDS in us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.csv), publication of 18 December 2026
- [RDS Extended Support overview](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-overview.html), [charges](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-charges.html) and [viewing support dates](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-viewing-support-dates.html)
- [Major version upgrades for RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.html) and [the major version upgrade process](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.Process.html)
- [Blue/Green Deployments overview](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-overview.html), [creating](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-creating.html) and [limitations](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-considerations.html)
- [Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing/)
- AWS CLI: [describe-db-instances](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-instances.html), [describe-db-major-engine-versions](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-major-engine-versions.html) and [ce get-dimension-values](https://docs.aws.amazon.com/cli/latest/reference/ce/get-dimension-values.html)
- [Terraform aws_db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
