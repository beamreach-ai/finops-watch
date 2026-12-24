---
title: "AWSSecretsManager-Secrets on Your AWS Bill: What It Is and How to Reduce It"
description: "AWSSecretsManager-Secrets is the AWS Secrets Manager storage charge: $0.40 per secret per month at list price. It grows with forgotten secrets and replicas; delete unused ones and cache reads."
permalink: /aws-bill-secrets-manager-secrets/
date: 2026-12-24
---

# AWSSecretsManager-Secrets on Your AWS Bill: What It Is and How to Reduce It

AWSSecretsManager-Secrets is the AWS Secrets Manager charge for every secret you store, $0.40 per secret per month at us-east-1 list price, prorated by the hour. Its partner line, the API request charge, is $0.05 per 10,000 calls. When people ask why their Secrets Manager cost is so high, the usual answer is a large number of secrets nobody uses any more, secrets replicated to several Regions, or applications that call GetSecretValue on every request instead of caching.

*Published 24 December 2026.*

## The short version

- Line item: `USE1-AWSSecretsManager-Secrets` for storage and `USE1-AWSSecretsManagerAPIRequest` for API calls (note: no hyphen before APIRequest), with the Region prefix changing: `USW2-`, `EUC1-`, `EU-` (Ireland, where the call line is `EU-AWSSecretsManager-APIRequests`). The Price List groups them as `AWSSecretsManager-Secret` and `AWSSecretsManager-APIRequest`. Service: AWS Secrets Manager.
- Price: $0.40 per secret per month and $0.05 per 10,000 API calls, list price, us-east-1. A replica in another Region is billed as a separate secret.
- Usually caused by: secrets left behind by old apps, environments and tenants; secrets replicated to extra Regions; code that fetches a secret on every request.
- Biggest fix: delete secrets nobody reads (check `LastAccessedDate` first), drop replicas you do not need, and cache secret values in the application.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [AWSSecretsManager-Secrets on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-secrets-manager-secrets.html).

## Sources

- [AWS Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/)
- [AWS Price List API, AWSSecretsManager offer](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSSecretsManager/current/index.json)
- [What is AWS Secrets Manager? (Pricing section)](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Delete an AWS Secrets Manager secret](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_delete-secret.html)
- [Replicate secrets across Regions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/replicate-secrets.html)
- [Secrets Manager best practices (caching)](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
- [Get secrets from Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets.html)
- [Monitor Secrets Manager with CloudWatch](https://docs.aws.amazon.com/secretsmanager/latest/userguide/monitoring-cloudwatch.html)
- [Secrets Manager quotas](https://docs.aws.amazon.com/secretsmanager/latest/userguide/reference_limits.html)
- [Secrets managed by other AWS services](https://docs.aws.amazon.com/secretsmanager/latest/userguide/service-linked-secrets.html)
- [ListSecrets API reference](https://docs.aws.amazon.com/secretsmanager/latest/apireference/API_ListSecrets.html)
- [Password management with Amazon RDS and Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
- [AWS Systems Manager pricing (Parameter Store)](https://aws.amazon.com/systems-manager/pricing/)
- [Cost and Usage Report line item columns](https://docs.aws.amazon.com/cur/latest/userguide/Lineitem-columns.html)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
