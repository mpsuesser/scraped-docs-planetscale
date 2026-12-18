---
url: https://planetscale.com/docs/postgres/sharding
title: "Sharding"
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

# Horizontal sharding for Postgres

> Scale past a single Postgres primary with Neki

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/sharding.md)

Neki version: [Neki](https://planetscale.com/docs/neki.md)

> [!NOTE]
>
> Neki is currently in Platform Preview. Platform Preview features are “Beta Features” under the PlanetScale Terms of Service or your applicable agreement with PlanetScale. Accordingly, Neki is subject to the limitations and disclaimers applicable to Beta Features and is not covered by any service level agreement.

[Neki](https://planetscale.com/docs/neki.md) scales past a single primary while keeping one connection string. A router sits in front of real Postgres so applications keep talking to one database while data lives on one cluster or many.

PlanetScale Postgres already helps with schema recommendations, Query Insights, and faster instances on [Metal](https://planetscale.com/docs/metal.md). Neki is the upgrade when you need more than one writer, schema changes that do not stall a large table, and backups that run per cluster instead of against one heap.

You do not have to shard on day one. A new Neki database starts as one unsharded cluster and still runs the router, admin service, and sidecar: one connection string, failover, and pooling without a client-facing PgBouncer. [When to shard](https://planetscale.com/docs/neki/when-to-shard.md) depends on your traffic, access patterns, and data.

> [card] [Neki documentation](https://planetscale.com/docs/neki.md)
>
> Architecture, data topology, query planning, and cluster configuration.

> [card] [Quickstart](https://planetscale.com/docs/neki/tutorials/planetscale-quick-start-guide.md)
>
> Create a Neki database, connect, and insert data.

> [card] [When to shard](https://planetscale.com/docs/neki/when-to-shard.md)
>
> Whether a single primary is still the cheaper answer.

> [card] [Neki vs PlanetScale Postgres](https://planetscale.com/docs/neki/coming-from-postgres.md)
>
> The upgrade from a single primary, and the habits that change.

## Why sharding matters

**Horizontal sharding** splits a logical table's rows across multiple database instances, each with its own primary. A router sends each query to the shard or shards that hold the rows. That differs from **vertical scaling**, where you add CPU, memory, or faster disks to one server.

A larger instance eventually hits a ceiling on write throughput and disk, and one failure takes the whole database with it. If read capacity is your bottleneck, replicas help, but you cannot add more write capacity to a single primary.

Sharding is the next step when you need:

* **More than one writer.** Writes spread across shard primaries instead of one WAL.
* **More storage than one instance can hold.** Each shard has its own disk.
* **A smaller blast radius.** A lagged replica, a vacuum, or a restore is a shard problem, not a whole-database problem.
* **Tenant isolation.** A noisy customer can live on its own shard instead of starving the rest of the cluster.

### When horizontal sharding makes sense

**Multi-tenant SaaS** often fits when a few tenants dominate storage or query volume. A tenant key can keep each tenant's rows together and keep heavy tenants from starving others.

**Very large datasets or I/O-heavy workloads** can exhaust one primary even after you tune queries and storage. Spreading rows across shards adds capacity that a larger instance does not.

**Write-heavy applications** can scale reads with replicas, but every write still hits one primary. Sharding splits those writes.

See [When to shard](https://planetscale.com/docs/neki/when-to-shard.md) for the full decision, including what partitioning does not solve.

## Tune queries and Metal first

Neki is still in Platform Preview, and PlanetScale Postgres is still the best single-primary Postgres. Use [Query Insights](https://planetscale.com/docs/postgres/monitoring/query-insights.md) and [schema recommendations](https://planetscale.com/docs/postgres/monitoring/schema-recommendations.md) before you split the database. Many limits are expensive queries or missing indexes, not a need for more primaries.

[Metal](https://planetscale.com/docs/metal.md) uses locally attached NVMe. Workloads that look like they need sharding are sometimes hitting I/O limits that Metal removes. Tune the workload and the storage class, then move to Neki when that one primary is still the limit.

Neki is the next upgrade. You can import into an unsharded Neki database then add shards and split data later. See [Neki vs PlanetScale Postgres](https://planetscale.com/docs/neki/coming-from-postgres.md) and [Migrate PostgreSQL to Neki](https://planetscale.com/docs/neki/imports/postgres.md).

## Frequently asked questions

> [accordion] What is horizontal sharding?
>
> Rows are split across multiple database servers, and a router sends each query using a shard key. See [Why sharding matters](#why-sharding-matters) for how that differs from vertical scaling.

> [accordion] When should I shard my Postgres database?
>
> After query tuning and [Metal](https://planetscale.com/docs/metal.md) still leave one primary as the limit. See [Tune queries and Metal first](#tune-queries-and-metal-first) and [When to shard](https://planetscale.com/docs/neki/when-to-shard.md).

> [accordion] Is Neki a fork of Vitess?
>
> No. It is built from scratch for Postgres. See [Neki vs Vitess](https://planetscale.com/docs/neki/vitess-and-postgres.md).

> [accordion] How does Neki relate to PlanetScale Postgres?
>
> Neki is the upgrade from a single Postgres primary. Each shard is real Postgres. [Neki vs PlanetScale Postgres](https://planetscale.com/docs/neki/coming-from-postgres.md) covers what you gain and the habits that change.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
