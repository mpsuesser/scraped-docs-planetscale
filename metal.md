---
url: https://planetscale.com/docs/metal
title: "Metal"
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

# PlanetScale Metal

> PlanetScale Metal databases are the same PlanetScale databases you know and love, powered by blazing-fast, locally-attached NVMe SSD drives instead of network-attached storage.

Available for Vitess, Neki, and Postgres.

![Metal SSD](https://mintcdn.com/planetscale-2/o_cHHlFu3sW-NBEp/metal/metal.png?fit=max\&auto=format\&n=o_cHHlFu3sW-NBEp\&q=85\&s=29fca543db198da06b42f346f7e8f5ea)

This translates to significant latency reduction, more consistent IO performance, and unlimited I/O Operations Per Second (IOPS).
Metal is an excellent choice for high-IOPS and other performance-critical workloads.
With Metal, your database now has the ability to use modern NVMe SSD technology to its full potential.

> [!TIP]
>
> Metal nodes for Postgres now [start at \$50/month](https://planetscale.com/blog/50-dollar-planetscale-metal-is-ga-for-postgres).

## Using a Metal database

PlanetScale databases come in two main flavors: **Metal** and **network-attached storage**.
When you create a database on PlanetScale, you can choose between these two options:

![Choose between network attached storage and Metal](https://mintcdn.com/planetscale-2/o_cHHlFu3sW-NBEp/metal/nas-and-metal.png?fit=max\&auto=format\&n=o_cHHlFu3sW-NBEp\&q=85\&s=d5c52a5146457cd2bb41df0d411a3669)

> [!WARNING]
>
> The storage for Metal databases does not autoscale.
> It is important to keep a close eye on the storage capacity of Metal databases, and upgrade well before running out of space.

When you create a Metal database, you must choose a drive size up front.

![Select storage drive size for a Metal database](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/metal/metal-drive-size.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=4619ff56ac0b7927853673027c817f86)

You should select a drive size that best suits your current data size, while also taking into account growth trends.
When the time comes that you need more storage, we make it easy to upgrade to larger NVMe drives with just a few clicks of a button.
You can learn more about creating and resizing Metal databases in our [creation and upgrade documentation](https://planetscale.com/docs/metal/create-a-metal-database.md).

## Monitoring your storage

Fixed-sized drives also means that you must closely monitor how much storage your database is using.
You can do so by looking at the storage information on the PlanetScale dashboard:

![Storage indicator in PlanetScale](https://mintcdn.com/planetscale-2/o_cHHlFu3sW-NBEp/metal/storage.png?fit=max\&auto=format\&n=o_cHHlFu3sW-NBEp\&q=85\&s=83ff544d4bf373bbc2e1f31001cd6434)

We will send you email notices when your database storage reaches the following thresholds: 60%, 75%, 85%, 90%, 95%.
We will also email you when we estimate that your storage will run out in 1 week and 24 hours, based on recent usage trends.

Reaching or getting close to a drive's max capacity is dangerous and can lead to failures.
It's important to closely monitor your database's disk usage in the dashboard and check your regular storage email notifications.
We have an additional safeguard in place to protect your data: When we detect that your Metal disk has 6GB or less of available space, we automatically switch it to read-only mode until resized.
Ideally, you should resize to a larger drive long before reaching this point.

## Workload suitability

Using Metal is a clear win for many workloads.
Many of our current Metal customers have been able to either (A) save money, (B) increase performance, or (C) do both at the same time by switching to Metal.
The per-GB cost of metal storage is more affordable than network-attached storage with high IOPS capacity, and the improved IO performance allows you to use smaller compute instances in some cases.

There are some scenarios where a network-attached storage database may be a better choice.
Here, we provide some general suggestions to help you choose the ideal type of database for your needs.
If you'd like a more personalized assessment, please [reach out to support](https://planetscale.com/contact?initial=support) with the specifics of your workload.

Generally, these types of database workloads are ideal for Metal:

* If your workload has significant I/O demands, Metal is an ideal choice.
  A network-attached storage database has limitations on how quickly it can read and write data due to the additional network hops.
  Metal databases allow you to unlock the full potential of modern NVMe technology, providing ultra-high throughput.
* If you have experience running up against the limits of AWS EBS IOPS or have a large `gp3` or `io2` `EBS` volume bill.
  Metal provides unlimited IOPS and will likely yield performance improvement, cost savings, or both.
  There is no need to pay extra for access to the I/O throughput of the local drive.
* If low-latency database performance is critical to your business needs.
* If you are concerned about long-tail p99+ performance.

However, there are some scenarios where choosing network-attached storage may still be preferable:

* Very small databases that have both low compute and low storage requirements may be better suited for network-attached storage.
* Databases where the majority of active rows fit in RAM.
  In this case, the I/O demand on the storage is probably low, and you won't see as much of a performance boost by using Metal.
* If you frequently resize your database, Metal may not be the best option.
  Metal instance resizes generally take longer than a network-attached storage resize as they require copying data between drives.

## Metal Performance

We've mentioned several times that Metal can provide you better performance.
What does that look like in practice?
Let's look at two examples.

### PlanetScale Insights

Below is a screenshot showing the p50 and p95 response times for the database that was powering PlanetScale Insights as of Q4 2024.

![The effect of Metal on the Insights database](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/metal/metal-insights-p50-p95.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=72e13b6aa3194554e9df33b8c4f0784a)

You can pretty clearly see when the database was switched over from network-attached storage instance types to Metal.
The p50 response times were cut in half, and the p95 had approximately a 7x improvement.

The workload was and continues to be very I/O bound.
The Insights database ingests a large amount of time-series data, and is frequently queried to pull the data that we use to generate graphs in Insights.
Metal provides a huge improvement for this type of workload.

### Large, sharded database

One of our existing customers runs several large, sharded databases.
We migrated these databases to Metal during the internal release of our product.
Below is a screenshot of the p99 latencies of a set of shards that we migrated from network-attached storage database to Metal instances.

![The effect of Metal on a large sharded database](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/metal/customer-p99.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=a84d3817e70911f12f7efeb5f16d7fae)

Though their p99 response times were already very good, Metal was able to further cut it in half.

### Cost and performance

We migrated yet another large customer during our internal release.
After switching to Metal, they saw a significant improvement in API call latency for one of their critical APIs.

![API latency improvement](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/metal/customer-api-improvement.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=6c4e45811787200857a4ec36facc8625)

We can clearly see that starting on Dec 20, the long tail of latency was reduced significantly.
This is due to the lower latency and improved consistency of local NVMe disk performance.

This same customer also saw some significant cost savings with their move to Metal.

![Cost savings with Metal](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/metal/customer-pricing-drop.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=42a404dc0d886e8a93647798ed63e609)

The performance of the database improved and the AWS costs to run dropped from over \$100 per day to \~\$30 per day.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
