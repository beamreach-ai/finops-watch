---
title: "VpcEndpoint-Hours on Your AWS Bill: What It Is and How to Reduce It"
description: "VpcEndpoint-Hours is the AWS PrivateLink interface endpoint charge: $0.01 per endpoint per AZ-hour at us-east-1 list price. It grows with endpoints copied into every VPC and AZ; consolidate them."
permalink: /aws-bill-vpc-endpoint-hours/
date: 2026-12-22
---

# VpcEndpoint-Hours on Your AWS Bill: What It Is and How to Reduce It

VpcEndpoint-Hours is the hourly charge for AWS PrivateLink interface VPC endpoints, and VpcEndpoint-Bytes is the charge for the data they process. In US East (N. Virginia) the list price is $0.01 per endpoint per Availability Zone per hour, plus $0.01 per GB for the first 1 PB a month. When people ask why their VPC endpoint cost is so high, the usual answer is many small endpoints, each copied into every VPC and every zone, billing around the clock whether or not they carry traffic.

*Published 22 December 2026.*

## The short version

- Line item: `USE1-VpcEndpoint-Hours` and `USE1-VpcEndpoint-Bytes` in us-east-1, and another prefix elsewhere: `USW2-VpcEndpoint-Hours`, `EU-VpcEndpoint-Hours` (Ireland), `EUC1-VpcEndpoint-Bytes`, `APS1-VpcEndpoint-Hours`. In Cost Explorer they sit under the service Amazon Virtual Private Cloud.
- Price: $0.01 per VPC endpoint per AZ-hour and $0.01 per GB processed (first 1 PB a month in the region), list price, us-east-1.
- Usually caused by: the same set of interface endpoints (ECR, STS, CloudWatch Logs, SSM, KMS and others) created in every VPC, in three zones each, by a module or landing zone template.
- Biggest fix: delete endpoints with no traffic, use free gateway endpoints for S3 and DynamoDB, and share one set of endpoints across VPCs where the network design allows it.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [VpcEndpoint-Hours on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-vpc-endpoint-hours.html).

## Sources

- [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)
- [AWS Price List API, AmazonVPC us-east-1 offer file](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/us-east-1/index.json)
- [Amazon VPC pricing (NAT gateway)](https://aws.amazon.com/vpc/pricing/)
- [Create an interface VPC endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html)
- [Access AWS services through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)
- [CloudWatch metrics for AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-cloudwatch-metrics.html)
- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [AWS PrivateLink for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html)
- [Cost Explorer filters](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
