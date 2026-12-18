---
url: https://planetscale.com/docs/vitess/schema-changes/throttling-deploy-requests
title: "Throttling Deploy Requests"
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

# Throttling deploy requests

This page covers Vitess.

## Overview

Deploy requests, though non-blocking, do consume some resources as the online schema change process occurs. Normally, you don't need to get involved, as the [Vitess tablet throttler](https://vitess.io/docs/reference/features/tablet-throttler/) automatically identifies when replication lag is high on your database and [slows down migration progress](https://vitess.io/docs/user-guides/schema-changes/audit-and-control/#controlling-throttling).

For long-running schema changes that take several minutes or hours, you may wish to increase throttling on your deploy request to mitigate load on your database.

![Deploy request throttling settings page](https://mintcdn.com/planetscale-2/xsX1e-5IXCYXbX59/vitess/schema-changes/throttling-deploy-requests/deploy-request-throttling.png?fit=max\&auto=format\&n=xsX1e-5IXCYXbX59\&q=85\&s=ca78fce20d99ca8c7025570ffda96ef6)

## How it works

The throttle setting allows you to adjust the underlying Vitess tablet throttler for deploy requests. The throttle setting is a value between 0 and 95, where 0 means throttling is effectively disabled, and 95 is nearly fully throttled, which will drastically slow down migrations. 95 is currently the max throttle setting available.

For example, if you set the throttle value to 25, deploy requests will run at about 75% of their normal speed. The lower the number, the less throttling.

## Managing throttler settings

There are three ways to adjust the throttler for deploy requests:

* At the database level
* At the keyspace level
* At the deploy request level

You must be an [Organization Administrator](https://planetscale.com/docs/security/access-control.md#organization-administrator) or [Database Administrator](https://planetscale.com/docs/security/access-control.md#database-administrator) for the database that you're configuring in order to change these settings at the database level.

However, any organization member who has permission to deploy a deploy request is able to adjust the configuration at the deploy request level.

### Managing throttler settings at the database or keyspace level

For the first two options, first select your database, click "Settings" in the left nav, and scroll down to "Advanced settings". Here, you'll see the options to configure deploy request throttling.

You can adjust the slider or manually type in the value you'd like to set throttling to.

If you'd like to set throttling at the [keyspace](https://planetscale.com/docs/vitess/sharding/keyspaces.md) level so that each keyspace is throttled differently, check "Set throttling per keyspace". This will give you the option to individually adjust the sliders for each keyspace.

Click "Save throttling settings". Going forward, these throttler settings will apply to every deploy request as configured.

### Managing throttler settings per deploy request

You also have the option to manually configure throttler settings on each deploy request.

Once you click "Deploy changes" on a deploy request, click the arrow next to "throttling" to show the settings to adjust the throttle value for that deploy request. From here, you'll see the same options to adjust the value for each keyspace or for all keyspaces.

Changes to throttler configuration on the deploy request page will only apply to that individual deploy request and will not affect the database level throttler configurations.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
