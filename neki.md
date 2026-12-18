---
url: https://planetscale.com/docs/neki
title: "Neki"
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

# Neki

> Horizontal sharding for Postgres

> [!NOTE]
>
> Neki is currently in Platform Preview. Platform Preview features are “Beta Features” under the PlanetScale Terms of Service or your applicable agreement with PlanetScale. Accordingly, Neki is subject to the limitations and disclaimers applicable to Beta Features and is not covered by any service level agreement.

Neki is the best way to scale a highly-available Postgres database. It provides sharding, zero-downtime operations, online DDL, replication workflows, and sophisticated cluster management capabilities, all using real Postgres.

Neki abstracts all of this capability behind a single connection string that speaks the Postgres wire protocol.
It accomplishes this by placing a sophisticated proxy (router) between clients and the Postgres nodes.
This router parses, plans, and coordinates all of the Postgres traffic, routing it to the correct nodes in an extremely efficient way.

All of these capabilities come with the other PlanetScale features like [Insights](https://planetscale.com/docs/neki/monitoring/query-insights.md), [anomalies](https://planetscale.com/docs/neki/monitoring/anomalies.md), and [schema recommendations](https://planetscale.com/docs/neki/monitoring/schema-recommendations.md).
This makes it a perfect solution for anything from a massive database storing hundreds of terabytes across many shards, all the way down to small, unsharded Postgres databases with a handful of gigabytes.

You do not have to shard to use Neki. A new database starts as an unsharded cluster. You still get all the benefits of zero-downtime upgrades, cluster management, connection pooling and more.
Whether you later shard depends on your traffic, access patterns, and data — see [When to shard](https://planetscale.com/docs/neki/when-to-shard.md).

Already on Postgres? [Import your database into Neki](https://planetscale.com/docs/neki/imports/overview.md) while your application stays online.

> [card] [Architecture](https://planetscale.com/docs/neki/overview.md)
>
> The components of a Neki deployment and how they fit together.

> [card] [When to shard](https://planetscale.com/docs/neki/when-to-shard.md)
>
> Whether sharding is the right answer to the limits you're hitting.

> [card] [Quickstart](https://planetscale.com/docs/neki/tutorials/planetscale-quick-start-guide.md)
>
> Create your first Neki database, connect, and insert data.

> [card] [Neki vs PlanetScale Postgres](https://planetscale.com/docs/neki/coming-from-postgres.md)
>
> The upgrade from a single primary, and the habits that change.

## Availability and access

Neki is currently available through the PlanetScale Platform Preview. An organization administrator can select **Join the Platform Preview** from the organization dashboard or open **Organization settings** > **Platform Preview** and accept the preview terms. Neki then appears as a database engine.

## From the maintainers of Vitess

Neki is built by PlanetScale, the maintainers of [Vitess](https://planetscale.com/docs/vitess.md).
Vitess already runs some of the largest services on the internet, including Slack, Square, and Cursor.

Neki is not a Vitess port.
It is built from scratch to specifically solve the scalability and operational challenges of Postgres.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
