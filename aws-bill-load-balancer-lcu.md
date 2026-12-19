---
title: "LCUUsage and LoadBalancerUsage on Your AWS Bill: What It Is and How to Reduce It"
description: "LCUUsage is the AWS load balancer capacity unit charge: $0.008 per LCU-hour for an ALB at us-east-1 list price. It grows with processed bytes, connections or rules; cut bytes and reorder rules."
permalink: /aws-bill-load-balancer-lcu/
date: 2026-12-19
---

# LCUUsage and LoadBalancerUsage on Your AWS Bill: What It Is and How to Reduce It

LCUUsage is the charge for the load balancer capacity units (LCUs) your Elastic Load Balancing load balancers use each hour, and LoadBalancerUsage is the charge for each hour a load balancer exists. In US East (N. Virginia) an Application Load Balancer costs $0.008 per LCU-hour plus $0.0225 per load balancer-hour at list price. When people ask why their ALB or load balancer cost on AWS is so high, the usual answer is processed bytes (large responses or file downloads through the load balancer), followed by many listener rules at a high request rate, and many small load balancers each paying the hourly charge.

*Published 19 December 2026.*

## The short version

- Line item: `LCUUsage` and `LoadBalancerUsage` in us-east-1 (no prefix), and a region prefix elsewhere: `USE2-LCUUsage`, `USW2-LCUUsage`, `EU-LCUUsage` (Ireland), `EUC1-LCUUsage`, `APS1-LoadBalancerUsage`. The operation tells you the load balancer type: `LoadBalancing:Application`, `LoadBalancing:Network` or `LoadBalancing:Gateway`.
- Price: $0.008 per LCU-hour (ALB), $0.006 per LCU-hour (NLB), $0.004 per LCU-hour (GWLB), plus $0.0225 per ALB or NLB-hour, list price, us-east-1.
- Usually caused by: bytes processed (1 GB per hour is one LCU), new or active connections, rule evaluations above 10 rules per request, and one load balancer per app or per Kubernetes Ingress.
- Biggest fix: find which of the four dimensions sets your LCU count in CloudWatch, then shrink that one. Merge or delete load balancers that only pay the hourly charge.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [LCUUsage and LoadBalancerUsage on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-load-balancer-lcu.html).

## Sources

- [Elastic Load Balancing pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [AWS Price List API, AWSELB region index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSELB/current/region_index.json)
- [AWS Price List API, AWSELB us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSELB/current/us-east-1/index.json)
- [Elastic Load Balancing FAQs](https://aws.amazon.com/elasticloadbalancing/faqs/)
- [CloudWatch metrics for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [CloudWatch metrics for your Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-cloudwatch-metrics.html)
- [Listener rules for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html)
- [Capacity reservations for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/capacity-unit-reservation.html)
- [Monitor LCU reservation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/monitor-capacity-unit-reservation.html)
- [AWS CLI describe-capacity-reservation](https://docs.aws.amazon.com/cli/latest/reference/elbv2/describe-capacity-reservation.html)
- [Cost Explorer filters and usage type groups](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [AWS Load Balancer Controller Ingress annotations](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/)
- [Terraform aws_lb resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
