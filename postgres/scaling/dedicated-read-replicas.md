---
url: https://planetscale.com/docs/postgres/scaling/dedicated-read-replicas
title: "Dedicated Read Replicas"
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

# Dedicated read replicas

> Independently sized dedicated read replicas for scaling Postgres reads across locations.

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/scaling/read-only-regions.md)

## Overview

Dedicated read replicas maintain continuously updated copies of a production branch in locations you select. Use them to serve read traffic closer to your applications and users or to isolate read-heavy workloads from the primary cluster.

A dedicated read replica differs from the [replicas in your primary cluster](https://planetscale.com/docs/postgres/scaling/replicas.md):

* Primary-cluster replicas provide high availability and read capacity within the primary location.
* Dedicated read replicas are Postgres nodes distinct from the primary cluster and provide independently sized read capacity in a location you select.

Each dedicated read replica has a unique name and contains one or more read-only instances. Configure its location, cluster size, replica count, storage, and supported Postgres parameters independently of the primary cluster. You can create multiple dedicated read replicas in the same location.

Dedicated read replicas can be created in the same cloud region as the primary or in different regions from the same cloud provider. For example, you cannot have your primary in an AWS region and a dedicated read replica in a GCP region.

Database administrators and organization administrators can create and manage dedicated read replicas.

> [!WARNING]
>
> PlanetScale asynchronously replicates changes to dedicated read replicas. Applications that query them must tolerate [replication lag and temporarily stale results](https://planetscale.com/docs/postgres/scaling/replicas.md#data-consistency-and-replication-lag).

## Create a dedicated read replica

**Step 1**

In the [PlanetScale dashboard](https://app.planetscale.com), select your database and production branch.

**Step 2**

Select **Clusters** in the left navigation, then select the **Dedicated read replicas** tab.

**Step 3**

Select **Add a dedicated read replica**.

**Step 4**

Enter a unique name, then choose the location, number of replicas, cluster size, and storage settings. The dashboard shows the estimated monthly compute and storage cost.

**Step 5**

Select **Add dedicated read replica**. The dedicated read replica appears with a **Provisioning** status until it is ready.

## Change a dedicated read replica

Set the cluster size, replica count, storage, and supported Postgres parameters independently for each dedicated read replica.

**Step 1**

Open the production branch's **Clusters** page and select **Dedicated read replicas**.

**Step 2**

Change the **Replica size** or **Number of replicas** for the cluster.

**Step 3**

For network-attached storage, configure the minimum disk size, storage limit, autoscaling, IOPS, or throughput.

**Step 4**

To change a supported Postgres parameter, expand **Customize cluster parameters** and enter the new value.

**Step 5**

Select **Save replica changes**. Changes apply immediately.

The **Changes** tab shows the status and history of dedicated read replica changes.

Storage settings apply independently to each dedicated read replica. For storage controls and limits, see [Cluster storage configuration](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md).

Set parameter values on a dedicated read replica at or above the corresponding primary-cluster values. Changing a parameter restarts the dedicated read replica.

For PlanetScale Metal, a dedicated read replica size must have enough storage for the primary cluster's current disk usage and required headroom.

## Connect to a dedicated read replica

Managed roles and passwords work across the primary cluster and its dedicated read replicas. The host and username are different for each dedicated read replica. The dashboard displays the connection details at creation time.

**Step 1**

Open the production branch and select **Connect**.

**Step 2**

Create or select a role.

**Step 3**

Under **Connection target**, choose the named dedicated read replica that you want to connect to.

**Step 4**

Copy the connection string or individual connection values that the dashboard provides.

You can also select a read-only connection target from a role's details page under **Settings** > **Roles**.

> [!NOTE]
>
> The generated username ends in `|replica`, which distributes connections across the read-only instances in the selected cluster.

Dedicated read replicas reject `INSERT`, `UPDATE`, `DELETE`, and other write operations.

To retrieve connection details from the CLI, pass the dedicated read replica name to `pscale role get`:

```bash theme={null}
pscale role get <database> <branch> <role-id> --dedicated-read-replica <dedicated-read-replica-name>
```

## Monitor a dedicated read replica

Prometheus metrics for a dedicated read replica use `planetscale_database_branch_id` to identify the replica and `planetscale_upstream_database_branch_id` to identify its parent database branch. See the [Prometheus metrics reference](https://planetscale.com/docs/postgres/monitoring/prometheus-metrics-postgres.md).

## Detach a dedicated read replica

Detaching a dedicated read replica turns it into an independent, writable database branch. The new branch keeps the replica's name, data, cluster size, replica count, and storage settings. It stops replicating from its parent branch.

Detach a replica to split a workload onto its own branch or to keep a writable copy of your data in another location.

> [!WARNING]
>
> Detaching is irreversible. The new branch can't become a dedicated read replica again.

### Example: Move your database to another region

If you need to move your production branch to another region for operational reasons, use a dedicated read replica:

1. [Create a dedicated read replica](#create-a-dedicated-read-replica) in the new region. It stays in sync with your production branch.
2. Prepare [logical replication](https://planetscale.com/docs/postgres/integrations/logical-cdc.md) on your production branch. Do this before you detach so that no writes are missed.
3. When the replica has caught up, [detach the replica](#detach-a-replica). It becomes a writable branch in the new region.
4. Start logical replication from your production branch to the new branch. Writes made after you detach now reach the new branch.
5. Stop writes on your production branch. When the new branch has caught up, move your application's writes to it.

The new region must use the same cloud provider as your current production branch.

### Before you detach

* **Check replication lag.** Replication is asynchronous, and detaching doesn't wait for the replica to catch up. Writes on the parent branch that the replica hasn't replayed yet aren't on the new branch. To keep every write, pause writes on the parent branch, then confirm that the replica has caught up.
* **Finish pending changes.** You can't detach a replica while it isn't ready, while one of its changes is still in progress, while a major Postgres version upgrade is in progress, or while a PgBouncer attached to it is resizing.

### Detach a replica

**Step 1**

Open the production branch's **Clusters** page and select **Dedicated read replicas**.

**Step 2**

Open the actions menu for the replica and select **Detach replica**.

**Step 3**

Review the confirmation, then select **Detach replica**.

To detach a replica from the CLI:

```bash theme={null}
pscale dedicated-read-replica detach <database> <branch> <dedicated-read-replica-name>
```

Type `<database>/<branch>/<dedicated-read-replica-name>` to confirm, or pass `--force` to skip the prompt.

The new branch appears in your database's branch list and shows as not ready while PlanetScale finishes setting it up. This usually takes a few minutes. Connections to the new branch can drop once during this time.

### After you detach

* **Roles and passwords:** The new branch gets a copy of the parent branch's roles. Existing passwords keep working. Get the new connection details from the new branch's **Connect** page.
* **Dedicated PgBouncers:** A PgBouncer attached to the replica moves to the new branch and connects to its primary.
* **Separate data:** Writes on the parent branch don't reach the new branch, and writes on the new branch don't reach the parent branch.

### Backups after detaching

PlanetScale starts a backup of the new branch as soon as it's ready. The new branch doesn't share the parent branch's backups, so it has no backups until that first backup finishes. Until then, you can't:

* Restore the new branch from a backup or to a point in time.
* Create a dedicated read replica for the new branch.

The time the first backup takes depends on the size of your data. After it finishes, the new branch follows its normal backup schedule.

## Manage dedicated read replicas with the API

The [PlanetScale API](https://planetscale.com/docs/api/reference/getting-started-with-planetscale-api.md) supports dedicated read replica management:

* [List dedicated read replicas](https://planetscale.com/docs/api/reference/list_dedicated_read_replicas.md)
* [Create a dedicated read replica](https://planetscale.com/docs/api/reference/create_dedicated_read_replica.md)
* [Get a dedicated read replica](https://planetscale.com/docs/api/reference/get_dedicated_read_replica.md)
* [Update a dedicated read replica](https://planetscale.com/docs/api/reference/update_dedicated_read_replica.md)
* [Delete a dedicated read replica](https://planetscale.com/docs/api/reference/delete_dedicated_read_replica.md)
* [Detach a dedicated read replica](https://planetscale.com/docs/api/reference/detach_dedicated_read_replica.md)
* [List dedicated read replica change requests](https://planetscale.com/docs/api/reference/list_dedicated_read_replica_change_requests.md)

Creating a dedicated read replica requires a unique name and region slug. The API defaults to one instance and the primary cluster's size when you omit `replicas` and `cluster_size`.

Create and update requests accept a `storage` object containing `minimum_storage_bytes`, `maximum_storage_bytes`, `storage_autoscaling`, `storage_iops`, and `storage_throughput_mibs`.

Get, update, delete, and detach requests identify a dedicated read replica by name. To retrieve role connection details for a specific cluster, pass its name in the [`dedicated_read_replica` query parameter](../../api/reference/get_role.md).

## Delete a dedicated read replica

**Step 1**

Open the production branch's **Clusters** page and select **Dedicated read replicas**.

**Step 2**

Select **Delete replica cluster** for the cluster you want to remove.

**Step 3**

Confirm by selecting **Delete replica cluster**.

> [!WARNING]
>
> Deleting a dedicated read replica is irreversible and stops its connection endpoint.

## Pricing

The dashboard displays the estimated monthly compute and storage cost when you create or change a dedicated read replica. PlanetScale prorates charges when you create, delete, or resize clusters.

Compute charges consist of:

* The location's dedicated read replica rate for the first instance.
* The standard additional-replica rate for every instance after the first.

For network-attached storage, PlanetScale bills every instance in a dedicated read replica for its configured storage, IOPS, and throughput. PlanetScale Metal cluster prices include their local storage.

Cross-region replication traffic for Postgres dedicated read replicas is billed per GB with no included allowance. See [cross-region dedicated read replica traffic pricing](https://planetscale.com/docs/postgres/pricing.md#cross-region-dedicated-read-replica-traffic).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
