---
url: https://planetscale.com/docs/neki/imports/supabase
title: "Supabase"
description: ""
access_date: 2026-12-21T21:45:30.917Z
current_date: 2026-12-21T21:45:30.917Z
---

Neki copies your schema and data while Supabase continues to serve reads and writes. It connects to your Supabase database as an **external shard** and streams changes until you switch traffic to Neki. For an offline import, use [`pg_dump` and `pg_restore`](postgres.md).

The steps are the same for every Postgres source. This guide shows where Supabase keeps each setting. For a source without a guide, see [Import from any Postgres](any-postgres.md). For an overview of import methods and requirements, see [Import a database into Neki](overview.md). If something goes wrong, see [Migration troubleshooting](troubleshooting.md).

Your application connects to Neki before the switch. Until the switch, Neki sends the queries for the imported tables to Supabase. After the switch, Neki serves them from its own shards and streams each change back to Supabase. If you need to, you can switch your traffic back to Supabase until you complete the import.

Neki needs a direct IPv4 connection to your Supabase database. On Supabase, this requires the IPv4 add-on. Every table that you import needs a primary key, or a unique index on columns that are `NOT NULL`.

Before beginning a migration, you should check our [extensions documentation](../extensions.md) to ensure that all of the extensions you rely on will work on Neki.

