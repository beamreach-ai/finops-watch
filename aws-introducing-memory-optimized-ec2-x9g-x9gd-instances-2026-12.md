---
title: "EC2 X9g Pricing 2026: Graviton5 X9g Costs 25% More Than X8g"
description: "EC2 X9g and X9gd Graviton5 instances launched 1 December 2026 in US East (N. Virginia) and US West (Oregon). List price x9g.large $0.24424 an hour, 25% above x8g.large at $0.1954 for the same 32 GiB."
permalink: /aws-introducing-memory-optimized-ec2-x9g-x9gd-instances-2026-12/
date: 2026-12-11
---

# EC2 X9g Pricing 2026: Graviton5 X9g Costs 25% More Than X8g

From 1 December 2026 Amazon EC2 X9g and X9gd memory-optimized instances on Graviton5 are available in US East (N. Virginia) and US West (Oregon). At list price every X9g size costs 25% more per hour than the X8g size with the same vCPUs and memory: x9g.large is $0.24424 an hour against $0.1954 for x8g.large, both with 2 vCPUs and 32 GiB. X9gd adds local NVMe for another 15% on top of X9g. Nobody's existing bill changes; the new family only costs more if you choose it.

*Published 11 December 2026.*

## The short version

- Changed: two new instance families, X9g (EBS only) and X9gd (local NVMe), in eight virtual sizes from 1 to 192 vCPUs plus one bare metal size. Same 1:16 vCPU to memory ratio and same memory per size as X8g.
- Effective: now, in US East (N. Virginia) and US West (Oregon) only. On-Demand, Spot and Savings Plans.
- Who it affects: teams running X8g or X2gd for in-memory databases, analytics, vector databases or EDA, and anyone sizing a new memory-heavy workload. Existing instances keep their price.
- Worth: X9g is $0.04884 an hour more than X8g at the large size and $4.68864 more at 48xlarge, list price, US East (N. Virginia). AWS claims up to 25% more compute performance, which at best cancels the 25% premium.
- Do now: before anyone picks X9g for a new build, check whether the workload is memory bound. If it is, X8g gives the same GiB for 20% less.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [EC2 X9g Pricing 2026: Graviton5 X9g Costs 25% More Than X8g](https://beamreach.ai/docs/aws-introducing-memory-optimized-ec2-x9g-x9gd-instances-2026-12.html).

## Sources

- [Introducing memory-optimized Amazon EC2 X9g and X9gd instances](https://aws.amazon.com/about-aws/whats-new/2026/12/memory-optimized-ec2-x9g-x9gd-instances/) (AWS What's New, 1 December 2026)
- [AWS Price List file for Amazon EC2, US East (N. Virginia)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/us-east-1/index.csv) (version 20261210235143, published 10 December 2026; X9g rates effective 1 December 2026)
- [Amazon EC2 X9g instances](https://aws.amazon.com/ec2/instance-types/x9g/)
- [Amazon EC2 X8g instances](https://aws.amazon.com/ec2/instance-types/x8g/)
- [Amazon EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)
- [Memory optimized instances, EC2 instance types guide](https://docs.aws.amazon.com/ec2/latest/instancetypes/mo.html)
- [Introducing Amazon EC2 X8g instances](https://aws.amazon.com/about-aws/whats-new/2024/09/amazon-ec2-x8g-instances/) (AWS What's New, September 2024)
- [Savings Plans types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html)
- [Modify Reserved Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ri-modifying.html)
- [Compatibility for changing the instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/resize-limitations.html) and [Change the instance type of an EBS-backed instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html)
- [AWS CLI: ec2 describe-instances](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html), [ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html), [pricing get-products](https://docs.aws.amazon.com/cli/latest/reference/pricing/get-products.html), [savingsplans describe-savings-plans](https://docs.aws.amazon.com/cli/latest/reference/savingsplans/describe-savings-plans.html), [ec2 describe-reserved-instances](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-reserved-instances.html), [ec2 describe-spot-price-history](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-spot-price-history.html)
- [AWS Price List Service endpoints](https://docs.aws.amazon.com/general/latest/gr/billing.html)
- [Terraform AWS provider: aws_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
