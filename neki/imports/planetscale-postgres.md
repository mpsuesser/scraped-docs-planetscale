---
url: https://planetscale.com/docs/neki/imports/planetscale-postgres
title: "Planetscale Postgres"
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

# Migrate from PlanetScale Postgres to PlanetScale Neki

> Use this guide to migrate a PlanetScale Postgres database to PlanetScale Neki in the same organization.

Neki copies your schema and data while [PlanetScale Postgres](https://planetscale.com/docs/postgres.md) continues to serve reads and writes. It connects to your PlanetScale Postgres branch as an **external shard** and streams changes until you switch traffic to Neki. For an offline import, use [`pg_dump` and `pg_restore`](postgres.md).

For an overview of import methods and requirements, see [Import a database into Neki](https://planetscale.com/docs/neki/imports/overview.md). If something goes wrong, see [Migration troubleshooting](https://planetscale.com/docs/neki/imports/troubleshooting.md).

Your application connects to Neki before the switch. Until the switch, Neki sends the queries for the imported tables to PlanetScale Postgres. After the switch, Neki serves them from its own shards and streams each change back to PlanetScale Postgres. If you need to, you can switch your traffic back until you complete the import.

Both databases must be in the same PlanetScale organization. PlanetScale creates the role that Neki uses on your PlanetScale Postgres branch, so you do not share a password. A production PlanetScale Postgres branch can only be connected to a production Neki branch. Every table that you import needs a primary key, or a unique index on columns that are `NOT NULL`.

Before beginning a migration, you should check our [extensions documentation](https://planetscale.com/docs/neki/extensions.md) to ensure that all of the extensions you rely on will work on Neki.

> [!NOTE]
>
> Want expert guidance for your migration? Email [migrations@planetscale.com](mailto:migrations@planetscale.com) to have PlanetScale help plan and run the migration.

## 1. Prepare your PlanetScale Neki database

Create a new Neki database in the [PlanetScale dashboard](https://app.planetscale.com), in the same organization as your PlanetScale Postgres database. Ensure you select the correct cloud region. You typically want to use the same region as your PlanetScale Postgres database and your other application infrastructure.

The examples in this guide import the tables into the shard group that your Neki database starts with, `main` in the examples. To spread the tables over more shards, add them first, wait until each new shard has a ready primary, and use their shard group and a shard key in the target topology of steps 5 and 6. See [Add destination shards](https://planetscale.com/docs/neki/data-migration.md#add-destination-shards).

Once the database is ready, navigate to your dashboard and click the **Connect** button. Create a new role for your application. See [Roles](https://planetscale.com/docs/neki/connecting/roles.md).

Copy the connection credentials into environment variables for later use:

```bash theme={null}
NEKI_USERNAME=pscale_api_XXXXXXXXXX
NEKI_PASSWORD=pscale_pw_<PLANETSCALE_DATABASE_PASSWORD>
NEKI_HOST=XXXX.pg.psdb.cloud
NEKI_DBNAME=postgres
```

Note the username. You need it again in step 2.

## 2. Prepare the PlanetScale Postgres database

Neki reads your changes with logical replication. PlanetScale Postgres already sets `wal_level` to `logical`. Also turn on these two parameters, so the import survives a failover:

| Parameter | Value | Why |
| - | - | - |
| `sync_replication_slots` | `on` | The replicas keep a copy of the import's replication slots. |
| `hot_standby_feedback` | `on` | The replicas keep the rows that the slots on them still need. |

In your PlanetScale Postgres database, open the **Clusters** page and go to the **Parameters** tab. Click **Show advanced parameters**, set both parameters to `on`, and click **Queue parameter changes**. The **Changes** tab then lists the queued change:

![Queued parameter changes in PlanetScale Postgres](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/planetscale-postgres/parameter-changes.png?fit=max\&auto=format\&n=KGruVKpEbO7uDSHd\&q=85\&s=e9d2e772143efef7bc3ff872feeabf78)

Click **Apply changes** on the **Parameters** tab. These two parameters apply without a restart. See [Parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md). You can confirm the settings on your PlanetScale Postgres database:

```sql theme={null}
postgres=> SELECT name, setting FROM pg_settings
           WHERE name IN ('wal_level', 'sync_replication_slots', 'hot_standby_feedback')
           ORDER BY name;
          name          | setting
------------------------+---------
 hot_standby_feedback   | on
 sync_replication_slots | on
 wal_level              | logical
```

The import also needs free replication slots and WAL senders. Each table that Neki copies at the same time uses two replication slots. Check `max_replication_slots` and `max_wal_senders` under **Show advanced parameters**, and raise them if other replication already uses most of them. See [Logical replication and CDC](https://planetscale.com/docs/postgres/integrations/logical-cdc.md).

Before the switch, Neki runs each query on PlanetScale Postgres as the role of the Neki user that sent it. PlanetScale Postgres therefore needs a role with the same name as your Neki username from step 1. Create it as the `postgres` role of your PlanetScale Postgres database, and grant it access to your tables and sequences:

```sql theme={null}
CREATE ROLE pscale_api_XXXXXXXXXX NOLOGIN;
GRANT pscale_api_XXXXXXXXXX TO postgres;
GRANT USAGE ON SCHEMA public TO pscale_api_XXXXXXXXXX;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO pscale_api_XXXXXXXXXX;
GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO pscale_api_XXXXXXXXXX;
```

If your tables use enum or composite types, also grant `USAGE` on each type. Repeat these commands for each Neki role that your application uses.

## 3. Add PlanetScale Postgres to Neki as an external shard

In the PlanetScale dashboard, open your Neki database and go to **Clusters** > **External shards**. Create a new external shard:

* Select **PlanetScale database in this organization** as the source.
* Select your PlanetScale Postgres **Database**, then its **Branch**.
* Set **Branch database** to the database on that branch that holds your tables, usually `postgres`.
* Leave **Connection is read-only** unchecked, because Neki writes to PlanetScale Postgres for the import and for reverse replication.

![Create an external shard from a PlanetScale Postgres database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/planetscale-postgres/new-external-shard.png?fit=max\&auto=format\&n=KGruVKpEbO7uDSHd\&q=85\&s=ef79588a2595cda8a60e02c7eea1463f)

Click **Create external shard**. PlanetScale then creates a role on your PlanetScale Postgres branch for the import. The role inherits `postgres`, can replicate, and is granted the roles that own the tables in the branch database. You do not handle its password. The external shard shows in **Clusters** > **External shards**, with the role as its user:

![The PlanetScale Postgres external shard in PlanetScale Neki](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/planetscale-postgres/external-shards.png?fit=max\&auto=format\&n=KGruVKpEbO7uDSHd\&q=85\&s=921fd6b97c2cf814f5a46f0fd0d9d61e)

You can also create the external shard with the [PlanetScale CLI](https://planetscale.com/docs/cli.md). `--postgres-branch` takes the ID of your PlanetScale Postgres branch, which `pscale branch show` returns:

```bash theme={null}
pscale branch show <POSTGRES_DATABASE> main --org <ORG> --format json
pscale branch external-shard create <NEKI_DATABASE> main pg-source \
  --org <ORG> \
  --postgres-branch <POSTGRES_BRANCH_ID> \
  --postgres-database postgres
```

Set `--postgres-database` to the database on that branch that holds your tables. It defaults to `postgres`. Do not pass `--read-only`.

Neki then restarts its shards to connect to PlanetScale Postgres. Wait until the external shard has a writable primary. This can take several minutes. Run this query on Neki:

```sql theme={null}
SELECT uid, has_writable_primary
FROM __neki.list_shards()
WHERE external;
```

## 4. Tell Neki where your tables are

Neki routes queries with its [data topology](https://planetscale.com/docs/neki/data-topology.md). Add a shard group for the external shard, and bind each table that you import to it.

If your tables are in the `postgres` database on PlanetScale Postgres, both databases are named `postgres`. So you add the imported tables to the existing `postgres` entry of your topology, and keep its other settings as they are. First read the current topology on Neki:

```sql theme={null}
SELECT __neki.get_data_topology();
```

For example, if the current default shard group is `main`, the external shard is named `pg-source`, and you import the tables `customers` and `orders`:

```json theme={null}
"shard_groups": [
  { "uid": "main", "key_ranges": [{ "shard_uid": "main" }] },
  { "uid": "ext_postgres", "key_ranges": [{ "shard_uid": "pg-source" }] }
],
"databases": {
  "postgres": {
    "authoritative_shard_group": "main",
    "default_shard_group": "main",
    "schemas": { "public": {
      "default_shard_group": "main",
      "tables": {
        "customers": { "shard_group": "ext_postgres" },
        "orders": { "shard_group": "ext_postgres" }
      }
    }}
  }
}
```

Keep the rest of your topology document as it is. A topology update is a complete replacement. You can edit the document in **Clusters** > **Data topology**:

![Edit the data topology in the Neki dashboard](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/planetscale-postgres/data-topology.png?fit=max\&auto=format\&n=KGruVKpEbO7uDSHd\&q=85\&s=8f2c61f75ff7bf696c1cc081b461e412)

You can also validate, store, and apply the document with SQL. See [Data topology](https://planetscale.com/docs/neki/data-topology.md).

## 5. Check the import with a dry run

To copy table grants from PlanetScale Postgres, omit `skip_grants` from both the dry run and workflow creation. The examples use `"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS"` in both calls to import source roles without their passwords. Alternatively, create any missing roles named in the grants on Neki first and omit `import_cluster_auth` from both calls.

Use `"skip_grants": true` only if your application role already has the access it needs on Neki. The Neki router rejects `GRANT` on tables it routes to an external shard.

Before you import, run a dry run. It checks each grant that the import needs on PlanetScale Postgres and writes nothing:

```sql theme={null}
SELECT report FROM __neki.move_tables_create(
  'import_postgres',
  'postgres',
  '{"default_shard_group": "main", "schemas": {"public": {"default_shard_group": "main", "tables": {"customers": {"shard_group": "ext_postgres"}, "orders": {"shard_group": "ext_postgres"}}}}}',
  'postgres',
  '{"default_shard_group": "main", "schemas": {"public": {"default_shard_group": "main", "tables": {"customers": {"shard_group": "main"}, "orders": {"shard_group": "main"}}}}}',
  ARRAY['public.customers', 'public.orders'],
  ARRAY['public.customers', 'public.orders'],
  '{"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS", "dry_run": true, "output_format": "md"}'
);
```

The first topology must match the `postgres` entry of your current topology, with the tables bound to the external shard group. The second binds the tables to the Neki shard group, here `main`. Add a shard key there for each table that you shard.

Always list the tables that you import. Without a list, Neki imports every table of every schema in the PlanetScale Postgres database.

The report says **OK** when PlanetScale Postgres is ready. For each finding that is not `ok`, the report gives the command that fixes it.

## 6. Copy schema and data from PlanetScale Postgres to Neki

> [!WARNING]
>
> You should not make any schema changes during the migration process. You may continue to select, insert, update, and delete data, keeping your application fully online during this process.

Once the dry run passes, create the MoveTables workflow with the same options except for `"dry_run": true` and `"output_format": "md"`:

```sql theme={null}
SELECT * FROM __neki.move_tables_create(
  'import_postgres',
  'postgres',
  '{"default_shard_group": "main", "schemas": {"public": {"default_shard_group": "main", "tables": {"customers": {"shard_group": "ext_postgres"}, "orders": {"shard_group": "ext_postgres"}}}}}',
  'postgres',
  '{"default_shard_group": "main", "schemas": {"public": {"default_shard_group": "main", "tables": {"customers": {"shard_group": "main"}, "orders": {"shard_group": "main"}}}}}',
  ARRAY['public.customers', 'public.orders'],
  ARRAY['public.customers', 'public.orders'],
  '{"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS"}'
);
```

Once the workflow is created, open a separate connection to Neki as your application role from step 1. Verify that you can read from and write to the imported tables. Only then point your clients at Neki. PlanetScale Postgres still serves reads and writes until cutover.

Neki copies the schema from PlanetScale Postgres to its shards. You do not need to copy it with `pg_dump`. Neki then copies the rows and streams each later change. To check on the progress, run this query on Neki:

```sql theme={null}
SELECT workflow, status, traffic_state, streams_streaming, streams_copying, streams_error
FROM __neki.list_workflows();
```

When every stream is streaming, Neki has copied all rows and keeps them current.

Before you switch, compare the rows on both sides. The comparison takes a consistent snapshot on PlanetScale Postgres and on Neki and compares every row:

```sql theme={null}
SELECT __neki.differ_create('import_postgres', 'pre_cutover');
SELECT * FROM __neki.differ_status('import_postgres', 'pre_cutover');
SELECT * FROM __neki.differ_report('import_postgres', 'pre_cutover');
```

Wait until the status shows that the comparison is complete. If the report shows a mismatch, do not switch. See [Validate before cutover](https://planetscale.com/docs/neki/data-migration.md#validate-before-cutover).

## 7. Handling sequences

Logical replication does not synchronize the `nextval` values for [sequences](https://www.postgresql.org/docs/current/sql-createsequence.html). With this import, you do not need to advance them yourself. Neki moves the sequences of the imported tables when it switches traffic.

At each switch, Neki advances the sequences on the side that receives writes past the values used on the other side. New rows therefore do not collide with existing keys. The `nextval` values after a switch can skip ahead, for example by up to 1,000 values.

## 8. Cutting over to Neki

Before you cut over, ensure that the comparison in step 6 shows no mismatch. Then switch reads and writes to Neki, with reverse replication enabled:

```sql theme={null}
SELECT * FROM __neki.workflow_switch_traffic(
  'import_postgres',
  '{"enable_reverse_replication": true}'
);
```

Neki pauses writes for a moment, switches, and then continues. Your application keeps its connection to Neki, so you do not deploy new credentials. From now on, Neki serves the imported tables and streams each change back to PlanetScale Postgres.

If you find a problem after the switch, you can switch your traffic back to PlanetScale Postgres. Neki then streams each change from PlanetScale Postgres to Neki again, and you can switch to Neki again later:

```sql theme={null}
SELECT * FROM __neki.workflow_reverse_traffic('import_postgres');
```

Once you are comfortable with Neki, complete the import:

```sql theme={null}
SELECT __neki.workflow_complete('import_postgres', NULL);
```

This removes the replication slots and publications that the import created on PlanetScale Postgres. It keeps your tables on PlanetScale Postgres. After you complete the import, Neki no longer streams changes to PlanetScale Postgres, and you cannot switch back.

Once this is complete, Neki is now your primary database! We recommend you keep your old database around for at least a few days, just in case you discover any data or schemas you forgot to copy over to Neki.

## 9. Post-migration cleanup (optional)

Remove the external shard from your data topology, then delete it in **Clusters** > **External shards**, or with the CLI. `pscale branch external-shard list` shows the ID of the external shard:

```bash theme={null}
pscale branch external-shard list <NEKI_DATABASE> main --org <ORG>
pscale branch external-shard delete <NEKI_DATABASE> main <EXTERNAL_SHARD_ID> --org <ORG>
```

A few minutes later, PlanetScale also deletes the role that it created for the external shard on your PlanetScale Postgres branch.

The switch changes the topology itself: it binds the imported tables to your Neki shard group. Start your edit from the current topology, which `SELECT __neki.get_data_topology();` returns, and not from an older copy of the document. A document that still binds the tables to the external shard group sends their queries back to PlanetScale Postgres.

The import also leaves a `__neki` schema on PlanetScale Postgres. Once you have deleted the external shard, you can drop it:

```sql theme={null}
DROP SCHEMA __neki CASCADE;
```

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
