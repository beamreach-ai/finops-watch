---
title: "IAM Access Analyzer Pricing 2026: 120 Days Free Unused Access Analysis"
description: "Since 11 December 2026, any AWS account that disables IAM role manager gets a no-cost unused access analyzer for 120 days, up from 90. List price after that: $0.20 per IAM role or user per month."
permalink: /aws-iam-extends-no-cost-unused-access-analyzer-2026-12/
date: 2026-12-12
---

# IAM Access Analyzer Pricing 2026: 120 Days Free Unused Access Analysis

Starting 11 December 2026, AWS gives every account that disables IAM role manager a no-cost unused access analyzer for 120 days, once per account. Before this, the free period was 90 days and only accounts created with the new AWS experience got one. After the free period, unused access analysis costs $0.20 per IAM role or IAM user per month at list price (US East, N. Virginia), so the extra 30 days are worth about one month of that charge: $14 at list price for an account with 70 roles and users.

*Published 12 December 2026.*

## The short version

- Changed: the free unused access analyzer now lasts 120 days instead of 90, and any account that disables role manager gets one, not just new AWS experience accounts.
- Effective: now (announced 11 December 2026). Analyzers that already existed are extended to 120 days, counted from the day AWS created them.
- Who it affects: AWS accounts that want IAM unused access findings and do not already get them from a paid analyzer.
- Worth: 120 days of unused access analysis at no charge. At the list price of $0.20 per role or user per month (US East, N. Virginia), that is $56 for a 70-identity account over the period, in this example.
- Do now: run `aws iam get-account-properties` and `aws accessanalyzer list-analyzers --type ACCOUNT_UNUSED_ACCESS` in each account to see whether it already has a free or paid analyzer.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [IAM Access Analyzer Pricing 2026: 120 Days Free Unused Access Analysis](https://beamreach.ai/docs/aws-iam-extends-no-cost-unused-access-analyzer-2026-12.html).

## Sources

- [AWS What's New: AWS IAM extends the no-cost unused access analyzer to all accounts that disable role manager (11 December 2026)](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/)
- [IAM Access Analyzer pricing](https://aws.amazon.com/iam/access-analyzer/pricing/)
- [AWS Price List API, AWSIAMAccessAnalyzer, us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSIAMAccessAnalyzer/current/us-east-1/index.json)
- [IAM User Guide: No-cost unused access analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_role-manager_least-privilege.html#id_roles_create_role-manager_least-privilege_no-cost)
- [IAM User Guide: Role manager](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_role-manager.html)
- [IAM User Guide: Create an unused access analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-create-unused.html)
- [AWS CLI: iam get-account-properties](https://docs.aws.amazon.com/cli/latest/reference/iam/get-account-properties.html)
- [AWS CLI: iam put-account-properties](https://docs.aws.amazon.com/cli/latest/reference/iam/put-account-properties.html)
- [AWS CLI: accessanalyzer list-analyzers](https://docs.aws.amazon.com/cli/latest/reference/accessanalyzer/list-analyzers.html)
- [Terraform: aws_accessanalyzer_analyzer](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/accessanalyzer_analyzer)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
