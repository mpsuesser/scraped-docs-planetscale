---
url: https://planetscale.com/docs/postgres/troubleshooting/switchovers
title: "Switchovers"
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

# Switchovers

> Move the primary of a Postgres branch to a replica on demand.

This page covers Postgres.

## Overview

A switchover moves the primary of a Postgres branch to one of its replicas on demand. The current primary steps down and a replica is promoted in its place, using the same battle-tested mechanism PlanetScale uses for [automatic failovers](https://planetscale.com/docs/postgres/operations-philosophy.md). Writes are briefly interrupted (on the order of seconds) while the switch completes.

Switchovers are useful when you want to:

* Verify that your application tolerates a primary change before you depend on it during an unplanned failover
* Move the primary ahead of planned work, instead of waiting for routine maintenance to switch over the primary for you

> [!NOTE]
>
> A branch without replicas has nothing to promote. Requesting a switchover on a single-node branch **restarts the instance in place** instead, and the branch is unreachable while it comes back. Check the `method` field on the switchover (`switchover` or `restart`) to see which one a branch got.

## Start a switchover

A branch accepts one switchover at a time. You can start one from the dashboard, the CLI, or the API.

### Dashboard

On the branch page, open the cluster actions menu (the kebab icon next to the cluster summary) and select **Switch over to replica**. On a single-node branch the action reads **Restart cluster** instead.

### CLI

```bash theme={null}
pscale branch switchover $DATABASE $BRANCH
```

### API

```bash theme={null}
curl -X POST \
  "https://api.planetscale.com/v1/organizations/$ORG/databases/$DATABASE/branches/$BRANCH/switchovers" \
  -H "Authorization: $API_TOKEN"
```

See the [create switchover API reference](https://planetscale.com/docs/api/reference/create_switchover.md) for details.

## Choose the replica to promote

By default, an eligible replica is selected automatically. To pick one yourself, first find replica names with `pscale branch infra $DATABASE $BRANCH` or on the branch page in the dashboard, then pass the exact replica `name` as the candidate:

```bash theme={null}
pscale branch switchover $DATABASE $BRANCH --candidate $REPLICA_NAME
```

```bash theme={null}
curl -X POST \
  "https://api.planetscale.com/v1/organizations/$ORG/databases/$DATABASE/branches/$BRANCH/switchovers" \
  -H "Authorization: $API_TOKEN" \
  -d '{"candidate": "$REPLICA_NAME"}'
```

A candidate can only be specified for a branch with replicas.

## Controlling when a switchover happens

By default, planned maintenance switches the primary over whenever it is necessary. To choose when that happens, set the **Failover strategy** parameter to `manual` on the [Parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md) tab.

With the `manual` strategy:

1. Maintenance restarts the replicas as usual.
2. Before it performs the switchover, maintenance waits. A banner on the dashboard shows that the branch has a pending switchover.
3. When you're ready, select **Switch over to replica** in the banner, or [start a switchover](#start-a-switchover) from the CLI or the API.
4. Maintenance is executed on the old primary.

> [!NOTE]
>
> The `manual` strategy only applies to planned maintenance. Emergency failovers still happen right away. For example, if the primary fails, or its node is going away or has imminent maintenance, the failover does not wait.

## Track the outcome

A switchover moves through `pending`, `running`, and a terminal state of `succeeded` or `failed`. List or fetch switchovers via the API:

```bash theme={null}
curl "https://api.planetscale.com/v1/organizations/$ORG/databases/$DATABASE/branches/$BRANCH/switchovers" \
  -H "Authorization: $API_TOKEN"
```

> [!WARNING]
>
> A switchover that ends in the `failed` state has an **unconfirmed outcome**: the primary may still have moved, and nothing is rolled back. Check which instance is currently primary (with `pscale branch infra` or the dashboard) before retrying.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
