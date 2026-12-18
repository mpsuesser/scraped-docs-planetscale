---
url: https://planetscale.com/docs/neki/branching
title: "Branching"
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

# Branching

> Create development branches, restore from backups, and run production with high availability.

A Neki branch is an isolated database environment with its own routers,
Postgres instances, data, configuration, backups, and billing. Use production
branches for serving workloads and development branches for disposable testing.

## Development branches start empty

Creating a Neki development branch provisions a new, isolated environment. It
does not copy the parent branch's schema or data. Apply your schema migrations
to the new branch and load only the test data you need.

To create a branch containing existing data, restore a [backup](https://planetscale.com/docs/neki/backups.md)
to a new branch instead of creating an ordinary development branch.

## Create a development branch

**Step 1**

From the PlanetScale dashboard, select your Neki database.

**Step 2**

Open the branch menu and select **New branch**.

**Step 3**

Choose **Development**, enter a branch name, and review the selected region and estimated price.

**Step 4**

Select **Create branch** and wait for the branch to become ready.

**Step 5**

Apply your application's schema migrations and seed data.

The new branch uses development shard and router SKUs. Its infrastructure and
usage are billed independently from the parent. See [Neki pricing](https://planetscale.com/docs/neki/pricing.md).

## Work with an isolated branch

Connections, roles, configuration profiles, parameters, extensions, and data
topology are branch-scoped. Verify the selected branch before changing its
configuration or running DDL.

An empty development branch is useful for testing schema setup from scratch.
See [Development environments](https://planetscale.com/docs/neki/development-environments.md) for a repeatable
setup and guidance for production-like data.

## Promote a branch

New branches are created as development branches. You can [promote a branch](https://planetscale.com/docs/neki/promote-branch.md) to production.

## Move development data to production

To keep the data from a development branch, create a backup and restore it to a
new branch with production configuration. See [Restore a
backup](https://planetscale.com/docs/neki/backups.md#restore-a-backup) for the required configuration-profile
and router sizes.

## Delete a branch

Deleting a branch removes its database infrastructure and data. The default
branch cannot be deleted while other branches remain. Confirm that any backup
or export you need has completed before deletion.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
