---
url: https://planetscale.com/docs/vitess/pricing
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

# Pricing

> A single Vitess database cluster includes the resources equivalent to 5 always-on instances within the base monthly plan cost.

This page covers Vitess.

Postgres version: [Postgres](https://planetscale.com/docs/postgres/pricing.md)

Vitess clusters are charged based on the following:

* Cluster size and [region](#region-pricing)
* Storage size (for network-attached storage clusters)
* [Branch](https://planetscale.com/docs/vitess/schema-changes/branching.md) hours beyond the included 1440 hours
* Number of [replicas](https://planetscale.com/docs/vitess/scaling/replicas.md)
* Number and size of [VTGates](https://planetscale.com/docs/vitess/scaling/vtgates.md)
* [Read-only regions](https://planetscale.com/docs/vitess/scaling/read-only-regions.md)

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

## Branches

Each database includes one production branch that provides a primary instance and two replica instances spread across availability zones.
The primary serves all queries by default, but the replicas can be used to serve read traffic, and are also used to maintain high-availability of your cluster.

In addition to the three instances used by your production branch, \~1440 hours of [development branch](https://planetscale.com/docs/planetscale-plans.md#development-branches) time per month is included.
The development branch time works out to two "always on" database instances, though we do recommend spinning them up and down and as needed during your development cycle.

These development branches can replace your existing development or staging environment on other providers.
Instead of purchasing 2-3 databases on PlanetScale to recreate your environment, you can just purchase one database cluster and use [branching](https://planetscale.com/docs/vitess/schema-changes/branching.md) for development.

You can upsize and downsize your cluster at any time. Pricing is prorated to the millisecond, so if you temporarily upsize, you will only be charged for the larger cluster size for the time that it was running. Billing for a new cluster size begins as soon as you begin the resize. You can also spin up additional production branches at any timing for additional cost. The pricing for these is also prorated.

## Read-only regions

[Read-only regions](https://planetscale.com/docs/vitess/scaling/read-only-regions.md) are an additional cost. Each read-only region is configured per keyspace with its own cluster size and replica count: the read-only region rate for the selected cluster size covers a single replica, and each additional replica is billed at the standard additional replica rate. Storage for read-only regions is billed as standalone storage and does not count toward your plan's included storage.

See the [read-only regions pricing documentation](https://planetscale.com/docs/vitess/scaling/read-only-regions.md#availability-and-pricing) for per-region rates and storage costs.

> [!NOTE]
>
> Cluster size options are capped at `PS-160` until you have a successfully paid an invoice of at least \$100. If you need larger sizes immediately, please [contact us](https://planetscale.com/contact) to unlock all sizes. You can find the full list of cluster sizes in our [Plans documentation](https://planetscale.com/docs/planetscale-plans.md#base-plan).

## Region pricing

### Amazon Web Services

> [card] [ap-northeast-1 (Tokyo)](https://planetscale.com/pricing?region=ap-northeast)

> [card] [ap-south-1 (Mumbai)](https://planetscale.com/pricing?region=ap-south)

> [card] [ap-southeast-1 (Singapore)](https://planetscale.com/pricing?region=ap-southeast)

> [card] [ap-southeast-2 (Sydney)](https://planetscale.com/pricing?region=aws-ap-southeast-2)

> [card] [eu-central-1 (Frankfurt)](https://planetscale.com/pricing?region=eu-central)

> [card] [ca-central-1 (Montreal)](https://planetscale.com/pricing?region=aws-ca-central-1)

> [card] [eu-west-1 (Dublin)](https://planetscale.com/pricing?region=eu-west)

> [card] [eu-west-2 (London)](https://planetscale.com/pricing?region=aws-eu-west-2)

> [card] [sa-east-1 (Sao Paulo)](https://planetscale.com/pricing?region=aws-sa-east-1)

> [card] [us-east-1 (N. Virginia)](https://planetscale.com/pricing?region=us-east)

> [card] [us-east-2 (Ohio)](https://planetscale.com/pricing?region=us-east-2)

> [card] [us-west-2 (Oregon)](https://planetscale.com/pricing?region=us-west)

### Google Cloud

> [card] [asia-northeast3 (Seoul, South Korea)](https://planetscale.com/pricing?region=gcp-asia-northeast3)

> [card] [europe-west4 (Eemshaven, Netherlands)](https://planetscale.com/pricing?region=gcp-europe-west4)

> [card] [northamerica-northeast1 (Montréal, Québec)](https://planetscale.com/pricing?region=gcp-northamerica-northeast1)

> [card] [us-central1 (Council Bluffs, Iowa)](https://planetscale.com/pricing?region=gcp-us-central1)

> [card] [us-east1 (Moncks Corner, South Carolina)](https://planetscale.com/pricing?region=gcp-us-east1)

> [card] [us-east4 (Ashburn, Virginia)](https://planetscale.com/pricing?region=gcp-us-east4)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
