---
url: https://planetscale.com/docs/neki/vitess-and-postgres
title: "Vitess And Postgres"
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

# Neki vs Vitess

> Vitess concepts mapped to Neki's Postgres architecture

If you already know Vitess, Neki will look familiar. A router sits in front of shards, configuration defines data placement, and live workflows can copy and stream data for operations such as resharding while the database continues serving traffic. Cutover, failures, and client reconnects can still produce transient errors that applications must handle.

However, Neki is not Vitess with MySQL swapped for Postgres.
Many parts of Vitess's design are MySQL-specific.
Neki serves a similar purpose but implements routing and cluster operations for Postgres semantics.

## The shared model

| | Vitess | Neki |
| - | - | - |
| Client protocol | MySQL | Postgres |
| Query router | VTGate | [Router](https://planetscale.com/docs/neki/overview.md#routers) |
| Database in a shard | MySQL | Postgres |
| Routing model | Keyspaces, VSchema, and vindexes | [Data topology](https://planetscale.com/docs/neki/data-topology.md), shard groups, and shard indexes |
| Data movement | VReplication | [Replicator](https://planetscale.com/docs/neki/replication.md) workflows |
| Cluster operations | vtctld and related control plane | [Admin service](https://planetscale.com/docs/neki/overview.md#the-admin) |

Both systems route queries, control fanout, coordinate primary changes, and move data while continuing to serve eligible traffic.
The implementation for each system is designed with the underlying relational database in mind.

## Related comparisons

* [Neki vs PlanetScale Postgres](https://planetscale.com/docs/neki/coming-from-postgres.md)
* [PlanetScale Postgres vs Vitess](https://planetscale.com/docs/postgres-vs-vitess.md)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
