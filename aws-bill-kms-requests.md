---
title: "KMS-Requests on Your AWS Bill: What It Is and How to Reduce It"
description: "KMS-Requests is AWS KMS API calls at $0.03 per 10,000 list price in us-east-1; KMS-Keys is $1 per key per month. Usually S3 SSE-KMS reads without Bucket Keys. Fix: enable S3 Bucket Keys."
permalink: /aws-bill-kms-requests/
date: 2026-12-23
---

# KMS-Requests on Your AWS Bill: What It Is and How to Reduce It

KMS-Requests is the AWS Key Management Service charge for API calls such as Decrypt, Encrypt and GenerateDataKey, at $0.03 per 10,000 requests list price in us-east-1 after a free tier of 20,000 requests a month. KMS-Keys is $1 per customer managed key per month. When people ask why their AWS KMS cost is so high, the usual answer is that another service, most often S3 with SSE-KMS, calls KMS on every object read or write.

*Published 23 December 2026.*

## The short version

- Line item: `us-east-1-KMS-Requests` and `us-east-1-KMS-Keys`. KMS uses the full region name as the prefix, not a short code: `us-west-2-KMS-Requests`, `eu-west-1-KMS-Requests`, `eu-central-1-KMS-Keys`. The free tier shows as `Global-KMS-Requests`. Service: AWS Key Management Service.
- Price: $0.03 per 10,000 symmetric requests ($3.00 per million) and $1 per customer managed key per month, prorated hourly, list price, us-east-1.
- Usually caused by: S3 buckets encrypted with SSE-KMS and no S3 Bucket Key, Lambda or application code that calls Decrypt on every request, and many customer managed keys.
- Biggest fix: turn on S3 Bucket Keys, which AWS says can reduce KMS request costs by up to 99 percent, and cache data keys or decrypted secrets in your code.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [KMS-Requests on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-kms-requests.html).

## Sources

- [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)
- [AWS Price List API, awskms region index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/awskms/current/region_index.json)
- [AWS Price List API, awskms us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/awskms/current/us-east-1/index.json)
- [Rotating AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [Deleting AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html)
- [Monitoring AWS KMS with CloudWatch](https://docs.aws.amazon.com/kms/latest/developerguide/monitoring-cloudwatch.html)
- [CloudWatch metrics by AWS service](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/aws-services-cloudwatch-metrics.html)
- [Logging AWS KMS API calls with CloudTrail](https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html)
- [Querying CloudTrail logs in Athena](https://docs.aws.amazon.com/athena/latest/ug/cloudtrail-logs.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html)
- [AWS Encryption SDK data key caching](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/data-key-caching.html)
- [SQS key management](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-key-management.html)
- [DynamoDB encryption at rest: how it works](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/encryption.howitworks.html)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
