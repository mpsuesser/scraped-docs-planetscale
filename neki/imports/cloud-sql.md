---
url: https://planetscale.com/docs/neki/imports/cloud-sql
title: "Cloud Sql"
description: ""
access_date: 2026-12-21T21:45:30.917Z
current_date: 2026-12-21T21:45:30.917Z
---

Neki copies your schema and data while Cloud SQL continues to serve reads and writes. It connects to your Cloud SQL instance as an **external shard** and streams changes until you switch traffic to Neki. For an offline import, use [`pg_dump` and `pg_restore`](postgres.md).

The steps are the same for every Postgres source. This guide shows where Cloud SQL keeps each setting. For a source without a guide, see [Import from any Postgres](any-postgres.md). For an overview of import methods and requirements, see [Import a database into Neki](overview.md). If something goes wrong, see [Migration troubleshooting](troubleshooting.md).

Your application connects to Neki before the switch. Until the switch, Neki sends the queries for the imported tables to Cloud SQL. After the switch, Neki serves them from its own shards and streams each change back to Cloud SQL. If you need to, you can switch your traffic back to Cloud SQL until you complete the import.

This guide assumes that your Cloud SQL instance has a public IP address, as Neki needs it to connect and replicate. If you cannot enable this due to security policies, [contact support](https://planetscale.com/contact?initial=support) for more specific guidance.

These instructions need a Cloud SQL for PostgreSQL version that supports logical replication. Every table that you import needs a primary key, or a unique index on columns that are `NOT NULL`.

Before beginning a migration, you should check our [extensions documentation](../extensions.md) to ensure that all of the extensions you rely on will work on Neki.

Want expert guidance for your migration? Email [migrations@planetscale.com](mailto:migrations@planetscale.com) to have PlanetScale help plan and run the migration.

## 1\. Prepare your PlanetScale Neki database

Create a new Neki database in the [PlanetScale dashboard](https://app.planetscale.com/). Ensure you select the correct cloud region. You typically want to use a region close to your Cloud SQL instance and your other application infrastructure.

![Create a new PlanetScale Neki database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/create-database.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=284b43e535fe4d529ba59ea18fd6a770)

Create a new PlanetScale Neki database

![Create a new PlanetScale Neki database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/create-database-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=05005f657e6c0ab8d5cb2a98de35c55b)

Create a new PlanetScale Neki database

Add the shards that will hold the imported tables, and wait until each new shard has a ready primary. See [Add destination shards](../data-migration.md#add-destination-shards).

Once the database is ready, navigate to your dashboard and click the **Connect** button. Create a new role for your application. See [Roles](../connecting/roles.md).

![Connect to a PlanetScale Neki database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/connect.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=8594376f50049d6a52cc0d1707d63ab4)

Connect to a PlanetScale Neki database

![Connect to a PlanetScale Neki database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/connect-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=bf60ac12c2c6f83dcd4e48897f9b832a)

Connect to a PlanetScale Neki database

Copy the connection credentials into environment variables for later use:

```shellscript
NEKI_USERNAME=pscale_api_XXXXXXXXXX
NEKI_PASSWORD=pscale_pw_<PLANETSCALE_DATABASE_PASSWORD>
NEKI_HOST=XXXX.pg.psdb.cloud
NEKI_DBNAME=postgres
```

Note the username. You need it again in step 3.

## 2\. Prepare the Cloud SQL instance

For Neki to import your database, the Cloud SQL instance needs a public IP address. In the Google Cloud console, open your instance and go to **Connections** > **Networking**. If **Public IP** is off, turn it on.

On the same page, add an authorized network for each PlanetScale IP address for the region of your Neki database. See [Import public IP addresses](../../postgres/imports/import-ips.md) to get the list. If you cannot do this, or you have questions, please [contact support](https://planetscale.com/contact?initial=support) to explore your migration options.

![Cloud SQL public IP and authorized networks](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/cloud-sql/networking.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=b7bf55ff3b089a496039506e0e1beec0)

Cloud SQL public IP and authorized networks

You also need to ensure that logical replication is enabled. Open your instance and click **Edit**. Under **Flags and parameters**, add the database flag `cloudsql.logical_decoding` with the value `on`:

![Cloud SQL logical decoding flag](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/cloud-sql/flags.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=d5d75b9114a34b1867443e6d0a65bd9f)

Cloud SQL logical decoding flag

If you use `gcloud`, the `--database-flags` option replaces every flag on the instance. Include any existing flags you want to keep in the same command:

```shellscript
gcloud sql instances patch <INSTANCE> --database-flags=cloudsql.logical_decoding=on
```

`cloudsql.logical_decoding` needs a restart. Cloud SQL restarts the instance when you save the flag, which causes a short period of downtime. You can confirm that the `wal_level` is set to `logical` by running `SHOW wal_level;` on your instance:

```sql
postgres=> SHOW wal_level;
 wal_level
-----------
 logical
```

If you see a result other than `logical`, then it is not configured correctly.

The import uses one replication slot and one WAL sender for each Neki shard that receives the tables. Check that `max_replication_slots` and `max_wal_senders` leave room for them.

## 3\. Create the import roles on Cloud SQL

Neki connects to Cloud SQL with a role of its own. Run these commands on Cloud SQL as the `postgres` user, or as another user with the `cloudsqlsuperuser` role. Replace `<password>` with a strong password:

```sql
CREATE ROLE neki_import LOGIN REPLICATION PASSWORD '<password>';
GRANT CREATE ON DATABASE <database> TO neki_import;
```

Neki creates its publication and its `__neki` schema in the source database, so `neki_import` needs `CREATE` on that database. Replace `<database>` with the name of the database you import.

To publish a table, a role must own it. If another role owns your tables, grant that role to `neki_import`:

```sql
GRANT <table_owner> TO neki_import;
```

For reverse replication, Neki must be able to set `session_replication_role`. With it, Neki can stream each change back to Cloud SQL after the switch. Cloud SQL can refuse a `GRANT SET ON PARAMETER` from the `postgres` user. You do not need the grant if the dry run in step 6 reports that `neki_import` can already set the parameter.

Before the switch, Neki runs each query on Cloud SQL as the role of the Neki user that sent it. Cloud SQL therefore needs a role with the same name as your Neki username from step 1. Create it, and grant it access to your tables and sequences:

```sql
CREATE ROLE pscale_api_XXXXXXXXXX NOLOGIN;
GRANT pscale_api_XXXXXXXXXX TO neki_import;
GRANT USAGE ON SCHEMA public TO pscale_api_XXXXXXXXXX;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO pscale_api_XXXXXXXXXX;
GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO pscale_api_XXXXXXXXXX;
```

If your tables use enum or composite types, also grant `USAGE` on each type. Repeat these commands for each Neki role that your application uses.

## 4\. Add Cloud SQL to Neki as an external shard

Create the external shard with the [PlanetScale CLI](../../cli.md). Use the public IP address of your instance as the host. Replace `<ORG>` and `<DATABASE>` with your organization and database names, and `<password>` with the password of `neki_import`:

```shellscript
pscale branch external-shard create <DATABASE> main cloudsql-1 \
  --org <ORG> \
  --primary-host XXX.XXX.XXX.XXX \
  --primary-database XXXX \
  --primary-user neki_import \
  --primary-password '<password>'
```

Set `--primary-database` to the name of the database on Cloud SQL that holds your tables. The port defaults to `5432`. Set `--primary-port` if Cloud SQL listens on another port. Do not pass `--read-only`, because Neki writes to Cloud SQL for the import and for reverse replication.

Neki then restarts its shards to connect to Cloud SQL. Wait until the external shard has a writable primary. This can take several minutes. Run this query on Neki:

```sql
SELECT uid, has_writable_primary
FROM __neki.list_shards()
WHERE external;
```

## 5\. Tell Neki where your tables are

Neki routes queries with its [data topology](../data-topology.md). Add a shard group for the external shard, and bind each table that you import to it. Bind the tables under the name of the **Cloud SQL database**, not the Neki database. For example, if the Cloud SQL database is `app` and it holds the table `orders`:

```json
"shard_groups": [
  { "uid": "ext_cloudsql", "key_ranges": [{ "shard_uid": "cloudsql-1" }] }
],
"databases": {
  "app": {
    "default_shard_group": "ext_cloudsql",
    "schemas": { "public": { "tables": {
      "orders": { "shard_group": "ext_cloudsql" }
    }}}
  }
}
```

Keep the rest of your topology document as it is. A topology update is a complete replacement. You can edit the document in **Clusters** > **Data topology**, or validate, store, and apply it with SQL. See [Data topology](../data-topology.md).

![Edit the data topology in the Neki dashboard](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/data-topology.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=9e1ac3b52c8af537e7464a50f7ab8c40)

Edit the data topology in the Neki dashboard

![Edit the data topology in the Neki dashboard](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/data-topology-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=c2a714bd88b3c829c189ce4430869e4a)

Edit the data topology in the Neki dashboard

## 6\. Check the import with a dry run

To copy table grants, omit `skip_grants` from both the dry run and workflow creation. Create any missing roles named in the grants on Neki first, or use `import_cluster_auth` in both calls as shown below. Cloud SQL does not expose password hashes, so the examples import roles without passwords.

Use `"skip_grants": true` only if your application role already has the access it needs on Neki. The Neki router rejects `GRANT` on tables it routes to an external shard.

Before you import, run a dry run. It checks each grant that the import needs on Cloud SQL and writes nothing:

```sql
SELECT report FROM __neki.move_tables_create(
  'import_cloudsql',
  'app',
  '{"schemas": {"public": {"tables": {"orders": {"shard_group": "ext_cloudsql"}}}}}',
  'postgres',
  '{"schemas": {"public": {"tables": {"orders": {"shard_group": "main", "primary_indexes": [{"shard_index": "xxhash_user_id", "columns": ["user_id"]}]}}}}}',
  ARRAY['public.orders'],
  ARRAY['public.orders'],
  '{"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS", "dry_run": true}'
);
```

The first topology binds the tables on Cloud SQL to the external shard group. The second binds them to the Neki shard group, here `main`, and names the shard key.

The report has `"ok": true` when Cloud SQL is ready. For each finding that is not `ok`, the report gives the `GRANT` command that fixes it.

## 7\. Copy schema and data from Cloud SQL to Neki

You should not make any schema changes during the migration process. You may continue to select, insert, update, and delete data, keeping your application fully online during this process.

Once the dry run passes, create the MoveTables workflow with the same options except for `"dry_run": true`:

```sql
SELECT * FROM __neki.move_tables_create(
  'import_cloudsql',
  'app',
  '{"schemas": {"public": {"tables": {"orders": {"shard_group": "ext_cloudsql"}}}}}',
  'postgres',
  '{"schemas": {"public": {"tables": {"orders": {"shard_group": "main", "primary_indexes": [{"shard_index": "xxhash_user_id", "columns": ["user_id"]}]}}}}}',
  ARRAY['public.orders'],
  ARRAY['public.orders'],
  '{"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS"}'
);
```

Once the workflow is created, open a separate connection to Neki as your application role from step 1. Verify that you can read from and write to the imported tables. Only then point your clients at Neki. Cloud SQL still serves reads and writes until cutover.

Neki copies the schema from Cloud SQL to its shards. You do not need to copy it with `pg_dump`. Neki then copies the rows and streams each later change. To check on the progress, run this query on Neki:

```sql
SELECT workflow, status, traffic_state, streams_streaming, streams_copying, streams_error
FROM __neki.list_workflows();
```

When every stream is streaming, Neki has copied all rows and keeps them current.

Before you switch, compare the rows on both sides. The comparison takes a consistent snapshot on Cloud SQL and on Neki and compares every row:

```sql
SELECT __neki.differ_create('import_cloudsql', 'pre_cutover');
SELECT * FROM __neki.differ_status('import_cloudsql', 'pre_cutover');
SELECT * FROM __neki.differ_report('import_cloudsql', 'pre_cutover');
```

Wait until the status shows that the comparison is complete. If the report shows a mismatch, do not switch. See [Validate before cutover](../data-migration.md#validate-before-cutover).

## 8\. Handling sequences

Logical replication does not synchronize the `nextval` values for [sequences](https://www.postgresql.org/docs/current/sql-createsequence.html). With this import, you do not need to advance them yourself. Neki moves the sequences of the imported tables when it switches traffic.

At each switch, Neki advances the sequences on the side that receives writes past the values used on the other side. New rows therefore do not collide with existing keys. The `nextval` values after a switch can skip ahead, for example by up to 1,000 values.

The role with your Neki username needs `USAGE`, `SELECT`, and `UPDATE` on each sequence, as granted in step 3. The dry run checks these grants.

## 9\. Cutting over to Neki

Before you cut over, ensure that the comparison in step 7 shows no mismatch. Then switch reads and writes to Neki, with reverse replication enabled:

```sql
SELECT * FROM __neki.workflow_switch_traffic(
  'import_cloudsql',
  '{"enable_reverse_replication": true}'
);
```

Neki pauses writes for a moment, switches, and then continues. Your application keeps its connection to Neki, so you do not deploy new credentials. From now on, Neki serves the imported tables and streams each change back to Cloud SQL.

If you find a problem after the switch, you can switch your traffic back to Cloud SQL. Neki then streams each change from Cloud SQL to Neki again, and you can switch to Neki again later:

```sql
SELECT * FROM __neki.workflow_reverse_traffic('import_cloudsql');
```

Once you are comfortable with Neki, complete the import:

```sql
SELECT * FROM __neki.workflow_complete('import_cloudsql');
```

This removes the replication slots and publications that the import created on Cloud SQL. It keeps your tables on Cloud SQL. After you complete the import, Neki no longer streams changes to Cloud SQL, and you cannot switch back to Cloud SQL.

Once this is complete, Neki is now your primary database! We recommend you keep your old instance around for at least a few days, just in case you discover any data or schemas you forgot to copy over to Neki.

To remove the external shard, first remove it from your data topology. Neki does not tear down an external shard while the data topology still refers to it. Start from the current topology, which `SELECT __neki.get_data_topology();` returns, and not from an older copy of the document: the switch binds the imported tables to your Neki shard group, and a document that still binds them to `ext_cloudsql` sends their queries back to Cloud SQL. Remove the `ext_cloudsql` shard group, and set the database’s `default_shard_group` to your Neki shard group. Then delete the external shard in **Clusters** > **External shards**, or with the CLI. `pscale branch external-shard list` shows the ID of the external shard:

```shellscript
pscale branch external-shard list <DATABASE> main --org <ORG>
pscale branch external-shard delete <DATABASE> main <EXTERNAL_SHARD_ID> --org <ORG>
```

The import can also leave a `__neki` schema on Cloud SQL. Once you have deleted the external shard, you can drop it:

```sql
DROP SCHEMA __neki CASCADE;
```

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.
