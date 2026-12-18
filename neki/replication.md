---
url: https://planetscale.com/docs/neki/replication
title: "Replication"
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

# Replicator workflows

> Copy and change streaming for migrations and online schema changes

The Neki Replicator builds a copy of live table data on a new target while applications continue using the source shards.
It copies the existing rows first, then streams new changes until the target catches up.

Neki uses this process to move tables, redistribute rows across shards, and rebuild tables for online schema changes.
It lasts only for the workflow and is separate from Postgres physical replication, which supports replicas used for reads and failover.

## Workflows

Three operations use Replicator workflows:

* **MoveTables** moves selected tables to another database, or to a shard
  group whose physical shards are not the source shards.
* **Reshard** redistributes declared tables in one source shard group into a
  target shard group in the same database. After an [unsharded
  import](https://planetscale.com/docs/neki/imports/postgres.md), Reshard is the path that shards those
  tables.
* **Online schema changes** can [build a shadow table and keep it
  current](https://planetscale.com/docs/neki/schema-changes.md#one-workflow-across-all-shards) until the shadow is
  ready.

Not every schema change requires data movement.
Changes that Neki can apply directly do not run a copy-and-stream workflow.

Each workflow creates one or more independent Replicator streams. A stream
connects one source shard to one target shard. When parallel table streams are
enabled, several streams can run between the same pair. A workflow that spans
several source or target shards therefore makes progress through several
streams rather than through one deployment-wide stream.

During a Reshard of a large `events` table, each stream reads from one source shard and writes
to one target shard.
The [data topology](https://planetscale.com/docs/neki/data-topology.md) determines which copied rows and later source changes belong to that target.

## Copy and stream

The copying stage transfers rows that already exist. Neki copies tables in
batches so that a large table does not need to be moved in one transaction.
After each copy cycle, Neki applies WAL changes for the rows already copied,
reducing WAL retention. Within one stream, tables are copied one after another.
A workflow can still copy concurrently because it can have several streams.

Each copy cycle reads from a consistent source snapshot while the source remains
available for reads and writes. Changes made during the copy are also sent to
the target, so it can catch up without requiring the application to stop writing.

Copying and streaming add work to both the source and target.
The impact is greater for large tables and write-heavy workloads.

After the initial copy finishes, Neki streams new source changes to the target
until the workflow completes or switches traffic.

## Progress and resumption

Neki records progress as data is copied and streamed. If a stream is interrupted,
it resumes from committed progress instead of restarting the entire copy.

Reaching the streaming stage does not switch application traffic by itself.
Before routing changes or a shadow table takes over, Neki waits for the
target to catch up.

Until the target takes over, applications continue reading from and writing to
the source. Replicator workflows do not merge changes written independently
to the target.

[Data migration](https://planetscale.com/docs/neki/data-migration.md#moving-traffic) explains the traffic
switch, cutover checks, and completion stages for online DDL.

## What Replicator does not cover

Replicator workflows are only used for temporary data-movement workflows.
Other Neki features use different systems:

* **Postgres replicas** use physical replication for availability and
  failover.
* **[Reference-table
  writes](https://planetscale.com/docs/neki/reference-tables-and-gsis.md#reference-table-writes)**
  update every copy as part of the original write.
* **[Global secondary
  indexes](https://planetscale.com/docs/neki/reference-tables-and-gsis.md#gsi-mappings-for-writes)** are
  updated with the original table write.
* **Query fanout** sends a query to multiple existing shards without creating
  another copy of the data.
* **Direct schema changes** are [applied without a copy-and-stream
  workflow](https://planetscale.com/docs/neki/schema-changes.md#how-direct-ddl-works).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
