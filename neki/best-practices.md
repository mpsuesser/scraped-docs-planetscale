---
url: https://planetscale.com/docs/neki/best-practices
title: "Best Practices"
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

# Neki best practices

> Data placement, transaction scope, and workload isolation

## Design data placement before adding shards

For sharded data, choose shard keys from queries and transactions your application relies on. Prefer keys that:

* Distribute data and writes evenly.
* Appear in the predicates of latency-sensitive queries.
* Keep rows that are joined or updated together in the same shard group.
* Remain stable for the lifetime of a row.

Index shard-key columns and keep their statistics current for query planning.
See [Data topology](https://planetscale.com/docs/neki/data-topology.md#shard-indexes) for details.

Use [reference tables or global secondary indexes (GSIs)](https://planetscale.com/docs/neki/reference-tables-and-gsis.md)
when queries need data that their shard-key route does not provide:

* Reference tables duplicate a small shared dataset across shards so joins to
  sharded data remain local.
* GSIs map another lookup key to the owner row's shard key.

Topology declarations do not bootstrap historical data. Populate and verify
every reference-table copy before binding it. Create a GSI disabled, backfill
and verify its lookup table while following owner changes, and enable it only
at cutover. An enabled but incomplete GSI can return incomplete results without
an error.

`COPY FROM` does not maintain GSI lookup rows for a sharded owner table. Keep
the GSI disabled while copying, then backfill, verify, and enable it through the
same activation process.

Once application data is placed across shards, leave the [authoritative shard group](https://planetscale.com/docs/neki/data-topology.md#authoritative-shard-group) as a separate shard.
Size it for metadata, catalog work, sequence reservations, and remaining unsharded tables.

## Keep transactions on one shard when possible

Neki can route a transaction to more than one shard, but cross-shard transactions do not provide atomic commit across all shards.
Include the shard key in transactional queries and verify the query plan before depending on multi-statement behavior.
See [Transactions across shards](https://planetscale.com/docs/neki/transactions.md).

## Watch for scatter queries

A query without enough routing information can run on every shard.
Use `EXPLAIN` and [Query Insights](https://planetscale.com/docs/neki/monitoring/query-insights.md) to look for an unexpected number of shard calls, then add a routing predicate or revisit the topology.

## Separate workload classes

Shards do not need to be evenly sized or identically configured.
Assign resources, replicas, parameters, extensions, and more according to the requirements of the data within the shard.

Use additional [router groups](https://planetscale.com/docs/neki/cluster-configuration.md#configure-router-groups) when a workload needs independent router sizing or autoscaling.
Choose the group on the **Connect** page.

Profile, router, and Admin changes are asynchronous. Follow the object's
**Changes** tab and wait for it to finish before submitting a dependent change.
PlanetScale's [orchestration layer](https://planetscale.com/docs/neki/terminology.md#orchestration-layer)
rolls the requested configuration through the affected resources.

## Monitor capacity and recovery

Review [Metrics](https://planetscale.com/docs/neki/monitoring/metrics.md) for CPU, memory, connections, storage, router errors, and replication lag.
On the **Storage** tab, also watch WAL growth and archive failures.
[Anomalies](https://planetscale.com/docs/neki/monitoring/anomalies.md) flags queries that run slower than their baseline.

Schedule an [MCP](https://planetscale.com/docs/mcp-server.md) agent to review [Query Insights](https://planetscale.com/docs/neki/monitoring/query-insights.md), query errors, and [schema recommendations](https://planetscale.com/docs/neki/monitoring/schema-recommendations.md).
[Self-improving database](https://planetscale.com/docs/self-improving-database.md) has prompts you can run with Cursor Automations.

Required [backup](https://planetscale.com/docs/neki/backups.md) schedules run automatically.
Choose retention for manual backups, and periodically restore into a disposable branch.
A successful backup verifies that data was captured; a restore test verifies the recovery workflow your application depends on.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
