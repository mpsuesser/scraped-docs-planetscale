---
url: https://planetscale.com/docs/postgres/traffic-control/examples-and-recipes
title: "Examples And Recipes"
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

# Examples and recipes

> Scenarios to help you design effective resource budgets.

This page covers Postgres.

This video walkthrough demonstrates a situation where high-priority traffic is degraded by slower, low-priority traffic and how to solve it with resource budgets.

[DEMO: Protect your database with Traffic Control](https://www.youtube-nocookie.com/embed/OLfeiG63UfA?rel=0)

The following are more recipes and examples for common uses of Database Traffic Control.

## Example 1: Protect production from OLAP and ad‑hoc queries

**Problem**

Your analytics team and business intelligence (BI) tools run heavy queries on the same Postgres database as your user‑facing application. Occasionally, a dashboard or ad‑hoc query slows down the entire system.

**Approach**

1. [Create a dedicated database user](https://planetscale.com/docs/postgres/connecting/roles.md), for example `olap_user`.
2. Require analytics tools and analysts to connect using `olap_user`.
3. In **Insights → Database Traffic Control**, click **New resource budget**:
   * **Name**: `OLAP user limits`
   * **Mode**: Warn (initially)
   * **Matching criteria**: System attribute `username = olap_user`
   * **Limits**:
     * Moderate server share and rate
     * Burst limit set low enough to prevent any single analytics query from consuming a large share of the budget
     * Concurrency set lower than the application users
4. Observe violations in **Warn** mode and adjust limits.
5. Switch the resource budget to **Enforce** once the pattern is stable.

**Outcome**

Analytics queries cannot consume unlimited concurrency or capacity. If a dashboard or exploratory query behaves badly, it hits the resource budget limits before impacting application traffic.

***

## Example 2: Tame a misbehaving integration or extract, transform, load (ETL) job

**Problem**

A third‑party integration or ETL job runs periodic backfills or syncs. When it runs, it spikes query volume and sometimes slows down production.

**Approach**

1. [Assign the integration its own database user](https://planetscale.com/docs/postgres/connecting/roles.md), for example `integration_user`.
2. In **Insights → Database Traffic Control**, click **New resource budget**:
   * **Name**: `Integration limits`
   * **Mode**: Warn
   * **Matching criteria**: System attribute `username = integration_user`
   * **Limits**:
     * Conservative concurrency (for example, a small percentage of worker processes)
     * Modest capacity and rate suitable for the job's schedule
     * Burst low enough to prevent any single integration query from being too expensive
3. Let the resource budget run in Warn mode through several integration runs.
4. Tune limits so that normal runs do not trigger violations, but unexpected spikes do.
5. Change Mode to **Enforce**.

**Outcome**

The integration runs reliably, but if it is misconfigured or begins to behave differently, Database Traffic Control limits its impact and makes the problem visible via violations.

***

## Example 3: Soft‑launch a new feature with tight initial limits

**Problem**

You want to launch a new feature that requires several new queries. You are not yet confident about how those queries will behave in production.

**Approach**

1. Ensure your application tags queries from the new feature, for example `feature='new_dashboard'`.
2. In **Insights → Database Traffic Control**, click **New resource budget**:
   * **Name**: `New dashboard feature`
   * **Mode**: Warn
   * **Matching criteria**: Tag rule `feature` = `new_dashboard`
   * **Limits**:
     * Tight initial limits on server share, burst limit, and maximum concurrent queries
3. Launch the feature to a subset of users.
4. Watch violations and [Insights](https://planetscale.com/docs/postgres/monitoring/query-insights.md) metrics to see how the feature behaves.
5. If everything looks healthy, gradually relax limits.
6. Once the feature is stable and widely rolled out, consider whether you still need a dedicated resource budget or whether the traffic can be absorbed into your general application limits.

**Outcome**

You can safely roll out the feature knowing that any unexpected behavior is constrained to a well‑defined resource budget, without needing to manage separate database users for each feature.

***

## Example 4: Target a specific application via tags

**Problem**

You want to limit or closely observe traffic from a particular application without relying on username matching. For example, a new frontend app is sending traffic to the same database as an existing monolith.

**Approach**

1. Ensure your application emits a tag identifying itself, for example `app='event-website'`.
2. In **Insights → Database Traffic Control**, click **New resource budget**:
   * **Name**: `Event website limits`
   * **Mode**: Warn (initially)
   * **Matching criteria**: Tag rule `app` = `event-website`
3. Configure limits appropriate for this app:
   * Server share and rate that reflect normal behavior for this traffic
   * Burst limit set low enough that a single query from this app cannot consume a disproportionate share of the budget
   * Maximum concurrent queries lower than core app traffic
4. Let the resource budget run in **Warn** mode while the app rolls out.
5. Review violations and performance:
   * If the app is noisy or misbehaving, you will see frequent violations
   * If it behaves as expected, violations should be rare or absent
6. When you are confident in the configuration, switch the resource budget to **Enforce** to actively constrain this traffic.

**Outcome**

You can control and observe traffic from a specific application based on tags, without changing your database users. This is especially useful when multiple apps share the same username for historical reasons.

***

## Example 5: Limit traffic from a specific API route

**Problem**

A specific API endpoint in your application generates heavy database queries. For example, an `/api/export` or `/api/search` route that allows users to request large result sets, and you want to prevent these queries from impacting the rest of your application.

**Approach**

1. Ensure your application uses [query tags](https://planetscale.com/docs/postgres/monitoring/query-tags.md) to tag queries with the originating route, for example `route='api-export'`.
2. In **Insights → Database Traffic Control**, click **New resource budget**:
   * **Name**: `Export endpoint limits`
   * **Mode**: Warn (initially)
   * **Matching criteria**: Tag rule `route` = `/api/export`
   * **Limits**:
     * Lower maximum concurrent queries than general application traffic
     * Moderate server share and rate to allow exports to complete, but with limits
     * Burst limit is sized so that a single large export query cannot exhaust the budget
3. Monitor violations to understand typical export behavior.
4. Adjust limits so that normal exports succeed, but unusually large or concurrent requests are constrained.
5. Switch to **Enforce** once you are confident in the configuration.

**Outcome**

Heavy queries from specific endpoints are isolated from the rest of your application traffic. Users can still run exports, but a spike in export requests or an unusually expensive query will not degrade performance for other users.

***

These examples are starting points. As your organization gains experience, you can develop your own internal playbooks and standard resource budget templates for common workloads.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
