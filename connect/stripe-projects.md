---
url: https://planetscale.com/docs/connect/stripe-projects
title: "Stripe Projects"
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

# Stripe Projects

> Stripe Projects allows you to provision and manage PlanetScale Postgres and MySQL/Vitess databases directly from the Stripe CLI with the Stripe Projects developer preview.

Available for Vitess and Postgres.

Resources are provisioned in your PlanetScale account with normal access and dashboards. Your billing page in the PlanetScale dashboard will indicate that you are connected to the Stripe app and payments are made through Stripe.

> [!NOTE]
>
> [Stripe Projects](https://docs.stripe.com/projects) is currently in **developer preview**. You can request access to try it out [here](https://projects.dev/).

## Before you begin

Before you can use PlanetScale with the Stripe CLI, you'll need:

* [Access](https://projects.dev/) to the developer preview
* A Stripe account
* A PlanetScale account (or Stripe Projects can create one for you)
* The [Stripe CLI](https://docs.stripe.com/stripe-cli) installed and up to date
* The Projects plugin installed:

```bash theme={null}
stripe plugin install projects
```

## Quickstart

Initialize Stripe Projects in your app directory, add a PlanetScale database, and sync credentials to your local environment:

```bash theme={null}
# Enter into your app directory
cd my-app

# Initialize a new Stripe project
stripe projects init

# Add a PlanetScale Postgres database
stripe projects add planetscale/postgresql

# Or add a PlanetScale MySQL database
stripe projects add planetscale/mysql

# Sync credentials to your local .env file
stripe projects env --sync
```

After syncing, your `.env` file will be updated with your PlanetScale database connection string.

## Add a database

When you run `stripe projects add`, you can sign in to your existing PlanetScale account or let Stripe Projects create a new one. You'll be prompted to configure:

* Database name
* Cluster size
* Region
* Number of replicas

Once confirmed, your database is provisioned and credentials are returned in an agent-readable format.

## Manage credentials

List your project's environment variables (values are not shown):

```bash theme={null}
stripe projects env list
```

Sync credentials to your local `.env` file:

```bash theme={null}
stripe projects env --sync
```

Rotate credentials for your PlanetScale database:

```bash theme={null}
stripe projects rotate planetscale/postgresql
stripe projects rotate planetscale/mysql
```

## Check project status

Review your project's linked providers, provisioned services, and health:

```bash theme={null}
stripe projects status
```

## Open your PlanetScale dashboard

```bash theme={null}
stripe projects open planetscale
```

## Remove a database

> [!WARNING]
>
> This is a destructive operation. Running this command will **delete your PlanetScale database**.

```bash theme={null}
stripe projects remove planetscale/postgresql
stripe projects remove planetscale/mysql
```

## Non-interactive and agent use

All commands support flags for use in CI/CD pipelines, scripts, and AI agents:

| Flag | Description |
| - | - |
| `--json` | Return output as structured JSON |
| `--no-interactive` | Disable prompts; commands fail if input is missing |
| `--auto-confirm` | Accept confirmation prompts automatically |
| `--quiet` | Suppress non-essential output |

Example — add a database with no prompts:

```bash theme={null}
stripe projects add planetscale/postgresql \
  --no-interactive \
  --json
```

## Further reading

For full documentation on Stripe Projects, including billing, LLM context generation, the complete command reference, and regional availability, see the [Stripe Projects documentation](https://docs.stripe.com/stripe-projects). You can also [view PlanetScale in the Stripe Marketplace](https://marketplace.stripe.com/apps/planetscale) to get started.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
