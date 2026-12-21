---
url: https://planetscale.com/docs/neki/imports/overview
title: "Overview"
description: ""
access_date: 2026-12-21T21:45:30.917Z
current_date: 2026-12-21T21:45:30.917Z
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

# Import a database into Neki

> Choose how to bring an existing Postgres database into Neki, and find the guide for your source.

This page covers Neki.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/imports/database-imports.md)

Postgres version: [Postgres](https://planetscale.com/docs/postgres/imports/postgres-imports.md)

You can bring an existing Postgres database into Neki in two ways:

* **Online import with an external shard (recommended).** Your application continues running while Neki copies your data, and you can switch back to the source until you complete the import.
* **Offline dump and restore.** You stop writes, dump the source with `pg_dump`, and restore it into Neki with `pg_restore`.

> [!NOTE]
>
> Want expert guidance for your migration? Email
> [migrations@planetscale.com](mailto:migrations@planetscale.com) to have
> PlanetScale help plan and run the migration.

## Which databases you can import

You can import any database that runs PostgreSQL 13 or later and supports logical replication. That includes self-hosted servers, servers on a virtual machine or in Kubernetes, and managed services, whether or not they have a guide here. Neki uses only standard PostgreSQL features: logical replication, a publication, and a role that can replicate. The steps are therefore the same for every source. A provider guide only shows where that provider keeps each setting. For a source without a guide, follow [Import from any Postgres](https://planetscale.com/docs/neki/imports/any-postgres.md).

The online import does not work with a database that only speaks the Postgres wire protocol, such as CockroachDB, or with a service that does not let you turn on logical replication or create a role that can replicate. Use dump and restore for these.

## Online import with an external shard

An **external shard** connects your Neki branch to an existing Postgres database. Neki treats the source as one more shard. It can route queries to tables that still live on the source, copy them into Neki, and keep them in sync until you switch.

![During the import, Neki sends the queries for the imported tables to your database through the external shard, and copies then streams the tables into its own shards](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/overview/import-during.png?fit=max\&auto=format\&n=KGruVKpEbO7uDSHd\&q=85\&s=3cdc0867615ffbf8fa9a411634cb4e1e)

An online import follows these steps:

1. Create your Neki database and [add the shards](https://planetscale.com/docs/neki/data-migration.md#add-destination-shards) that will hold the imported tables.
2. Add the source as an external shard from your Neki branch dashboard, in **Clusters** > **External shards**. Choose **External PostgreSQL database** for any Postgres database that Neki can reach, or **PlanetScale database in this organization** for a PlanetScale Postgres branch. You can also create it with [`pscale branch external-shard create`](../../cli/branch.md#external-shards).
3. Update the [data topology](https://planetscale.com/docs/neki/data-topology.md) so that Neki routes queries for your tables to the external shard.
4. Run `__neki.move_tables_create` with `"dry_run": true`. Once the dry run passes, run it again without `dry_run` to create the MoveTables workflow. Neki will copy the schema and data and stream every later change.
5. Connect to Neki as your application role and verify that you can read from and write to the imported tables. Only then point your clients at Neki. The source will still serve reads and writes until cutover.
6. Once all streams are streaming, compare the rows on both sides with a differ.
7. Switch traffic to Neki with `__neki.workflow_switch_traffic`. With reverse replication enabled, Neki will stream each change back to the source, so you can switch back with `__neki.workflow_reverse_traffic`.
8. Complete the import with `__neki.workflow_complete`. Then remove the external shard from the data topology, and only after that delete the external shard.

After the cutover, Neki serves the imported tables from its own shards, and streams each change back to the source until you complete the import:

![After the cutover, Neki serves the imported tables from its own shards and streams each change back to your database](https://mintcdn.com/planetscale-2/KGruVKpEbO7uDSHd/neki/imports/overview/import-after.png?fit=max\&auto=format\&n=KGruVKpEbO7uDSHd\&q=85\&s=363570bb14c8e509fc8c3baa0ecef834)

The provider guides below walk through each step for a specific source. For every function and option, see the [data migration reference](https://planetscale.com/docs/neki/data-migration.md).

## Offline dump and restore

Use [dump and restore](https://planetscale.com/docs/neki/imports/postgres.md) when the database is small, when you can stop writes for the length of the import, or when Neki cannot reach the source over the network. The import goes into an unsharded Neki database. You can [reshard](https://planetscale.com/docs/neki/data-migration.md#reshard-existing-tables) it later.

## Compare the two methods

| | Online import with an external shard | Offline dump and restore |
| :- | :- | :- |
| **Downtime** | A short pause in writes during the switch | Writes stop for the whole import |
| **Rollback** | Switch back to the source until you complete the import | Keep using the source |
| **Network** | Neki connects to the source over TLS | Only the machine running `pg_dump` and `pg_restore` needs access |
| **Source changes** | Logical replication, an import role, and privileges | None |
| **Best for** | Production databases that must stay online | Small databases or test imports |

## Before you start

Check these before you start an online import. Each provider guide shows how to set them up for that source.

* **Minimum size.** Every [configuration profile](https://planetscale.com/docs/neki/cluster-configuration.md#configuration-profiles) on the destination Neki branch must use `PS-10` or larger.
* **Postgres version.** The source runs PostgreSQL 13 or later. Reverse replication needs the import role to set `session_replication_role`. The `GRANT SET ON PARAMETER` statement in the guides needs PostgreSQL 15 or later, so on PostgreSQL 13 or 14, check in the dry run that the import role can set it before you rely on switching back to the source.
* **Logical replication.** The source has `wal_level` set to `logical`. On managed services, this is usually a parameter or flag, and changing it can need a restart.
* **TLS.** Neki connects to the source over TLS. Connections without TLS are refused.
* **Network access.** Neki must reach the source on its Postgres port. If the source has IP restrictions, allow the [PlanetScale import IP addresses](https://planetscale.com/docs/postgres/imports/import-ips.md) for your region.
* **Source role and privileges.** Neki connects with a role that can replicate, has `CREATE` on the source database for its publication and its `__neki` schema, and owns the imported tables or is granted the role that owns them. For reverse replication, it also needs `SET` on `session_replication_role`. Until the switch, Neki runs each query on the source as a role with the same name as your Neki user, so create that role on the source and grant it access to your tables. On a PlanetScale Postgres source, PlanetScale creates the connection role for you, but you still create the role named after your Neki user.
* **Primary keys.** Every table that you import needs a primary key, or a unique index on columns that are `NOT NULL`.
* **Extensions.** Check that every extension you rely on is [supported on Neki](https://planetscale.com/docs/neki/extensions.md).
* **Roles and grants.** The Neki router rejects `GRANT` on tables it routes to an external shard. Use `"skip_grants": true` only if your application role already has the access it needs on Neki. To copy source grants, omit `skip_grants` from both the dry run and workflow creation. Create any missing roles named in the grants on Neki beforehand, or set `"import_cluster_auth": "IMPORT_CLUSTER_AUTH_WITHOUT_PASSWORDS"` in both calls to import source roles without their passwords.
* **No schema changes.** Do not change the schema of the tables you import until you complete the import. You can keep reading and writing data as usual.
* **Sequences.** You do not need to move sequences yourself. Neki advances the sequences of the imported tables at each switch, so `nextval` values can skip ahead.

### Recommended starting sizes

Attaching your Postgres database as an external shard doesn’t copy any data. During the import, Postgres still serves your application’s traffic while Neki reads the tables you selected and replicates new writes. To verify the copy, Neki reads rows from both databases and compares them. Before you start, check how much CPU, disk I/O, and network capacity your source has to spare at peak traffic. If your source Postgres instance is already near its limits at peak traffic, consider temporarily scaling it up before you start the import. Leave enough free disk space for the write-ahead log (WAL) that Postgres retains if replication falls behind.

On the destination Neki branch, size each configuration profile for its busiest shard. Choose a size with enough memory and CPU for that shard’s workload. Check that its storage can handle the required IOPS and that its connection limit covers peak demand.

Even if you import only a few tables, Neki reads the entire source schema. A complex schema can increase memory use during the import.

## Provider guides

> [card] [Amazon RDS](https://planetscale.com/docs/neki/imports/rds.md)

> [card] [Amazon Aurora](https://planetscale.com/docs/neki/imports/aurora.md)

> [card] [Google Cloud SQL](https://planetscale.com/docs/neki/imports/cloud-sql.md)

> [card] [Google AlloyDB](https://planetscale.com/docs/neki/imports/alloydb.md)

> [card] [Azure Database for PostgreSQL](https://planetscale.com/docs/neki/imports/azure.md)

> [card] [Supabase](https://planetscale.com/docs/neki/imports/supabase.md)

> [card] [PlanetScale Postgres](https://planetscale.com/docs/neki/imports/planetscale-postgres.md)

> [card] [Any Postgres](https://planetscale.com/docs/neki/imports/any-postgres.md)

For a source without a guide, follow [Import from any Postgres](https://planetscale.com/docs/neki/imports/any-postgres.md).

If something goes wrong, see [Migration troubleshooting](https://planetscale.com/docs/neki/imports/troubleshooting.md).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
