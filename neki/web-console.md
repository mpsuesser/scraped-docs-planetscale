---
url: https://planetscale.com/docs/neki/web-console
title: "Web Console"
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

# Web console

> Run Postgres queries and DDL from the dashboard.

## Get started

Run Postgres queries and DDL from the **Console** page. The console is
available on any database branch. It is [disabled for production
branches](#enable-for-production-branches) by default to protect production
data.

**Step 1**

From the PlanetScale dashboard, select your Neki database.

**Step 2**

Select **Console**.

**Step 3**

Choose the branch and select **Connect**.

Once connected, run queries or apply DDL against the branch. Use `EXPLAIN` or
`EXPLAIN ANALYZE` in front of `SELECT`, `INSERT`, `UPDATE`, and `DELETE`
statements to see how the database executes a query.

## Inspect database objects

The console supports a subset of `psql` meta commands. Type `\?` or `help;` to
show the complete list in the console.

Use `\d` without a name to list tables, partitioned tables, views, materialized
views, sequences, and foreign tables. Add a relation name to inspect its
columns, data types, nullability, and defaults:

```text theme={null}
\d public.orders
```

Use the more specific commands when you only want one type of object. For
example, `\dt` lists tables and `\di` lists indexes and their definitions.

Commands that accept a pattern support `*` for any number of characters and
`?` for one character. You can also include a schema name:

```text theme={null}
\dt public.*
\di *created_at*
```

> [!NOTE]
>
> `\d` and `\dt` also show tables in Neki's internal `__neki` schema. Filter
> with a pattern such as `public.*` to show only objects in your application
> schema. Do not use the `__neki` schema for application objects.

The console accepts `\d+`, but it returns the same information as `\d`. Other
`psql` meta commands that are not listed below are not supported.

## Logical databases

After connecting to a branch, use the **Database** dropdown in the console
header to choose which logical database to connect to. The default database
name is `postgres`.

You can also switch databases from the console prompt with `\connect
database_name` or `\c database_name`, just like in `psql`. Run `\l` to list the
available databases on the branch.

Switching databases reconnects the console and clears the current output.

## Primary and replica connections

After connecting to a branch, use the **Server** dropdown in the console header
to choose which instance to connect to:

* **Primary** — Connect to the primary Postgres instance for read and write queries.
* **Replica** — Connect to a replica for read-only queries.

If a branch has no replicas, the console connects to the primary and the
**Replica** option is unavailable.

Switching between primary and replica reconnects the console and clears the
current output.

### Connection roles

The console creates a short-lived Postgres role for each connection. The
inherited permissions depend on the selected server and your organization or
database role.

Tables created during a web console session are reassigned to the `postgres`
role shortly after the session ends. Until reassignment completes, newly
created tables may temporarily appear owned by the console's short-lived role.

#### Development branches

All organization roles (member, analyst, administrator) have full read and
write access to development branch consoles on the primary. On a replica, the
console always uses a read-only role.

#### Production branches

Production branch console access also requires the [web console
setting](#enable-for-production-branches) to be enabled. Once enabled, access
depends on your role:

| Role | Console access | Primary permissions |
| :- | :- | :- |
| Organization or database **Administrator** | Read and write | `pg_read_all_data`, `pg_write_all_data`, `postgres` |
| Organization or database **Analyst** | Read-only | `pg_read_all_data` only |
| **Member** | No access | — |

On a **replica**, the console always uses a read-only role with
`pg_read_all_data`, regardless of your primary permissions.

## Supported console commands

| Command | Description |
| :- | :- |
| ?, \\? | Synonym for `help` |
| clear, reset | Clear the current input statement |
| help, \h | Display list of commands |
| ; | Send SQL statement to server |
| \connect \[database], \c \[database] | Connect to a different logical database |
| \d \[name] | List relations, or show a relation's columns, types, nullability, and defaults |
| \dt \[pattern] | List tables and partitioned tables |
| \dv \[pattern] | List views and materialized views |
| \di \[pattern] | List indexes and their definitions |
| \ds \[pattern] | List sequences |
| \da \[pattern] | List aggregate functions |
| \db \[pattern] | List tablespaces |
| \dc \[pattern] | List casts |
| \dconfig \[pattern] | List configuration parameters with non-default values |
| \dD \[pattern] | List domains |
| \det \[pattern] | List foreign tables |
| \dn \[pattern] | List schemas |
| \do \[pattern] | List operators |
| \dO \[pattern] | List collations |
| \dp, \z \[pattern] | List access privileges |
| \dT \[pattern] | List data types |
| \du \[pattern] | List roles |
| \l \[pattern] | List databases |
| \df \[pattern] | List functions |
| \dx \[pattern] | List extensions |

Commands with uppercase letters, including `\dD`, `\dO`, and `\dT`, are case
sensitive.

## Keyboard shortcuts

| Shortcut | Action |
| :- | :- |
| <kbd>Up</kbd> and <kbd>Down</kbd> | Move through query history when the cursor is on the first or last line of the current input |
| <kbd>Command</kbd>+<kbd>K</kbd> on macOS or <kbd>Ctrl</kbd>+<kbd>K</kbd> elsewhere | Clear console output |
| <kbd>Command</kbd>+<kbd>Up</kbd> and <kbd>Command</kbd>+<kbd>Down</kbd> on macOS, or <kbd>Ctrl</kbd> with the arrow keys elsewhere | Move between previous result blocks |
| <kbd>Up</kbd> and <kbd>Down</kbd> while autocomplete is open | Select a suggestion |
| <kbd>Enter</kbd> or <kbd>Tab</kbd> while autocomplete is open | Apply the selected suggestion |
| <kbd>Escape</kbd> | Close the current autocomplete suggestions |

## Enable for production branches

By default, the web console is disabled for production branches to prevent
accidental data loss.

You can enable the web console for production branches on the **Settings**
page for the given database,
`app.planetscale.com/<org>/<database>/settings`.

Select the checkbox for **Allow web console access to production branches**,
then scroll down and select **Save database settings** to save your changes.

This enables the web console to run queries against production branches for
the given database.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
