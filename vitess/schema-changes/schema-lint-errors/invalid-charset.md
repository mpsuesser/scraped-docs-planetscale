---
url: https://planetscale.com/docs/vitess/schema-changes/schema-lint-errors/invalid-charset
title: "Invalid Charset"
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

# INVALID_CHARSET schema lint error

> Fix unsupported table or column character sets in a PlanetScale Vitess schema.

This page covers Vitess.

## What this error means

`INVALID_CHARSET` means a table or column uses a character set that PlanetScale does not allow for schema linting.

Common messages include:

```text theme={null}
table "users" has an invalid table charset utf16: only utf8, utf8mb4, and utf8mb3 charsets are supported.
table "users" has an invalid column charset utf16: only utf8, utf8mb4, and utf8mb3 charsets are supported.
```

PlanetScale supports `utf8mb4`, `utf8mb3`, `utf8`, `latin1`, and `ascii`. We recommend `utf8mb4` for new schemas.

## Why PlanetScale rejects it

Vitess must be able to parse, compare, and apply schemas consistently across branches and tablets. Unsupported charsets can make schema diffs and data movement unsafe or incompatible with the target MySQL configuration.

## How to fix it

Convert the table or column to a supported character set, preferably `utf8mb4`.

```sql theme={null}
ALTER TABLE users CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

For a single column override, update the column definition:

```sql theme={null}
ALTER TABLE users
  MODIFY display_name varchar(255)
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci
  NOT NULL;
```

If the table contains existing data, test the conversion on a development branch first and confirm your application handles the new collation rules.

## Related docs

* [MySQL compatibility](https://planetscale.com/docs/vitess/troubleshooting/mysql-compatibility.md)
* [Deploy requests](https://planetscale.com/docs/vitess/schema-changes/deploy-requests.md)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
