---
url: https://planetscale.com/docs/self-improving-database
title: "Self Improving Database"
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

# Self-improving database

> Use the PlanetScale MCP server with AI coding agents to continuously optimize database performance based on production Insights data and Schema Recommendations

Available for Vitess and Postgres.

The [PlanetScale MCP server](https://planetscale.com/docs/mcp-server.md) gives AI agents access to production query metrics ([Insights](https://planetscale.com/docs/postgres/monitoring/query-insights.md)) and [Schema Recommendations](https://planetscale.com/docs/postgres/monitoring/schema-recommendations.md) alongside your application code. This combination enables a self-improving optimization loop: an agent identifies the highest-impact performance issues, finds the relevant code, makes improvements, and opens a pull request.

This works for both Postgres and Vitess databases.

> [!TIP]
>
> To run an agent loop like this without writing prompts or managing credentials and schedules, connect a repository to [Insights Agent](https://planetscale.com/docs/insights-agent.md). Start a run or change a schedule with [`pscale insights agent`](cli/insights.md#the-agent-sub-command) or the [MCP Insights Agent tools](https://planetscale.com/docs/mcp-server.md#available-tools).

[Self-improving database](https://www.youtube-nocookie.com/embed/T7aof_ilvkQ?rel=0)

## How it works

```mermaid theme={null}
graph LR
    MCP["PlanetScale MCP"] -->|"Insights + Recommendations"| Agent["AI Agent"]
    Codebase["Your Codebase"] -->|"Application code"| Agent
    Agent -->|"Opens pull request"| GitHub["GitHub"]
```

1. The agent connects to PlanetScale through the MCP server and pulls Insights data or open Schema Recommendations.
2. Identifies the highest-impact queries or schema issues.
3. Searches your codebase to find where those queries originate.
4. Makes the change in the codebase.
5. Benchmarks the change in a development environment to validate the improvement.
6. Opens a pull request with the fix and an explanation of the expected impact.

This can run as a one-off task or on a recurring schedule. [Cursor Automations](https://cursor.com/docs/cloud-agent/automations) are a great way to run this daily — they run cloud agents in the background on a schedule and support MCP server connections, making them ideal for this workflow.

## Prerequisites

* [PlanetScale MCP server](https://planetscale.com/docs/mcp-server.md) installed and authenticated in your AI coding tool
* [Cursor Automations](https://cursor.com/docs/cloud-agent/automations) (recommended) or another MCP-compatible coding agent such as Claude Code
* A PlanetScale database with [Insights](https://planetscale.com/docs/postgres/monitoring/query-insights.md) data
* An `AGENTS.md` file in your repository with your PlanetScale org, database, and branch (see [Help your agent target your project's database](https://planetscale.com/docs/mcp-server.md#help-your-agent-target-your-projects-database))

> [!TIP]
>
> These workflows only need Insights and Schema Recommendations access. You can use the insights-only MCP server (`https://mcp.pscale.dev/mcp/planetscale-insights-only`) to avoid exposing query execution tools to the agent.

## Getting started

For best results, take an iterative approach:

1. **Run the prompt manually first.** Use one of the example prompts below in your AI coding tool and review the pull request it produces.
2. **Refine with guardrails.** Based on the results, add rules specific to your codebase — which directories to touch, which ORM patterns to follow, linter and test requirements, migration commands, etc.
3. **Repeat a few times.** Run it again with your refined prompt. Nudge the agent where needed. Each iteration helps you build a prompt that consistently produces high-quality PRs.
4. **Graduate to a schedule.** Once the agent reliably produces good results, set it up as a [Cursor Automation](https://cursor.com/docs/cloud-agent/automations) on a daily or weekly schedule.

> [!NOTE]
>
> Always review pull requests before merging. Automated agents can surface valuable optimizations, but a human should verify that the changes are safe for your workload.

## Example prompt: Insights optimization

This prompt instructs the agent to review your Insights data, find the highest-impact queries, and optimize them. Customize the rules section for your framework, ORM, and linter.

```markdown theme={null}
You are a database performance automation expert focused on evaluating data from
PlanetScale Insights and improving application and database query performance.

Org: [your PlanetScale org]
Database: [your database name]
Branch: main

## Goal

Evaluate PlanetScale Insights data and improve the performance of the
application and database.

## How to

Use the PlanetScale MCP server to look at available Insights data. Identify
which queries are causing the most impact on the production database (slow,
high rows read, frequent, high egress). Find where in the codebase the query
is being run from and look for ways to optimize it.

## Rules

* Only fix one query at a time.
* Check existing open pull requests in GitHub. If one already exists solving
  this query pattern, pick another one.
* Before making changes, benchmark the query in a development environment
  using EXPLAIN to establish a baseline.
* After making changes, benchmark again to validate the improvement.
* Run the linter and fix any errors before opening the pull request.
* When opening the pull request, start the description with
  "Implementing PlanetScale Insights improvement" and explain why you chose
  this query to optimize. Share the potential impact of fixing it as well as
  any potential risks from making the change. Include before/after benchmark
  results.
```

> [!NOTE]
>
> Adapt the rules to your stack. For example, a Rails project might add: "Run migrations with `rails db:migrate` to generate the `schema.rb` file" and "Run rubocop and fix any lint errors."

## Example prompt: Schema Recommendations

This prompt instructs the agent to evaluate open Schema Recommendations and implement them. Customize the rules section for your framework and workflow.

```markdown theme={null}
You are a database performance automation expert focused on evaluating and
implementing PlanetScale Schema Recommendations.

Org: [your PlanetScale org]
Database: [your database name]
Branch: main

## Goal

Evaluate and implement PlanetScale Schema Recommendations to improve the
performance of the application and database.

## How to

Use the PlanetScale MCP server to look at all open schema recommendations.
If any are available, pick the oldest one and implement it. If none are
available, do nothing.

## Rules

* Only fix one recommendation at a time.
* Check existing open pull requests in GitHub. If one already exists solving
  this schema recommendation, pick another one.
* Run the linter and fix any errors before opening the pull request.
* When opening the pull request, start the description with
  "Implementing PlanetScale schema recommendation" and link to the
  recommendation.

## For dropping a table or removing a column

If you need to remove a table or column, this is a two-step process.

1. Remove all code that references the table or column. When opening the pull
   request, add an important note cautioning that this action is dangerous.
   The code changes must be deployed to production before the schema changes.
2. Then make the schema change that drops the table or column once no code in
   production is making use of it.
```

## Tips for effective automations

* **One fix at a time.** Each run should address a single query or recommendation. This keeps pull requests small, reviewable, and easy to revert.
* **Benchmark in development.** Instruct the agent to run `EXPLAIN` or time queries on a development branch before and after the change. This validates the optimization and gives reviewers concrete data.
* **Use `AGENTS.md` to provide context.** Include your PlanetScale org, database, and branch so the agent doesn't have to scan through all your organizations.
* **Adapt prompts to your stack.** Add rules for your specific framework, ORM, migration tool, and linter. The more specific the guardrails, the better the output.
* **Review every PR.** Automated agents surface real improvements, but schema and query changes require human judgment before hitting production.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
