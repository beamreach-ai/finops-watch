---
title: "CloudWatch Omni Pricing 2026: Agent Experiments, Agent Cost and SLOs"
description: "CloudWatch Omni added agent experiments, an agent cost dashboard (preview) and SLOs on 1 December 2026. Existing bills do not change. Experiments bill AgentCore Evaluations at $0.50 per 1,000 tasks."
permalink: /aws-cloudwatch-omni-includes-agent-experiments-agent-cost-2026-12/
date: 2026-12-02
---

# CloudWatch Omni Pricing 2026: Agent Experiments, Agent Cost and SLOs

On 1 December 2026 Amazon CloudWatch Omni added agent experiments, an agent cost dashboard in preview, and Service Level Objectives (SLOs). No existing CloudWatch bill changes: the dashboard and Omni alerts are included at no additional charge, and SLO pricing is not published. Agent experiments are the only new cost. Each experiment run is an Amazon Bedrock AgentCore evaluation, billed at list price at $0.50 per 1,000 orchestration tasks plus $0.20 per million input tokens and $1.00 per million output tokens. A 200-case, 3-evaluator gate run 40 times a month comes to $73.20 at list price.

*Published 2 December 2026.*

## The short version

- Changed: three features added to CloudWatch Omni. Agent experiments (CI release gates with evaluators), agent cost (preview, estimated spend of Bedrock model calls by agent, model, session or attribute) and SLOs with error budget and burn-rate alerts.
- Effective: now, in all 12 Regions where CloudWatch Omni is available.
- Who it affects: teams running AI agents that send OpenTelemetry spans to CloudWatch. SLOs are open to any service in Omni. Everyone else sees nothing on the bill.
- Worth: nothing on existing bills. Experiments add AgentCore Evaluations charges only when you run them. The agent cost dashboard is free within service quotas. SLO pricing is not published.
- Do now: before adding the CI gate, count test cases times evaluators times runs per month. At list price that is $0.50 per 1,000 plus the evaluator tokens.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [CloudWatch Omni Pricing 2026: Agent Experiments, Agent Cost and SLOs](https://beamreach.ai/docs/aws-cloudwatch-omni-includes-agent-experiments-agent-cost-2026-12.html).

## Sources

- [Amazon CloudWatch Omni now includes agent experiments, agent cost, and SLOs](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-omni-agent-observability-v2/), AWS What's New, 1 December 2026
- [Amazon CloudWatch Omni pricing](https://aws.amazon.com/cloudwatch/omni/pricing/)
- [Understanding your Omni bill](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-understand-pricing.html), CloudWatch User Guide
- [Amazon Bedrock AgentCore pricing](https://aws.amazon.com/bedrock/agentcore/pricing/), Evaluations section
- [Experiments](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-agents-experiments.html), CloudWatch User Guide
- [Agent cost](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-agent-cost.html), CloudWatch User Guide
- [Monitor service reliability with SLOs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-monitor-service-reliability-with-slos.html), CloudWatch User Guide
- [Supported Regions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-supported-regions.html), CloudWatch User Guide
- [Amazon CloudWatch Omni](https://aws.amazon.com/cloudwatch/omni/), product page
- [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS DevOps Agent pricing](https://aws.amazon.com/devops-agent/pricing/)
- [AWS CLI: ce get-dimension-values](https://docs.aws.amazon.com/cli/latest/reference/ce/get-dimension-values.html), [ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html), [logs describe-log-groups](https://docs.aws.amazon.com/cli/latest/reference/logs/describe-log-groups.html)
- [Terraform: aws_cloudwatch_log_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group)
- [CloudWatch Omni experiments SDK](https://github.com/aws-observability/cloudwatch-omni-experiments-sdk-python)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
