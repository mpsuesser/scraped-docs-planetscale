---
url: https://planetscale.com/docs/api/reference/oauth-access-scopes
title: "Oauth Access Scopes"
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

# OAuth access scopes

> The full list of OAuth application access scopes.

See the [OAuth documentation](https://planetscale.com/docs/api/reference/oauth.md) for more information on creating OAuth applications on PlanetScale.

## User access

| Access permissions | Description |
| :- | :- |
| read\_user | Read user |
| write\_user | Write user |
| read\_organizations | Read a user's organizations |

## Organization access

| Access permissions | Description |
| :- | :- |
| write\_organization | Write organization |
| read\_organization | Read organization |
| read\_invoices | Read organization invoices |
| delete\_organization | Delete organization |
| read\_databases | Read organization databases |
| create\_databases | Create organization databases |
| write\_databases | Write organization databases |
| delete\_databases | Delete organization databases |
| write\_members | Write members |
| read\_members | Read members |
| delete\_members | Delete members |
| read\_branches | Read database branches |
| write\_branches | Write database branches |
| delete\_branches | Delete database branches |
| promote\_branches | Promote database branches |
| delete\_production\_branches | Delete a production database branch |
| manage\_production\_branch\_passwords | Read, write, and delete production branch passwords |
| write\_deploy\_requests | Create and update deploy requests in a database |
| read\_deploy\_requests | Read deploy requests in a database |
| deploy\_deploy\_requests | Deploy deploy requests in a database |
| approve\_deploy\_requests | Approve deploy requests in a database |
| write\_comments | Create deploy request comments in a database |
| read\_comments | Read deploy request comments in a database |
| manage\_passwords | Read, write, and delete branch passwords |
| write\_backups | Create and update backups |
| read\_backups | Read backups |
| delete\_backups | Delete backups |
| delete\_production\_branch\_backups | Delete production backups |
| restore\_backups | Restore this branch's backups to new branches |
| restore\_production\_branch\_backups | Restore production branch backups to new |
| write\_insights\_agents | Start Insights Agent runs and change their schedules in an organization |

## Database access

| Access permissions | Description |
| :- | :- |
| write\_members | Write members |
| read\_members | Read members |
| delete\_members | Delete members |
| read\_branches | Read database branches |
| write\_branches | Write database branches |
| delete\_branches | Delete database branches |
| promote\_branches | Promote database branches |
| delete\_production\_branches | Delete a production database branch |
| manage\_production\_branch\_passwords | Read, write, and delete production branch passwords |
| write\_deploy requests | Create and update deploy requests in a database |
| read\_deploy\_requests | Read deploy requests in a database |
| deploy\_deploy\_requests | Deploy deploy requests in a database |
| approve\_deploy\_requests | Approve deploy requests in a database |
| write\_comments | Create deploy request comments in a database |
| read\_comments | Read deploy request comments in a database |
| read\_database | Read database information |
| delete\_database | Delete a database |
| write\_database | Write database |
| manage\_passwords | Read, write, and delete branch passwords |
| write\_backups | Create and update backups |
| read\_backups | Read backups |
| delete\_backups | Delete backups |
| delete\_production\_branch\_backups | Delete production backups |
| restore\_backups | Restore this branch's backups to new branches |
| restore\_production\_branch\_backups | Restore production branch backups to new branches |
| write\_insights\_agent | Start Insights Agent runs and change their schedules |

## Branch access

| Access permissions | Description |
| :- | :- |
| manage\_passwords | Read, write, and delete branch passwords |
| write\_branch | Write a database branch |
| read\_branch | Read a database branch |
| delete\_branch | Delete a database branch |
| write\_backups | Create and update backups |
| read\_backups | Read backups |
| delete\_backups | Delete backups |
| restore\_backups | Restore this branch's backups to new branches |

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
