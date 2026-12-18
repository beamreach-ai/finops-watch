---
title: "SavingsPlanNegation and SavingsPlanRecurringFee on Your AWS Bill: What They Mean"
description: "SavingsPlanNegation cancels On-Demand cost a Savings Plan covers. SavingsPlanRecurringFee is the hourly commitment, e.g. $0.071 for an m5.large vs $0.096 list. Cut the unused commitment."
permalink: /aws-bill-savings-plan-negation/
date: 2026-12-18
---

# SavingsPlanNegation and SavingsPlanRecurringFee on Your AWS Bill: What They Mean

SavingsPlanNegation is a negative line that cancels the On-Demand cost of usage your Savings Plan covered, and SavingsPlanRecurringFee is the hourly commitment you pay for the plan, whether you use it or not. They are not extra charges: an m5.large in us-east-1 shows $0.096 an hour of covered usage at list price, minus $0.096 of negation, and the plan's rate of $0.071 an hour sits in the recurring fee. When people ask "why is my savings plan recurring fee so high", the usual answer is a commitment larger than the usage it now covers.

*Published 18 December 2026.*

## The short version

- Line item: these are line item types (`line_item_line_item_type` in the CUR, "Charge type" in Cost Explorer): `SavingsPlanCoveredUsage`, `SavingsPlanNegation`, `SavingsPlanRecurringFee`, plus `SavingsPlanUpfrontFee`. The negation keeps the usage type of what it covers, such as `BoxUsage:m5.large` (us-east-1) or `USW2-BoxUsage:m5.large`. The recurring fee has a plan usage type: `ComputeSP:1yrNoUpfront` (no region prefix), or `EC2SP:m5.1yrNoUpfront` in us-east-1 and `USW2-`, `EU-`, `EUC1-`, `APS1-EC2SP:m5.1yrNoUpfront` elsewhere.
- Price: the recurring fee is your commitment per hour. For example, a 1-year No Upfront Compute Savings Plan rate for a Linux m5.large in us-east-1 is $0.071 an hour, against an On-Demand list price of $0.096.
- Usually caused by: a commitment bought for more usage than now runs, so part of the fee buys nothing.
- Biggest fix: run eligible usage onto the plan until utilization is near 100%, and size the next purchase to the steady baseline.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [SavingsPlanNegation and SavingsPlanRecurringFee on Your AWS Bill: What They Mean](https://beamreach.ai/docs/aws-bill-savings-plan-negation.html).

## Sources

- [Savings Plans pricing (Compute and EC2 Instance Savings Plans)](https://aws.amazon.com/savingsplans/compute-pricing/)
- [AWS Price List API, Savings Plans region index](https://pricing.us-east-1.amazonaws.com/savingsPlan/v1.0/aws/AWSComputeSavingsPlan/current/region_index.json)
- [Amazon EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)
- [Understanding Savings Plans in the Cost and Usage Report](https://docs.aws.amazon.com/cur/latest/userguide/cur-sp.html)
- [CUR 2.0 savings plan columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-savings-plan.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [Cost Explorer filters and charge types](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html)
- [Understanding how Savings Plans apply to your usage](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html)
- [Returning a purchased Savings Plan](https://docs.aws.amazon.com/savingsplans/latest/userguide/return-sp.html)
- [Monitoring Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-monitoring.html)
- [Reserved Instances and Savings Plans discount sharing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ri-turn-off.html)
- [GetSavingsPlansUtilizationDetails API reference](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetSavingsPlansUtilizationDetails.html)
- [GetSavingsPlansCoverage API reference](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetSavingsPlansCoverage.html)
- [AWS CLI get-savings-plans-utilization-details](https://docs.aws.amazon.com/cli/latest/reference/ce/get-savings-plans-utilization-details.html)
- [AWS CLI get-savings-plans-coverage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-savings-plans-coverage.html)
- [AWS CLI describe-savings-plans](https://docs.aws.amazon.com/cli/latest/reference/savingsplans/describe-savings-plans.html)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
