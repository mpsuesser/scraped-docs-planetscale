---
url: https://planetscale.com/docs/vitess/schema-changes/schema-lint-errors/blob-in-unique-key
title: "Blob In Unique Key"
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

# BLOB_IN_UNIQUE_KEY schema lint error

> Fix primary keys that include BLOB or TEXT columns.

This page covers Vitess.

## What this error means

`BLOB_IN_UNIQUE_KEY` means a primary key includes a `BLOB` or `TEXT` column.

A common error message is:

```text theme={null}
table "documents" contains BLOB or TEXT column "body" in the primary key.
```

## Why PlanetScale rejects it

PlanetScale needs a stable and efficient unique row identity for online schema changes. `BLOB` and `TEXT` columns are not accepted for that row identity because they can be large and are typically indexed through prefixes rather than complete values.

## How to fix it

Use a surrogate primary key or a bounded column type that can be indexed fully.

Invalid:

```sql theme={null}
CREATE TABLE documents (
  body text NOT NULL,
  PRIMARY KEY (body(255))
);
```

Recommended:

```sql theme={null}
CREATE TABLE documents (
  id bigint unsigned NOT NULL,
  body text NOT NULL,
  PRIMARY KEY (id)
);
```

If the text value must be unique, consider adding a generated or application-managed hash column with a unique key after evaluating collision risk.

```sql theme={null}
CREATE TABLE documents (
  id bigint unsigned NOT NULL,
  body text NOT NULL,
  body_sha256 binary(32) NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY documents_body_sha256_idx (body_sha256)
);
```

## Related docs

* [Changing primary and unique keys](https://planetscale.com/docs/vitess/schema-changes/onlineddl-change-unique-keys.md)
* [MySQL compatibility](https://planetscale.com/docs/vitess/troubleshooting/mysql-compatibility.md)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
