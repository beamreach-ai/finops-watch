---
title: "PublicIPv4:InUseAddress on Your AWS Bill: What It Is and How to Reduce It"
description: "AWS bills $0.005 per public IPv4 address per hour (list price, about $3.65 a month each) as PublicIPv4:InUseAddress or IdleAddress. Usual cause: EC2 in public subnets and idle Elastic IPs."
permalink: /aws-bill-public-ipv4-address/
date: 2026-12-01
---

# PublicIPv4:InUseAddress on Your AWS Bill: What It Is and How to Reduce It

PublicIPv4:InUseAddress is the AWS public IPv4 address charge: $0.005 per address per hour at list price, in every commercial region, for each public IPv4 address attached to something in your account. PublicIPv4:IdleAddress is the same price for addresses you hold but have not attached, usually Elastic IPs. One address is about $3.65 a month at list price, so the line is large when you have many: EC2 instances in public subnets, load balancers in every Availability Zone, publicly accessible databases, and Elastic IPs nobody released. Searches for "aws ip address charge" or "elastic ip cost" usually mean this line.

*Published 1 December 2026.*

## The short version

- Line item: `USE1-PublicIPv4:InUseAddress` and `USE1-PublicIPv4:IdleAddress` in us-east-1, and another prefix elsewhere: `USW2-PublicIPv4:InUseAddress`, `EU-PublicIPv4:InUseAddress` (Ireland), `EUC1-PublicIPv4:InUseAddress`, `APS1-PublicIPv4:IdleAddress`. Unlike NAT gateway lines, us-east-1 has a prefix. In Cost Explorer they sit under the service Amazon Virtual Private Cloud.
- Price: $0.005 per public IPv4 address per hour, list price, the same in every AWS commercial region. In-use and idle cost the same.
- Usually caused by: subnets that auto-assign a public IP to every instance, one address per Availability Zone on each internet-facing load balancer, publicly accessible RDS instances, and Elastic IPs left allocated after their resource was deleted.
- Biggest fix: move instances that do not serve internet traffic into private subnets behind a NAT gateway or load balancer, and release idle Elastic IPs.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [PublicIPv4:InUseAddress on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-public-ipv4-address.html).

## Sources

- [Amazon VPC pricing (Public IPv4 Address tab)](https://aws.amazon.com/vpc/pricing/)
- [AWS Price List API, AmazonVPC offer file](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/index.json)
- [New AWS public IPv4 address charge and Public IP Insights (AWS News Blog)](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/)
- [Identify and optimize public IPv4 address usage on AWS (AWS Networking blog)](https://aws.amazon.com/blogs/networking-and-content-delivery/identify-and-optimize-public-ipv4-address-usage-on-aws/)
- [View Public IP Insights (Amazon VPC IPAM User Guide)](https://docs.aws.amazon.com/vpc/latest/ipam/view-public-ip-insights.html)
- [Elastic IP addresses (Amazon EC2 User Guide)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)
- [Configure the public IPv4 addressing attribute for a subnet](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-public-ip.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Elastic Load Balancing pricing (Public IPv4 Address Charge)](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Application Load Balancers (IP address type)](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html)
- [Amazon RDS DB instances in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)
- [AWS services that support IPv6](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ipv6-support.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS CLI: describe-addresses](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-addresses.html)
- [AWS CLI: describe-network-interfaces](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-network-interfaces.html)
- [AWS CLI: get-ipam-discovered-public-addresses](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-ipam-discovered-public-addresses.html)
- [AWS CLI: modify-subnet-attribute](https://docs.aws.amazon.com/cli/latest/reference/ec2/modify-subnet-attribute.html)
- [AWS CLI: ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
