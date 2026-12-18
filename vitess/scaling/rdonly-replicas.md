---
url: https://planetscale.com/docs/vitess/scaling/rdonly-replicas
title: "Rdonly Replicas"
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

# Read-only replicas

> Add read-only replicas in your primary region to run analytics, reports, and other long-running queries away from the replicas that serve your application.

This page covers Vitess.

Neki version: [Neki](https://planetscale.com/docs/neki/read-only-replicas.md)

> [!NOTE]
>
> Read-only replicas aren't available on branches that have [read-only regions](https://planetscale.com/docs/vitess/scaling/read-only-regions.md).

## Overview

Read-only replicas are additional replicas in your primary region that serve only the queries you explicitly send to them. Use them for analytics, reporting, ETL jobs, and other long-running queries that you want to keep away from the [replicas](https://planetscale.com/docs/vitess/scaling/replicas.md) serving your application.

Read-only replicas:

* only serve queries sent to `@rdonly`, so heavy queries on them don't affect your application's replicas
* are never promoted to primary, so they don't take part in failover and don't add availability
* don't acknowledge commits, so they don't make writes more durable
* reject writes
* are configured per [keyspace](https://planetscale.com/docs/vitess/sharding/keyspaces.md), in your primary region

Vitess calls read-only replicas `rdonly` tablets, which is why you target them with `@rdonly`.

### Replicas, read-only replicas, and read-only regions

| | Replicas | Read-only replicas | Read-only regions |
| :- | :- | :- | :- |
| Where | Primary region | Primary region | Other regions |
| Used for | Application reads, failover | Analytics, ETL, long-running queries | Low-latency reads near your users |
| How to query | Replica credential or `USE @replica` | `<KEYSPACE_NAME>@rdonly` connection string or `USE @rdonly` | Replica credential or region-scoped credential |
| Can become primary | Yes | No | No |
| Counts for write durability | Yes | No | No |

## How to add read-only replicas

**Step 1**

In the [PlanetScale dashboard](https://app.planetscale.com), select your database.

**Step 2**

Click "**Clusters**" in the left nav and make sure your production branch is selected.

**Step 3**

Select the keyspace. The first keyspace is selected by default.

**Step 4**

On the "**Instances**" tab, choose the number of "**Read-only replicas**". The monthly cost per shard is shown next to your selection.

**Step 5**

Click "**Save changes**".

You can also set the number with the [PlanetScale CLI](https://planetscale.com/docs/cli/keyspace.md):

```bash theme={null}
pscale keyspace resize <DATABASE_NAME> <BRANCH_NAME> <KEYSPACE_NAME> --rdonly-replicas 2
```

In the [PlanetScale API](https://planetscale.com/docs/api), set `rdonly_replicas` on the keyspace resize request.

New read-only replicas restore your latest backup and then replicate from the primary. Until a new read-only replica has caught up enough to be healthy, it doesn't serve queries, and `@rdonly` queries might fail with `no healthy tablet available` if the shard has no other healthy read-only replica. Once it serves queries, it can still be slightly behind the primary. For large databases, catching up can take a while.

While the change is in progress, you can't deploy schema changes or make other changes to the keyspace's cluster.

## How to change or remove read-only replicas

Change the number of "**Read-only replicas**" and click "**Save changes**". Set it to `0` to remove all read-only replicas from the keyspace.

## How to query read-only replicas

Read-only replicas only serve queries from connections that ask for them with `@rdonly`. Your application's existing connections are not affected: they keep using your primary and replicas.

### 1. Create a password for read-only replica connections

**Step 1**

Go to your database's production branch.

**Step 2**

Click the "**Connect**" button in the top right. If you see a list of active passwords, click "**Create new password**".

**Step 3**

On the "**Connect**" page, select "**Primary**" as the connection type and "**Read-only**" as the [role](https://planetscale.com/docs/vitess/security/password-roles.md).

**Step 4**

Click "**Create password**" to generate a new username and password pair.

Alternatively, create the password from the CLI:

```bash theme={null}
pscale password create <DATABASE_NAME> <BRANCH_NAME> <PASSWORD_NAME> --role reader
```

The **Primary** connection type is what lets the connection target `@rdonly` in your primary region. Don't use a **Replica** password: it routes queries to your replicas, not to your read-only replicas. The **Read-only** role makes sure these connections can't write, even if they are switched back to the primary.

### 2. Connect with `<KEYSPACE_NAME>@rdonly` as the database name

Use the password's host, username, and password as usual, but set the database name to `<KEYSPACE_NAME>@rdonly`. For a database with one keyspace, the keyspace name is the database name. For example, with the MySQL client:

```bash theme={null}
mysql -h <HOST> -u <USERNAME> -p -D <KEYSPACE_NAME>@rdonly
```

In your application or job, put `<KEYSPACE_NAME>@rdonly` wherever your driver or connection pool takes the database name. Every connection opened this way is served by read-only replicas, including new connections from a connection pool.

### Switch an open connection with `USE @rdonly`

If you can't change the database name, run this on an open connection instead:

```sql theme={null}
USE @rdonly
```

From then on, queries on that connection are served by read-only replicas, for every keyspace. To send the connection back to the primary, run `USE @primary`.

`USE @rdonly` only applies to the connection you run it on. A new connection from your connection pool starts on the primary again, so run `USE @rdonly` on every new connection, for example with your pool's "on connect" or "init command" setting. Setting the database name (step 2) avoids this.

### What to expect on `@rdonly` connections

* Writes (`INSERT`, `UPDATE`, `DELETE`) fail.
* You can't switch to `@rdonly` inside an open transaction. Run `USE @rdonly` first.
* If a shard has no healthy read-only replica, queries to that shard fail with a `no healthy tablet available` error. They are not sent to your replicas or to the primary.
* Data can be slightly behind the primary. See [Replication lag](#replication-lag).

To take a logical dump from a read-only replica, use [`pscale database dump --rdonly`](../../cli/database.md).

## Concepts

### Replication lag

Read-only replicas replicate from the primary like other replicas, and data on them can be slightly stale. Under heavy query load they can fall further behind. PlanetScale keeps serving queries from a read-only replica while it is behind, so check replication lag if your queries need recent data. If a read-only replica falls too far behind, it stops serving until it catches up, and `@rdonly` queries to that shard fail.

To measure the lag of the read-only replicas, run this on a connection that uses `@rdonly`:

```sql theme={null}
SELECT max_repl_lag();
```

It returns the highest replication lag, in seconds, across the read-only replicas. See also [Data consistency and replication lag](https://planetscale.com/docs/vitess/scaling/replicas.md#data-consistency-and-replication-lag).

### Sharded keyspaces

The number of read-only replicas applies to each shard. For example, a keyspace with 4 shards and 2 read-only replicas runs 8 read-only replicas in total.

### Cluster size, upgrades, and maintenance

Read-only replicas use the keyspace's cluster size, including on shards that have their own [cluster size](https://planetscale.com/docs/vitess/cluster-configuration/per-shard-sizing.md). When you change the keyspace's cluster size, and during upgrades and maintenance, PlanetScale restarts or replaces read-only replicas one at a time.

If a shard has only one read-only replica, `@rdonly` queries to that shard can fail while it restarts or is replaced. If your workload can't accept these failures, add two or more read-only replicas, and retry failed connections and queries.

## Limitations

* Read-only replicas are only available on production branches.
* A branch can't have read-only replicas and [read-only regions](https://planetscale.com/docs/vitess/scaling/read-only-regions.md) at the same time. To add a read-only region, set read-only replicas to `0` on every keyspace and wait for the change to finish. To add read-only replicas, remove the branch's read-only regions first.
* You can't choose a separate cluster size for read-only replicas. They use the keyspace's cluster size. [Contact support](https://planetscale.com/docs/support.md) if you need a different size.
* Read-only replicas aren't available on [external keyspaces](https://planetscale.com/docs/vitess/cluster-configuration.md#create-an-external-keyspace).
* A branch with read-only replicas can't be demoted from production. Set read-only replicas to `0` first.
* New branches and restores from a backup don't copy read-only replicas. Add them again after the new branch is promoted to production.

## Availability and pricing

Read-only replicas are available on the [Base and Enterprise plans](https://planetscale.com/docs/planetscale-plans.md).

### Replica costs

Each read-only replica is billed at the additional replica rate for the keyspace's cluster size, the same rate as additional [replicas](https://planetscale.com/docs/vitess/scaling/replicas.md). The replicas included with your cluster size don't cover read-only replicas. For sharded keyspaces, charges apply to each shard. Charges are prorated, so adding or removing read-only replicas mid-month only bills the time they were running.

### Storage costs

Each read-only replica also stores a full copy of its shard's data, billed at the same storage rate as your other replicas. On [Metal](https://planetscale.com/docs/metal.md), storage is included in the cluster size price.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
