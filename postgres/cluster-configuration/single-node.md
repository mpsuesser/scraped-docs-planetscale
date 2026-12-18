---
url: https://planetscale.com/docs/postgres/cluster-configuration/single-node
title: "Single Node"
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

# Single node

> Single node Postgres databases come with a single primary and no replicas, and are a great cost-effective option for development or production workloads that do not require high availability.

This page covers Postgres.

> [!NOTE]
>
> Single node is only available for network-attached storage databases. You cannot create a single node
> [Metal](https://planetscale.com/docs/metal.md) database.

Single node databases are available on all network-attached storage cluster sizes and begin at \$5/month. For full single node pricing, see the [pricing](https://planetscale.com/pricing) page.

To create a single node database, just select "**Single node**" and your cluster size during the database creation process.

## Resizing your single node database

You can upsize or downsize your single node Postgres database by going to "**Clusters**", selecting the cluster size from the dropdown, and clicking "**Queue instance changes**", "**Apply changes**". During the resize, we will surge a new replica on the selected size, sync your data, promote the replica to primary, and decommission the old node.

## Switch from single node to HA

To upgrade your single node database to an HA cluster, go to the Clusters page, select the "HA Primary + Multi-replica" option, choose your cluster size from the dropdown (network-attached storage or [Metal](https://planetscale.com/docs/metal.md)), click "Queue instance changes", and click "Apply changes".

During this process, 2 additional replicas across 3 Availability Zones are added to your database cluster. If you selected a Metal cluster, your data is copied over to the new instances with locally-attached storage. It follows the process described in the [Upgrading to a Metal database documentation](https://planetscale.com/docs/metal/create-a-metal-database.md#upgrading-an-existing-database-to-metal).

## Switch from HA to single node

To switch an HA database with 1 primary and 2+ replicas to single node, go to your Clusters page, select "Single node", choose a cluster size, click "Queue instance changes", and click "Apply changes".

This will remove any existing replicas you have and leave you with a single non-HA primary.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
