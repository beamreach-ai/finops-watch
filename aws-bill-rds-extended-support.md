---
title: "RDS Extended Support Charges on Your AWS Bill: What It Is and How to Reduce It"
description: "RDS Extended Support bills $0.100 per vCPU-hour (list price, us-east-1) for databases on a major version past end of standard support, such as MySQL 8.0. The fix is a major version upgrade."
permalink: /aws-bill-rds-extended-support/
date: 2026-12-12
---

# RDS Extended Support Charges on Your AWS Bill: What It Is and How to Reduce It

RDS Extended Support is an extra hourly charge AWS adds to every RDS for MySQL, RDS for PostgreSQL and Aurora database still running a major version past its end of standard support date. At list price in us-east-1 it is $0.100 per vCPU-hour in years 1 and 2 and $0.200 per vCPU-hour in year 3, on top of the normal instance price. It is usually large because MySQL 8.0, MySQL 5.7, PostgreSQL 11 to 13 or Aurora MySQL 2 databases were never upgraded, and every vCPU of every primary, standby and read replica is charged. If you are asking "why is my RDS bill higher since August 2026", MySQL 8.0 entered Extended Support on 1 August 2026.

*Published 12 December 2026.*

## The short version

- Line item: `ExtendedSupport:Yr1-Yr2:MySQL8.0`, `ExtendedSupport:Yr3:MySQL5.7`, `ExtendedSupport:Yr1-Yr2:PostgreSQL13`, `ExtendedSupport:Yr1-Yr2:AuroraMySQL2` and similar, under the service Amazon Relational Database Service. us-east-1 has no prefix; other regions add one: `USE2-ExtendedSupport:Yr1-Yr2:MySQL8.0`, `USW2-...`, `EU-...` (Ireland), `EUC1-...`, `APS1-...`. Aurora Serverless v2 uses `ExtendedSupport:Yr1-Yr2:ASv2:AuroraPostgreSQL13` or `ASv2-ExtendedSupport:Yr1-Yr2:AuroraPostgreSQL13`.
- Price: $0.100 per vCPU-hour in years 1 and 2, $0.200 per vCPU-hour in year 3, list price, us-east-1. Aurora Serverless v2: $0.085 per ACU-hour (years 1 and 2) and $0.170 (year 3).
- Usually caused by: databases left on a major version after its RDS end of standard support date. RDS enrolls them automatically; the CLI, API and CloudFormation default to enrolled.
- Biggest fix: a major version upgrade to a version under standard support. Deleting databases nobody uses also stops the charge.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [RDS Extended Support Charges on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-rds-extended-support.html).

## Sources

- [Amazon RDS pricing](https://aws.amazon.com/rds/pricing/)
- [Amazon RDS for PostgreSQL pricing (Extended Support FAQ)](https://aws.amazon.com/rds/postgresql/pricing/)
- [Amazon RDS for MySQL pricing](https://aws.amazon.com/rds/mysql/pricing/)
- [Amazon Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)
- [AWS Price List API, AmazonRDS, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.json)
- [RDS Extended Support charges](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-charges.html)
- [Using RDS Extended Support](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support.html)
- [RDS Extended Support overview](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-overview.html)
- [Creating a DB instance with Extended Support](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-creating-db-instance.html)
- [Viewing Extended Support enrollment](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-viewing.html)
- [Aurora Extended Support charges](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/extended-support-charges.html)
- [RDS for MySQL versions and support dates](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.Concepts.VersionMgmt.html)
- [RDS for PostgreSQL release calendar](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-release-calendar.html)
- [Aurora MySQL release calendar](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraMySQLReleaseNotes/AuroraMySQL.release-calendars.html)
- [Aurora PostgreSQL release calendar](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraPostgreSQLReleaseNotes/aurorapostgresql-release-calendar.html)
- [RDS Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html)
- [Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing/)
- [Terraform aws_db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance) and [aws_rds_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/rds_cluster)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
