---
url: https://planetscale.com/docs/support
title: "Support"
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

# PlanetScale Support

> PlanetScale’s team has a combined 600 years of experience running databases at scale.

Our support goes well beyond what you might have experienced with other providers.
We partner closely with our customers whether they are launching a AAA game or planning brand new architecture.
Even with the Standard tier, you can expect timely, and thorough responses from engineers.
We also have an active [Discord server](https://pscale.link/community) where you can chat with staff as well as a [GitHub Discussion board](https://github.com/planetscale/discussion/discussions).
If you’re looking into Vitess or already running it on your own, the security of knowing you have a direct line to the core maintainers and co-creators of Vitess is invaluable.

PlanetScale believes all our users, from those running small databases to those running large, mission-critical workloads, deserve to get the help they need.

We are committed to providing the following support options.

## Standard

* Included for Base plan customers
* Access to support engineers via [email](mailto:support@planetscale.com) and [web ticketing](https://planetscale.com/contact?initial=support)
* Access to the [PlanetScale GitHub Discussion](https://github.com/planetscale/discussion/discussions) board
* Ability to [submit support tickets](https://planetscale.com/contact?initial=support)
* Target response time of 2 business days

## Business

* Available as an upgrade for Base plans and included on Enterprise plans
* Access to the [PlanetScale GitHub Discussion](https://github.com/planetscale/discussion/discussions) board
* Access to support engineers via email and [web ticketing](https://planetscale.com/contact?initial=support)
* Enhanced response times including Urgent and High Priority coverage
* [Business Response Times](#initial-response-times)

## Enterprise

* Available upgrade for Enterprise Plan customers
* Enhanced email and [web ticketing](https://planetscale.com/contact?initial=support) support
* Additional options for technical account management, Slack-based support, and phone escalation
* Mission-critical response times including continuous support coverage
* [Enterprise Response Times](#initial-response-times)

> [!NOTE]
>
> [Contact our sales team](https://planetscale.com/contact) for Business and Enterprise support pricing.

## Initial response times

> [!NOTE]
>
> Tickets must be submitted through web ticketing to be eligible for response times.
>
> 12x5 means from 6am to 6pm Pacific Standard Time (UTC -8), Monday through Friday, excluding public holidays in the United States.
>
> Standard support includes a target first response time of 2 business days.

| Support plan | P1 (Urgent) | P2 (High) | P3 (Normal) | P4 (Low) |
| :- | :- | :- | :- | :- |
| Standard (Base plan) | 12x5 | 12x5 | 12x5 | 12x5 |
| Business (Optional Upgrade) | 1 hour (24x7) | 4 hours (24x7) | 1 business day (12x5) | 2 business days (12x5) |
| Enterprise (Optional Upgrade) | 15 minutes (24x7) | 1 hour (24x7) | 4 hours (12x5) | 12 hours (12x5) |

## Ticket priorities

P1 (Urgent) and P2 (High) priority tickets are reserved exclusively for production database issues, excepting confirmed security incidents. Development, staging, or non-production environments should use P3 (Normal) or P4 (Low) priority levels.

> [!NOTE]
>
> PlanetScale Support has the ability to update a ticket's priority if it does not generally match these guidelines.

| Priority | Description |
| :- | :- |
| **P4 (Low)** | One or more of:  - General platform and workflow questions - Feature requests - General product feedback |
| **P3 (Normal)** | One or more of: - Partial, non-critical loss of functionality of the PlanetScale platform. Users are able to continue using core platform functionality. - A non-production application running against the PlanetScale platform is impaired or down. - There is a partial, non-critical loss of use of the platform with a medium-to-low business impact. Short-term workaround is available. |
| **P2 (High)** | One or more of: - A production application is experiencing performance issues due to the PlanetScale platform. - Intermittent issues and reduced quality of service for significant features. - Operations can continue in a restricted fashion, although long-term productivity might be adversely affected. - A temporary workaround is available for an issue that was previously a P1 (Urgent). |
| **P1 (Urgent)** | One or more of: - Production applications are down due to the PlanetScale platform and no workaround is immediately available. - A complete loss of ability to serve queries, commit transactions, or a significant feature impacting production workflows is completely unavailable. - All or a substantial portion of your data on PlanetScale production branches is at significant risk of loss or corruption. - A confirmed security incident has been identified. |

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
