---
url: https://planetscale.com/docs/neki/development-environments
title: "Development Environments"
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

# Development environments

> Set up empty branches for schema work and disposable test data.

Use a Neki development branch for application development, integration tests,
schema rehearsal, and other non-production work. Each branch is isolated from
its parent and has its own connection strings and infrastructure.

## Initialize the environment

[Development branches start empty](https://planetscale.com/docs/neki/branching.md#development-branches-start-empty).
Treat environment creation as a repeatable application setup:

**Step 1**

Create a [development branch](https://planetscale.com/docs/neki/branching.md#create-a-development-branch) and wait for it to become ready.

**Step 2**

Create a role or password for the branch.

**Step 3**

Run the same schema migration command used by a fresh application deployment.

**Step 4**

Load deterministic seed or fixture data.

**Step 5**

Run a connection check and the application's integration tests.

This workflow catches migrations that accidentally depend on objects or data
already present in a long-lived database.

## Test with representative topology

A new development branch begins with one managed shard. One shard is enough for
most schema and compatibility tests, but it cannot reveal every distributed
query problem.

When testing sharding behavior:

* Create the additional shards and data topology deliberately.
* Seed rows that cover every key range.
* Test single-shard and scatter query plans.
* Exercise joins, transactions, sequences, reference tables, and GSIs used by
  the application.
* Check [Query Insights](https://planetscale.com/docs/neki/monitoring/query-insights.md) and router metrics for
  unexpected fan-out.

## Use production-like data safely

Restore a backup to a new branch when a test requires existing data. Apply your
organization's access-control, retention, and sensitive-data policies to the
restored branch. Delete the branch and any retained manual backups after the
test is complete.

Restore sizing determines the new branch type. Select a development cluster
SKU for every configuration profile and a development router SKU when creating
a disposable environment. If you omit sizing, the restore inherits the source
profile and router settings; restoring a production backup without development
overrides creates a production branch with production availability, branch
limits, and billing. Development and production profile sizes cannot be mixed
in one restore.

Do not use a development branch as a production failover target. To serve
production traffic from a tested environment, [promote the
branch](https://planetscale.com/docs/neki/promote-branch.md) first. Promotion is not a
substitute for a production availability and recovery plan.

## Control cost

Development branches have separate shard, router, storage, backup, and network
usage. Delete environments that are no longer needed and keep test backup
retention intentional. See [Neki pricing](https://planetscale.com/docs/neki/pricing.md#development-branches).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
