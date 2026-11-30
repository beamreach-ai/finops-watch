---
title: "NatGateway-Bytes on Your AWS Bill: What It Is and How to Reduce It"
description: "NatGateway-Bytes is the NAT gateway data processing charge: $0.045 per GB at us-east-1 list price. It is usually S3 or container traffic that could skip the NAT gateway via a free gateway endpoint."
permalink: /aws-bill-nat-gateway-bytes/
date: 2026-11-30
---

# NatGateway-Bytes on Your AWS Bill: What It Is and How to Reduce It

NatGateway-Bytes is the charge for every gigabyte that passes through an AWS NAT gateway, and NatGateway-Hours is the charge for each hour the gateway exists. In US East (N. Virginia) both are $0.045 at list price: $0.045 per GB processed and $0.045 per gateway-hour. When people ask why NAT gateway is so expensive, the usual answer is traffic from private subnets to Amazon S3, DynamoDB, container registries or other AWS services that goes through the NAT gateway when it does not need to.

*Published 30 November 2026.*

## The short version

- Line item: `NatGateway-Bytes` and `NatGateway-Hours` in us-east-1 (no prefix), and a region prefix elsewhere: `USE2-NatGateway-Bytes`, `USW2-NatGateway-Bytes`, `EU-NatGateway-Bytes` (Ireland), `EUC1-NatGateway-Bytes`, `APS1-NatGateway-Bytes`. In Cost Explorer they sit under EC2-Other.
- Price: $0.045 per GB processed and $0.045 per NAT gateway-hour, list price, us-east-1.
- Usually caused by: large transfers to S3 or DynamoDB in the same region, image pulls and package downloads, and instances sending traffic to a NAT gateway in another Availability Zone.
- Biggest fix: a gateway VPC endpoint for S3 and DynamoDB, which has no hourly or data processing charge.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [NatGateway-Bytes on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-nat-gateway-bytes.html).

## Sources

- [Amazon VPC pricing (NAT gateway)](https://aws.amazon.com/vpc/pricing/)
- [AWS Price List API, AmazonEC2 region index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/region_index.json)
- [Amazon EC2 On-Demand pricing (data transfer within a region)](https://aws.amazon.com/ec2/pricing/on-demand/)
- [Pricing for NAT gateways (Amazon VPC User Guide)](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html)
- [NAT gateway basics](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html)
- [Regional NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)
- [NAT gateway metrics and dimensions](https://docs.aws.amazon.com/vpc/latest/userguide/metrics-dimensions-nat-gateway.html)
- [Create CloudWatch alarms for a NAT gateway](https://docs.aws.amazon.com/vpc/latest/userguide/create-nat-gateway-alarms.html)
- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)
- [Find the top contributors to NAT gateway traffic (AWS re:Post)](https://repost.aws/knowledge-center/vpc-find-traffic-sources-nat-gateway)
- [Reduce NAT gateway data transfer costs (AWS re:Post)](https://repost.aws/knowledge-center/vpc-reduce-nat-gateway-transfer-costs)
- [Cost Explorer filters and usage type groups](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [Optimize and save on the "other" services (AWS blog)](https://aws.amazon.com/blogs/aws-cloud-financial-management/optimize-and-save-on-the-other-services/)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
