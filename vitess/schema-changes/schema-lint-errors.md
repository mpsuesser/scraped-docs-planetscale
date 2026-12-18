---
url: https://planetscale.com/docs/vitess/schema-changes/schema-lint-errors
title: "Schema Lint Errors"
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

# Schema lint errors

> Schema lint errors explain why a PlanetScale Vitess schema change, deploy request, or import cannot be safely applied.

This page covers Vitess.

## Overview

PlanetScale validates MySQL schema, Vitess VSchema, and routing rule changes before applying them to a production branch. These checks protect deploy requests and imports from changes that Vitess cannot apply safely or that would make data inaccessible after a merge.

When a check fails, PlanetScale returns a schema lint error with an error code, a description, and context such as the keyspace, table, column, VSchema JSON path, or vindex name. Use the error-specific pages below with the exact error description shown in the dashboard or API response.

## Error reference

* [`UNSPECIFIED`](schema-lint-errors/unspecified.md)
* [`NO_UNIQUE_KEY`](schema-lint-errors/no-unique-key.md)
* [`FOREIGN_KEYS_DISALLOWED`](schema-lint-errors/foreign-keys-disallowed.md)
* [`INVALID_CHARSET`](schema-lint-errors/invalid-charset.md)
* [`UNSUPPORTED_FEATURE`](schema-lint-errors/unsupported-feature.md)
* [`UNSUPPORTED_SHARDED_FEATURE`](schema-lint-errors/unsupported-sharded-feature.md)
* [`INVALID_VSCHEMA`](schema-lint-errors/invalid-vschema.md)
* [`DUPLICATE_ENUM_VALUE`](schema-lint-errors/duplicate-enum-value.md)
* [`UNSUPPORTED_PARTITIONING_FEATURE`](schema-lint-errors/unsupported-partitioning-feature.md)
* [`INVALID_TABLE_REFERENCED_IN_VIEW`](schema-lint-errors/invalid-table-referenced-in-view.md)
* [`INVALID_COLUMN_REFERENCED_IN_VIEW`](schema-lint-errors/invalid-column-referenced-in-view.md)
* [`BLOB_IN_UNIQUE_KEY`](schema-lint-errors/blob-in-unique-key.md)
* [`PARTIAL_KEY_IN_UNIQUE_KEY`](schema-lint-errors/partial-key-in-unique-key.md)
* [`FOREIGN_KEYS_CIRCULAR_DEPENDENCY`](schema-lint-errors/foreign-keys-circular-dependency.md)
* [`FOREIGN_KEYS_NONEXISTENT_TABLE`](schema-lint-errors/foreign-keys-nonexistent-table.md)
* [`FOREIGN_KEYS_REFERENCED_VIEW`](schema-lint-errors/foreign-keys-referenced-view.md)
* [`FOREIGN_KEYS_UNRESOLVED`](schema-lint-errors/foreign-keys-unresolved.md)
* [`INVALID_ROUTING_RULES`](schema-lint-errors/invalid-routing-rules.md)

## General troubleshooting flow

1. Read the error description first. It usually names the specific table, column, vindex, JSON path, or routing rule that failed validation.
2. Fix the schema or VSchema on a development branch.
3. If the fix depends on another object, such as a referenced table or a sequence table, deploy that dependency first.
4. Create a new deploy request after the branch schema is valid.

For broader context, see [deploy requests](https://planetscale.com/docs/vitess/schema-changes/deploy-requests.md), [safe migrations](https://planetscale.com/docs/vitess/schema-changes/safe-migrations.md), [VSchema](https://planetscale.com/docs/vitess/sharding/vschema.md), and [Vindexes](https://planetscale.com/docs/vitess/sharding/vindexes.md).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
