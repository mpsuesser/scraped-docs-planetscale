---
url: https://planetscale.com/docs/postgres/extensions/auto_explain
title: "Auto_explain"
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

# Extensions: auto_explain

> auto_explain logs execution plans for slow statements automatically to help troubleshoot query performance.

This page covers Postgres.

## Dashboard Configuration

This extension requires activation via the PlanetScale dashboard before it can be used. It is loaded through `session_preload_libraries` and does not require a database restart.

To enable auto\_explain:

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Clusters** page from the menu on the left

**Step 3**

Choose the branch whose extensions you'd like to configure in the "**Branch**" dropdown

**Step 4**

Select the **Extensions** tab

**Step 5**

Enable auto\_explain and configure its parameters

**Step 6**

Click **Queue extension changes** to apply the configuration

**Step 7**

Once you're ready to apply the changes, click "**Apply changes**"

## Parameters

### auto\_explain.log\_min\_duration

* **Type**: Integer (milliseconds)
* **Default**: `-1`
* **Description**: Minimum statement duration to log a plan for. Set to `-1` to disable logging by duration.

### auto\_explain.log\_analyze

* **Type**: Boolean
* **Default**: `false`
* **Description**: Uses `EXPLAIN ANALYZE` for logged plans to include actual execution statistics.

### auto\_explain.log\_buffers

* **Type**: Boolean
* **Default**: `false`
* **Description**: Includes buffer usage statistics in logged plans.

### auto\_explain.log\_wal

* **Type**: Boolean
* **Default**: `false`
* **Description**: Includes WAL usage statistics in logged plans.

### auto\_explain.log\_timing

* **Type**: Boolean
* **Default**: `true`
* **Description**: Includes per-node timing information in logged plans.

### auto\_explain.log\_triggers

* **Type**: Boolean
* **Default**: `false`
* **Description**: Includes trigger execution statistics in logged plans.

### auto\_explain.log\_verbose

* **Type**: Boolean
* **Default**: `false`
* **Description**: Uses `EXPLAIN VERBOSE` output for logged plans.

### auto\_explain.log\_format

* **Type**: Select
* **Options**: text, xml, json, yaml
* **Default**: `text`
* **Description**: Output format used when logging plans.

### auto\_explain.log\_level

* **Type**: Select
* **Default**: `log`
* **Description**: Log severity used when writing query plans.

### auto\_explain.log\_nested\_statements

* **Type**: Boolean
* **Default**: `false`
* **Description**: Logs plans for nested statements that run inside functions.

### auto\_explain.sample\_rate

* **Type**: Decimal
* **Default**: `1`
* **Minimum**: `0`
* **Maximum**: `1`
* **Description**: Fraction of statements that are sampled for plan logging.

## Usage

`auto_explain` is not installed with `CREATE EXTENSION`. After enabling it in the dashboard, sessions load it through `session_preload_libraries`.

You can verify and tune settings in SQL:

```sql theme={null}
SHOW session_preload_libraries;

SET auto_explain.log_min_duration = '250ms';
SET auto_explain.sample_rate = 0.25;
```

Logged plans appear in your cluster logs when statements match the configured thresholds.

## External Documentation

For more detail about `auto_explain` behavior and parameter semantics, see the [official PostgreSQL documentation](https://www.postgresql.org/docs/current/auto-explain.html).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
