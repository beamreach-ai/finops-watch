---
title: "Cloud SQL for PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade"
description: "Cloud SQL for PostgreSQL 14 enters paid extended support on 1 February 2027. Every 14 instance is billed at $0.07 per vCPU per hour list price, $102.20 a month for 2 vCPUs. Upgrade to PostgreSQL 18."
permalink: /cloud-sql-for-postgresql-14-end-of-support-2027/
date: 2026-12-11
---

# Cloud SQL for PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade

Cloud SQL for PostgreSQL 14 reaches the end of regular support on 1 February 2027, when Google enrols every instance still running 14 in extended support automatically and starts billing for it. The extended support charge is $0.07 per vCPU per hour at list price in Iowa (us-central1) for the first two years, so a 2 vCPU instance costs an extra $102.20 a month on top of its normal price. The target is PostgreSQL 18, the current default version, reachable with one in-place upgrade. Instances still on 14 on 1 February 2030 are upgraded by Google automatically.

*Published 11 December 2026.*

## The short version

- Deadline: 1 February 2027. PostgreSQL 14 enters extended support on Cloud SQL and every 14 instance is enrolled and billed automatically.
- Charge: $0.07 per vCPU per hour ($0.14 for high availability) at list price in Iowa (us-central1) for years 1 and 2, then double, on top of the normal instance price.
- Who it affects: any Cloud SQL instance whose database version starts with POSTGRES_14, in any project, region or edition. Read replicas count.
- Do now: list every 14 instance across projects (command below) and upgrade the least important one to 18 as a rehearsal.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Cloud SQL for PostgreSQL 14 End of Support 2027: Extended Support Cost and How to Upgrade](https://beamreach.ai/docs/cloud-sql-for-postgresql-14-end-of-support-2027.html).

## Sources

- [Cloud SQL for PostgreSQL database versions](https://cloud.google.com/sql/docs/postgres/db-versions)
- [Cloud SQL for PostgreSQL extended support](https://cloud.google.com/sql/docs/postgres/extended-support)
- [Cloud SQL pricing, extended support section](https://cloud.google.com/sql/pricing#extended-support-pricing)
- [Upgrade the database major version in-place](https://cloud.google.com/sql/docs/postgres/upgrade-major-db-version-inplace) and [by migrating data](https://cloud.google.com/sql/docs/postgres/upgrade-major-db-version-migrate)
- [Cloud SQL for PostgreSQL extensions](https://cloud.google.com/sql/docs/postgres/extensions), [flags](https://cloud.google.com/sql/docs/postgres/flags) and [committed use discounts](https://cloud.google.com/sql/docs/postgres/cud)
- gcloud reference: [sql instances list](https://cloud.google.com/sdk/gcloud/reference/sql/instances/list), [describe](https://cloud.google.com/sdk/gcloud/reference/sql/instances/describe), [patch](https://cloud.google.com/sdk/gcloud/reference/sql/instances/patch), [pre-check-major-version-upgrade](https://cloud.google.com/sdk/gcloud/reference/sql/instances/pre-check-major-version-upgrade), [projects list](https://cloud.google.com/sdk/gcloud/reference/projects/list) and [asset list](https://cloud.google.com/sdk/gcloud/reference/asset/list)
- [Cloud Asset Inventory: listing assets](https://cloud.google.com/asset-inventory/docs/listing-assets)
- [View your billing reports](https://cloud.google.com/billing/docs/how-to/reports) and [Google Cloud SKUs](https://cloud.google.com/skus)
- [Terraform google_sql_database_instance](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/sql_database_instance)
- [PostgreSQL 15.0 release notes](https://www.postgresql.org/docs/release/15.0/) and [PostgreSQL 18.0 release notes](https://www.postgresql.org/docs/release/18.0/)
- [endoflife.date: PostgreSQL](https://endoflife.date/postgresql)

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
