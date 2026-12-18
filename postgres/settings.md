---
url: https://planetscale.com/docs/postgres/settings
title: "Settings"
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

# Settings

> The Settings page allows you to configure general settings and options for your PlanetScale Postgres database.

This page covers Postgres.

To access the settings:

**Step 1**

From the PlanetScale organization dashboard, select your database

**Step 2**

Navigate to **Settings** on the left sidebar menu

## General Settings

### Database Name

The database name field displays your current database name. **This name cannot be changed** because it's used to connect to the database. Changing the name would break existing connections and applications.

### Default Branch

The default branch dropdown allows you to select which branch serves as the default for your database. This branch will be used as the source when creating new development branches.

Only production branches can be set as the default. New branches created from the **Branches** page start as development branches. [Promote the branch](https://planetscale.com/docs/postgres/promote-branch.md) before it can be the default.

> [!NOTE]
>
> A branch's region cannot be changed after creation. To run production in a different region, create a new branch in the desired region, migrate your schema and data into it, and then set it as the default branch. See [Changing regions](https://planetscale.com/docs/postgres/branching.md#changing-regions) for the full procedure.

To change the default branch:

**Step 1**

Click the **Default branch** dropdown

**Step 2**

Select the desired branch from the list

**Step 3**

Click **Save database settings** at the bottom of the page

### Restrict Branch Regions

The "Restrict branch regions" option allows you to limit where new branches can be created geographically. When enabled, new branches can only be created in the same region as the default branch.

This setting controls where **new** branches can be created. It does not move existing branches, and it cannot change the region of the default branch or any other existing branch — branch regions are fixed at creation. See [Changing regions](https://planetscale.com/docs/postgres/branching.md#changing-regions) for more information.

To enable region restrictions:

**Step 1**

Check the **Restrict branch regions** checkbox

**Step 2**

Click **Save database settings** to apply the change

This setting is useful for:

* Compliance requirements that mandate data residency
* Cost optimization by keeping resources in a specific region
* Reducing latency by keeping all branches in the same geographic area

### Development branch limit

The development branch limit controls how many development branches the database can have at the same time. The default is 100. Set any number from 1 to 5,000.

To change the limit:

**Step 1**

Enter a number in **Development branch limit**

**Step 2**

Click **Save database settings**

When the database is at its limit, delete development branches you no longer need, or raise the limit, before creating another one. For a limit above 5,000, [contact support](https://planetscale.com/contact).

### Save Settings

After making any changes to the general settings, click the **Save database settings** button to apply your changes.

## Delete Database

The settings page also provides the option to permanently delete your database. This action is irreversible and will:

* Delete the entire database and all of its branches
* Remove all data and backups permanently
* Disconnect any applications currently connected to the database
* Include usage charges in your final invoice through the deletion date

> [!WARNING]
>
> Database deletion cannot be undone. Make sure you have proper backups and that no critical applications depend on this database before proceeding.

To delete a database:

**Step 1**

Scroll to the bottom of the Settings page

**Step 2**

Click the red **Delete database** button

**Step 3**

Enter the database name

**Step 4**

Click **Delete database** to confirm

Only Organization Administrators and Database Administrators have permission to delete databases. See the [Access Control documentation](https://planetscale.com/docs/security/access-control.md) for more information about user permissions.

To add a confirmation step before anyone can delete the database, enable [deletion protection](https://planetscale.com/docs/security/deletion-protection.md). To require two administrators to approve the delete, see [Require multiple administrators for deletion](https://planetscale.com/docs/security/multiple-admins-required-for-deletion.md).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
