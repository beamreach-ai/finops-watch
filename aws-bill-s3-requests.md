---
title: "S3 Requests-Tier1 and Tier2 on Your AWS Bill: What It Is and How to Reduce It"
description: "Requests-Tier1 is S3 PUT, COPY, POST and LIST requests at $0.005 per 1,000 list price in us-east-1; Requests-Tier2 is GET at $0.0004. Usually small objects or polling: batch writes, cut LISTs."
permalink: /aws-bill-s3-requests/
date: 2026-12-17
---

# S3 Requests-Tier1 and Tier2 on Your AWS Bill: What It Is and How to Reduce It

Requests-Tier1 and Requests-Tier2 are Amazon S3 request charges. Tier1 counts PUT, COPY, POST and LIST requests at $0.005 per 1,000 list price in US East (N. Virginia); Tier2 counts GET, HEAD and all other requests at $0.0004 per 1,000. When people ask why their S3 request cost is so high, the answer is almost always request count, not data size: applications writing many tiny objects, or code that lists a bucket over and over.

*Published 17 December 2026.*

## The short version

- Line item: `Requests-Tier1` and `Requests-Tier2` in us-east-1 (no prefix), and a region prefix elsewhere: `USE2-Requests-Tier1`, `USW2-Requests-Tier1`, `EU-Requests-Tier1` (Ireland), `EUC1-Requests-Tier2`, `APN1-Requests-Tier2`. Service: Amazon Simple Storage Service.
- Price: $0.005 per 1,000 Tier1 requests and $0.0004 per 1,000 Tier2 requests, list price, us-east-1. That is $5.00 and $0.40 per million.
- Usually caused by: many small PUTs (logs, events, thumbnails), LIST polling, and very high GET or HEAD rates on hot objects.
- Biggest fix: write fewer, larger objects and stop listing buckets in a loop. A Tier1 request costs 12.5 times a Tier2 request, so start with Tier1.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [S3 Requests-Tier1 and Tier2 on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-s3-requests.html).

## Sources

- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)
- [AWS Price List API, AmazonS3 region index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/region_index.json)
- [AWS Price List API, AmazonS3 us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/us-east-1/index.json)
- [Understanding billing and usage reports for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/aws-usage-report-understand.html)
- [AWS Region billing codes](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-region-billing-codes.html)
- [Billing for Amazon S3 error responses](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ErrorCodeBilling.html)
- [Cost Explorer filters and usage type groups](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-filtering.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [S3 metrics and dimensions in CloudWatch](https://docs.aws.amazon.com/AmazonS3/latest/userguide/metrics-dimensions.html)
- [Monitoring S3 with CloudWatch](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudwatch-monitoring.html)
- [S3 server access logging](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerLogs.html)
- [Using S3 access logs to identify requests](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-s3-access-logs-to-identify-requests.html)
- [S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
- [S3 Inventory](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html)
- [Requester Pays buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RequesterPaysBuckets.html)
- [Amazon Data Firehose buffering hints](https://docs.aws.amazon.com/firehose/latest/dev/create-configure-backup.html)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
