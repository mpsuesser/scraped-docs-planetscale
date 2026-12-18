---
url: https://planetscale.com/docs/security/multiple-admins-required-for-deletion
title: "Multiple Admins Required For Deletion"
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

# Require multiple administrators for deletion

> Require two administrators to approve database deletion

Available for Vitess, Neki, and Postgres.

When `multiple_admins_required_for_deletion` is enabled, two different [Organization Administrators](https://planetscale.com/docs/security/access-control.md#organization-administrator) or [Database Administrators](https://planetscale.com/docs/security/access-control.md#database-administrator) must request deletion before the database can be deleted. The first request records intent. The second request, from a different administrator, completes the delete.

Database administrators can turn it on for one database from the database's **Settings** page with **Require two admins to delete this database**, with the [Update database settings](https://planetscale.com/docs/api/reference/update_database_settings.md) API, or with the CLI:

```bash theme={null}
pscale database update <DATABASE_NAME> --multiple-admins-required-for-deletion
```

Organization administrators can turn it on for every database in the organization, including databases created later, from the organization's **Settings** page with **Require two admins to delete databases**, with the [Update an organization](https://planetscale.com/docs/api/reference/update_organization.md) API (`multiple_admins_required_for_database_deletion`), or with the CLI:

```bash theme={null}
pscale org update --org <ORGANIZATION_NAME> --multiple-admins-required-for-database-deletion
```

While the organization setting is on, each database's own setting is on and can't be changed.

Your organization must have at least two administrators so a second administrator can approve the delete.

## What this setting covers

With the setting on, two administrators must approve:

* Database deletion, including all branches, data, and backups
* [Keyspace](https://planetscale.com/docs/vitess/sharding.md) deletion on Vitess databases

If a database also has [deletion protection](https://planetscale.com/docs/security/deletion-protection.md) enabled, disable that protection before administrators can request deletion.

## Request deletion

**Step 1**

From the PlanetScale organization dashboard, select the database

**Step 2**

Open **Settings**

**Step 3**

Click **Delete database** and confirm the database name

The dashboard shows **Deleting this database requires two administrators** and lists outstanding requests. After you submit a request, you can cancel your own request from that same settings section. A second administrator must then request deletion for the delete to proceed.

The same two-administrator flow appears when deleting a Vitess keyspace.

## Check whether it is enabled

The [Get a database](https://planetscale.com/docs/api/reference/get_database.md) API response includes `multiple_admins_required_for_deletion`, which is true when either the database or its organization requires two administrators.

The [Get an organization](https://planetscale.com/docs/api/reference/get_organization.md) API response includes `multiple_admins_required_for_database_deletion`.

Terraform database data sources expose the database attribute.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
