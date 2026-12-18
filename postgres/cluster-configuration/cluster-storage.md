---
url: https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage
title: "Cluster Storage"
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

# Cluster storage configuration

> You can configure storage settings for network-attached storage PlanetScale Postgres clusters in the "**Storage**" tab on the Clusters page for your database.

This page covers Postgres.

> [!NOTE]
>
> For PlanetScale Postgres clusters launched on PlanetScale Metal instances, storage is scaled by directly scaling the cluster instance size. Storage autoscaling is not available for Metal clusters. To learn more see the documentation for [PlanetScale Metal](https://planetscale.com/docs/metal.md)

## Configuring storage settings

You must be a database or organization administrator to modify these settings. Adjusting these settings may incur additional charges. To learn more about pricing for storage, see [pricing](https://planetscale.com/docs/postgres/pricing.md).

**Step 1**

From the PlanetScale organization dashboard, select the desired database

**Step 2**

Navigate to the **Clusters** page from the menu on the left

**Step 3**

Choose the branch whose storage settings you'd like to configure in the "**Branch**" dropdown

**Step 4**

Select the **Storage** tab

**Step 5**

Configure your disk size and autoscaling settings

**Step 6**

Set your storage limit as needed

**Step 7**

Click "**Queue storage changes**"

**Step 8**

Once you're ready to apply the changes, click "**Apply changes**"

## Minimum disk size configuration

Configure the minimum disk size for your database cluster. This setting determines the initial storage capacity allocated to your database. The disk size is specified in GB and serves as the baseline storage allocation for your cluster.

You're billed for the allocated size, which can be larger after the disk grows via autoscaling. To shrink, lower the minimum, then queue and apply the change. See [Manually shrinking](https://planetscale.com/docs/postgres/cluster-configuration/disk-autoscaling.md#manually-shrinking).

> [!NOTE]
>
> The maximum disk size for network-attached storage is 65536 GB (64 TB).

## Enable autoscaling

> [!NOTE]
>
> PlanetScale storage autoscaling is only for network-attached storage database clusters. For [PlanetScale Metal](https://planetscale.com/docs/metal.md) based clusters you will need to increase the cluster instance size.

Disk autoscaling is enabled by default upon database creation. Disk autoscaling automatically increases storage when your database approaches a disk size utilization threshold, preventing storage-related outages without manual intervention. You can also manually shrink your disk.

Autoscaling can be configured by going to "Clusters" > "Storage" > and clicking the "Enable autoscaling" checkbox.

For more information, see the [Disk autoscaling documentation](https://planetscale.com/docs/postgres/cluster-configuration/disk-autoscaling.md).

## Storage limit

The storage limit sets the maximum amount of storage that can be allocated to your database cluster through autoscaling. This acts as a ceiling to prevent unlimited storage growth and helps control costs.

When autoscaling is enabled, your storage can grow from the minimum disk size up to the storage limit you specify. The storage limit should be set higher than your initial disk size to allow for growth while providing a reasonable upper bound for your storage costs.

> [!NOTE]
>
> The maximum disk size for network-attached storage is 65536 GB (64 TB).

## IOPS

Configure the maximum input/output operations per second for your database. This will be limited by your database cluster size and disk size.

### Storage volume type and IOPS

| Storage type | Default IOPS | Maximum IOPS |
| - | - | - |
| AWS gp3 | 3,000 | 80,000 (at 160 GB or larger disk size) |

> [!NOTE]
>
> The default of **3,000 IOPS** is included with all AWS gp3 network-attached storage clusters at no additional cost. You are only charged for IOPS above this baseline if you manually increase the IOPS setting.

> [!NOTE]
>
> On GCP Persistent Disk clusters, IOPS are not configured manually. Instead, IOPS scale automatically with your disk size at no additional cost.

## Bandwidth

The maximum amount of data that can be read or written to your database in a single second. This will be limited by your database cluster size and configured IOPS.

### Storage volume type and bandwidth

| Storage type | Default bandwidth | Maximum bandwidth |
| - | - | - |
| AWS gp3 | 125 MiB/s | 2,000 MiB/s (at 8,000 IOPS or higher) |

> [!NOTE]
>
> The default of **125 MiB/s** throughput is included with all AWS gp3 network-attached storage clusters at no additional cost. You are only charged for throughput above this baseline if you manually increase the bandwidth setting.

> [!NOTE]
>
> On GCP Persistent Disk clusters, bandwidth is not configured manually. Instead, throughput scales automatically with your disk size at no additional cost.

### AWS storage throughput limits

For databases created on AWS-based clusters the **maximum configurable throughput** your cluster can support is based on CPU architecture and cluster size.

| CPU Architecture | Cluster Size | Maximum Throughput (in MiB/s) |
| - | - | - |
| AWS x86-64 | PS-DEV, PS-10, PS-20, PS-40, PS-80, PS-160, PS-320, PS-640, PS-1280, PS-2560 | 2000 |
| AWS aarch64/ARM64 | PS-DEV, PS-10, PS-20, PS-40, PS-80, PS-160, PS-320, PS-640, PS-1280 | 593 |
| AWS aarch64/ARM64 | PS-2560 | 2000 |

## Monthly storage cost

Displays the estimated monthly cost for your current storage configuration. If you adjust your storage configuration the number shown represents the new monthly estimate for the configured values. Billing for storage changes begins once the storage change has completed.

## Tracking changes to storage settings

You can click on the "Changes" tab on the Clusters page to view a log of any changes made to your storage settings. The log will include the settings affected, the original and updated values, status, user that made the changes, start time, and end time.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
