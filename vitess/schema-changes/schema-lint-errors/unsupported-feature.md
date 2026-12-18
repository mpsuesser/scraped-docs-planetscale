---
url: https://planetscale.com/docs/vitess/schema-changes/schema-lint-errors/unsupported-feature
title: "Unsupported Feature"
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

# UNSUPPORTED_FEATURE schema lint error

> Resolve PlanetScale schema lint errors for unsupported MySQL or Vitess features.

This page covers Vitess.

## What this error means

`UNSUPPORTED_FEATURE` is used for schema features PlanetScale cannot safely apply through Vitess. The exact fix depends on the full error message and any context shown with it, such as the affected table, storage engine, or check constraint.

Known cases include:

* Non-InnoDB storage engines, such as `MyISAM`.
* Unsupported SQL features such as `JSON_TABLE`.
* Too many columns in one table.
* Too many tables or views in one schema.
* Check constraint names that are too long for older MySQL/Vitess rename behavior.
* Generic precondition failures that do not have a more specific lint code.

## Why PlanetScale rejects it

Deploy requests are applied by Vitess. Some MySQL features either are not supported by Vitess, cannot be represented safely in the online schema change flow, or exceed limits that protect branch creation and deploy reliability.

## How to fix it

Start with the exact error description.

If the error names a storage engine, use InnoDB:

```sql theme={null}
ALTER TABLE archived_orders ENGINE = InnoDB;
```

If the error mentions too many columns or too many tables/views, split the schema or reduce the object count before deploying.

If the error mentions a check constraint name, shorten the constraint name. For older MySQL versions, avoid long generated check names and avoid names with more than three characters after a `<table>_chk_` prefix.

```sql theme={null}
ALTER TABLE accounts
  ADD CONSTRAINT balance_chk CHECK (balance >= 0);
```

If the error mentions `JSON_TABLE`, rewrite the query or schema design to avoid relying on `JSON_TABLE` in PlanetScale Vitess.

## Related docs

* [MySQL compatibility](https://planetscale.com/docs/vitess/troubleshooting/mysql-compatibility.md)
* [PlanetScale system limits](https://planetscale.com/docs/vitess/troubleshooting/planetscale-system-limits.md)
* [Deploy requests](https://planetscale.com/docs/vitess/schema-changes/deploy-requests.md)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
