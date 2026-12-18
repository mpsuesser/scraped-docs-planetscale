---
url: https://planetscale.com/docs/postgres/dashboard
title: "Dashboard"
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

# PlanetScale Postgres database dashboard

> When you navigate to a database in your PlanetScale organization, you'll see a comprehensive view of your cluster health, performance metrics, and management options. You can filter this view by [branch](branching.md) by selecting from the branch dropdown at the top.

This page covers Postgres.

Neki version: [Neki](https://planetscale.com/docs/neki/neki-dashboard.md)

From the dashboard you can review:

* Your cluster's topology diagram
* Real-time performance metrics
* Summary and statistics
* Connection management
* Branch-specific views and controls

## Cluster topology

The cluster topology diagram provides a visual representation of your PostgreSQL database infrastructure, including:

* **Primary node**: The main database instance that handles all write operations
* **Replica nodes**: Read-only copies of your primary database for improved read performance and high availability

Each node includes information about the region, instance type, real-time resource utilization (CPU and memory percentage), and cluster size.

If you had additional replicas beyond the 2 default, you'll see them in this diagram.

## Database summary

The database summary section on the right-hand side displays key statistics about your PostgreSQL environment, including:

* **PostgreSQL version**: Shows the current PostgreSQL version (e.g., "17.4")
* **Tables**: Total number of tables across all schemas
* **Branches**: Count of database branches in your environment
* **CPU utilization**: Percentage of CPU currently used
* **Next backup**: Shows when the next scheduled backup will occur (e.g., "in 8 hours")
* **Total storage**: Amount of storage currently used

Production branches are clearly marked with visual indicators and badges to distinguish them from development branches. The summary also shows the current state and health of each branch, making it easy to assess your database environment at a glance.

## Performance metrics

The performance metrics section includes a dropdown to select different metrics and a time-series graph showing data over the selected time period. Available metrics include:

* Query latency (shown as p95, p99, p50, and p99.9 percentiles)
* Queries per second
* Rows read
* Rows written
* Query errors

You can select each metric from the dropdown to update the graph. There's also a "View all query insights" link to access more detailed query performance data.

### Slowest queries

The "Slowest queries during the last 24 hours" section at the bottom of the dashboard shows a detailed table with:

* **Query**: The actual SQL query text
* **Count**: Number of times the query was executed
* **p50 latency (ms)**: The median query execution time in milliseconds

This helps you identify performance bottlenecks and queries that may need optimization.

## Connecting to your database

The "**Connect**" button allows you to generate or reset your default credentials for your Postgres database. For more information, see the [Connecting documentation](https://planetscale.com/docs/postgres/connecting.md).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
