---
title: "AWS Glue Pricing 2026: Graviton Workers Cost 10% Less per DPU-Hour"
description: "From 29 November 2026 AWS Glue 6.0 Spark jobs can run on Graviton workers at $0.277 per DPU-hour instead of $0.308 in US East (N. Virginia), 10% less at list price. One worker-type change."
permalink: /aws-glue-offers-graviton-based-workers-delivering-up-2026-11/
date: 2026-11-30
---

# AWS Glue Pricing 2026: Graviton Workers Cost 10% Less per DPU-Hour

From 29 November 2026, AWS Glue Spark jobs on Glue 6.0 or later can run on Graviton (arm64) workers. In US East (N. Virginia) a general-purpose Graviton DPU-hour is $0.277 at list price against $0.308 for the x86 worker of the same size, 10.1% less. Memory-optimized R workers go from $0.364 to $0.328 per M-DPU-hour. Switching is a one-field change of the job's worker type, and AWS says Graviton becomes the default worker type from Glue 6.1.

*Published 30 November 2026.*

## The short version

- Changed: every Glue worker size has a `.GRAVITON` variant (G.1X.GRAVITON to G.16X.GRAVITON, R.1X.GRAVITON to R.8X.GRAVITON) priced 10% below the x86 variant. Interactive sessions and notebooks get the same rate.
- Effective: now, for jobs on Glue 6.0 or later, in all AWS Commercial, GovCloud (US) and China Regions.
- Who it affects: anyone running Glue for Apache Spark jobs, streaming jobs or interactive sessions. Python shell jobs, crawlers, Flex runs and Data Catalog charges do not change.
- Worth: $0.031 per DPU-hour at list price in US East (N. Virginia). A nightly job using 300 DPU-hours a month goes from $92.40 to $83.10. Jobs still on Glue 5.x pay $0.44 and would pay 37% less on Glue 6.0 Graviton.
- Do now: list your jobs' Glue version and worker type with `aws glue get-jobs`. Anything on 6.0 with an x86 G or R worker is a candidate.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [AWS Glue Pricing 2026: Graviton Workers Cost 10% Less per DPU-Hour](https://beamreach.ai/docs/aws-glue-offers-graviton-based-workers-delivering-up-2026-11.html).

## Sources

- [AWS Glue now offers AWS Graviton-based workers, delivering up to 34% lower costs](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-graviton-processors-lower-costs/) (AWS What's New, 29 November 2026)
- [AWS Price List file for AWS Glue, US East (N. Virginia)](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSGlue/current/us-east-1/index.json) (version 20261129210921)
- [AWS Glue pricing](https://aws.amazon.com/glue/pricing/)
- [AWS Glue worker types](https://docs.aws.amazon.com/glue/latest/dg/worker-types.html)
- [AWS Glue API: Job](https://docs.aws.amazon.com/glue/latest/webapi/API_Job.html)
- [Migrating to AWS Glue 6.0](https://docs.aws.amazon.com/glue/latest/dg/migrating-version-60.html)
- [AWS Glue release notes](https://docs.aws.amazon.com/glue/latest/dg/release-notes.html)
- [AWS Glue 6.0 delivers 30% price reduction and Iceberg v3 support](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-glue-6-0-price-reduction-iceberg-v3/) (AWS What's New, 21 August 2026)
- [AWS CLI: glue get-jobs](https://docs.aws.amazon.com/cli/latest/reference/glue/get-jobs.html), [glue get-job-runs](https://docs.aws.amazon.com/cli/latest/reference/glue/get-job-runs.html), [glue update-job](https://docs.aws.amazon.com/cli/latest/reference/glue/update-job.html), [ce get-cost-and-usage](https://docs.aws.amazon.com/cli/latest/reference/ce/get-cost-and-usage.html)
- [Terraform AWS provider: aws_glue_job](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/glue_job)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
