---
url: https://planetscale.com/docs/postgres/backups
title: "Backups"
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

# Back up and restore

> PlanetScale Postgres databases include comprehensive backup and restore capabilities to protect your data. The backup system provides both automated scheduled backups and manual on-demand backups, as well as [point-in-time recovery (PITR)](backups/point-in-time-recovery.md) support through Write-Ahead Log (WAL) archiving.

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/backups.md)

## Automatic scheduled backups

### Default backup schedule

All PlanetScale Postgres databases include automatic scheduled backups that run every 12 hours for production and development branches. Default backups are created automatically and don't require any setup. There are no additional charges for these backups. WAL logs are retained for the same period as your oldest backup.

Both backups and WAL files are stored in highly durable, available, and secure storage off of your cluster, in the same cloud provider and region as the cluster.

## Additional backups

> [!NOTE]
>
> Custom backup schedules and manually created on-demand backups can incur additional charges. See [Backup Pricing](#backup-pricing) for more information.

### Custom backup schedules

You can create additional custom backup schedules for more frequent backups or specific timing requirements. You must be an organization administrator or database administrator to create or modify a custom backup schedule.

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Backups** page from the menu on the left

**Step 3**

Click **Add new schedule**

**Step 4**

Configure your schedule:

* **Run every**: Configure the frequency of the backup schedule based on hours, days, weeks, months
* **Time**: Specify when the backup should start. Depending on frequency pick either the offset of the hour, the time of the day, the day of the week and time of that day, or which day of the week of the month, and the hour of that day
* **Retention**: How long to keep backups (hours, days, weeks, months, or years)
* **Name**: The name for your custom backup schedule. If left blank, an auto-generated name will be created.

**Step 5**

Click **Save schedule**

### Manual backups

You can create a one-off on-demand backup of your database branch:

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Backups** page from the menu on the left

**Step 3**

Click **Create new backup**

**Step 4**

Select a branch

**Step 5**

Enter a name

**Step 6**

Select if this backup is an [Emergency backup](#emergency-backups)

**Step 7**

Specify how long you want to keep the backup (hours, days, weeks, months, or years)

**Step 8**

Click **Create backup**

### Emergency backups

Emergency backups are available when you need an immediate backup regardless of database state or ongoing operations. Unlike regular backups, emergency backups do not rely on previous backups or previous WALs.

They also may use additional primary database resources during creation. They are only recommended when regular backups are failing due to WAL corruption or other issues.

> [!NOTE]
>
> Emergency backups may impact database performance and should only be used in critical situations where immediate backup is required.

## Viewing backups

### Backup List

All backups can be viewed on your Backups page.

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Backups** page from the menu on the left

**Step 3**

View all backups with details:

* Backup name
* Branch name
* Size
* Backed up (a timestamp will be displayed if backup has completed)

You can click into any backup to see the branch, expiration date, restore to a new branch, and to toggle preventing backup deletion.

## Restoring from Backups

### Creating a Restored Branch

Restore any backup to a new database branch:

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
* **IOPS** and **Throughput**: On AWS network-attached storage, set the disk performance for the new branch. Large restores are often limited by throughput, so raising it can speed up the restore. See [cluster storage](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md#iops) for limits and pricing.

**Step 6**

Click **Restore backup**

A new branch will be created based on this backup and will become visible under the **Branches** page. The IOPS and throughput settings stay on the restored branch, and you can change them later from its storage settings.

From the CLI, pass `--storage-iops` and `--storage-throughput` to [`pscale backup restore`](../cli/backup.md#restore-a-backup-to-a-new-branch). Through the API, pass `storage_iops` and `storage_throughput_mibs` in the `storage` object when you [create a branch](https://planetscale.com/docs/api/reference/create_branch.md) from a backup or a point in time.

### Point-in-time recovery

PlanetScale Postgres supports precise [point-in-time recovery (PITR)](https://planetscale.com/docs/postgres/backups/point-in-time-recovery.md) using Write-Ahead Log (WAL) files. This allows you to restore to any specific moment within your backup retention window, not just to backup snapshots.

**Key benefits:**

* Restore to any timestamp between your oldest backup and 5 minutes prior to the current time
* More precise than traditional backup-only restoration
* Essential for recovering from data corruption or accidental changes

**Restore time considerations:** The time required depends on your cluster size, data volume, and how far back you're restoring. Restoring to recent points (within default 12-hour backup intervals) is typically quick, while restoring to older points may require replaying multiple days of WAL files.

For detailed examples and step-by-step instructions, see the [Point-in-time recovery documentation](https://planetscale.com/docs/postgres/backups/point-in-time-recovery.md).

### Restored Branch Behavior

* Restored branches are independent database branches
* They include all data as of the restore point
* Restored branches are always created in the **same cloud region** as the source branch
* Database extensions are **not** restored - you'll need to reinstall any extensions
* Restored branches can be promoted to production or used for testing
* Backup expiration is automatically extended to ensure the restored branch can create new backups

### Roles on a restored branch

[User-defined roles](https://planetscale.com/docs/postgres/connecting/roles.md) created in PlanetScale are restored with the branch. They appear on the new branch's Roles page, and they keep ownership of the objects they owned in the backup.

Passwords are reset. Credentials from the source branch do not work on the restored branch. [Reset the role's password](https://planetscale.com/docs/postgres/connecting/roles.md#resetting-role-credentials) on the restored branch to get a new one.

Short-lived roles PlanetScale creates for schema recommendations and the web console are not kept. Objects they owned are reassigned to the default `postgres` role.

Roles created with `CREATE ROLE` inside Postgres are part of the restored data, but they still do not appear on the Roles page.

## Backup retention

The default, included backup schedule retains backups for 2 days. Default automatic backups cannot be manually deleted from the dashboard, CLI, or API, including by organization administrators; however, deleting a branch or database removes access to its backups. For more details on database deletion configuration, see [deletion protection](https://planetscale.com/docs/security/deletion-protection.md) and [requiring multiple administrators for deletion](https://planetscale.com/docs/security/multiple-admins-required-for-deletion.md). You can set a custom retention period for custom backup schedules and manual one-off backups.

Additionally, you can choose to protect any individual backup from deletion. Click on the backup you'd like to protect, and click the "**Prevent backup deletion**" toggle. A protected backup retains both the base backup and the Write-Ahead Log (WAL) files needed for [point-in-time recovery](https://planetscale.com/docs/postgres/backups/point-in-time-recovery.md). Keep in mind that custom backups and included backups that are retained beyond the default retention policy will incur additional charges.

## Backup pricing

PlanetScale Postgres includes backup storage with every database branch. Each branch receives backup storage equal to **twice the allocated disk size**. For example, a database with 50 GB of storage includes 100 GB of backup storage.

To learn more about how backup storage is measured and pricing for additional storage, see [pricing](https://planetscale.com/docs/postgres/pricing.md).

### Monitor your usage

Track your backup storage usage and costs on the **Backups** page in your database dashboard. The page shows a breakdown of storage usage and any overage charges per branch, helping you optimize retention policies if needed.

If you need additional assistance, [contact](https://planetscale.com/contact?initial=support) the PlanetScale support team.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
