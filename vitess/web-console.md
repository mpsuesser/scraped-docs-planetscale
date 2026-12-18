---
url: https://planetscale.com/docs/vitess/web-console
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

> The PlanetScale web console is an interactive interface for running MySQL queries and DDL (Create, Alter, and Delete) against your PlanetScale database branches.

This page covers Vitess.

Postgres version: [Postgres](https://planetscale.com/docs/postgres/web-console.md)

## Get started

The PlanetScale web console can be used to query to any database branch; however, it is [disabled for production branches](https://planetscale.com/docs/vitess/web-console.md#enable-for-production-branches) by default to protect production data.

To access the web console, navigate to a database, and click on the "Console" tab in the page navigation. From here, you can select which branch you'd like to connect to by selecting it in the dropdown and clicking "Connect".

Once you have accessed the web console, you can run queries against your database branch, or apply DDL to branches without [safe migrations](https://planetscale.com/docs/vitess/schema-changes/safe-migrations.md) enabled.

The following are examples of MySQL statements you may find useful within the web console:

Use `SHOW TABLES;` to see a list of the tables in your database branch.

Use `DESCRIBE table_name;` to obtain information about a given table's structure.

Use `EXPLAIN` in front of `SELECT`, `DELETE`, `INSERT`, `REPLACE` and `UPDATES` statements to learn how the database is executing a query. This can be useful for optimizing slow queries.

## Primary and replica connections

After connecting to a branch, use the **Server** dropdown in the console header to choose which node to connect to:

* **Primary** — Connect to the primary node. Use this for read and write queries.
* **Replica** — Connect to a read replica. The console uses read-only credentials on replica connections.

If a branch has no replicas, the console connects to the primary and the **Replica** option is unavailable.

Switching between primary and replica reconnects the console and clears the current output.

## Supported console commands

| Command | Description |
| :- | :- |
| ?, \\? | Synonym for `help` |
| clear, \c | Clear the current input statement |
| help, \h | Display list of commands |
| ego, \G | Send command to server |
| go, \g | Send command to server |

## Enable for production branches

By default, the web console is disabled for production branches to prevent accidental data loss.

You can enable the web console for production branches on the "Settings" page for the given database,
`app.planetscale.com/<org>/<database>/settings`.

Select the checkbox for "Allow web console access to production branches", then scroll down and click the "Save database settings" button to save your changes.

This will enable the ability to use the web console to run queries against production branches for the given database.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
