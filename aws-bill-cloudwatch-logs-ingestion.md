---
title: "CloudWatch Logs DataProcessing-Bytes on Your AWS Bill: What It Is and How to Reduce It"
description: "DataProcessing-Bytes is CloudWatch Logs ingestion: $0.50 per GB at us-east-1 list price. It usually comes from verbose app or container logs; lower log levels and the Essentials class cut it."
permalink: /aws-bill-cloudwatch-logs-ingestion/
date: 2026-12-15
---

# CloudWatch Logs DataProcessing-Bytes on Your AWS Bill: What It Is and How to Reduce It

DataProcessing-Bytes is the Amazon CloudWatch Logs charge for every gigabyte of log data your applications and agents send into a Standard class log group, $0.50 per GB at us-east-1 list price. When people ask why CloudWatch is so expensive, this line is usually the answer: debug-level application logs, per-request access logs or container logs shipped in full, often to log groups that keep everything forever.

*Published 15 December 2026.*

## The short version

- Line item: `USE1-DataProcessing-Bytes` (the Price List also carries `DataProcessing-Bytes` with no prefix for us-east-1), `USE2-DataProcessing-Bytes`, `USW2-DataProcessing-Bytes`, `EU-DataProcessing-Bytes` (Ireland), `EUC1-DataProcessing-Bytes`. Storage of the same logs is `<prefix>-TimedStorage-ByteHrs`. Both sit under the CloudWatch service.
- Price: $0.50 per GB ingested into the Standard log class, and $0.03 per GB-month stored, list price, us-east-1.
- Usually caused by: DEBUG or INFO logging left on in production, per-request access logs, container and agent logs shipped in full, and the same logs sent twice.
- Biggest fix: send less. Raise log levels and drop noisy sources at the agent; then move bulk logs to the cheaper Essentials class and set a retention period.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [CloudWatch Logs DataProcessing-Bytes on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-cloudwatch-logs-ingestion.html).

## Sources

- [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS Price List API, AmazonCloudWatch region index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/region_index.json)
- [Analyzing, optimizing, and reducing CloudWatch costs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_billing.html)
- [CloudWatch Logs log classes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch_Logs_Log_Classes.html)
- [Working with log groups and log streams (retention)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)
- [CloudWatch Logs metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CloudWatch-Logs-Monitoring-CloudWatch-Metrics.html)
- [CloudWatch search expressions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-search-expressions.html)
- [CloudWatch metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html)
- [Lambda log-level filtering](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-log-level.html)
- [Amazon CloudWatch launches tiered pricing for AWS Lambda logs (May 2025)](https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-cloudwatch-tiered-pricing-additional-destinations-aws-lambda-logs/)
- [VPC flow logs (pricing)](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [AWS CLI: ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html)
- [AWS CLI: logs describe-log-groups](https://docs.aws.amazon.com/cli/latest/reference/logs/describe-log-groups.html)
- [AWS CLI: logs put-retention-policy](https://docs.aws.amazon.com/cli/latest/reference/logs/put-retention-policy.html)
- [Cost Explorer filters](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [Terraform aws_cloudwatch_log_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group)
- [Terraform aws_lambda_function](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
