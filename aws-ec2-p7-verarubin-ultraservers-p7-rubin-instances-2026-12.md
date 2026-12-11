---
title: "EC2 P7 Pricing 2026: Rubin GPUs cost $25.834 per GPU-hour on Capacity Blocks"
description: "From 1 December 2026 EC2 P7-Rubin (8 NVIDIA Rubin GPUs) is $206.67 an hour and a P7-VeraRubin UltraServer (72 GPUs) $2,082.96 an hour at list price via Capacity Blocks for ML. 60% more per GPU-hour than P6-B300."
permalink: /aws-ec2-p7-verarubin-ultraservers-p7-rubin-instances-2026-12/
date: 2026-12-11
---

# EC2 P7 Pricing 2026: Rubin GPUs cost $25.834 per GPU-hour on Capacity Blocks

From 1 December 2026, AWS sells NVIDIA Rubin GPUs on EC2 through Capacity Blocks for ML (and inside AWS AI Factories), not On-Demand. A p7-rubin.48xlarge instance with 8 Rubin GPUs is $206.67 per instance-hour ($25.834 per GPU-hour) at list price in US West (Oregon). A u-p7-verarubinx72 UltraServer with 72 Rubin GPUs is $2,082.96 per UltraServer-hour ($28.93 per GPU-hour) at list price in US East (N. Virginia). Per GPU-hour, P7-Rubin costs 60% more than p6-b300.48xlarge. Nothing changes for anyone who does not buy a new block.

*Published 11 December 2026.*

## The short version

- Changed: two new GPU products with published Capacity Blocks prices. P7-Rubin: $206.67 per instance-hour. P7-VeraRubin UltraServer: $2,082.96 per UltraServer-hour. No On-Demand, Spot or Savings Plan price exists.
- Effective: now. The announcement is dated 1 December 2026 and the pricing page carries the rows.
- Who it affects: teams buying GPU blocks for training, fine-tuning, RL post-training or large-model inference, and anyone planning their next P6-B300 or P5en block.
- Worth: at list price, P7-Rubin is $9.688 more per GPU-hour than P6-B300 in US West (Oregon). A block of 8 P7-Rubin instances for 7 days is $277,764.48 up front against $173,601.79 for the same count of P6-B300.
- Do now: before you reserve, measure your job's speed-up over P6-B300. Below 1.6x, P7-Rubin costs more per unit of work at list price.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [EC2 P7 Pricing 2026: Rubin GPUs cost $25.834 per GPU-hour on Capacity Blocks](https://beamreach.ai/docs/aws-ec2-p7-verarubin-ultraservers-p7-rubin-instances-2026-12.html).

## Sources

- [Amazon EC2 P7-VeraRubin UltraServers and P7-Rubin instances are now generally available](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/) (AWS What's New, 1 December 2026)
- [Amazon EC2 Capacity Blocks for ML pricing](https://aws.amazon.com/ec2/capacityblocks/pricing/)
- [Amazon EC2 Capacity Blocks for ML](https://aws.amazon.com/ec2/capacityblocks/)
- [Amazon EC2 P7 UltraServers and instances](https://aws.amazon.com/ec2/instance-types/p7/)
- [Amazon EC2 P6e and P6 instances](https://aws.amazon.com/ec2/instance-types/p6/)
- [Capacity Blocks pricing and billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-blocks-pricing-billing.html)
- [Purchase a Capacity Block](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-blocks-purchase.html)
- [Capacity Blocks for ML](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-blocks.html)
- [AWS CLI: ec2 describe-capacity-block-offerings](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-capacity-block-offerings.html), [describe-capacity-reservations](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-capacity-reservations.html), [describe-capacity-blocks](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-capacity-blocks.html), [ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html)
- [Terraform AWS provider: aws_ec2_capacity_block_offering](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ec2_capacity_block_offering), [aws_ec2_capacity_block_reservation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ec2_capacity_block_reservation)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
