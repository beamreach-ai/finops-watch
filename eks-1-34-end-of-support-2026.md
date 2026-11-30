---
title: "Amazon EKS 1.34 End of Support 2026: Extended Support Cost and How to Upgrade"
description: "Amazon EKS 1.34 leaves standard support on 2 December 2026. Clusters stay up but are billed $0.60 per cluster per hour, about $438 a month each at list price. Upgrade to 1.36 or 1.37 to stop it."
permalink: /eks-1-34-end-of-support-2026/
date: 2026-11-30
---

# Amazon EKS 1.34 End of Support 2026: Extended Support Cost and How to Upgrade

Amazon EKS 1.34 reaches end of standard support on 2 December 2026 (UTC+0). Nothing breaks on that date. Every 1.34 cluster with the default upgrade policy is enrolled in extended support automatically and the cluster fee rises from $0.10 to $0.60 per cluster per hour, which is $438.00 a month per cluster at list price in us-east-1 instead of $73.00. Upgrading to Kubernetes 1.36 or 1.37, one minor version at a time, stops the extended support charge.

*Published 30 November 2026.*

## The short version

- Deadline: 2 December 2026. EKS 1.34 enters extended support. Clusters keep running and are not upgraded unless their upgrade policy is STANDARD.
- Charge: $0.60 per cluster per hour list price in us-east-1, including the normal $0.10 fee, for every hour the control plane stays on 1.34.
- Who it affects: anyone with an EKS cluster whose control plane reports version 1.34, in any region or account.
- Do now: list every cluster and its version across regions and accounts (command below), then upgrade the least important one first.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Amazon EKS 1.34 End of Support 2026: Extended Support Cost and How to Upgrade](https://beamreach.ai/docs/eks-1-34-end-of-support-2026.html).

## Sources

- [Amazon EKS Kubernetes release calendar](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)
- [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/)
- [AWS Price List, AmazonEKS, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEKS/current/us-east-1/index.json), version 20261111153557
- [View the cluster upgrade policy](https://docs.aws.amazon.com/eks/latest/userguide/view-upgrade-policy.html)
- [Disable EKS extended support](https://docs.aws.amazon.com/eks/latest/userguide/disable-extended-support.html)
- [Update existing cluster to new Kubernetes version](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)
- [Roll back a cluster](https://docs.aws.amazon.com/eks/latest/userguide/rollback-cluster.html)
- [Cluster insights](https://docs.aws.amazon.com/eks/latest/userguide/cluster-insights.html)
- [Kubernetes versions standard support, release notes 1.34 to 1.37](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions-standard.html)
- [Update a managed node group](https://docs.aws.amazon.com/eks/latest/userguide/update-managed-node-group.html)
- [Update an Amazon EKS add-on](https://docs.aws.amazon.com/eks/latest/userguide/updating-an-add-on.html)
- [AWS Savings Plans FAQ](https://aws.amazon.com/savingsplans/faq/)
- [Terraform aws_eks_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_cluster) and [aws_eks_node_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_node_group)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
