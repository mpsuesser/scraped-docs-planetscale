---
url: https://planetscale.com/docs/vitess/troubleshooting/mysql-compatibility
title: "Mysql Compatibility"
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

# MySQL compatibility

> PlanetScale Vitess is built on open-source Vitess, a database clustering system for horizontal scaling of MySQL.

This page covers Vitess.

Postgres version: [Postgres](https://planetscale.com/docs/postgres/postgres-compatibility.md)

## Overview

PlanetScale databases run on MySQL 8. If you're [importing an existing database](https://planetscale.com/docs/vitess/imports/database-imports.md), PlanetScale supports MySQL database versions `5.7` through `8.0`.

New PlanetScale databases are created on MySQL 8 with character set `utf8mb4_0900_ai_ci`. PlanetScale supports `utf8`, `utf8mb4`, and `utf8mb3`, character sets. We also support `latin1` and `ascii` character sets, but do not recommend them.

## MySQL compatibility limitations

The following reference guide will cover some MySQL syntax, features, and more that PlanetScale either does not support or has limitations around. We are actively working on driving up compatibility, but it's an ongoing effort and will take some time to complete. See this [project board on GitHub](https://github.com/vitessio/vitess/projects/4) to learn what the Vitess team is currently focusing on.

If you're importing a database, there are some additional requirements that you can find in our [Database imports documentation](https://planetscale.com/docs/vitess/imports/database-imports.md).

### Queries, functions, syntax, data types, and SQL modes

> [!NOTE]
>
> &#x20;\= *Limitations in support*
>
> &#x20;\= *Not supported*

| Statement | Support | Description |
| - | - | - |
| `ALTER TABLE...RENAME COLUMN` | | Renaming columns and tables may be destructive. See our [guide for column rename recommendations](https://planetscale.com/docs/vitess/schema-changes/handling-table-and-column-renames.md). |
| `CREATE DATABASE` | | You cannot `CREATE` a logical database within a PlanetScale Vitess database. |
| `CREATE USER` | | Vitess does not support MySQL's native user and privilege management. Create database credentials through the PlanetScale dashboard, API, CLI, or [password roles](https://planetscale.com/docs/vitess/security/password-roles.md). |
| `DROP DATABASE` | | You cannot `DROP` a logical database within a PlanetScale Vitess database. |
| `JSON_TABLE` | | The [`JSON_TABLE` function](https://dev.mysql.com/doc/refman/8.4/en/json-table-functions.html#function_json-table) is not yet supported. All other [JSON SQL functions](https://dev.mysql.com/doc/refman/8.4/en/json-function-reference.html) should work. |
| `PROCEDURE` | | We do not support any form of [stored routines](https://dev.mysql.com/doc/refman/8.4/en/stored-routines.html). |
| `FUNCTION` | | We do not support any form of [stored routines](https://dev.mysql.com/doc/refman/8.4/en/stored-routines.html). |
| `TRIGGER` | | We do not support any form of [stored routines](https://dev.mysql.com/doc/refman/8.4/en/stored-routines.html). |
| `EVENT` | | We do not support any form of [stored routines](https://dev.mysql.com/doc/refman/8.4/en/stored-routines.html). |
| `LOAD DATA INFILE` | | Loading data via [`LOAD DATA INFILE` is not supported](https://github.com/vitessio/vitess/issues/2976). |
| `LOCK TABLES` | | [`LOCK TABLES`](https://dev.mysql.com/doc/refman/8.4/en/lock-tables.html) is not supported. |
| `KILL` | | We do not support killing queries or shards from the command line. |
| `:=` | | The `:=` assignment operator is not yet supported. |
| `SET GLOBAL time_zone` | | The global time zone is set to UTC and can not be modified. |
| `SET GLOBAL sql_mode` | | The global SQL mode can not be changed permanently. Set each new session's mode instead with `SET sql_mode`. |
| `PIPES_AS_CONCAT` | | Enabling this SQL mode can interfere with Vitess' evalengine parsing the SQL queries so enabling it may result in incorrect or unexpected results. Please use MySQL's standard dialect instead, e.g. `CONCAT()`. |
| `ANSI_QUOTES` | | Enabling this SQL mode can interfere with Vitess' evalengine parsing the SQL queries so enabling it may result in incorrect or unexpected results. Please use MySQL's standard quotation instead. |
| `WITH RECURSIVE` | | Experimental support for recursive common table expressions (CTEs) was introduced in Vitess 21 for `SELECT` queries. |

## Miscellaneous

| Action | Support | Description |
| - | - | - |
| **Empty schemas** | | Databases with empty schemas are invalid. You cannot deploy a schema change to production if no tables exist. |
| **Non-InnoDB Storage engine** | | We only support [InnoDB](https://dev.mysql.com/doc/refman/8.4/en/innodb-storage-engine.html) storage engine. |
| **No applicable unique key** | | We require all tables have a [unique, non-null key](https://planetscale.com/docs/vitess/schema-changes/onlineddl-change-unique-keys.md) and that respective covered columns are shared between old and new schema. |
| **Direct DDL** | | We do [not allow Direct DDL](https://planetscale.com/docs/vitess/schema-changes/how-online-schema-change-tools-work.md) on production branches when [safe migrations](https://planetscale.com/docs/vitess/schema-changes/safe-migrations.md) is enabled. This includes `TRUNCATE` statements. |
| **Binary log access** | | PlanetScale does not currently support binlog replication to external databases. |
| **Large JSON documents** | | MySQL supports JSON documents up to 1 GB in size. However, we do not recommend to store more than a few MB in a JSON document for performance reasons. |

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
