---
url: https://planetscale.com/docs/neki/neki-dashboard
title: "Neki Dashboard"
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

# Neki database dashboard

> Cluster topology, summary statistics, and query performance for a Neki database

This page covers Neki.

Postgres version: [Postgres](https://planetscale.com/docs/postgres/dashboard.md)

Open a Neki database to see the selected [branch](https://planetscale.com/docs/neki/branching.md): its cluster topology, summary statistics, and recent query performance.

Each branch in Neki is a distinct instance. Switch branches from the dropdown at the top right.

From the dashboard you can review:

* The [routers](https://planetscale.com/docs/neki/terminology.md#router) and the Postgres instances in each [shard](https://planetscale.com/docs/neki/terminology.md#shard)
* Live CPU and memory usage on the routers, primary, and replicas
* Database summary statistics
* Query performance for the branch
* Connection details and a new-branch action

## Cluster topology

The diagram in the center of the dashboard shows the infrastructure that serves the selected branch.

![Dashboard infrastructure diagram for a Neki production branch: a router in three availability zones above shard sh1, which has one primary and two replicas in AWS us-east-1](https://mintcdn.com/planetscale-2/6i1lJ6cNfB-VSsaH/neki/neki-dashboard/infrastructure-diagram.png?fit=max\&auto=format\&n=6i1lJ6cNfB-VSsaH\&q=85\&s=b28585fecdce842dcd1c641a0bc7d229)

[Routers](https://planetscale.com/docs/neki/terminology.md#router) sit above the Postgres instances. A branch can have more than one router. Each router card in the diagram shows how many instances run across availability zones, its size, live CPU, and memory.

Below the routers, the diagram shows each shard:

* **Primary**: the writable Postgres instance for that shard, with region, cluster size, and live CPU and memory
* **Replicas**: read-only Postgres instances that copy from the primary. Each replica shows region, cluster size, and replication lag

A production branch is marked **HA**. Development branches contain a primary database with no replicas.

If the branch has more than one shard, the control under the diagram lists them and their readiness. Select a shard to show its primary and replicas.
**Manage** opens [cluster configuration](https://planetscale.com/docs/neki/cluster-configuration.md) to add, assign, or resize shards.

How data arrives into shards is configured by the database's [data topology](https://planetscale.com/docs/neki/data-topology.md).

## Database summary

The panel on the right shows:

* **Postgres version** and CPU architecture
* **Tables**, **Branches**, **Region**, and **Next backup**
* **Egress bandwidth**, **Provisioned IOPS**, and **Total storage** for the selected branch
* The current billing cycle
* The next [maintenance window](https://planetscale.com/docs/neki/cluster-configuration/maintenance-windows.md), with a **Manage** link

## Performance metrics

Below the diagram, a dropdown selects a time-series graph for the branch.
Available metrics include:

* Query latency (p50, p95, p99, p99.9, and max)
* Queries per second
* Rows read
* Rows written
* Query errors

**View all query insights** opens [Query Insights](https://planetscale.com/docs/neki/monitoring/query-insights.md) for query-pattern detail.
Historical router, shard, and storage graphs live on the [Metrics](https://planetscale.com/docs/neki/monitoring/metrics.md) page.

## Connecting to your database

**Connect** generates credentials for a router on the selected branch.
See [Connect to Neki](https://planetscale.com/docs/neki/connecting.md).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
