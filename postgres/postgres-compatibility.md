---
url: https://planetscale.com/docs/postgres/postgres-compatibility
title: "Postgres Compatibility"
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

# Postgres compatibility

> PlanetScale Postgres is built on standard PostgreSQL, providing full compatibility with PostgreSQL features. This page documents the specific behaviors, limitations, and differences you should be aware of when using PlanetScale Postgres.

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/troubleshooting/mysql-compatibility.md)

## Overview

PlanetScale Postgres runs on PostgreSQL versions 17 and 18 for production, with PostgreSQL 19.0 available as a preview release for testing. See our [supported versions](https://planetscale.com/docs/postgres/cluster-configuration/versions.md) documentation for the specific versions available.

PlanetScale Postgres is designed to be fully compatible with standard PostgreSQL. Unlike PlanetScale Vitess, which has [certain MySQL compatibility limitations](https://planetscale.com/docs/vitess/troubleshooting/mysql-compatibility.md), PlanetScale Postgres supports the full PostgreSQL feature set, including stored procedures, triggers, and foreign keys.

## Full PostgreSQL feature support

PlanetScale Postgres supports all core PostgreSQL features:

| Feature | Support | Notes |
| - | - | - |
| Stored procedures and functions | ✅ | Full support for `CREATE FUNCTION` and `CREATE PROCEDURE` |
| Foreign keys and constraints | ✅ | All constraint types supported |
| Triggers | ✅ | All trigger types supported |
| Materialized views | ✅ | Full support including `REFRESH MATERIALIZED VIEW` |
| Transactions and ACID | ✅ | Full transactional support |
| JSON/JSONB | ✅ | All JSON functions and operators |
| Full-text search | ✅ | Including `tsvector`, `tsquery`, and related functions |
| Table partitioning | ✅ | Range, list, and hash partitioning |
| Logical replication | ✅ | As source or target — see [logical replication documentation](https://planetscale.com/docs/postgres/integrations/logical-cdc.md) |
| Window functions | ✅ | Full support |
| Common Table Expressions (CTEs) | ✅ | Including recursive CTEs |
| `LISTEN`/`NOTIFY` | ✅ | Full support for pub/sub messaging |
| `CREATE DATABASE` / multiple logical databases | ✅ | Create multiple PostgreSQL databases within a single cluster |

## Tool compatibility

PlanetScale Postgres works with the PostgreSQL ecosystem:

* **Drivers**: Standard PostgreSQL drivers and connection strings (libpq, psycopg, pg, node-postgres, etc.)
* **ORMs**: Prisma, ActiveRecord, Sequelize, Drizzle, Django ORM, SQLAlchemy, and others
* **Monitoring**: pganalyze, Datadog DBM — see [monitoring documentation](https://planetscale.com/docs/postgres/monitoring/pganalyze.md)
* **Migration tools**: pgcopydb — see [import documentation](https://planetscale.com/docs/postgres/imports/postgres-imports.md)
* **CDC tools**: Debezium, Fivetran, Airbyte, ClickPipes — see [CDC documentation](https://planetscale.com/docs/postgres/integrations/logical-cdc.md)

## PlanetScale-specific behaviors

While PlanetScale Postgres is fully PostgreSQL-compatible, there are some platform-specific behaviors to be aware of.

### Roles and permissions

> [!NOTE]
>
> The following reference describes PlanetScale-specific permission behaviors.

| Behavior | Description |
| - | - |
| **No SUPERUSER access** | PlanetScale does not grant `SUPERUSER` privileges as part of our security model. The default role has near-superuser capabilities. See [role management](https://planetscale.com/docs/postgres/connecting/roles.md) for details. |
| **Default role permissions** | The default `postgres` role has `NOSUPERUSER CREATEDB CREATEROLE INHERIT LOGIN REPLICATION BYPASSRLS` and inherits permissions including `pg_read_all_data`, `pg_write_all_data`, `pg_monitor`, `pg_read_all_settings`, `pg_read_all_stats`, `pg_stat_scan_tables`, `pg_signal_backend`, `pg_checkpoint`, `pg_maintain`, `pg_use_reserved_connections`, and `pg_create_subscription`. See [role management](https://planetscale.com/docs/postgres/connecting/roles.md) for the complete list. |
| **User-defined roles** | Create application-specific roles with minimal required permissions. Roles created via the dashboard, CLI, or API are managed by PlanetScale. |

Most operations that would require `SUPERUSER` in vanilla PostgreSQL work with PlanetScale's default role. If you encounter a specific use case requiring elevated permissions, [contact support](https://planetscale.com/contact?initial=support).

### Extensions

PlanetScale supports a curated list of vetted PostgreSQL extensions. See the [extensions documentation](https://planetscale.com/docs/postgres/extensions.md) for the complete list.

| Behavior | Description |
| - | - |
| **Curated extension list** | Extensions must be on our supported list. You can [request new extensions](https://ps-extensions.io/) or contact support. |
| **Version pinning** | Extension versions are pinned to each PostgreSQL major version and do not auto-upgrade. |
| **Restart requirements** | Some extensions require a cluster restart to enable. These are marked in the [extensions documentation](https://planetscale.com/docs/postgres/extensions.md#supported-extensions). |
| **Dashboard configuration** | Extensions requiring shared memory or background workers must be enabled through the PlanetScale dashboard. |

> [!WARNING]
>
> When migrating to PlanetScale Postgres, verify that your required extensions are supported and check version compatibility. Extensions like PostGIS may have version differences that affect functionality.

### Branch behavior

PlanetScale Postgres uses [branches](https://planetscale.com/docs/postgres/branching.md) for isolated database environments.

| Behavior | Description |
| - | - |
| **Configuration not inherited** | New branches start with default configuration. Extensions and custom parameters must be re-enabled on each branch. |
| **Isolated environments** | Branches are completely isolated. Schema and data changes in one branch do not affect others. |
| **No automatic schema sync** | Unlike PlanetScale Vitess deploy requests, schema changes must be manually applied to each branch. |

### Configuration and logging

| Behavior | Description |
| - | - |
| **Log line prefix** | The `log_line_prefix` does not include database (`%d`) and user (`%u`) identifiers by default, but can be [customized](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md) to include them. |
| **Default search path** | Default `search_path` is `"$user", public`. Custom search paths from source databases need manual configuration via `ALTER ROLE ... SET search_path = 'your_schema'`. |
| **Parameter changes** | Some parameters require a cluster restart. See [parameters documentation](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md) for details. |

### Operational characteristics

| Behavior | Description |
| - | - |
| **Failover behavior** | Production clusters have 1 primary and 2 replicas. Failovers typically complete in seconds. See [operations philosophy](https://planetscale.com/docs/postgres/operations-philosophy.md). |
| **Disk autoscaling** | Storage autoscaling is enabled by default for network-attached storage clusters, automatically growing disk when utilization thresholds are reached. See [storage configuration](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md). |
| **No CPU/RAM autoscaling** | Cluster sizing is manual. Use the Clusters page to monitor utilization and resize as needed. |

## Migrating to PlanetScale Postgres

For detailed migration guidance, including step-by-step instructions for importing your existing PostgreSQL database, see our [import documentation](https://planetscale.com/docs/postgres/imports/postgres-imports.md).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
