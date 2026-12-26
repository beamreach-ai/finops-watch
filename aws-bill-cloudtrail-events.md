---
title: "CloudTrail PaidEventsRecorded on Your AWS Bill: What It Is and How to Reduce It"
description: "CloudTrail PaidEventsRecorded is $2.00 per 100,000 extra management events, DataEventsRecorded $0.10 per 100,000 data events (list price). Fix duplicate trails and broad S3 selectors."
permalink: /aws-bill-cloudtrail-events/
date: 2026-12-26
---

# CloudTrail PaidEventsRecorded on Your AWS Bill: What It Is and How to Reduce It

PaidEventsRecorded is the AWS CloudTrail charge for every extra copy of management events a trail delivers, $2.00 per 100,000 events at us-east-1 list price; the first copy in each region is free. DataEventsRecorded is the charge for data events (S3 object, Lambda invoke, DynamoDB item calls), $0.10 per 100,000 events at list price, with no free copy. When people ask why CloudTrail cost is so high, the answer is usually a second trail duplicating management events, or a trail logging data events for every S3 bucket.

*Published 26 December 2026.*

## The short version

- Line item: `<region>-PaidEventsRecorded` and `<region>-DataEventsRecorded`, for example `USE1-PaidEventsRecorded`, `USE1-DataEventsRecorded`, `USW2-DataEventsRecorded`, `EU-PaidEventsRecorded` (Ireland), `EUC1-DataEventsRecorded` (Frankfurt). Service: AWS CloudTrail.
- Price: $2.00 per 100,000 paid management events and $0.10 per 100,000 data events, list price, us-east-1 (the same in every region checked).
- Usually caused by: two trails recording the same management events in one region (often an organization trail plus an account trail), and data event selectors set to "all S3 buckets" or "all Lambda functions".
- Biggest fix: delete or narrow the duplicate trail, and use advanced event selectors to log only the buckets, functions and API calls someone actually reviews.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [CloudTrail PaidEventsRecorded on Your AWS Bill: What It Is and How to Reduce It](https://beamreach.ai/docs/aws-bill-cloudtrail-events.html).

## Sources

- [AWS CloudTrail pricing](https://aws.amazon.com/cloudtrail/pricing/)
- [AWS Price List API, AWSCloudTrail region index](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSCloudTrail/current/region_index.json)
- [AWS Price List API, AWSCloudTrail us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSCloudTrail/current/us-east-1/index.json)
- [Viewing your CloudTrail cost and usage with Cost Explorer](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-costs.html)
- [Managing CloudTrail trail costs](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-trail-manage-costs.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Suppressing recursive events with recursive logging](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-trail-recursive-logging.html)
- [Creating a CloudTrail table in Athena with partition projection](https://docs.aws.amazon.com/athena/latest/ug/create-cloudtrail-table-partition-projection.html)
- [AWS CLI: ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html)
- [AWS CLI: cloudtrail describe-trails](https://docs.aws.amazon.com/cli/latest/reference/cloudtrail/describe-trails.html)
- [AWS CLI: cloudtrail get-event-selectors](https://docs.aws.amazon.com/cli/latest/reference/cloudtrail/get-event-selectors.html)
- [CUR 2.0 line item columns](https://docs.aws.amazon.com/cur/latest/userguide/table-dictionary-cur2-line-item.html)
- [Terraform aws_cloudtrail](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudtrail)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