This guide migrates the tables of your application, usually in the `public` schema. It does not migrate the schemas that Supabase manages, such as `auth`, `storage`, and `realtime`. Your tables must not depend on those schemas, see [step 3](#3-prepare-the-supabase-database). If you use Supabase Auth, see [Migrating from Supabase Auth](../../postgres/imports/supabase.md#migrating-from-supabase-auth).

Want expert guidance for your migration? Email [migrations@planetscale.com](mailto:migrations@planetscale.com) to have PlanetScale help plan and run the migration.

## 1\. Prepare your PlanetScale Neki database

Create a new Neki database in the [PlanetScale dashboard](https://app.planetscale.com/). Ensure you select the correct cloud region. You typically want to use the same region as your Supabase project and your other application infrastructure.

![Create a new PlanetScale Neki database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/create-database.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=f207c15e229219292d535c6b3e568f85)

Create a new PlanetScale Neki database

![Create a new PlanetScale Neki database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/create-database-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=cb8e832e22ada7ed66b661cb7d5aac13)

Create a new PlanetScale Neki database

The examples in this guide import the tables into the shard group that your Neki database starts with, `main` in the examples. To spread the tables over more shards, add them first, wait until each new shard has a ready primary, and use their shard group and a shard key in the target topology of steps 6 and 7. See [Add destination shards](../data-migration.md#add-destination-shards).

Once the database is ready, navigate to your dashboard and click the **Connect** button. Create a new role for your application. See [Roles](../connecting/roles.md).

![Create a role for your application in PlanetScale Neki](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/connect.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=2116df96d52f1969cbc3aeff6c4a6103)

Create a role for your application in PlanetScale Neki

![Create a role for your application in PlanetScale Neki](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/connect-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=4535d867166a9f0b97f864e67d3d91c6)

Create a role for your application in PlanetScale Neki

Copy the connection credentials into environment variables for later use:

```shellscript
NEKI_USERNAME=pscale_api_XXXXXXXXXX
NEKI_PASSWORD=pscale_pw_<PLANETSCALE_DATABASE_PASSWORD>
NEKI_HOST=XXXX.pg.psdb.cloud
NEKI_DBNAME=postgres
```

Note the username. You need it again in step 3.

## 2\. Enable IPv4 direct connections in Supabase

Neki needs a direct connection to your Supabase database. Direct connections to Supabase use IPv6 unless you enable the IPv4 add-on, and Neki connects over IPv4. The Supabase pooler does not work for this import, because Neki needs a replication connection.

If you have not enabled direct IPv4 connections yet, open your Supabase project and go to **Project Settings** > **Add-ons**. Enable **Dedicated IPv4 address**:

![Dedicated IPv4 address add-on in Supabase](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/supabase-ipv4.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=5a0af85f0d00983fd017fa79eeec937e)

Dedicated IPv4 address add-on in Supabase

![Dedicated IPv4 address add-on in Supabase](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/supabase-ipv4-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=33bb92c0d4a9ebc4a59e1475c6cef14d)

Dedicated IPv4 address add-on in Supabase

Supabase notes that enabling this might incur downtime. Take that into account when planning your migration.

Use the direct connection host, for example `db.XXXX.supabase.co`, and port `5432` for the rest of this guide. Do not use the pooler host. You can find them in Supabase by clicking **Connect**, then **Direct**, then **Direct connection**:

![Direct connection parameters in Supabase](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/supabase-connect.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=cbf9381e0b4910dca0744ec5d1cbe172)

Direct connection parameters in Supabase

![Direct connection parameters in Supabase](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/supabase-connect-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=30cf887bc0c20b2a737dfc6fc4d40cbb)

Direct connection parameters in Supabase

If you use Supabase network restrictions, allow the PlanetScale IP addresses for the region of your Neki database. The form in step 4 lists them, and so does [Import public IP addresses](../../postgres/imports/import-ips.md). You manage the restrictions in **Database** > **Settings** > **Network restrictions**:

![Network restrictions in Supabase](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/supabase-network-restrictions.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=e45ea1af41daa9d5880f94f61ba4783b)

Network restrictions in Supabase

![Network restrictions in Supabase](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/supabase-network-restrictions-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=4abc7355ebec3c44c257e17cb6762757)

Network restrictions in Supabase

## 3\. Prepare the Supabase database

Supabase enables logical replication by default. You can confirm that the `wal_level` is set to `logical` by running `SHOW wal_level;` on your Supabase database:

```sql
postgres=> SHOW wal_level;
 wal_level
-----------
 logical
```

Neki connects to Supabase as the `postgres` role. On Supabase, this role owns the tables that you create, has the `REPLICATION` attribute, and can set `session_replication_role`, which reverse replication needs. A new role cannot get these rights on Supabase, so use `postgres` for the import.

Before the switch, Neki runs each query on Supabase as the role of the Neki user that sent it. Supabase therefore needs a role with the same name as your Neki username from step 1. Create it as `postgres`, and grant it access to your tables and sequences:

```sql
CREATE ROLE pscale_api_XXXXXXXXXX NOLOGIN;
GRANT pscale_api_XXXXXXXXXX TO postgres;
GRANT USAGE ON SCHEMA public TO pscale_api_XXXXXXXXXX;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO pscale_api_XXXXXXXXXX;
GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO pscale_api_XXXXXXXXXX;
```

If your tables use enum or composite types, also grant `USAGE` on each type. Repeat these commands for each Neki role that your application uses.

Neki does not copy the schemas that Supabase manages, so your tables cannot depend on them. Before the import, remove or replace these in the tables that you import:

- Foreign keys to tables in `auth` or `storage`, such as a key to `auth.users`.
- Triggers and functions that read or write those schemas.
- Row-level security policies for the Supabase roles `anon`, `authenticated`, and `service_role`, or that call functions such as `auth.uid()`. Neki refuses to create a policy for a role that it does not have, even with `skip_grants`.

The dry run in step 6 reports what still blocks the import.

Supabase limits the number of replication slots and WAL senders, and the amount of WAL that one replication slot can hold. Check them on your Supabase database:

```sql
SHOW max_replication_slots;
SHOW max_wal_senders;
SHOW max_slot_wal_keep_size;
```

Each table that Neki copies at the same time uses two replication slots. The replication slot holds WAL from the start of the copy until Neki catches up. If your database writes more WAL than `max_slot_wal_keep_size` in that time, Supabase drops the slot and the import fails. For a large database, raise these values with the [Supabase CLI](https://supabase.com/docs/guides/database/custom-postgres-config) before you start. Leave enough free disk for the extra WAL.

## 4\. Add Supabase to Neki as an external shard

In the PlanetScale dashboard, open your Neki database and go to **Clusters** > **External shards**. Create a new external shard:

- Select **External PostgreSQL database** as the source.
- Set the host to your direct connection host, for example `db.XXXX.supabase.co`, and the port to `5432`.
- Set the database to `postgres`, the user to `postgres`, and the password to your Supabase database password.
- Leave **Primary connection is read-only** unchecked, because Neki writes to Supabase for the import and for reverse replication.

![Create an external shard for Supabase](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/new-external-shard.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=fd436b40da479718d806dd56b04043a2)

Create an external shard for Supabase

![Create an external shard for Supabase](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/new-external-shard-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=bbd06691da594078c43be9aca1484fd2)

Create an external shard for Supabase

Click **Create external shard**. The external shard then shows in **Clusters** > **External shards**:

![The Supabase external shard in PlanetScale Neki](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/external-shards.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=b5d0d5f8889e3de1caaf18f1ad3c0b9d)

The Supabase external shard in PlanetScale Neki

![The Supabase external shard in PlanetScale Neki](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/external-shards-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=706732574b3ede132c79d232fa9322d9)

The Supabase external shard in PlanetScale Neki

You can also create the external shard with the [PlanetScale CLI](../../cli.md). Replace `<ORG>` and `<DATABASE>` with your organization and database names, and `<password>` with your Supabase database password:

```shellscript
pscale branch external-shard create <DATABASE> main supabase \
  --org <ORG> \
  --primary-host db.XXXX.supabase.co \
  --primary-database postgres \
  --primary-user postgres \
  --primary-password '<password>'
```

Do not pass `--read-only`.

Neki then restarts its shards to connect to Supabase. Wait until the external shard has a writable primary. This can take several minutes. Run this query on Neki:

```sql
SELECT uid, has_writable_primary
FROM __neki.list_shards()
WHERE external;
```

## 5\. Tell Neki where your tables are

Neki routes queries with its [data topology](../data-topology.md). Add a shard group for the external shard, and bind each table that you import to it.

Your Supabase database and your Neki database are both named `postgres`. So you add the imported tables to the existing `postgres` entry of your topology, and keep its other settings as they are. First read the current topology on Neki:

```sql
SELECT __neki.get_data_topology();
```

For example, if the current default shard group is `main`, and you import the tables `customers` and `orders`:

```json
"shard_groups": [
  { "uid": "main", "key_ranges": [{ "shard_uid": "main" }] },
  { "uid": "ext_supabase", "key_ranges": [{ "shard_uid": "supabase" }] }
],
"databases": {
  "postgres": {
    "authoritative_shard_group": "main",
    "default_shard_group": "main",
    "schemas": { "public": {
      "default_shard_group": "main",
      "tables": {
        "customers": { "shard_group": "ext_supabase" },
        "orders": { "shard_group": "ext_supabase" }
      }
    }}
  }
}
```

Keep the rest of your topology document as it is. A topology update is a complete replacement. You can edit the document in **Clusters** > **Data topology**:

![Edit the data topology in the Neki dashboard](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/data-topology.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=c78c010195fe34a07cd2aefa2f668f7f)

Edit the data topology in the Neki dashboard

![Edit the data topology in the Neki dashboard](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/supabase/data-topology-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=98d8358030e6c36d580a0a096d948e4f)

Edit the data topology in the Neki dashboard

You can also validate, store, and apply the document with SQL. See [Data topology](../data-topology.md).

## 6\. Check the import with a dry run

Supabase grants access to roles such as `anon`, `authenticated`, and `service_role`. Review which roles your grants name. To copy the grants, omit `skip_grants` from both the dry run and workflow creation. The examples use `"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS"` in both calls to import source roles without their passwords. Alternatively, create the missing roles on Neki first and omit `import_cluster_auth` from both calls.

Use `"skip_grants": true` only if your application role already has the access it needs on Neki. The Neki router rejects `GRANT` on tables it routes to an external shard.

Before you import, run a dry run. It checks each grant that the import needs on Supabase and writes nothing:

```sql
SELECT report FROM __neki.move_tables_create(
  'import_supabase',
  'postgres',
  '{"default_shard_group": "main", "schemas": {"public": {"default_shard_group": "main", "tables": {"customers": {"shard_group": "ext_supabase"}, "orders": {"shard_group": "ext_supabase"}}}}}',
  'postgres',
  '{"default_shard_group": "main", "schemas": {"public": {"default_shard_group": "main", "tables": {"customers": {"shard_group": "main"}, "orders": {"shard_group": "main"}}}}}',
  ARRAY['public.customers', 'public.orders'],
  ARRAY['public.customers', 'public.orders'],
  '{"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS", "dry_run": true, "output_format": "md"}'
);
```

The first topology must match the `postgres` entry of your current topology, with the tables bound to the external shard group. The second binds the tables to the Neki shard group, here `main`. Add a shard key there for each table that you shard.

Always list the tables that you import. Without a list, Neki imports every table of every schema in the Supabase database, including the schemas that Supabase manages.

The report says **OK** when Supabase is ready. For each finding that is not `ok`, the report gives the command that fixes it.

## 7\. Copy schema and data from Supabase to Neki

You should not make any schema changes during the migration process. You may continue to select, insert, update, and delete data, keeping your application fully online during this process.

Once the dry run passes, create the MoveTables workflow with the same options except for `"dry_run": true` and `"output_format": "md"`:

```sql
SELECT * FROM __neki.move_tables_create(
  'import_supabase',
  'postgres',
  '{"default_shard_group": "main", "schemas": {"public": {"default_shard_group": "main", "tables": {"customers": {"shard_group": "ext_supabase"}, "orders": {"shard_group": "ext_supabase"}}}}}',
  'postgres',
  '{"default_shard_group": "main", "schemas": {"public": {"default_shard_group": "main", "tables": {"customers": {"shard_group": "main"}, "orders": {"shard_group": "main"}}}}}',
  ARRAY['public.customers', 'public.orders'],
  ARRAY['public.customers', 'public.orders'],
  '{"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS"}'
);
```

Once the workflow is created, open a separate connection to Neki as your application role from step 1. Verify that you can read from and write to the imported tables. Only then point your clients at Neki. Supabase still serves reads and writes until cutover.

Neki copies the schema from Supabase to its shards. You do not need to copy it with `pg_dump`. Neki then copies the rows and streams each later change. To check on the progress, run this query on Neki:

```sql
SELECT workflow, status, traffic_state, streams_streaming, streams_copying, streams_error
FROM __neki.list_workflows();
```

When every stream is streaming, Neki has copied all rows and keeps them current.

Before you switch, compare the rows on both sides. The comparison takes a consistent snapshot on Supabase and on Neki and compares every row:

```sql
SELECT __neki.differ_create('import_supabase', 'pre_cutover');
SELECT * FROM __neki.differ_status('import_supabase', 'pre_cutover');
SELECT * FROM __neki.differ_report('import_supabase', 'pre_cutover');
```

Wait until the status shows that the comparison is complete. If the report shows a mismatch, do not switch. See [Validate before cutover](../data-migration.md#validate-before-cutover).

## 8\. Handling sequences

Logical replication does not synchronize the `nextval` values for [sequences](https://www.postgresql.org/docs/current/sql-createsequence.html). With this import, you do not need to advance them yourself. Neki moves the sequences of the imported tables when it switches traffic.

At each switch, Neki advances the sequences on the side that receives writes past the values used on the other side. New rows therefore do not collide with existing keys. The `nextval` values after a switch can skip ahead, for example by up to 1,000 values.

## 9\. Cutting over to Neki

Before you cut over, ensure that the comparison in step 7 shows no mismatch. Then switch reads and writes to Neki, with reverse replication enabled:

```sql
SELECT * FROM __neki.workflow_switch_traffic(
  'import_supabase',
  '{"enable_reverse_replication": true}'
);
```

Neki pauses writes for a moment, switches, and then continues. Your application keeps its connection to Neki, so you do not deploy new credentials. From now on, Neki serves the imported tables and streams each change back to Supabase.

If you find a problem after the switch, you can switch your traffic back to Supabase. Neki then streams each change from Supabase to Neki again, and you can switch to Neki again later:

```sql
SELECT * FROM __neki.workflow_reverse_traffic('import_supabase');
```

Once you are comfortable with Neki, complete the import:

```sql
SELECT __neki.workflow_complete('import_supabase', NULL);
```

This removes the replication slots and publications that the import created on Supabase. It keeps your tables on Supabase. After you complete the import, Neki no longer streams changes to Supabase, and you cannot switch back to Supabase.

Once this is complete, Neki is now your primary database! We recommend you keep your old database around for at least a few days, just in case you discover any data or schemas you forgot to copy over to Neki.

## 10\. Post-migration cleanup (optional)

Remove the external shard from your data topology, then delete it in **Clusters** > **External shards**, or with the CLI. `pscale branch external-shard list` shows the ID of the external shard:

```shellscript
pscale branch external-shard list <DATABASE> main --org <ORG>
pscale branch external-shard delete <DATABASE> main <EXTERNAL_SHARD_ID> --org <ORG>
```

The switch changes the topology itself: it binds the imported tables to your Neki shard group. Start your edit from the current topology, which `SELECT __neki.get_data_topology();` returns, and not from an older copy of the document. A document that still binds the tables to the external shard group sends their queries back to Supabase.

The import also leaves a `__neki` schema on Supabase. Once you have deleted the external shard, you can drop it:

```sql
DROP SCHEMA __neki CASCADE;
```

If you no longer need direct external connections to Supabase, you can also disable the IPv4 add-on from the Supabase dashboard.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.
