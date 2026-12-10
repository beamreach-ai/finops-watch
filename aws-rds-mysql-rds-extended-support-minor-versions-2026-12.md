---
title: "RDS MySQL Extended Support Pricing 2026: $0.10 to $0.20 per vCPU-hour"
description: "RDS for MySQL 5.7 and 8.0 now run only under Extended Support. New minors 5.7.44 and 8.0.46-rds.20261202 shipped 8 Dec 2026; the fee is $0.10 per vCPU-hour for 8.0 and $0.20 for 5.7 in us-east-1."
permalink: /aws-rds-mysql-rds-extended-support-minor-versions-2026-12/
date: 2026-12-10
---

# RDS MySQL Extended Support Pricing 2026: $0.10 to $0.20 per vCPU-hour

RDS for MySQL Extended Support costs $0.10 per vCPU-hour for MySQL 8.0 and $0.20 per vCPU-hour for MySQL 5.7 at list price in US East (N. Virginia), on top of the instance price. The minor versions 5.7.44-rds.20261202 and 8.0.46-rds.20261202, released on 8 December 2026, change no price, but every RDS for MySQL 5.7 and 8.0 instance now pays this fee. For a 2 vCPU db.m6g.large that is $146.00 per month on 8.0 and $292.00 per month on 5.7, against an instance list price of $110.96 per month. The fee stops only with a major version upgrade to 8.4 or newer, or by deleting the instance.

*Published 10 December 2026.*

## The short version

- Changed: new Extended Support minors for MySQL 5.7 and 8.0 (tzdata2026f plus CVE fixes). No new price. The fee applies to every 5.7 and 8.0 instance, standby and read replica.
- Effective: the fee has run since 1 March 2024 for 5.7 (year 3 rate since 1 March 2026) and since 1 August 2026 for 8.0.
- Who it affects: any account with an RDS for MySQL instance whose engine version starts with 5.7 or 8.0. Aurora MySQL has its own rates.
- Worth: at list price in US East (N. Virginia), $0.20 per hour for a 2 vCPU 8.0 instance and $0.40 per hour for a 2 vCPU 5.7 instance. A Multi-AZ pair of db.m6g.large pays $292.00 per month on 8.0 and $584.00 on 5.7.
- Do now: list every MySQL instance on 5.7 or 8.0 across accounts and Regions, multiply vCPUs by the rate, and put the 8.4 upgrade on the calendar.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [RDS MySQL Extended Support Pricing 2026: $0.10 to $0.20 per vCPU-hour](https://beamreach.ai/docs/aws-rds-mysql-rds-extended-support-minor-versions-2026-12.html).

## Sources

- https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-mysql-extended-support-minor-5744-8046-rds/
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.Concepts.VersionMgmt.html
- https://aws.amazon.com/rds/mysql/pricing/
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/us-east-1/index.csv
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/eu-central-1/index.csv
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support.html
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/extended-support-charges.html
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.MySQL.Major.html
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-switching.html
- https://docs.aws.amazon.com/cli/latest/reference/rds/describe-db-instances.html
- https://docs.aws.amazon.com/cli/latest/reference/rds/create-blue-green-deployment.html
- https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html
- https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
