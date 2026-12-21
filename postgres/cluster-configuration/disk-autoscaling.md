---
url: https://planetscale.com/docs/postgres/cluster-configuration/disk-autoscaling
title: "Disk Autoscaling"
description: ""
access_date: 2026-12-21T16:19:11.383Z
current_date: 2026-12-21T16:19:11.383Z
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

# Disk autoscaling

> Disk autoscaling automatically increases storage when your database approaches a disk size utilization threshold, preventing storage-related outages without manual intervention. You can also manually shrink your disk allocation.

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/cluster-configuration/disk-autoscaling.md)

> [!NOTE]
>
> PlanetScale storage autoscaling is only for network-attached storage database clusters. For [PlanetScale
> Metal](https://planetscale.com/docs/metal.md) clusters, you need to increase the cluster instance size to increase storage space.

Cloud providers like AWS and GCP limit how frequently network-attached disks can be resized.
In both cases, there is a multi-hour cooldown period between resizing operations. These volumes also typically do not support shrinking. PlanetScale disk autoscaling grows disks past those limits. To shrink, we copy your data onto a new, smaller disk and replace the old one.

**Disk autoscaling is enabled by default upon database creation.**

We provide two growth modes:

* **In-place growth mode** — This is the default scaling mode that expands storage capacity by resizing existing volumes directly, without requiring failovers or connection disruption. This method leverages the native volume-resize capability of AWS EBS and GCP Persistent Disk.
* **Surge growth mode** — Surge growth creates new volumes with larger capacity and orchestrates failover to the new storage, circumventing AWS EBS and GCP Persistent Disk [resize limitations](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ModifyVolume.html).

You shrink a disk yourself from the Storage tab. A shrink copies your data onto a new, smaller disk and restarts the database, because AWS and GCP volumes can't shrink in place. See [Manually shrinking](#manually-shrinking).

Autoscaling will grow the cluster's storage without requiring you to make any configuration changes. The new additional space will become available as soon as the scaling action has completed. Disks are never shrunk automatically. After usage drops, use [Manually shrinking](#manually-shrinking) to shrink the disk.

> [!NOTE]
>
> You're billed for the allocated disk, not how much data you have.

## Autoscaling thresholds and behaviors

When enabled, disk growth kicks in when your disk utilization reaches the following thresholds. Shrink is never automatic. A shrink is only suggested in the dashboard when utilization falls below the thresholds below.

### Grow thresholds

Automatic disk growth, whether in-place or surge, activates when disk utilization reaches these thresholds:

* **75%** for disks smaller than 4 TB
* **90%** for disks larger than or equal to 4 TB

### Suggested shrink thresholds

A disk shrink will be suggested in the "Clusters" configuration storage tab when disk utilization falls below these thresholds:

* **12.5%** for disks smaller than 1 TB
* **15%** for disks between 1 TB and 2 TB
* **25%** for disks larger than 2 TB

For example, if you have a 200 GB disk allocation and are only using 20 GB, we will suggest the disk can be shrunk because it's below the existing 12.5% threshold.

### Key disk autoscaling behavior:

* Cluster storage can only scale once in a multi-hour period
* Cluster storage scales proportionally based on current size
  * Smaller disks receive larger percentage increases, while larger disks receive smaller percentage increases
* Disks smaller than 4 TB grow by at least 50% when autoscaling occurs
  * Disks between 1 TB and 4 TB grow to 1.5x their current size, and smaller disks grow by more, up to 4x
* Disks 4 TB and larger grow in fixed 1 TB increments
* A disk is never shrunk automatically and disk shrinking must be initiated manually
* If you need to scale cluster storage by more than 200% within 24 hours, manually scale disk size ahead of time
* Autoscaling will not scale past your configured [**Storage limits**](#storage-limits)

## Surge growth mode

Our surge growth creates new volumes with larger capacity and orchestrates failover to the new storage, circumventing any resize rate limits.

When our disk autoscaler is able to spread out disk scale-up sufficiently, no downtime is required to scale the disks. When data growth is rapid, the autoscaler may need to complete a **surge resize** to support the writes.
In this case, PlanetScale creates brand new, larger network-attached storage volumes to replace the old ones. Surge growth causes a brief failover event that severs existing database connections. Applications must handle connection recovery.

If the surge autoscaler is able to complete the resize before your disk fills, downtime will be minimal for growing the disk (seconds).
If your disk fills before the new disks are ready, you will experience a longer period of downtime.

We make every effort to keep your network-attached storage disk from filling, but it's important for the database administrators to pay close attention to storage and take manual intervention when necessary.

## Manually shrinking

**Step 1**

Open the database, go to **Clusters**, pick the branch, and open the **Storage** tab

**Step 2**

Lower **Minimum disk size** to the size you want

**Step 3**

Click **Queue storage changes**

**Step 4**

Click **Apply changes**

A shrink copies your data onto a new, smaller disk and replaces the old one. Neither AWS EBS nor GCP Persistent Disk can shrink a volume in place.

The replacement restarts the database. Existing connections drop, and applications must reconnect.

## Enable or disable disk autoscaling

Disk autoscaling is enabled by default upon database creation. Turn it on or off from "Clusters" > "Storage" with the "Enable autoscaling" checkbox.

## Storage limits

The storage limit sets the maximum amount of storage that can be allocated to your database cluster through autoscaling. This acts as a ceiling to prevent unlimited storage growth and helps control costs.

When autoscaling is enabled, your storage can grow from the minimum disk size up to the storage limit you specify. The storage limit should be set higher than your initial disk size to allow for growth while providing a reasonable upper bound for your storage costs.

> [!NOTE]
>
> The maximum disk size for network-attached storage is 65536 GB (64 TB).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
