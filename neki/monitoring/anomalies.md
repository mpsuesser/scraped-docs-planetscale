---
url: https://planetscale.com/docs/neki/monitoring/anomalies
title: "Anomalies"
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

# Anomalies

> Periods when a high share of queries run slower than the established baseline.

This page covers Neki.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/monitoring/anomalies.md)

Postgres version: [Postgres](https://planetscale.com/docs/postgres/monitoring/anomalies.md)

PlanetScale Insights continuously analyzes query performance to establish a
baseline. When a high enough percentage of queries run more slowly than that
baseline, Insights records an anomaly.

Anomalies are available on every Neki cluster.

## Open Anomalies

From the [PlanetScale dashboard](https://app.planetscale.com), select a Neki
database and branch, then select **Insights** and **Anomalies**.

## Read the Anomalies graph

The graph shows the percentage of queries executing slower than the 97.7th
(2-sigma) percentile baseline on the y-axis and time on the x-axis. The
**expected** line is the share of slow queries that is statistically normal
for a database with uniform performance over time. Small deviations are
normal. Only substantial, sustained deviations are treated as an anomaly.

Periods of unhealthy performance are highlighted. Select an anomaly to open its
detail view, which shows when the period started and ended, how long it lasted,
and the slow-query percentage before, during, and after it.

The detail view then lists signals from the same period:

* **Correlated queries**, with the execution rate of each one.
* Queries per second, rows written per second, rows read per second, and errors
  per second for the branch.
* Shard-primary CPU utilization, memory utilization, and IOPS.
* Backups that were running during the period.

These signals are measured over the anomaly's window; none of them is
identified as the cause. A correlated query ran while the anomaly was open,
which makes it worth investigating, but it can equally be a victim of the
slowdown or unrelated to it.

Compare the same period on [Metrics](https://planetscale.com/docs/neki/monitoring/metrics.md) before deciding
what to change. A shard-primary CPU or IOPS spike, rising replica lag, or a
router latency increase without matching Postgres load each point at a different
explanation.

## Anomalies vs query latency

A query-latency spike does not always indicate an anomaly, because Insights
compares each query against its own baseline rather than against an absolute
threshold.

For example, a weekly report that always runs a few slow queries raises branch
query latency at the same time each week. Those queries are running at their
expected latency, so Insights does not record an anomaly.

## Investigate an anomaly

Use the anomaly details to decide whether you need to act.

A common case is a new query that runs often, reads many rows, and consumes
enough resources to slow other traffic. Open each correlated query in
[Query Insights](https://planetscale.com/docs/neki/monitoring/query-insights.md) and check its execution count,
rows read, and shard calls over the anomaly window to establish whether it
is a likely contributor, a victim, or unrelated. If it contributed, consider
adding an index, reducing the rows read, or changing the routing predicate.

After you change a query or schema, return to Anomalies and Query Insights to
confirm the pattern returned to its baseline.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
