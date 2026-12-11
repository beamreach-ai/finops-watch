---
title: "Amazon Bedrock AgentCore Pricing 2026: Evaluations cut 10x, cost per agent"
description: "AgentCore Evaluations list prices fell on 1 December 2026: built-in evaluators from $2.40 to $0.20 per 1M input tokens, custom from $1.50 to $0.50 per 1,000. Per-agent and fleet cost views in preview."
permalink: /aws-bedrock-agentcore-adds-cost-visibility-every-agent-2026-12/
date: 2026-12-11
---

# Amazon Bedrock AgentCore Pricing 2026: Evaluations cut 10x, cost per agent

Amazon Bedrock AgentCore Evaluations is cheaper from 1 December 2026: built-in evaluators now cost $0.50 per 1,000 orchestration tasks plus $0.20 per 1M input tokens and $1.00 per 1M output tokens at list price in US East (N. Virginia), down from $2.40 and $12.00 per 1M tokens. Custom evaluators fall from $1.50 to $0.50 per 1,000. On AWS's own worked example the monthly Evaluations bill drops from $1,804.50 to $178.50. The same announcement adds estimated cost per agent, session and span in AgentCore Observability and a fleet view in AWS Agent Registry, both in preview and both billed only through CloudWatch.

*Published 11 December 2026.*

## The short version

- Changed: AgentCore Evaluations moved to a per-task plus per-token model at a twelfth of the old token rates. AgentCore Observability and AWS Agent Registry gained estimated cost views (preview).
- Effective: announced 1 December 2026; the pricing page showed the new rates on 2 December. AWS has not published a separate effective date.
- Who it affects: every account running AgentCore Evaluations. Cost visibility only covers agents in US East (N. Virginia), US East (Ohio) and US West (Oregon).
- Worth: on AWS's example workload, $1,626.00 less per month, a 90.1% cut, at list price in US East (N. Virginia).
- Do now: pull last month's Evaluations usage types from Cost Explorer and recompute them at the new rates.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Amazon Bedrock AgentCore Pricing 2026: Evaluations cut 10x, cost per agent](https://beamreach.ai/docs/aws-bedrock-agentcore-adds-cost-visibility-every-agent-2026-12.html).

## Sources

- [AWS What's New: Amazon Bedrock AgentCore adds cost visibility for every agent and fleet, plus lower-cost evaluations (1 December 2026)](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/)
- [Amazon Bedrock AgentCore pricing (live page, read 2 December 2026)](https://aws.amazon.com/bedrock/agentcore/pricing/)
- [Amazon Bedrock AgentCore pricing, archived 3 November 2026 (before prices)](http://web.archive.org/web/20261103191145/https://aws.amazon.com/bedrock/agentcore/pricing/)
- [AWS Price List, AmazonBedrockAgentCore, US East (N. Virginia), version 30 November 2026](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockAgentCore/current/us-east-1/index.csv)
- [AWS Price List, AmazonCloudWatch, US East (N. Virginia)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/us-east-1/index.csv)
- [AgentCore docs: About agent cost visibility](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-about-agent-cost-visibility.html)
- [AgentCore docs: Set up agent cost visibility](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-set-up.html)
- [AgentCore docs: Turn on cost metrics](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-turn-on-cost-metrics.html)
- [AgentCore docs: Model pricing caveats](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-model-pricing-caveats.html)
- [AgentCore docs: Viewing agent fleet cost and usage in AWS Agent Registry](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/registry-cost-observability.html)
- [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
