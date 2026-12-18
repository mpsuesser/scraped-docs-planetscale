---
url: https://planetscale.com/docs/postgres/pricing
title: "Pricing"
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

# PlanetScale Postgres pricing

> PlanetScale Postgres databases are billed based on their configuration and usage.

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/pricing.md)

## How much does production Postgres cost?

PlanetScale Postgres starts at **\$5/month** for a [single node](https://planetscale.com/docs/postgres/cluster-configuration/single-node.md) with no replicas. If your application needs automatic failover, high availability (HA) starts at **\$15/month** for one primary and two replicas across three availability zones.

The examples below use ARM64 instances with 10 GB of AWS gp3 storage per node in Northern Virginia (`us-east-1`). Prices are for a full month as of December 2026. The HA rate covers all three nodes.

| Size (memory per node) | Monthly cluster price |
| :- | :- |
| PS-5 (512 MiB) | \$5 single node or \$15 HA |
| PS-10 (1 GiB) | \$10 single node or \$30 HA |
| PS-20 (2 GiB) | \$17 single node or \$50 HA |
| PS-40 (4 GiB) | \$28 single node or \$83 HA |
| PS-80 (8 GiB) | \$50 single node or \$148 HA |

Use [cluster metrics](https://planetscale.com/docs/postgres/monitoring/metrics.md) to check whether CPU or memory is limiting your workload. If you need more compute, [resize the cluster](https://planetscale.com/docs/postgres/cluster-configuration.md#adjusting-cluster-size). With network-attached storage, you can [increase disk space](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md) without changing the instance size. On PlanetScale Metal, choose a larger instance size to get more disk space.

### Example monthly bill for a small SaaS app

A single-node PS-10 cluster in `us-east-1` with 50 GB of disk, 100 GB of backup and WAL storage, and 150 GB of public egress costs an estimated **\$18/month** at the default IOPS and throughput.

* **\$10 for compute** covers a single primary with 1 GiB of memory.
* **\$5 for [disk](#storage-pricing)** covers 40 GB beyond the included 10 GB (40 GB × \$0.125/GB).
* **\$0 for [backups](#backups)** because a 50 GB disk includes 100 GB of backup storage.
* **\$3 for [public egress](#public-traffic)** covers 50 GB beyond the included 100 GB (50 GB × \$0.06/GB).

[Open this example in the pricing calculator](https://planetscale.com/pricing?engine=postgres\&region=us-east\&cluster=PS-10\&architecture=aarch64\&replicas=0\&storage=50\&backup=100\&egress=150) to check current rates or adjust the configuration.

If your application requires automatic failover, choose a high availability cluster.

## Overview

Understanding the relationship between **databases**, **branches**, and **clusters** is key to understanding your billing:

* **Database**: Your overall project (e.g., "my-ecommerce-app")
* **Branch**: Isolated database deployments that provide you with separate environments for development and testing, as well as restoring from backups. [Learn more about branching](https://planetscale.com/docs/postgres/branching.md)
* **Cluster**: The underlying compute and storage infrastructure that powers each branch

**Each branch runs on its own dedicated cluster** and is billed separately based on its configuration and usage.

* You are billed for the compute and storage resources (cluster) that power each branch (prorated to the millisecond each month)
* Every database branch you launch has default included amounts of:
  * [Cluster disk storage](#cluster-disk-storage)
  * [Backup storage](#backups)
  * [Network egress data transfer](#network-data-transfer)
  * [Replicas](#additional-replicas) for HA clusters
* Usage beyond the included defaults is charged based on the costs for that resource, this includes:
  * Cluster disk storage used beyond the included amount (for network-attached storage)
  * Backup storage used beyond the included amount
  * Network egress beyond the included amount
  * Additional replicas
  * [Dedicated PgBouncer](#pgbouncer-pricing) instances

There are no upfront commitments, and as you adjust your configuration or usage changes, pricing will automatically adjust from that point.

## Query live prices with SQL

Cluster SKU prices are available in a public, read-only Postgres table: `public.planetscale_prices`. You and your agent can query live prices with `SELECT`.

The role can only `SELECT` on that table. SSL is required. Connect through PgBouncer:

```
postgresql://pscale_api_hhdcchpiodja.dzken160d27q:pscale_pw_<PLANETSCALE_DATABASE_PASSWORD>@aws-us-east-1-3.pg.psdb.cloud:6432/postgres?sslmode=verify-full&sslrootcert=system
```

Each row is one priced cluster. Filter on `product` (`Postgres` or `Vitess`), `provider`, `region`, `machine_sku`, `replication_factor`, and `disk_sku` (empty string for `PS-*` network-attached SKUs). `price` is the monthly cluster cost in whole USD. It does not include extra storage, backups, egress, dedicated PgBouncers, or extra replicas.

```sql theme={null}
-- Postgres, 3-node HA PS-160 ARM in us-east-1
SELECT machine_sku, replication_factor, price
FROM planetscale_prices
WHERE product = 'Postgres'
  AND machine_sku = 'PS-160-ARM'
  AND provider = 'AWS'
  AND region = 'us-east-1'
  AND disk_sku = ''
  AND replication_factor = 3;
```

```sql theme={null}
-- Vitess, 3-node HA PS-160 in us-east-1
SELECT machine_sku, replication_factor, price
FROM planetscale_prices
WHERE product = 'Vitess'
  AND machine_sku = 'PS-160'
  AND provider = 'AWS'
  AND region = 'us-east-1'
  AND disk_sku = ''
  AND replication_factor = 3;
```

> [!NOTE]
>
> Not every SKU exists in every region. If a query returns no rows, that configuration is not sold there. Do not invent a price. Vitess SKUs in this catalog are mostly x86; there is no `PS-160-ARM` Vitess row.

Column meanings, more example queries, and an agent-friendly catalog are in [pricing.md](https://planetscale.com/pricing.md). The connection URI is also on the [pricing page](https://planetscale.com/pricing#pricing-database).

> [card] [pricing.md](https://planetscale.com/pricing.md)
>
> For an agent-friendly catalog of live cluster SKU rates and example SQL, fetch `https://planetscale.com/pricing.md`.

Prefer [https://planetscale.com/pricing.md](https://planetscale.com/pricing.md) for live Vitess, Neki, and Postgres cluster SKU rates.

> [!NOTE]
>
> For information on Vitess cluster pricing on the Base plan, see [Base plan cluster pricing](https://planetscale.com/docs/plans/cluster-sizing.md).

## Cluster instance size

Each database branch runs on its own dedicated cluster infrastructure. Clusters are billed based on the selected instance size and prorated to the millisecond. Each instance size includes defined amounts of vCPU cores and memory, as well as storage based on the storage type selected ([network-attached storage](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md) or [PlanetScale Metal](https://planetscale.com/docs/metal.md)). The dashboard and [pricing calculator](https://planetscale.com/pricing) show the current monthly rate for each size. How that rate is applied is described under [cluster pricing](#cluster-pricing).

You can [increase or decrease your cluster size](https://planetscale.com/docs/postgres/cluster-configuration.md) at any time. Pricing is prorated to the millisecond, so if you temporarily increase, you will only be charged for the larger cluster size for the time that it was running. Billing for a modified cluster size begins once the resize is completed. You can also [spin up additional production branches](https://planetscale.com/docs/postgres/branching.md) at any time for additional cost. The pricing for these is also prorated.

## Cluster disk storage

### Storage types explained

PlanetScale offers two storage options with different pricing models:

| [PlanetScale Metal](https://planetscale.com/docs/metal.md) | [Network-Attached Storage](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md) |
| - | - |
| **All-inclusive pricing** | **Configuration-based pricing** |
| - Storage cost is included in your cluster instance price  - High-performance NVMe SSDs directly attached to your servers  - To get more storage, you upgrade to a larger cluster size  - Best for: High-performance applications that need predictable costs | - First 10 GB included with each cluster  - Additional storage is billed separately from your cluster instance configuration  - Flexible scaling - add storage without changing cluster size  - Automatic disk scaling with [autoscaling](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md#enable-autoscaling)  - Best for: Applications with variable storage needs or cost optimization |

### Network-attached storage billing

For network-attached storage clusters, pricing varies by region and cloud provider:

* **Base storage**: you manually configure this in cluster settings, unless [autoscaling](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md#enable-autoscaling) is enabled
* **Additional IOPS**: you manually configure this in cluster settings (AWS only)
* **Additional Throughput**: you manually configure this in cluster settings (AWS only)

> [!NOTE]
>
> AWS gp3 and GCP Hyperdisk Balanced bill provisioned IOPS and throughput above their included baselines. GCP PD-SSD has volume-only pricing, with performance determined by disk size.

Billing for modified storage attributes begins once the change for the cluster has completed.

**What are IOPS and Throughput?**

* **IOPS** (Input/Output Operations Per Second): How many read/write operations your database can handle per second. Higher IOPS = faster response for many small database queries.
* **Throughput**: How much data can be transferred per second (MiB/s). Higher throughput = faster for large data operations like bulk imports.

**Default values for AWS gp3 storage:**

All network-attached storage clusters on AWS come with the following baseline performance included at no additional cost:

| Setting | Default value |
| - | - |
| IOPS | 3,000 IOPS |
| Throughput (Bandwidth) | 125 MiB/s |

These defaults apply to all PS-series cluster sizes (PS-5 through PS-2560). You only pay additional IOPS or throughput charges if you manually configure values above these baselines.

For more information on changing your cluster's storage, see the [Cluster storage configuration](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md) documentation.

## Backups

### Included backup storage

PlanetScale automatically includes backup storage with every database branch at no extra cost. Each branch gets backup storage equal to **2x your disk size**.

Examples:

| Disk Size | Backup Storage Included |
| :- | :- |
| 25 GB | 50 GB |
| 50 GB | 100 GB |
| 1000 GB | 2000 GB |

> [!NOTE]
>
> For clusters with [network-attached storage](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md) with [autoscaling](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md#enable-autoscaling) enabled, **backup** storage changes as your **disk storage** autoscales.

When your backup and WAL storage exceeds the included amount, additional storage is billed at **\$0.023 per GB per month**.

**Storage overage examples**:

| Storage Overage | Duration | Cost |
| :- | :- | :- |
| 100 GB | 30 days | \$2.30 |
| 100 GB | 15 days | \$1.15 |

### How backup billing works

**Storage calculation**: Both database data backups and WAL files are automatically compressed before being sent to backup storage. You're billed only on the compressed size, which is typically much smaller than your active database size.

Backup storage usage billing data is updated hourly.

For more details on backup functionality, see [Back up and restore](https://planetscale.com/docs/postgres/backups.md).

**What affects storage costs**:

| Factor | Impact |
| :- | :- |
| **Database activity** | More active databases generate more WAL files |
| **Backup retention** | Longer retention periods increase storage usage |
| **Oldest backup age** | WAL files are kept as long as your oldest backup exists |

## Network data transfer

### Public traffic

Outgoing network traffic (egress) is billed based on the amount of data transferred out of PlanetScale Postgres instances to any other host or destination.
Data transfer for [backups](https://planetscale.com/docs/postgres/backups.md) and [replication within a primary cluster](https://planetscale.com/docs/postgres/scaling/replicas.md) is free. Cross-region Postgres dedicated read replica traffic is billed separately.
Each branch has a default amount of included public network egress that is aggregated for all cluster instances in the entire branch.

| Branch Type | Included Public Network Egress |
| - | - |
| Production | 100 GB per month |
| PS-5 non-HA | 10 GB per month |
| Development (PS-DEV) | 10 GB per month |

Fetch the current public egress rate for a region from the [`/www/egress-rates`](https://api.planetscale.com/www/egress-rates?region=us-east) endpoint. Pass a supported region identifier in the `region` query parameter.

Incoming public network traffic (ingress) is free.

PlanetScale emails organization administrators when public egress for a Postgres database is higher than usual.

### Private traffic

For databases using [private connections](https://planetscale.com/docs/postgres/connecting/private-connections) (AWS PrivateLink or GCP Private Service Connect),
all network traffic over that connection — both egress and ingress — is charged at a flat rate of **\$0.01/GB**, regardless of region.
This replaces the standard regional egress pricing for traffic routed over private connections.
Each branch has a default amount of included private network traffic that is aggregated for all cluster instances in the entire branch.

| Branch Type | Included Private Network Traffic |
| - | - |
| Production | 100 GB per month |
| PS-5 non-HA | 10 GB per month |
| Development (PS-DEV) | 10 GB per month |

### Cross-region dedicated read replica traffic

Cross-region traffic between a Postgres primary cluster and a dedicated read replica is billed per GB with no included allowance.

* **Streaming**: WAL streamed from the primary cluster to the dedicated read replica.
* **Archive**: WAL fetched from the primary cluster's backups after streaming is interrupted.
* **Bootstrap**: The base backup and WAL downloaded when a dedicated read replica is created. Each replica downloads a separate copy.

> [!NOTE]
>
> Traffic is billed at the higher rate of the primary cluster’s region or the dedicated read replica’s region.

| Cloud provider | Regions | Streaming per GB | Archive + bootstrap per GB |
| :- | :- | :- | :- |
| AWS | `us-east-1` Northern Virginia `us-east-2` Ohio `us-west-2` Oregon `ca-central-1` Montreal `eu-central-1` Frankfurt `eu-west-1` Dublin `eu-west-2` London | \$0.04 | \$0.03 |
| AWS | `ap-south-1` Mumbai `ap-northeast-1` Tokyo `ap-southeast-1` Singapore | \$0.11 | \$0.10 |
| AWS | `ap-southeast-2` Sydney | \$0.12 | \$0.11 |
| AWS | `sa-east-1` Sao Paulo | \$0.16 | \$0.15 |
| GCP | `us-central1` Iowa `us-east1` South Carolina `us-east4` Virginia `northamerica-northeast1` Montreal | \$0.02 | \$0.02 |
| GCP | `europe-west1` Belgium `europe-west4` Netherlands | \$0.05 | \$0.05 |
| GCP | `asia-northeast3` Seoul | \$0.08 | \$0.08 |

## Additional replicas

Each production cluster includes 2 [replicas](https://planetscale.com/docs/postgres/scaling/replicas.md) (excluding [Single Node](https://planetscale.com/docs/postgres/cluster-configuration/single-node.md)) to provide high availability and additional read capacity alongside the primary. Certain read-heavy workloads may demand additional read replicas. If you need additional replicas beyond what is included, you can add them for an additional cost based on the branch's instance size and storage requirements. The cost of an additional replica instance is about one third of the highly available SKU rate. New replica billing begins once the change has completed.

Replicas with network-attached storage do not receive the 10 GB included disk allowance. You pay for the full configured disk size on each extra replica, plus any IOPS or throughput you provision above the baselines.

Development branches and Single Node databases do not support replicas. See [Replicas](https://planetscale.com/docs/postgres/scaling/replicas.md).

## Cluster pricing

The dashboard and [pricing calculator](https://planetscale.com/pricing) show the monthly SKU rate for each cluster size in your region. That rate is applied as follows:

* **Single Node** — you pay the single-node SKU rate for the time that size is running.
* **Highly Available** — you pay the highly available SKU rate, which covers one primary and two replicas.
* **Resizes** — billing for the new size starts when the resize completes and is prorated to the millisecond.
* **Metal** — local NVMe storage is included in the Metal SKU rate. Network-attached storage is billed separately, as described under [Cluster disk storage](#cluster-disk-storage).

Query live SKU prices with SQL from the public `planetscale_prices` table. See [Query live prices with SQL](#query-live-prices-with-sql).

> [!TIP]
>
> Visit the [pricing calculator](https://planetscale.com/pricing) for interactive, region-specific SKU rates.

## Storage pricing

Network-attached storage is billed per database instance. The primary and two replicas in an HA cluster each use the configured volume, IOPS, and throughput. Additional replicas use another full copy of the configured volume and do not receive the 10 GB included allowance.

For storage types with an included allowance, monthly volume cost before proration is:

```text theme={null}
included-instance volume cost = max(average storage GB - 10 GB, 0) × volume rate × included instances
additional-replica volume cost = average storage GB × volume rate × additional replicas
```

IOPS and throughput costs before proration are:

```text theme={null}
IOPS cost = max(provisioned IOPS - included IOPS, 0) × IOPS rate × total instances
throughput cost = max(provisioned MiB/s - included MiB/s, 0) × throughput rate × total instances
```

| Storage type | Included performance | Additional charges |
| :- | :- | :- |
| AWS gp3 | 3,000 IOPS and 125 MiB/s | Provisioned IOPS and throughput above the included baselines |
| GCP Hyperdisk Balanced | 3,000 IOPS and 140 MiB/s | Provisioned IOPS and throughput above the included baselines |
| GCP PD-SSD | Performance scales with disk size | No separate IOPS or throughput charge |

Volume rates vary by region. Fetch the current rate from the [`/www/storage-rates`](https://api.planetscale.com/www/storage-rates?region=us-east) endpoint:

* AWS regions return the gp3 volume rate.
* GCP regions return the Hyperdisk Balanced volume rate by default.
* Add `pd-ssd=true` for the GCP PD-SSD volume rate, for example [`gcp-us-central1&pd-ssd=true`](https://api.planetscale.com/www/storage-rates?region=gcp-us-central1\&pd-ssd=true).

The endpoint returns the volume rate per GB per month. The dashboard shows the IOPS and throughput rates available for the selected storage type and region.

## PgBouncer pricing

The local PgBouncer on the primary is included in the cluster SKU rate. A dedicated PgBouncer is a separate SKU. Its cost is based on the selected size's monthly rate and prorated for the time each configuration runs.

```text theme={null}
dedicated PgBouncer cost = PgBouncer SKU rate × total PgBouncers ÷ availability zones they run in
```

For example, 2 PgBouncers in each of three zones cost 6 ÷ 3 = 2 times the SKU rate. With [a different number in each zone](https://planetscale.com/docs/postgres/connecting/pgbouncer.md#pgbouncers-per-availability-zone), such as 4, 4, and 1, the cost is 9 ÷ 3 = 3 times the SKU rate.

Available dedicated sizes:

| Size | CPU | Memory |
| - | - | - |
| PGB-5 | 1/16 vCPU | 128 MB |
| PGB-10 | 1/8 vCPU | 256 MB |
| PGB-20 | 1/4 vCPU | 512 MB |
| PGB-40 | 1/2 vCPU | 1 GB |
| PGB-80 | 1 vCPU | 2 GB |
| PGB-160 | 2 vCPU | 4 GB |

The dashboard and [pricing calculator](https://planetscale.com/pricing) show the current monthly rate for each size in your region. In the calculator, enter the number of PgBouncers per availability zone. See [PgBouncer](https://planetscale.com/docs/postgres/connecting/pgbouncer.md).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
