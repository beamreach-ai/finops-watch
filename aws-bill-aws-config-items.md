---
title: "AWS Config ConfigurationItemRecorded on Your AWS Bill: What It Is and How to Reduce It"
description: "ConfigurationItemRecorded is AWS Config charging $0.003 per configuration item, us-east-1 list price. Churning resources usually drive it; exclude or daily-record noisy types."
permalink: /aws-bill-aws-config-items/
date: 2026-12-25
---

# AWS Config ConfigurationItemRecorded on Your AWS Bill: What It Is and How to Reduce It

ConfigurationItemRecorded is the AWS Config charge for every configuration item (CI) the configuration recorder writes, $0.003 per item at us-east-1 list price. A CI is a snapshot taken each time a recorded resource is created, changed or deleted. When people ask why AWS Config is so expensive, the answer is usually resources that change all the time: autoscaling and Spot instances, container network interfaces, and recording everything in every region and account.

*Published 25 December 2026.*

## The short version

- Line item: `ConfigurationItemRecorded` with no prefix in us-east-1, and `<prefix>-ConfigurationItemRecorded` elsewhere, for example `USE2-ConfigurationItemRecorded`, `USW2-ConfigurationItemRecorded`, `EU-ConfigurationItemRecorded` (Ireland), `EUC1-ConfigurationItemRecorded` (Frankfurt). Service: AWS Config.
- Price: $0.003 per configuration item recorded with continuous recording, list price, us-east-1. Daily (periodic) recording is $0.012 per item, list price.
- Usually caused by: ephemeral workloads (Auto Scaling, Spot, EMR, EKS and ECS tasks) whose create, change and delete events each write CIs, multiplied across regions and accounts.
- Biggest fix: find the top resource types with the `ConfigurationItemsRecorded` CloudWatch metric, then exclude the ones nobody audits or switch them to daily recording.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [AWS Config ConfigurationItemRecorded on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-aws-config-items.html).

## Sources

- [AWS Config pricing](https://aws.amazon.com/config/pricing/)
- [AWS Price List API, AWSConfig region index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSConfig/current/region_index.json)
- [AWS Price List API, AWSConfig us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSConfig/current/us-east-1/index.json)
- [Recording AWS resources with AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/select-resources.html)
- [Working with the configuration recorder](https://docs.aws.amazon.com/config/latest/developerguide/stop-start-recorder.html)
- [Changing the recording frequency](https://docs.aws.amazon.com/config/latest/developerguide/managing-recorder_console-change-recording-frequency.html)
- [RecordingMode API reference](https://docs.aws.amazon.com/config/latest/APIReference/API_RecordingMode.html)
- [RecordingModeOverride API reference](https://docs.aws.amazon.com/config/latest/APIReference/API_RecordingModeOverride.html)
- [AWS Config now supports recording exclusions by resource type](https://aws.amazon.com/blogs/mt/announcing-aws-config-now-supports-recording-exclusions-by-resource-type/)
- [Customize AWS Config resource tracking in AWS Control Tower](https://aws.amazon.com/blogs/mt/customize-aws-config-resource-tracking-in-aws-control-tower-environment/)
- [CloudWatch metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html)
- [AWS CLI: ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html)
- [AWS CLI: configservice describe-configuration-recorders](https://docs.aws.amazon.com/cli/latest/reference/configservice/describe-configuration-recorders.html)
- [AWS CLI: configservice get-resource-config-history](https://docs.aws.amazon.com/cli/latest/reference/configservice/get-resource-config-history.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [Terraform aws_config_configuration_recorder](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/config_configuration_recorder)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
