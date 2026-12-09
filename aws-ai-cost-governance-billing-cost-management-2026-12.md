---
title: "AWS AI Cost Governance Pricing 2026: Free Bedrock Budgets That Block Spend"
description: "Since 1 Dec 2026 AWS Billing shows Bedrock, Quick and Kiro spend within minutes and lets you cap Bedrock per account, at no extra cost. Only a third and later blocking budget costs $0.10 a day."
permalink: /aws-ai-cost-governance-billing-cost-management-2026-12/
date: 2026-12-09
---

# AWS AI Cost Governance Pricing 2026: Free Bedrock Budgets That Block Spend

AWS AI cost governance costs nothing extra: since 1 December 2026 the AWS Billing and Cost Management console shows Amazon Bedrock, AWS Quick and Kiro spend within minutes of usage, and AI budgets can alert you or block new Bedrock requests in chosen linked accounts when a daily, weekly or monthly cap is reached. The dashboard and alert-only budgets are free in all commercial Regions. A budget with blocking is an action-enabled budget under standard AWS Budgets pricing: the first two per month are free, each further one costs $0.10 per day at list price, so ten per-account blocking budgets cost $24.00 in a 30-day month.

*Published 9 December 2026.*

## The short version

- Changed: a new "AI Costs" dashboard and "AI cost budget" type with data within minutes, not the 24 to 48 hours of Cost Explorer. Bedrock budgets can block new model calls in linked accounts through a managed Service Control Policy.
- Effective: now, in all commercial AWS Regions except GovCloud (US) and China. The dashboard shows data from 25 November 2026 onward. User and group budgets are in preview.
- Who it affects: any account using Bedrock token-priced inference, Quick pay-per-use agent hours or Kiro pooled credits. Blocking needs AWS Organizations with SCPs enabled.
- Worth: no price change to AI usage. Free until you have more than two action-enabled budgets, then $0.10 per budget per day at list price (AWS Budgets pricing).
- Do now: open Billing and Cost Management, choose AI Costs, and compare the "Public On-Demand Cost" view with what you thought Bedrock cost this month.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [AWS AI Cost Governance Pricing 2026: Free Bedrock Budgets That Block Spend](https://beamreach.ai/docs/aws-ai-cost-governance-billing-cost-management-2026-12.html).

## Sources

- [Announcing AI cost governance in AWS Billing and Cost Management, AWS Cloud Financial Management blog](https://aws.amazon.com/blogs/aws-cloud-financial-management/ai-cost-governance/)
- [AI cost governance, What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/)
- [AI cost governance product page and FAQ](https://aws.amazon.com/aws-cost-management/ai-cost-governance/)
- [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)
- [Monitoring your AI spend with the AI cost dashboard, user guide](https://docs.aws.amazon.com/cost-management/latest/userguide/ai-cost-dashboard-what-is.html)
- [Creating an AI cost budget, user guide](https://docs.aws.amazon.com/cost-management/latest/userguide/create-ai-cost-budget.html)
- [Blocking Amazon Bedrock usage with an AI budget, user guide](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-block-bedrock.html)
- [Quotas and service limits for AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_reference_limits.html)
- [Kiro pricing](https://kiro.dev/pricing/)
- [AWS CLI: budgets describe-budgets](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/budgets/describe-budgets.html)
- [AWS CLI: ce get-cost-and-usage](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ce/get-cost-and-usage.html)
- [AWS CLI: organizations list-roots](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/organizations/list-roots.html)
- [Terraform aws_budgets_budget documentation source](https://raw.githubusercontent.com/hashicorp/terraform-provider-aws/main/website/docs/r/budgets_budget.html.markdown)
- [Terraform aws_budgets_budget_action documentation source](https://raw.githubusercontent.com/hashicorp/terraform-provider-aws/main/website/docs/r/budgets_budget_action.html.markdown)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
