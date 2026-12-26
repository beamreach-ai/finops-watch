---
title: "Azure Reservations Pricing 2027: No Exchanges for New VM and SQL Reservations"
description: "From 1 February 2027, new Azure VM, App Service and SQL Database reservations can't be exchanged, only traded in for a savings plan. For a D4s v5 at list price that flexibility costs 11.1% more."
permalink: /azure-azure-ends-exchanges-for-new-reservations-on-2026-12/
date: 2026-12-26
---

# Azure Reservations Pricing 2027: No Exchanges for New VM and SQL Reservations

Azure reservations keep their prices, but from 1 February 2027 a new 1-year or 3-year reservation for Virtual Machines, App Service, Azure SQL Database or any other service that savings plans cover can no longer be exchanged. It can still be traded in for a savings plan. At list price in East US, a Linux D4s v5 costs $86.50 a month on a 1-year reservation and $96.12 on a 1-year savings plan, so keeping flexibility after the cutoff costs 11.1% more for this example.

*Published 26 December 2026.*

## The short version

- Changed: compute and database reservations bought from 1 February 2027 can't be exchanged for another size, series, region or term. Trade-in to a savings plan stays allowed.
- Effective: 1 February 2027.
- Who it affects: anyone who buys or auto-renews Azure reservations for VMs, Dedicated Host, App Service, SQL Database, SQL Managed Instance and similar services.
- Worth: no list price changes. The cost is lost flexibility: a 1-year savings plan for a D4s v5 in East US is $9.62 a month more than a 1-year reservation, at list price.
- Do now: list every reservation with auto-renew on and every reservation expiring in 2027, and decide before 1 February which ones you will exchange, renew or replace.

## Details

How to check whether it applies to you, the steps and what to watch out for are on the full page: [Azure Reservations Pricing 2027: No Exchanges for New VM and SQL Reservations](https://beamreach.ai/docs/azure-azure-ends-exchanges-for-new-reservations-on-2026-12.html).

## Sources

- [Changes to the reservation exchange policy](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/reservation-exchange-policy-changes), Microsoft Learn (updated 7 December 2026)
- [Self-service exchanges and refunds for Azure Reservations](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/exchange-and-refund-azure-reservations), Microsoft Learn
- [Self-service trade-in for Azure savings plans](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/reservation-trade-in), Microsoft Learn
- [Decide between a savings plan and a reservation](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation), Microsoft Learn
- Azure Retail Prices API, `https://prices.azure.com/api/retail/prices?api-version=2023-01-01-preview` filtered on `Standard_D4s_v5` in `eastus` (query in step 3 above), read 26 December 2026
- [az reservations reservation-order](https://learn.microsoft.com/en-us/cli/azure/reservations/reservation-order) and [az reservations reservation](https://learn.microsoft.com/en-us/cli/azure/reservations/reservation), Azure CLI reference
- [Reservation exchange policy changes](https://docs.azure.cn/en-us/cost-management-billing/reservations/reservation-exchange-policy-changes), Azure China documentation
- [Most Azure reservation exchanges end in 2027](https://www.directionsonmicrosoft.com/reports/most-azure-reservation-exchanges-end-in-2027/), Directions on Microsoft
- [Azure reservation exchange policy 2027](https://www.usage.ai/blogs/azure/reservations/exchange-policy-2027/), Usage.ai

---

*Drafted with AI assistance; every price and calculation checked by a second agent against the provider's pages. Prices are list prices.*

[All FinOps Watch cards](./..) · [FinOps Watch on beamreach.ai](https://beamreach.ai/docs/finops-watch.html)
