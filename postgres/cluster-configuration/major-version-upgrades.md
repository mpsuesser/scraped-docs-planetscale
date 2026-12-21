---
url: https://planetscale.com/docs/postgres/cluster-configuration/major-version-upgrades
title: "Major Version Upgrades"
description: ""
access_date: 2026-12-21T14:59:37.018Z
current_date: 2026-12-21T14:59:37.018Z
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

# Postgres Major Version Upgrades

> Upgrade your Postgres cluster across Postgres major versions

This page covers Postgres.

PlanetScale Postgres supports upgrading the major version of a database, using our dedicated read replicas feature. With this method, you perform the upgrade on a dedicated read replica, and your old database remains available after the upgrade. We recommend two paths for switching to the newly upgraded database - either preventing writes to the primary for the duration of the upgrade (and then repointing your application to the new database), or using logical replication after detaching the dedicated read replica.

Upgrading a dedicated read replica detaches it into a writable branch under the same PlanetScale database rather than creating a separate top-level database, upgrades one of its replicas in place, then rebuilds the other replicas so they start running the new major version.
During Major Version Upgrades, we update extensions to their latest versions so they continue to work.
[Point-in-time recovery](https://planetscale.com/docs/postgres/backups/point-in-time-recovery.md) cannot restore across an upgrade.

Currently PlanetScale supports upgrading major versions in this way from Postgres 17 to Postgres 18. We only support upgrading to the latest minor version on any given major version.

## Upgrading with logical replication

Using logical replication for your major version upgrade provides higher availability and a more seamless path, but requires more steps. We recommend this for most production databases.

Logical replication does not replicate schema changes or sequence values. Do not run DDL on the primary from step 2 until cutover. Step 8d copies sequence values to the upgraded branch.

![Upgrade with logical replication: the slot LSN, replica replay and detached-from LSN on the primary's WAL](https://mintcdn.com/planetscale-2/qAVLymNU_EE0Gh1V/postgres/cluster-configuration/logical-replication-upgrade.svg?fit=max\&auto=format\&n=qAVLymNU_EE0Gh1V\&q=85\&s=5ebdc69e6d8a0dcb5ca8b1f3f449867a)

### 1. Select or provision a dedicated read replica

Major Version Upgrades can be performed on [Dedicated read replicas](https://planetscale.com/docs/postgres/scaling/dedicated-read-replicas.md), not directly on primary clusters.

### 2. Create a replication role and publication on your primary

Your primary must be configured for logical replication with failover-enabled slots. See [Logical replication and CDC](https://planetscale.com/docs/postgres/integrations/logical-cdc.md) for the required parameters and caveats. Note that all your tables must have a primary key, or `UPDATE/DELETE` on the primary will fail once logical replication is set up.

As the default role, create a role for the upgraded branch to connect with, and a publication listing every table to replicate:

```sql theme={null}
-- Run on the primary
CREATE USER upgrade_replicator WITH REPLICATION PASSWORD '<password>';

CREATE PUBLICATION upgrade_publication FOR TABLE
    table1, table2, table3;
```

Create the publication before the replication slot. The slot can only decode changes for publications that existed when it was created.

### 3. Create a replication slot on your primary

```sql theme={null}
-- Run on the primary, as upgrade_replicator
SELECT slot_name, lsn
FROM pg_create_logical_replication_slot(
  'upgrade_slot',           -- slot_name
  'pgoutput',               -- plugin
  false,                    -- temporary
  false,                    -- two_phase
  true                      -- failover
);
```

Record the `lsn` value. We create a replication slot on the primary before performing the upgrade, so that logical replication has a place to start from that's before the upgrade.

The slot retains WAL on the primary until it is dropped in step 8c. Monitor disk usage on the primary while the slot exists.

### 4. Wait for the dedicated read replica to replay past the slot's LSN

```sql theme={null}
-- Run on the dedicated read replica
SELECT pg_last_wal_replay_lsn() >= '<slot_lsn>'::pg_lsn AS caught_up;
```

Repeat until `caught_up` is `true`. The upgraded database then contains every change from before the slot's start, so logical replication does not miss any writes.

### 5. Upgrade the dedicated read replica

Using the UI, CLI, or API, upgrade the dedicated read replica to the new major version.

Note that upgrading the dedicated read replica upgrades all extensions on the replica to the latest versions so they continue to work.
If the upgrade fails, PlanetScale attempts to restart the replica on the old major version with its data intact.

### 6. Read the LSN the dedicated read replica was detached from

```sql theme={null}
-- Run on the upgraded branch
SHOW planetscale.upgraded_from_lsn;
```

The dedicated read replica kept replaying WAL from the primary after step 4, until it was detached. The upgraded branch already contains every change up to this LSN. Step 7 skips those changes, so they are not applied twice.

### 7. Set up logical replication from your primary to the upgraded branch

Create the subscription disabled, advance its replication origin to the detached-from LSN, then enable it:

```sql theme={null}
-- Run on the upgraded branch
CREATE SUBSCRIPTION upgrade_subscription
    CONNECTION 'host=<primary_host> port=5432 dbname=<database>
                user=upgrade_replicator.<branch_id>
                password=<password> sslmode=verify-full sslrootcert=system'
    PUBLICATION upgrade_publication
    WITH (
        copy_data = false,
        create_slot = false,
        slot_name = 'upgrade_slot',
        enabled = false
    );

SELECT pg_replication_origin_advance('pg_' || oid, '<detached_from_lsn>'::pg_lsn)
FROM pg_subscription
WHERE subname = 'upgrade_subscription';

ALTER SUBSCRIPTION upgrade_subscription ENABLE;
```

The `<branch_id>` suffix on the username is the primary's branch ID. See [Logical replication and CDC](https://planetscale.com/docs/postgres/integrations/logical-cdc.md) for how to find it.

Check that the subscription is receiving changes:

```sql theme={null}
-- Run on the upgraded branch
SELECT subname, received_lsn, latest_end_lsn, last_msg_receipt_time
FROM pg_stat_subscription
WHERE subname = 'upgrade_subscription';
```

After logical replication is working and your upgraded database is keeping up, you can test any read workloads desired against the upgraded database.

### 8. Cutover from your old version primary to the new version

After upgrade, the newly upgraded database needs to have its replicas rebuilt. We recommend waiting for that before cutting over.

The upgraded branch has no backups until its first backup finishes. Until then you cannot restore it from a backup or to a point in time. See [Backups after detaching](https://planetscale.com/docs/postgres/scaling/dedicated-read-replicas.md#backups-after-detaching).

#### 8a. Prevent writes to the old version primary

Stop your applications and end users from writing to the old primary.

#### 8b. Wait for logical replication to catch up

Read the primary's final WAL position:

```sql theme={null}
-- Run on the primary
SELECT pg_current_wal_lsn();
```

Then wait until the slot has confirmed it:

```sql theme={null}
-- Run on the primary
SELECT confirmed_flush_lsn >= '<final_lsn>'::pg_lsn AS caught_up
FROM pg_replication_slots
WHERE slot_name = 'upgrade_slot';
```

Repeat until `caught_up` is `true`.

#### 8c. Stop logical replication

```sql theme={null}
-- Run on the upgraded branch
DROP SUBSCRIPTION upgrade_subscription;
```

Dropping the subscription also drops `upgrade_slot` on the primary. Confirm it is gone, or the slot keeps retaining WAL on the primary:

```sql theme={null}
-- Run on the primary
SELECT slot_name FROM pg_replication_slots WHERE slot_name = 'upgrade_slot';
```

#### 8d. Copy sequence values to the upgraded branch

Logical replication does not replicate sequences, so the upgraded branch still has the values from when it was detached. Generate `setval` statements on the primary:

```sql theme={null}
-- Run on the primary
SELECT format('SELECT setval(%L, %s);',
              quote_ident(schemaname) || '.' || quote_ident(sequencename),
              last_value)
FROM pg_sequences
WHERE last_value IS NOT NULL;
```

Run the output on the upgraded branch.

#### 8e. Reconfigure your applications to use the upgraded branch

At this point it is safe to reconfigure and reconnect your applications to the newly upgraded branch.

### 9. Cleanup

After cutover, drop the publication on the old primary and the upgraded branch, and remove the role as well.

## Upgrading without logical replication

### 1. Select or provision a dedicated read replica

Major Version Upgrades can be performed on [Dedicated read replicas](https://planetscale.com/docs/postgres/scaling/dedicated-read-replicas.md), not directly on primary clusters.

### 2. Prevent writes to your primary

Stop your applications and end users from writing to the old primary.

### 3. Wait for the dedicated read replica to catch up

```sql theme={null}
-- Run on the primary
SELECT pg_current_wal_lsn();
```

```sql theme={null}
-- Run on the dedicated read replica
SELECT pg_last_wal_replay_lsn() >= '<primary_lsn>'::pg_lsn AS caught_up;
```

Repeat until `caught_up` is `true`.

### 4. Upgrade the dedicated read replica

Using the UI, CLI, or API, upgrade the dedicated read replica to the new major version.

Note that after an upgrade, the new branch has to have all of its other replicas rebuilt, so your database will run without HA until every rebuild finishes.
The upgraded branch has no backups until its first backup finishes. Until then you cannot restore it from a backup or to a point in time. See [Backups after detaching](https://planetscale.com/docs/postgres/scaling/dedicated-read-replicas.md#backups-after-detaching).
Note that upgrading the dedicated read replica upgrades all extensions on the replica to the latest versions so they continue to work.

### 5. Reconfigure your applications to use the upgraded branch

At this point it is safe to reconfigure and reconnect your applications to the newly upgraded branch.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
