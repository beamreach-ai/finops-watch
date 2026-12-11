---
title: "ElastiCache for Redis OSS 6 End of Support 2027: Extended Support Cost and How to Upgrade"
description: "Redis OSS 6 on ElastiCache ends standard support on 31 January 2027. From 1 February nodes pay an 80% Extended Support premium, $127.75 a month per cache.r7g.large at list price. Upgrade to Valkey."
permalink: /elasticache-for-redis-oss-6-end-of-support-2027/
date: 2026-12-11
---

# ElastiCache for Redis OSS 6 End of Support 2027: Extended Support Cost and How to Upgrade

Amazon ElastiCache for Redis OSS 6 reaches end of standard support on 31 January 2027, and from 1 February 2027 AWS automatically enrols every remaining Redis OSS 6 node in ElastiCache Extended Support at an 80% premium on the on-demand node price. Nothing is upgraded for you and nothing stops working. One cache.r7g.large in us-east-1 costs an extra $127.75 a month at list price, and the premium rises to 160% on 1 February 2029. The upgrade target is ElastiCache for Valkey, or Redis OSS 7.1 if you must stay on Redis OSS.

*Published 11 December 2026.*

## The short version

- Deadline: 31 January 2027 is the last day of standard support for Redis OSS 6 on ElastiCache. Extended Support charges start on 1 February 2027.
- Charge: 80% of the on-demand node price per node-hour in years 1 and 2, 160% in year 3. In us-east-1 that is $0.175 per hour on a cache.r7g.large that lists at $0.219. Reserved node discounts do not reduce the premium.
- Who it affects: every node-based ElastiCache cluster or replication group running Redis OSS with a version starting 6, in every region and account. Serverless caches are upgraded separately with `aws elasticache modify-serverless-cache` and are not covered here.
- Do now: list every Redis OSS 6 node with the command below, then upgrade in place to Valkey or Redis OSS 7.1 before 31 January 2027.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [ElastiCache for Redis OSS 6 End of Support 2027: Extended Support Cost and How to Upgrade](https://beamreach.ai/docs/elasticache-for-redis-oss-6-end-of-support-2027.html).

## Sources

- [ElastiCache Extended Support versions](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/extended-support-versions.html)
- [ElastiCache Extended Support](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/extended-support.html)
- [ElastiCache Extended Support charges](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/extended-support-charges.html)
- [Amazon ElastiCache pricing](https://aws.amazon.com/elasticache/pricing/)
- [AWS Price List API, Amazon ElastiCache, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonElastiCache/current/us-east-1/index.json) (prices unchanged on 10 December 2026)
- [Supported ElastiCache engine versions](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/engine-versions.html)
- [Upgrading engine versions, including cross-engine upgrades](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VersionManagement.HowTo.html)
- [Upgrade considerations for node-based clusters](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VersionManagement-upgrade-considerations.html)
- [Redis OSS major version behaviour differences](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VersionManagementConsiderations.html)
- [Modifying a replication group](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Replication.Modify.html)
- [AWS CLI: describe-cache-clusters](https://docs.aws.amazon.com/cli/latest/reference/elasticache/describe-cache-clusters.html)
- [AWS CLI: describe-replication-groups](https://docs.aws.amazon.com/cli/latest/reference/elasticache/describe-replication-groups.html)
- [AWS CLI: modify-replication-group](https://docs.aws.amazon.com/cli/latest/reference/elasticache/modify-replication-group.html)
- [Terraform AWS provider: aws_elasticache_replication_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/elasticache_replication_group)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
