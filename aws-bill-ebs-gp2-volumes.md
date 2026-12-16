---
title: "EBS:VolumeUsage.gp2 on Your AWS Bill: What It Is and How to Reduce It"
description: "EBS:VolumeUsage.gp2 bills gp2 EBS volumes by provisioned size: $0.10 per GB-month list price in us-east-1. Usual cause: gp2 defaults and unattached volumes. Main fix: move to gp3 at $0.08."
permalink: /aws-bill-ebs-gp2-volumes/
date: 2026-12-16
---

# EBS:VolumeUsage.gp2 on Your AWS Bill: What It Is and How to Reduce It

EBS:VolumeUsage.gp2 is the storage charge for Amazon EBS General Purpose SSD (gp2) volumes: $0.10 per GB-month at list price in us-east-1, billed on the size you provisioned, not the data you stored. It is usually large because old AMIs, launch templates and Terraform defaults still create gp2, and because unattached and oversized volumes keep billing. The newer gp3 type costs $0.08 per GB-month at list price, 20% less, which is the answer most people searching "gp2 vs gp3 cost" or "why is my EBS cost so high" are looking for.

*Published 16 December 2026.*

## The short version

- Line item: `EBS:VolumeUsage.gp2` in us-east-1 (no prefix there), and with a region prefix elsewhere: `USE2-EBS:VolumeUsage.gp2`, `USW2-EBS:VolumeUsage.gp2`, `EU-EBS:VolumeUsage.gp2` (Ireland), `EUC1-EBS:VolumeUsage.gp2`, `APS1-EBS:VolumeUsage.gp2`. The gp3 equivalent is `EBS:VolumeUsage.gp3`. In Cost Explorer the usage type group is "EC2: EBS - SSD(gp2)".
- Price: $0.10 per GB-month list price in us-east-1, I/O included. gp3 is $0.08 per GB-month list price there.
- Usually caused by: volumes still on gp2 because an AMI, launch template or `aws_ebs_volume` default chose it, unattached volumes left after instances were terminated, and volumes provisioned far larger than the data on them.
- Biggest fix: change gp2 volumes to gp3 in place with Elastic Volumes, and delete volumes in the `available` state that nobody needs.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [EBS:VolumeUsage.gp2 on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-ebs-gp2-volumes.html).

## Sources

- [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/)
- [AWS Price List API, AmazonEC2 region index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/region_index.json)
- [AWS Price List API, AmazonEC2 us-east-1 offer file (CSV)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/us-east-1/index.csv)
- [General Purpose SSD volumes (Amazon EBS User Guide)](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)
- [Modify a volume using Elastic Volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html)
- [Amazon EBS volume states](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-describing-volumes.html)
- [Preserve data when an instance is terminated](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/preserving-volumes-on-termination.html)
- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Amazon CloudWatch metrics for Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/using_cloudwatch_ebs.html)
- [Compute Optimizer EBS volume recommendations](https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-ebs-recommendations.html)
- [Cost Explorer filtering (usage type groups)](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [EKS: create a storage class](https://docs.aws.amazon.com/eks/latest/userguide/create-storage-class.html)
- [AWS CLI: ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html)
- [AWS CLI: ec2 describe-volumes](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-volumes.html)
- [AWS CLI: ec2 modify-volume](https://docs.aws.amazon.com/cli/latest/reference/ec2/modify-volume.html)
- [AWS CLI: ec2 describe-volumes-modifications](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-volumes-modifications.html)
- [Terraform AWS provider: aws_ebs_volume](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ebs_volume)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
