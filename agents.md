---
url: https://planetscale.com/docs/agents
title: "Agents"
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

# Agents

> Use agents with PlanetScale to answer database questions, investigate performance, and prepare fixes.

Connect an agent to PlanetScale to get help with your databases. The hosted MCP server provides access to database information and tools, while PlanetScale skills provide guidance for investigating queries and planning changes.

## PlanetScale Bot for Grok Bot

Get started with PlanetScale, ask questions about your database, and investigate slow or failing queries. Connect a codebase to trace database issues back to your code and help fix them via Cloud Agents, or set up webhooks to follow database events.

> [card] [Use the PlanetScale Bot template](https://x.ai/bot/0hgwu8KbM0FIY-idg0x6L)
>
> Preview PlanetScale Bot by PlanetScale and add a copy to Grok Bot.

> [card] [Set up Grok Bot](https://planetscale.com/docs/agents/grok-bot.md)
>
> Install Grok Bot, connect PlanetScale, and configure optional codebase and webhook access.

## Use your own agent

> [card] [Agent setup prompt](https://planetscale.com/docs/agent-setup/prompt.md)
>
> Set up PlanetScale skills, MCP, and the CLI in your coding agent.

> [card] [PlanetScale MCP server](https://planetscale.com/docs/mcp-server.md)
>
> Connect an MCP-compatible agent to your PlanetScale account.

> [card] [AI-enhanced development](https://planetscale.com/docs/ai-tooling.md)
>
> Explore PlanetScale plugins and skills for your development tools.

> [card] [Self-improving database](https://planetscale.com/docs/self-improving-database.md)
>
> Configure recurring database reviews with a coding agent.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
