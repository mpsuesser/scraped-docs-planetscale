---
url: https://planetscale.com/docs/neki/imports/azure
title: "Azure"
description: ""
access_date: 2026-12-21T21:45:30.917Z
current_date: 2026-12-21T21:45:30.917Z
---

Neki copies your schema and data while Azure continues to serve reads and writes. It connects to your Azure Database for PostgreSQL flexible server as an **external shard** and streams changes until you switch traffic to Neki. For an offline import, use [`pg_dump` and `pg_restore`](postgres.md).

The steps are the same for every Postgres source. This guide shows where Azure keeps each setting. For an overview of import methods and requirements, see [Import a database into Neki](overview.md). If something goes wrong, see [Migration troubleshooting](troubleshooting.md).

Your application connects to Neki before the switch. Until the switch, Neki sends the queries for the imported tables to Azure. After the switch, Neki serves them from its own shards and streams each change back to Azure. If you need to, you can switch your traffic back to Azure until you complete the import.

This guide covers **Azure Database for PostgreSQL flexible server**, the managed Postgres service on Azure. Azure retired Single Server, and its servers were moved to flexible server. Azure Cosmos DB for PostgreSQL and elastic clusters on flexible server run Citus, which spreads tables across nodes, so this guide does not apply to them. [Contact support](https://planetscale.com/contact?initial=support) to plan an import from Citus.

This guide assumes that your server uses **public access**, as Neki needs to reach it over the internet. A server created with **private access (VNet integration)** cannot switch to public access. If that is your case, or your security policies do not allow public access, [contact support](https://planetscale.com/contact?initial=support) for more specific guidance.

Every table that you import needs a primary key, or a unique index on columns that are `NOT NULL`.

Before beginning a migration, you should check our [extensions documentation](../extensions.md) to ensure that all of the extensions you rely on will work on Neki.

Want expert guidance for your migration? Email [migrations@planetscale.com](mailto:migrations@planetscale.com) to have PlanetScale help plan and run the migration.

## 1\. Prepare your PlanetScale Neki database

Create a new Neki database in the [PlanetScale dashboard](https://app.planetscale.com/). Ensure you select the correct cloud region. You typically want to use a region close to your Azure server and your other application infrastructure.

![Create a new PlanetScale Neki database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/create-database.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=284b43e535fe4d529ba59ea18fd6a770)

Create a new PlanetScale Neki database

![Create a new PlanetScale Neki database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/create-database-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=05005f657e6c0ab8d5cb2a98de35c55b)

Create a new PlanetScale Neki database

The examples in this guide import the tables into the shard group that your Neki database starts with, `main` in the examples. To spread the tables over more shards, add them first, wait until each new shard has a ready primary, and use their shard group and a shard key in the target topology of steps 6 and 7. See [Add destination shards](../data-migration.md#add-destination-shards).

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

## 2\. Prepare the Azure server

For Neki to import your database, it must be able to reach your server. In the Azure portal, open your server and go to **Settings** > **Networking**. Check that **Allow public access to this resource through the internet using a public IP address** is selected. Under **Firewall rules**, add a rule for each PlanetScale IP address for the region of your Neki database, with the same address as the start and end IP, and click **Save**. See [Import public IP addresses](../../postgres/imports/import-ips.md) to get the list. If you cannot do this, or you have questions, please [contact support](https://planetscale.com/contact?initial=support) to explore your migration options.

![Public access and firewall rules on the Networking page of an Azure flexible server](https://mintcdn.com/planetscale-2/gRwzcWgoCHvnHM4C/neki/imports/azure/networking.png?w=2500&fit=max&auto=format&n=gRwzcWgoCHvnHM4C&q=85&s=e754006d1c8af30de96d334d5d269598)

Public access and firewall rules on the Networking page of an Azure flexible server

You do not need **Allow public access from any Azure service within Azure to this server**. Neki connects from the PlanetScale IP addresses, not from Azure.

You can also add each rule with the Azure CLI:

```shellscript
az postgres flexible-server firewall-rule create \
  --resource-group <RESOURCE_GROUP> \
  --server-name <SERVER> \
  --name planetscale-1 \
  --start-ip-address XXX.XXX.XXX.XXX \
  --end-ip-address XXX.XXX.XXX.XXX
```

If Azure answers that firewall rules are not supported for a server without public access, turn public access on first with `az postgres flexible-server update --resource-group <RESOURCE_GROUP> --name <SERVER> --public-access Enabled`.

Azure requires TLS by default with the `require_secure_transport` parameter. Keep it on: Neki connects over TLS only.

You also need to ensure that logical replication is enabled. Go to **Settings** > **Server parameters**, search for `wal_level`, and set it to `LOGICAL`:

![wal_level set to LOGICAL on the Server parameters page](https://mintcdn.com/planetscale-2/gRwzcWgoCHvnHM4C/neki/imports/azure/server-parameters.png?w=2500&fit=max&auto=format&n=gRwzcWgoCHvnHM4C&q=85&s=2107af8975a49ca10d82778eaeefa9dc)

wal\_level set to LOGICAL on the Server parameters page

Click **Save**. `wal_level` is a static parameter, so Azure asks you to restart the server. Click **Save and Restart**. The restart causes a short period of downtime:

![Azure asks to restart the server to apply wal_level](https://mintcdn.com/planetscale-2/gRwzcWgoCHvnHM4C/neki/imports/azure/save-and-restart.png?w=2500&fit=max&auto=format&n=gRwzcWgoCHvnHM4C&q=85&s=400711191d673904b50bb9a9b0d0fa23)

Azure asks to restart the server to apply wal\_level

Or use the Azure CLI, then restart the server:

```shellscript
az postgres flexible-server parameter set \
  --resource-group <RESOURCE_GROUP> \
  --server-name <SERVER> \
  --name wal_level \
  --value logical
```

```shellscript
az postgres flexible-server restart --resource-group <RESOURCE_GROUP> --name <SERVER>
```

You can confirm that the `wal_level` is set to `logical` by running `SHOW wal_level;` on your server:

```sql
postgres=> SHOW wal_level;
 wal_level
-----------
 logical
```

If you see a result other than `logical`, then it is not configured correctly.

The import requires two free replication slots and two free WAL senders per replication stream. By default, Neki creates one stream for each destination shard. Check that `max_replication_slots` and `max_wal_senders` leave room for them. Both default to 10 on Azure.

If your server has high availability turned on, a failover can cause the import to lose its replication slots. To preserve persistent replication slots across a failover:

- On PostgreSQL 16 and earlier, configure the `pg_failover_slots` extension.
- On PostgreSQL 17 and later, enable `sync_replication_slots` and `hot_standby_feedback`. No extension is required.

See [Azure’s logical replication documentation](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/concepts-logical#failover-support-for-logical-replication-slots).

## 3\. Prepare the import roles on Azure

Neki connects to Azure as your **server admin**, the user you chose when you created the server. On Azure, the server admin is the login that works for the whole import:

- To publish a table, a role must own it. The server admin owns the tables it created.
- Neki creates its publication and its `__neki` schema in your database. The server admin owns the databases it created, so it can create them.
- For reverse replication, Neki must be able to set `session_replication_role`. With it, Neki can stream each change back to Azure after the switch. Azure lets the server admin set it, but refuses `GRANT SET ON PARAMETER` for any other role.

The server admin is a member of `azure_pg_admin`, not a superuser, and it cannot replicate by default. Run this on Azure as the server admin to let it replicate:

```sql
ALTER ROLE <admin> WITH REPLICATION;
```

If another role owns your tables, also grant that role to the server admin:

```sql
GRANT <table_owner> TO <admin>;
```

To use a dedicated login instead, create it with `CREATE ROLE neki_import LOGIN REPLICATION PASSWORD '<password>';`, grant it `CREATE` on your database, and grant it the role that owns your tables. On PostgreSQL 16 and later, this does not work for tables that the server admin owns: PostgreSQL makes the server admin a member of every role it creates, so you cannot grant the server admin to that role. For reverse replication, the dedicated login also needs `GRANT azure_pg_admin TO neki_import;`, which gives it the same rights as the server admin.

Before the switch, Neki runs each query on Azure as the role of the Neki user that sent it. Azure therefore needs a role with the same name as your Neki username from step 1. Create it, and grant it access to your tables and sequences:

```sql
CREATE ROLE pscale_api_XXXXXXXXXX NOLOGIN;
GRANT pscale_api_XXXXXXXXXX TO <admin>;
GRANT USAGE ON SCHEMA public TO pscale_api_XXXXXXXXXX;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO pscale_api_XXXXXXXXXX;
GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO pscale_api_XXXXXXXXXX;
```

If your tables use enum or composite types, also grant `USAGE` on each type. Repeat these commands for each Neki role that your application uses.

## 4\. Add Azure to Neki as an external shard

Create the external shard with the [PlanetScale CLI](../../cli.md). Use the host name of your server, `<server>.postgres.database.azure.com`, as the host. Replace `<ORG>` and `<DATABASE>` with your organization and database names, and `<admin>` and `<password>` with the user name and password of your server admin:

```shellscript
pscale branch external-shard create <DATABASE> main azure-1 \
  --org <ORG> \
  --primary-host <server>.postgres.database.azure.com \
  --primary-database XXXX \
  --primary-user <admin> \
  --primary-password '<password>'
```

Set `--primary-database` to the name of the database on Azure that holds your tables. The port defaults to `5432`. Set `--primary-port` if Azure listens on another port. Do not pass `--read-only`, because Neki writes to Azure for the import and for reverse replication.

Neki then restarts its shards to connect to Azure. Wait until the external shard has a writable primary. This can take several minutes. Run this query on Neki:

```sql
SELECT uid, has_writable_primary
FROM __neki.list_shards()
WHERE external;
```

## 5\. Tell Neki where your tables are

Neki routes queries with its [data topology](../data-topology.md). Add a shard group for the external shard, and bind each table that you import to it. Bind the tables under the name of the **database on Azure**, not the Neki database. For example, if the database on Azure is `app` and it holds the table `orders`:

```json
"shard_groups": [
  { "uid": "ext_azure", "key_ranges": [{ "shard_uid": "azure-1" }] }
],
"databases": {
  "app": {
    "default_shard_group": "ext_azure",
    "schemas": { "public": { "tables": {
      "orders": { "shard_group": "ext_azure" }
    }}}
  }
}
```

Your application connects to the same database name on Neki. If the database on Azure is not named `postgres`, create it on Neki first. Run this on Neki:

```sql
CREATE DATABASE app;
```

Keep the rest of your topology document as it is. A topology update is a complete replacement. You can edit the document in **Clusters** > **Data topology**, or validate, store, and apply it with SQL. See [Data topology](../data-topology.md).

![Edit the data topology in the Neki dashboard](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/data-topology.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=9e1ac3b52c8af537e7464a50f7ab8c40)

Edit the data topology in the Neki dashboard

![Edit the data topology in the Neki dashboard](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/rds/data-topology-darkmode.png?w=2500&fit=max&auto=format&n=KGruVKpEbO7uDSHd&q=85&s=c2a714bd88b3c829c189ce4430869e4a)

Edit the data topology in the Neki dashboard

## 6\. Check the import with a dry run

To copy table grants, omit `skip_grants` from both the dry run and workflow creation. Create any missing roles named in the grants on Neki first, or use `import_cluster_auth` in both calls as shown below. Azure does not expose password hashes, so the examples import roles without passwords.

Use `"skip_grants": true` only if your application role already has the access it needs on Neki. The Neki router rejects `GRANT` on tables it routes to an external shard.

Before you import, run a dry run. It checks each grant that the import needs on Azure and writes nothing:

```sql
SELECT report FROM __neki.move_tables_create(
  'import_azure',
  'app',
  '{"schemas": {"public": {"tables": {"orders": {"shard_group": "ext_azure"}}}}}',
  'app',
  '{"schemas": {"public": {"tables": {"orders": {"shard_group": "main"}}}}}',
  ARRAY['public.orders'],
  ARRAY['public.orders'],
  '{"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS", "dry_run": true}'
);
```

The first topology binds the tables on Azure to the external shard group. The second binds them to the Neki shard group, here `main`. Add a shard key there for each table that you shard. Both use the database name `app`, so your application keeps connecting to `app` after the switch.

The report says the result is OK when Azure is ready. Add `"output_format": "md"` to the options to get the report as Markdown. For each finding that is not OK, the report gives the command that fixes it.

## 7\. Copy schema and data from Azure to Neki

You should not make any schema changes during the migration process. You may continue to select, insert, update, and delete data, keeping your application fully online during this process.

Once the dry run passes, create the MoveTables workflow with the same options except for `"dry_run": true`:

```sql
SELECT * FROM __neki.move_tables_create(
  'import_azure',
  'app',
  '{"schemas": {"public": {"tables": {"orders": {"shard_group": "ext_azure"}}}}}',
  'app',
  '{"schemas": {"public": {"tables": {"orders": {"shard_group": "main"}}}}}',
  ARRAY['public.orders'],
  ARRAY['public.orders'],
  '{"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS"}'
);
```

Once the workflow is created, open a separate connection to Neki as your application role from step 1. Verify that you can read from and write to the imported tables. Only then point your clients at Neki. Azure still serves reads and writes until cutover.

Neki copies the schema from Azure to its shards. You do not need to copy it with `pg_dump`. Neki then copies the rows and streams each later change. To check on the progress, run this query on Neki:

```sql
SELECT workflow, status, traffic_state, streams_streaming, streams_copying, streams_error
FROM __neki.list_workflows();
```

When every stream is streaming, Neki has copied all rows and keeps them current.

Before you switch, compare the rows on both sides. The comparison takes a consistent snapshot on Azure and on Neki and compares every row:

```sql
SELECT __neki.differ_create('import_azure', 'pre_cutover');
SELECT * FROM __neki.differ_status('import_azure', 'pre_cutover');
SELECT * FROM __neki.differ_report('import_azure', 'pre_cutover');
```

Wait until the status shows that the comparison is complete. If the report shows a mismatch, do not switch. See [Validate before cutover](../data-migration.md#validate-before-cutover).

## 8\. Handling sequences

Logical replication does not synchronize the `nextval` values for [sequences](https://www.postgresql.org/docs/current/sql-createsequence.html). With this import, you do not need to advance them yourself. Neki moves the sequences of the imported tables when it switches traffic.

At each switch, Neki advances the sequences on the side that receives writes past the values used on the other side. New rows therefore do not collide with existing keys. The `nextval` values after a switch can skip ahead, for example by up to 1,000 values.

The role with your Neki username needs `USAGE`, `SELECT`, and `UPDATE` on each sequence, as granted in step 3. The dry run checks the import role’s sequence privileges, not those of your application role.

## 9\. Cutting over to Neki

Before you cut over, ensure that the comparison in step 7 shows no mismatch. Then switch reads and writes to Neki, with reverse replication enabled:

```sql
SELECT * FROM __neki.workflow_switch_traffic(
  'import_azure',
  '{"enable_reverse_replication": true}'
);
```

Neki pauses writes for a moment, switches, and then continues. Your application keeps its connection to Neki, so you do not deploy new credentials. From now on, Neki serves the imported tables and streams each change back to Azure.

If you find a problem after the switch, you can switch your traffic back to Azure. Neki then streams each change from Azure to Neki again, and you can switch to Neki again later:

```sql
SELECT * FROM __neki.workflow_reverse_traffic('import_azure');
```

Once you are comfortable with Neki, complete the import:

```sql
SELECT * FROM __neki.workflow_complete('import_azure');
```

This removes the replication slots and publications that the import created on Azure. It keeps your tables on Azure. After you complete the import, Neki no longer streams changes to Azure, and you cannot switch back to Azure.

Once this is complete, Neki is now your primary database! We recommend you keep your old instance around for at least a few days, just in case you discover any data or schemas you forgot to copy over to Neki.

To remove the external shard, first remove it from your data topology. Neki does not tear down an external shard while the data topology still refers to it. Start from the current topology, which `SELECT __neki.get_data_topology();` returns, and not from an older copy of the document: the switch binds the imported tables to your Neki shard group, and a document that still binds them to `ext_azure` sends their queries back to Azure. Remove the `ext_azure` shard group, and set the database’s `default_shard_group` to your Neki shard group. Then delete the external shard in **Clusters** > **External shards**, or with the CLI. `pscale branch external-shard list` shows the ID of the external shard:

```shellscript
pscale branch external-shard list <DATABASE> main --org <ORG>
pscale branch external-shard delete <DATABASE> main <EXTERNAL_SHARD_ID> --org <ORG>
```

The import can also leave a `__neki` schema on Azure. Once you have deleted the external shard, you can drop it:

```sql
DROP SCHEMA __neki CASCADE;
```

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.
