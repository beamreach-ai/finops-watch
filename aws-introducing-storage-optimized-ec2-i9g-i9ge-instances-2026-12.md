---
title: "EC2 I9g and I9ge Pricing 2026: 20% and 15% over I8g and I8ge, same storage"
description: "AWS EC2 I9g and I9ge storage optimized instances (Graviton5) sell from 1 December 2026 in N. Virginia and Oregon. List price is 20% above I8g and 15% above I8ge for the same NVMe capacity."
permalink: /aws-introducing-storage-optimized-ec2-i9g-i9ge-instances-2026-12/
date: 2026-12-11
---

# EC2 I9g and I9ge Pricing 2026: 20% and 15% over I8g and I8ge, same storage

From 1 December 2026, Amazon EC2 I9g and I9ge storage optimized instances on Graviton5 are on sale in US East (N. Virginia) and US West (Oregon). At list price an i9g.4xlarge is $1.6472 per hour against $1.3728 for an i8g.4xlarge, 20% more for the same 3,750 GB of NVMe. Every I9ge size costs 15% more than the I8ge size with the same storage. No existing bill changes; I8g and I8ge prices are unchanged.

*Published 11 December 2026.*

## The short version

- Changed: two new instance families, I9g (ten sizes, up to 45 TB NVMe) and I9ge (ten sizes, up to 120 TB NVMe). AWS claims up to 25% more compute than the prior generation and up to 100% (I9g) or 20% (I9ge) more real-time storage performance.
- Effective: now, on demand, Spot, Reserved Instances and Savings Plans.
- Who it affects: anyone choosing a storage optimized instance for a database, cache, search or analytics cluster in N. Virginia or Oregon. Existing I8g and I8ge fleets are not repriced.
- Worth: in US East (N. Virginia) at list price, I9g costs 20% more per hour than I8g and I9ge 15% more than I8ge, size for size, with identical storage. The gain is performance per dollar, not a lower bill.
- Do now: list your running storage optimized instances and their monthly cost. Only compute-bound or IOPS-bound clusters that can shrink in node count have a saving to test.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [EC2 I9g and I9ge Pricing 2026: 20% and 15% over I8g and I8ge, same storage](https://beamreach.ai/docs/aws-introducing-storage-optimized-ec2-i9g-i9ge-instances-2026-12.html).

## Sources

- [Introducing storage-optimized Amazon EC2 I9g and I9ge instances](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-i9g-and-i9ge-instances/), AWS What's New, 1 December 2026
- [Amazon EC2 I9g instances](https://aws.amazon.com/ec2/instance-types/i9g/), size tables for I9g and I9ge
- [Amazon EC2 I8g instances](https://aws.amazon.com/ec2/instance-types/i8g/), size tables for I8g and I8ge
- [Amazon EC2 on demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/), list prices for US East (N. Virginia) and US West (Oregon)
- [Storage optimized instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/so.html), EC2 documentation
- [Change the instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-type-change.html), EC2 user guide
- [What are Savings Plans?](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html), Savings Plans user guide
- [aws ec2 describe-instances](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html), [aws ec2 describe-instance-type-offerings](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-type-offerings.html), [aws ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html), AWS CLI reference
- [Terraform aws_instance resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
