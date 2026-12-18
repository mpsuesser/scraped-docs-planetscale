---
url: https://planetscale.com/docs/security/audit-log
title: "Audit Log"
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

# Audit log

> The organization audit log grants [Organization Administrators](access-control.md#organization-administrator) access to review **actions** performed by individual members of the organization.

Available for Vitess and Postgres.

In addition, each audit log includes **events** detailing who performed the **action** and when it happened.

Audit log events are retained for 6 months in your PlanetScale account. To retain logs longer, export them regularly with [`pscale audit-log list`](../cli/audit-log.md) or the [API](https://planetscale.com/docs/api/reference/list_audit_logs.md); for a record of Postgres database login attempts, see [Authentication attempts](https://planetscale.com/docs/postgres/monitoring/authentication-attempts.md).

> [!NOTE]
>
> Organization audit log access is limited to [Organization Administrators](https://planetscale.com/docs/security/access-control.md#organization-administrator).

## Review your organization audit log

You can review your organization audit log under [your PlanetScale **organization** settings](https://app.planetscale.com/~/settings/audit-log).

Once there, you can filter the audit log by **Actor** and/or **Action**.

Clicking and expanding individual log **event** names empowers you to investigate additional metadata that can provide broader context around what changed.

## Audited organization events

You can track the following organization **events** in your PlanetScale account:

| PlanetScale organization events | Actions | Database Engine |
| :- | :- | :- |
| access\_token | created  deleted  token\_leaked | Vitess, Postgres |
| backup\_policy | created  deleted | Vitess |
| branch\_maintenance\_schedule | created  deleted  started\_maintenance\_window  finished\_maintenance\_window | Vitess |
| branch\_maintenance\_window | created  deleted | Vitess |
| database | created  deleted  requested\_deletion  updated\_default\_branch  updated\_migration\_table\_name  removed\_member  added\_member | Vitess, Postgres |
| database\_branch | created  deleted  enabled\_safe\_migrations  disabled\_safe\_migrations  enabled\_foreign\_keys  disabled\_foreign\_keys  enabled\_vectors  updated\_cluster\_size  updated\_cluster\_config  updated\_vtgates  updated\_cluster\_update\_strategy | Vitess, Postgres |
| database\_branch\_keyspace | created  deleted  updated  requested\_deletion | Vitess |
| database\_branch\_password | created  deleted  password\_leaked  updated\_ip\_restrictions | Vitess, Postgres |
| database\_branch\_read\_only\_region | created  deleted | Vitess |
| database\_deploy\_request | created  deleted  closed | Vitess |
| database\_webhook | created  deleted | Vitess, Postgres |
| deploy\_request\_review | approved | Vitess |
| deployment | unqueued | Vitess |
| external\_datasource | created  deleted | Vitess, Postgres |
| integration | created  deleted | Vitess, Postgres |
| organization | created  deleted  joined  removed\_member  left  added\_member  revoked\_member\_tokens  enabled\_sso  disabled\_sso  enabled\_sso\_directory  disabled\_sso\_directory  enabled\_mfa\_requirement  disabled\_mfa\_requirement | Vitess, Postgres |
| organization\_custom\_role | created  updated  deleted | Vitess, Postgres |
| organization\_invitation | created  deleted | Vitess, Postgres |
| organization\_membership | created  updated\_role | Vitess, Postgres |
| organization\_team | created  deleted  added\_member  left  removed\_member | Vitess, Postgres |
| postgres\_role | created  deleted | PostgreSQL |
| regional\_failover\_event | created  deleted | Vitess, Postgres |
| service\_token | created  deleted  updated\_bulk\_database\_access  token\_leaked | Vitess, Postgres |
| user | created  deleted  signed\_in | Vitess, Postgres |

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
