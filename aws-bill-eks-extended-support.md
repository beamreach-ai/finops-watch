---
title: "EKS Extended Support Charges on Your AWS Bill: What It Is and How to Reduce It"
description: "EKS extended support costs $0.60 per cluster-hour at list price in us-east-1, against $0.10 in standard support, for clusters left on an old Kubernetes version. Upgrading the control plane stops it."
permalink: /aws-bill-eks-extended-support/
date: 2026-12-14
---

# EKS Extended Support Charges on Your AWS Bill: What It Is and How to Reduce It

EKS extended support is the higher hourly fee AWS charges for an Amazon EKS cluster whose Kubernetes version is past its 14 months of standard support. At list price in us-east-1 the cluster costs $0.60 per hour instead of $0.10: the usual `AmazonEKS-Hours:perCluster` line plus a separate $0.50 `AmazonEKS-Hours:extendedSupport` line. It is usually large because several clusters on Kubernetes 1.32, 1.33 or 1.34 were never upgraded, and extended support is on by default for clusters created outside the console. If you are asking "why did my EKS cost go up", 1.34 entered extended support on 2 December 2026.

*Published 14 December 2026.*

## The short version

- Line item: two lines per cluster under the service Amazon Elastic Container Service for Kubernetes. `USE1-AmazonEKS-Hours:perCluster` is the base cluster hour; `USE1-AmazonEKS-Hours:extendedSupport` is the extended support surcharge. Other regions swap the prefix: `USE2-`, `USW2-`, `EU-` (Ireland), `EUC1-`, `APS1-`.
- Price: $0.10 per cluster-hour (perCluster) plus $0.50 per cluster-hour (extendedSupport), so $0.60 per cluster-hour in total, list price, us-east-1. That is $438.00 a month per cluster instead of $73.00.
- Usually caused by: clusters still on a Kubernetes version past end of standard support (1.32, 1.33 and 1.34 as of this check) with the upgrade policy left at the default `EXTENDED`.
- Biggest fix: upgrade the control plane to a version in standard support (1.36 or 1.37), one minor version at a time. Deleting clusters nobody uses also stops it.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [EKS Extended Support Charges on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-eks-extended-support.html).

## Sources

- [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/)
- [AWS Price List API, AmazonEKS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEKS/current/index.json)
- [Amazon EKS Kubernetes version lifecycle and release calendar](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)
- [Kubernetes versions on extended support](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions-extended.html)
- [View the cluster upgrade policy](https://docs.aws.amazon.com/eks/latest/userguide/view-upgrade-policy.html)
- [Enable extended support](https://docs.aws.amazon.com/eks/latest/userguide/enable-extended-support.html)
- [Disable extended support](https://docs.aws.amazon.com/eks/latest/userguide/disable-extended-support.html)
- [Update an existing cluster to a new Kubernetes version](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)
- [Cluster insights](https://docs.aws.amazon.com/eks/latest/userguide/view-cluster-insights.html)
- [Amazon EKS FAQs](https://aws.amazon.com/eks/faqs/)
- [Savings Plans FAQ](https://aws.amazon.com/savingsplans/faqs/)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [Terraform aws_eks_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_cluster)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
