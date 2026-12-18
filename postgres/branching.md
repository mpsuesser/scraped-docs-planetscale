---
url: https://planetscale.com/docs/postgres/branching
title: "Branching"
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

# Branching

> Branches on PlanetScale Postgres are isolated database deployments that provide you with separate environments for development and testing, as well as restoring from backups.

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/schema-changes/branching.md)

When your PostgreSQL database is first initialized, a single production branch is created called `main` which acts as the default branch. You can then create development branches that you can use for development before shipping schema changes to production.

Branches are completely isolated databases. Changes made in one branch, whether to the schema or the data, do not affect any other branches for a given database. There is no data replication between branches, so writing data into one will not replicate to another.

> [!NOTE]
>
> New branches incur additional charges. The cost depends on the selected resources for the branch. The monthly price for the new branch will be shown during branch creation. See [pricing](https://planetscale.com/docs/postgres/pricing.md) for more information.

> [!WARNING]
>
> **A branch's region is set at creation.** To serve traffic from a different region, you can migrate to a new branch. See [Changing regions](#changing-regions) for the steps.

## Development and production branches

PlanetScale Postgres provides two types of database branches:

* **Development branches** — Development branches are for experimentation, testing new schemas, and limited exploration of your data. A new development branch starts on `PS-DEV`. It can later use a larger cluster size and still keep development permissions.

* **Production branches** — Production branches are intended for production traffic. They can run as a [single node](https://planetscale.com/docs/postgres/cluster-configuration/single-node.md) or with replicas. A production branch can be the [default branch](#set-as-default-branch) and has a weekly maintenance window.

New branches created from the **Branches** page start as development branches on `PS-DEV`. [Promote the branch](https://planetscale.com/docs/postgres/promote-branch.md) when it should serve production traffic. Only production branches can be set as the default branch.

Each database allows `100` development branches by default. Change the limit on the database [Settings](https://planetscale.com/docs/postgres/settings.md#development-branch-limit) page. The limit can be any number from 1 to 5,000. When a database is at its limit, delete development branches you no longer need, or raise the limit, before creating another one. For a limit above 5,000, [contact support](https://planetscale.com/contact).

## Create a branch

There are two ways to create a new Postgres branch: from the Branches page (no schema or data included) or by restoring from a backup (schema and data included).

Each branch is its own isolated database and uses its own storage separate from production. You will be charged for the storage consumed by all production and development branches.

We do not recommend using production data for development environments.

### From the Branches page

This method does not include schema or data.

Branches created via this method will always initialize as a single node `PS-DEV` database, which does not have any replicas and begins at \$5/month, depending on the region. After initialization, you have the option to upsize the branch or add replicas from the "Clusters" page in the dashboard.

**Step 1**

Click **Branches**

**Step 2**

Click **New branch**

**Step 3**

Give the branch a name

**Step 4**

Choose the base branch. This currently does not copy the schema.

**Step 5**

Select a region. See [Changing regions](#changing-regions) to migrate to a different region later.

**Step 6**

Click **Create branch**

> [!NOTE]
>
> If [Restrict branch regions](https://planetscale.com/docs/postgres/settings.md#restrict-branch-regions) is enabled in database settings, new branches can only be created in the same region as the default branch.

### From a backup

This method includes both the schema and the data for the selected backup.

The cluster size, and therefore cost, is inherited from your main parent branch.

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Backups** page from the menu on the left

**Step 3**

Select the backup you wish to restore from

**Step 4**

Click **Restore to new branch**

**Step 5**

Configure the restored branch:

* **Branch name**: Name for the new branch
* **Cluster size**: Choose the desired size of the new cluster

**Step 6**

Click **Restore backup**

A new branch will be created based on this backup and will become visible under the **Branches** page.

## Changing regions

A branch stays in the region you select at creation, so switching regions means migrating to a new branch. The process is straightforward — create a branch in the target region, bring your schema and data over, and promote it when ready.

**Step 1**

Create a new empty branch from the **Branches** page and select the desired region.

**Step 2**

Apply your schema to the new branch using standard PostgreSQL DDL.

**Step 3**

Copy data from the existing branch using a tool such as `pg_dump`/`pg_restore` or [pgcopydb](https://planetscale.com/docs/postgres/imports/postgres-migrate-pgcopydb.md).

**Step 4**

[Promote the branch](https://planetscale.com/docs/postgres/promote-branch.md) and choose a production cluster size and replica count.

**Step 5**

[Set it as the default branch](#set-as-default-branch) if needed, and update your application connection strings to point at the new branch.

**Keep in mind:**

* There is no data replication between branches, so schema and data need to be copied manually as described above.
* Branches created [from a backup](#from-a-backup) inherit the region of the source branch, so backups alone won't get you into a new region — use the migration steps instead.
* To run production in a new region, you'll need to promote the new branch to default. See [Set as default branch](#set-as-default-branch).

## View all branches

To view all branches for your PostgreSQL database:

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Click on the **Branches** drop down

**Step 3**

You'll see a list of all branches with their type (development/production)

**Step 4**

You can select a branch by its name to see its **Dashboard**

Similarly you can navigate directly to the Branches page to see all branches:

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Branches** page from the menu on the left

## Connect to a branch

Each branch has its own connection details. To connect to a specific branch:

**Step 1**

Navigate to the desired branch following either of the paths shown above

**Step 2**

Click the **Connect** button

**Step 3**

If you haven't already, follow the instructions to **Create the default role**

**Step 4**

Choose your preferred connection method ([direct or PgBouncer](https://planetscale.com/docs/postgres/connecting.md))

**Step 5**

Copy the connection string or credentials

**Step 6**

You should create new roles for specific use-cases and tailor their permissions appropriately for them

**Step 7**

In your application, use the specific role(s) and the preferred connection method.

For detailed connection instructions, see the [PostgreSQL connection documentation](https://planetscale.com/docs/postgres/connecting.md).

## Rename a branch

To rename a branch:

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Branches** page from the menu on the left

**Step 3**

Click on the three dots ("...") next to the branch you want to rename

**Step 4**

Select **Rename branch**

**Step 5**

Enter the new branch name

**Step 6**

Click **Save changes**

Renaming a branch does not affect that branch's credentials. You do not need to regenerate credentials if you rename a branch.

## Set as default branch

The default branch serves as the source branch when creating new development branches.

Only production branches can be the default branch. New branches created from the **Branches** page start as development branches. [Promote the branch](https://planetscale.com/docs/postgres/promote-branch.md) before setting it as the default.

To change the default branch:

### From the Branches page

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Go to the **Branches** tab in your database dashboard

**Step 3**

Click on the three dots ("...") next to the branch you want to set as default

**Step 4**

Click **Set as default branch**

### From the Settings page

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Settings** page from the menu on the left

**Step 3**

Select the branch from the **Default branch** dropdown you want to be the default branch

**Step 4**

Scroll down and click **Save database settings**

If you change the default branch and intend for it to power your production application, you may need to update your application credentials to reference the new default branch.

## Delete a branch

You can delete a branch that you no longer need:

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Go to the **Branches** tab in your database dashboard

**Step 3**

Click on the three dots ("...") next to the branch you want to delete

**Step 4**

Select **Delete**

**Step 5**

Confirm the deletion

**Important notes:**

* You cannot delete the default branch. You must first set another branch as the default branch.
* You cannot set development branches as the default branch.
* Only [Organization Administrators and Database Administrators](https://planetscale.com/docs/security/access-control.md) have permission to delete production branches. Database Members can delete non-production branches.
* Development branches are billed only for the time they are used, so it's beneficial to delete them when no longer needed.

## Schema changes

Since PlanetScale Postgres branches don't use [deploy requests like in Vitess](https://planetscale.com/docs/vitess/schema-changes/deploy-requests.md), you make schema changes directly on each branch:

**Step 1**

Connect to your development branch

**Step 2**

Make your schema changes using standard PostgreSQL DDL commands

**Step 3**

Test your changes in the development environment

**Step 4**

When ready, manually apply the same changes to your production branch

There's currently no automated way to merge schema changes between PlanetScale Postgres branches. You must manually copy your changes from development to production branches.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
