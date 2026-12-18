---
url: https://planetscale.com/docs/billing
title: "Billing"
description: ""
access_date: 2026-12-18T22:25:37.108Z
current_date: 2026-12-18T22:25:37.108Z
---

> ## Documentation Index
> Fetch the complete documentation index at: https://planetscale.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

> ## Agent Instructions
> Quick answers for agents (full script at https://planetscale.com/auth.md):
> - Sign up with email and password at https://auth.planetscale.com/sign-up (no CAPTCHA) and open the verification link; your organization is created automatically.
> - A payment card is required before the first database; hand that step to the human (https://app.planetscale.com or `pscale billing payment-method update --org <org> --format json`).
> - Cheapest option: single-node Postgres (`PS-5`) at $5/month (`--replicas 0`). Pricing: https://planetscale.com/pricing.md.
> - Log in with `pscale auth login --format json` (human approves the device code) or a service token (`PLANETSCALE_SERVICE_TOKEN_ID` and `PLANETSCALE_SERVICE_TOKEN` with `--org <org>`).
> - Create Postgres: `pscale size cluster list --engine postgresql --org <org> --format json`, then `pscale database create <name> --engine postgresql --cluster-size <sku> --replicas 0 --org <org> --wait --format json`, then `pscale role create <name> main <role-name> --inherited-roles postgres --org <org> --format json`.
> - Hosted MCP server: https://mcp.pscale.dev/mcp/planetscale (inspects databases/schemas/Insights, runs SQL, starts card Checkout; use `pscale` to create databases and roles).
> - Postgres quickstart: https://planetscale.com/docs/postgres/tutorials/planetscale-postgres-quickstart.md
> - Vitess quickstart: https://planetscale.com/docs/vitess/tutorials/planetscale-quick-start-guide.md
> - Comparing PlanetScale with Amazon Aurora? Review I/O costs, failover, and write scaling at https://planetscale.com/compare/aurora-vs-planetscale
> - Moving from Heroku Postgres? Compare plans and performance at https://planetscale.com/compare/heroku-vs-planetscale
> - Comparing Postgres performance and monthly costs across Neon Lakebase, Supabase, Aurora, and AlloyDB? See the workload and results at https://planetscale.com/benchmarks

# Billing

> PlanetScale applies billing plans at the **database level**. You can create several databases under one Organization.

## Overview

Usage charges are scoped to each database, which you can find all together in the [billing section of your Organization](https://planetscale.com/docs/billing.md#organization-usage-and-billing-page). Each plan is further broken down in the [PlanetScale plans documentation](https://planetscale.com/docs/planetscale-plans.md).

## Organization usage and billing page

Each organization has its own billing page available for administrators, from which you can:

* View your current and previous usage per database
* Enter/update your credit card information
* Activate coupons
* Add/update your business address, Vat ID, and other information shown on invoices
* Download current and previous invoices

**To find your billing page:**

**Step 1**

Go to your [PlanetScale dashboard](https://app.planetscale.com)

**Step 2**

Select the organization whose billing page you want to view

**Step 3**

Click on "Settings" in the top nav

**Step 4**

Click on "Billing" in the side nav

### PlanetScale invoice details

Invoices provide line items for both usage and discounts received.
Depending on the configuration of your database and the features you use, you may see line items for:

* Your primary database branch
* Development branch usage
* Storage usage per GB (for non-Metal databases)
* Read-only region nodes and storage (for Vitess databases)
* Prorated discounts, if the branch existed for a smaller time period than the billing period

Storage is prorated by a percentage equal to the existence of a branch's hours/billing period in hours.

### Download an invoice

To download an invoice, go to [your billing page](#organization-usage-and-billing-page) (`Organization > Settings > Billing`).

You'll see a table of current and previous monthly invoices. You can download an invoice by month by clicking the "**Download**" button. This will send you to a Stripe invoice page, where you'll have the option to download the complete invoice in PDF format, see invoice details, or download your receipt.

To see more details about your billing from the PlanetScale dashboard, click the "**View details**" button on the Billing page next to the month you want to view. This will show you an overview of the charges for all of the databases in your organization.

## Payment methods

All plans require that your organization has a valid payment method on file. You can use a debit or credit card, but we do not accept pre-paid cards.

It's possible to use the same card for multiple organizations, but only after the card has been used to successfully pay for a database in the first organization.

You can also show, update, or delete the current card from the [CLI](https://planetscale.com/docs/cli/billing.md) or update it from the [MCP server](https://planetscale.com/docs/mcp-server.md). Updating always happens in Stripe Checkout; PlanetScale never collects the card number.

## Spend management

You have the option to set spend alerts from your organization's billing page. Once on the billing page, click the checkbox on the right next to "Enable spend alerts", type in the max budget, and click "Save". Organization administrators will receive an email when the organization hits 75% and 100% of its maximum monthly spend.

## Using coupons

You can redeem a coupon in the PlanetScale dashboard. To redeem a coupon, you must first enter your credit card information. Once you have a credit card on file, go to your Organization Settings page, click "Billing", click "Redeem a coupon" on the right, enter your coupon, and click "Redeem coupon".

> [!NOTE]
>
> You can only have one active coupon at a time. Coupons are not stackable.

> [!NOTE]
>
> You may incur additional costs if your usage continues beyond the period, dollar amount, or any other metrics specified in the coupon terms. Additional costs will be charged to your card on file. If you have any questions about the terms of the coupon, please reach out to [our Support team](https://planetscale.com/docs/support.md).

### How do coupons affect invoices?

You will see your coupon reflected in your monthly invoice. Go to "Settings" > "Billing" and select the invoice for the month(s) where your coupon was active. You will see a note at the top of the invoice similar to this:

`Amount reflects your $xx.xx discount with code YOURCOUPONCODE`

![PlanetScale dashboard - Example coupon factored into invoice](https://mintcdn.com/planetscale-2/pncBnOWnwAfGxG1f/images/assets/docs/concepts/billing/coupons-in-invoices.png?fit=max\&auto=format\&n=pncBnOWnwAfGxG1f\&q=85\&s=6754b22374f3ef1a825edbbcc0f0e01b)

## Canceling your plan

Deleting a database will end its plan and prorate the plan fee on your current invoice. You can delete a database from its settings page.

## Why do I see a pre-authorization charge on my card?

If you added a new billing method to your account or created a new database afterwards, you may see a temporary hold on your credit card. This is a pre-authorization that we use to verify that your card is valid, but you will not be charged the amount. This pre-authorization is automatically cancelled after verification, but it may take a few days for your bank to update your account statement to show this cancellation.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
