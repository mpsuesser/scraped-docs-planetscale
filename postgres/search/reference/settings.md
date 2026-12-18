---
url: https://planetscale.com/docs/postgres/search/reference/settings
title: "Settings"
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

# Settings

> Postgres settings that control TIN.

This page covers Postgres.

These are ordinary Postgres GUCs (`SET`, `ALTER DATABASE … SET`, or `postgresql.conf`). Defaults are tuned for good performance, and you usually do not need to change them.

| Setting | Default | Notes |
| - | - | - |
| `tin.enable_custom_scan` | `on` | When `off`, falls back to generic index scanning (troubleshooting / comparison). |
| `tin.index_maintenance_mode` | `background` | How index maintenance runs: `background`, `foreground` (in the writing session), or `manual` (no automatic maintenance). |
| `tin.build_io_concurrency` | `0` (auto) | Caps concurrent disk I/O during `CREATE INDEX` / `REINDEX`. `1` serializes build I/O. |
| `tin.rss_baseline` | server-derived (MB) | Per-worker RSS estimate used when planning build parallelism. |
| `tin.maintenance_jobs_per_db` | `0` | How many of its own database's maintenance jobs a cluster-wide maintenance worker finishes before yielding to another database with queued work. `0` drains the current database first. Set it in `postgresql.conf` or with `ALTER SYSTEM`. A session `SET` is rejected. |
| `tin.track_page_reuse_stats` | `off` | When `on`, `EXPLAIN ANALYZE` reports distinct vs repeated index page reads. |

## Debug settings

The `tin.debug_*` settings are for debugging and testing TIN, not for production use. Each one forces a planning choice the cost model would otherwise make, so that an alternative plan can be measured. They never change query results, and a query shape that would be incorrect is still refused. All of them are session-level (`SET`) and default to following the cost model.

| Setting | Values | Default | Notes |
| - | - | - | - |
| `tin.debug_force_boolean_family` | `auto`, `fused`, `factored` | `auto` | For a query over several TIN indexes, force one combined scan (`fused`) or separate scans joined with boolean operators (`factored`). |
| `tin.debug_force_topk` | `auto`, `topk`, `exhaustive` | `auto` | For `ORDER BY tin.score(ctid) DESC LIMIT k`, force the bounded top-k scan or an exhaustive scored scan. |
| `tin.debug_force_multi_index_drive` | `auto`, `sparse`, `stripe` | `auto` | For a query over several TIN indexes, drive from the rarest required term (`sparse`) or evaluate by block range (`stripe`). |
| `tin.debug_force_conjunction_mode` | `auto`, `generic`, `pushdown`, `noadaptive` | `auto` | Override how an `AND` between a text predicate and another indexed predicate is executed. `noadaptive` only disables the adaptive verifier. |
| `tin.debug_force_visibility` | `auto`, `streaming`, `sorted` | `auto` | Where a count-only `AND` can check row visibility in streaming or sorted order, force one. |
| `tin.debug_disable_count_pushdown` | `on`, `off` | `off` | Disable the index-answered `count(*)` path so a plain aggregate over a scan runs instead. |
| `tin.debug_disable_index_probe` | `on`, `off` | `off` | Disable probing a btree index alongside the text search; mixed predicates fall back to a TIN scan with Postgres filters. |
| `tin.debug_force_parallel` | `on`, `off` | `off` | Drop serial plans that have a parallel sibling so the parallel plan is chosen, including on tables too small to qualify otherwise. |

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
