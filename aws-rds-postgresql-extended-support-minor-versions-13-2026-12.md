---
title: "RDS PostgreSQL Extended Support Pricing 2027: PostgreSQL 12 fee doubles 1 March"
description: "New RDS for PostgreSQL 11, 12 and 13 Extended Support minors change no price, but the PostgreSQL 12 fee doubles to $0.20 per vCPU-hour (us-east-1 list) on 1 March 2027 and 11 ends 31 March 2027."
permalink: /aws-rds-postgresql-extended-support-minor-versions-13-2026-12/
date: 2026-12-23
---

# RDS PostgreSQL Extended Support Pricing 2027: PostgreSQL 12 fee doubles 1 March

RDS for PostgreSQL Extended Support costs $0.10 per vCPU-hour in years 1 and 2 and $0.20 per vCPU-hour in year 3, at list price in US East (N. Virginia), on top of the instance price. The new minor versions 13.23-rds.20261112, 12.22-rds.20261113 and 11.22-rds.20261202, announced on 22 December 2026, change no price. What does change soon: PostgreSQL 12 moves to the year 3 rate on 1 March 2027, so a 2 vCPU instance goes from $146.00 to $292.00 per month at list price, and PostgreSQL 11 Extended Support ends on 31 March 2027.

*Published 23 December 2026.*

## The short version

- Changed: new Extended Support minors for RDS for PostgreSQL 13, 12 and 11 with CVE fixes. No new price.
- Effective: now. The next price step is 1 March 2027, when PostgreSQL 12 doubles to year 3 pricing.
- Who it affects: any RDS for PostgreSQL instance on major version 11, 12 or 13, including Multi-AZ standbys and read replicas. Aurora PostgreSQL has its own usage types.
- Worth: at list price in US East (N. Virginia), $0.20 per hour for a 2 vCPU instance on 12 or 13 today, and $0.40 per hour on 11, or on 12 from 1 March 2027.
- Do now: list every PostgreSQL 11, 12 and 13 instance across accounts and Regions and schedule the PostgreSQL 12 upgrades before 1 March 2027.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [RDS PostgreSQL Extended Support Pricing 2027: PostgreSQL 12 fee doubles 1 March](https://beamreach.ai/docs/aws-rds-postgresql-extended-support-minor-versions-13-2026-12.html).

## Sources

- https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-postgresql-extended-support/
- https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extendedsupport.html
- https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-release-calendar.html
- https://aws.amazon.com/rds/postgresql/pricing/
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.csv
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/eu-west-1/index.csv
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/eu-central-1/index.csv
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support.html
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.PostgreSQL.MajorVersion.html
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-creating.html
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-considerations.html
- https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-instances.html
- https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-engine-versions.html
- https://docs.aws.amazon.com/cli/latest/reference/rds/create-blue-green-deployment.html
- https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html
- https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
