---
url: https://planetscale.com/docs/vitess/schema-changes/data-branching
title: "Data Branching"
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

# Data Branching®

This page covers Vitess.

## Overview

The PlanetScale Data Branching® feature allows you to create isolated copies of your database that include both the schema and data. This differs from our [regular branching feature](https://planetscale.com/docs/vitess/schema-changes/branching.md), which only includes the schema.

## Enable the Data Branching® feature for your database.

Before you can use the feature, you have to enable it in your database settings page.

**Step 1**

Navigate to the database that you'd like to enable.

**Step 2**

Click on the "**Settings**" link in the header navigation bar.

**Step 3**

Scroll to the option with the text "**Enable Data Branching®**"

**Step 4**

Enable this option and click "**Save database settings**".

## Create a new seeded branch

**Step 1**

After enabling the Data Branching® feature, navigate to the dashboard page of the database.

**Step 2**

Clicking on "**New Branch**" should now offer an option to select "**Seed Data**".

* **None**: Creates a database branch with only the **schema** copied to the new branch.
* **From most recent backup**: Creates a database branch with both the **schema and data** from the latest backup of the Base branch.

![PlanetScale dashboard new branch dialog with seed option](https://mintcdn.com/planetscale-2/pncBnOWnwAfGxG1f/images/assets/docs/concepts/data-branching/branch.jpg?fit=max\&auto=format\&n=pncBnOWnwAfGxG1f\&q=85\&s=2f5a3a7f8ab31860712f14f90758ffd8)

> [!WARNING]
>
> Branching off of a production branch and seeding it with data can incur additional charges, as branches seeded from production are treated as production branches instead of development branches. See [question 5](#faq) in the FAQ below for more information.

3. Once you've selected an option, click "**Create branch**" to create a new branch.

   [Data Branching](https://player.vimeo.com/video/830572488?dnt=true)

### FAQ

> [accordion] Can I pick which backup is used for the new branch?
>
> PlanetScale picks the latest backup so that your new branch has the latest dataset to work with.

> [accordion] Can I pick which tables are copied into the new branch?
>
> PlanetScale seeds the new branch with **all the schema & data** from the base branch. We do not offer a way to filter out data or schema when creating a new branch.

> [accordion] Is data in the new branch kept up to date with changes to the base branch?
>
> PlanetScale does not provide data syncing between a production branch and a development branch.

> [accordion] When I merge my deploy request, will any data changes be merged back to the base branch?
>
> PlanetScale does not provide data syncing between a production branch and a development branch.

> [accordion] Will enabling the Data Branching® feature affect my billing?
>
> Yes, it can. If you are branching and seeding from a *development* branch, the new branch will count towards your [development branch usage hours](https://planetscale.com/docs/planetscale-plans.md#development-branches) in the same way that regular branching does, but because you're seeding it with data, it will also be billed for storage.
>
> However, if you branch and seed from a *production* branch, the new branch will be created as a production branch at the same resource size as the source production branch, and will therefore be billed at that size. It will also be seeded with the production data and include the 2 default production replicas, so you will be charged for the storage as well for however long the branch stays running.
>
> For example, if you are branching off a `PS-80` production branch with 100 GB of storage, and you seed the new branch with that source production branch's data, you will be billed for the new seeded branch as follows:
>
> * `PS-80 — $179`
> * `100 GB — ($0.50 * 100 GB) * 3 replicas = $135`
>
> We spin the new branch up using the same resource size as the production branch to ensure that large datasets initialize correctly and efficiently. After initialization, you may downgrade the branch size on the [Clusters page](https://planetscale.com/docs/vitess/cluster-configuration.md#adjust-your-cluster-size). All billing is prorated, so you will only be charged for the time your seeded branch is live. To avoid incurring extra charges, be sure to downsize your seeded branch, and delete it once you're done using it

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
