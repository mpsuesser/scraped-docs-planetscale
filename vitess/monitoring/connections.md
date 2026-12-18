---
url: https://planetscale.com/docs/vitess/monitoring/connections
title: "Connections"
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

# Inspect live Vitess connections

> Watch the live MySQL process list on a Vitess primary tablet, and cancel a query or terminate a connection from the PlanetScale CLI.

This page covers Vitess.

Postgres version: [Postgres](https://planetscale.com/docs/postgres/monitoring/connections.md)

## Overview

The `pscale branch connections` command shows what is running on a Vitess database branch right now: the
active sessions on a primary tablet, what each is executing, and how long it has been running. If a
session is stuck, you can cancel its query or terminate the connection directly.

[See what's happening in your database RIGHT NOW](https://www.youtube-nocookie.com/embed/j67zO-MixK0?rel=0)

It is the live equivalent of running `SHOW FULL PROCESSLIST` and `KILL` against a primary, without
opening a MySQL shell or holding database credentials. The command detects the branch engine
automatically; this guide covers Vitess branches. For Postgres, see
[Inspect live Postgres connections](https://planetscale.com/docs/postgres/monitoring/connections.md).

There are two ways to use it:

* **Interactively**, with `pscale branch connections top` — a terminal UI for watching activity live and
  taking action from the keyboard.
* **From scripts or AI agents**, with `pscale branch connections show` plus the `kill` command —
  one-shot, structured output designed to be safe to automate.

The full command and flag reference lives in the [`connections` CLI reference](../../cli/connections.md).

## Scope and limitations

For Vitess, `connections` targets one keyspace and one shard. If a branch has more than one keyspace, or a keyspace is
sharded, pass `--keyspace` and `--shard` to choose the tablet. An interactive `top` prompts you to
pick when a target is missing.

## Watch live activity with `top`

Run `top` in an interactive terminal to launch the live view:

```bash theme={null}
pscale branch connections top <database> <branch>
```

Target a specific keyspace and shard:

```bash theme={null}
pscale branch connections top <database> <branch> --keyspace <keyspace> --shard <shard>
```

The view refreshes about once per second; press `space` to pause. You can scrub back through the
recent in-memory history without leaving the live view: `[` and `]` step one sample at a time, `{` and
`}` jump to the oldest or newest, and `}` returns to live-follow.

### Reading the table

Each row is one session on the primary tablet, sorted by duration with the longest-running first. The
columns are:

| Column | Meaning |
| :- | :- |
| (marker) | `▶` marks the selected row. |
| `PID` | The MySQL thread ID — the connection's identity. |
| `TABLET` | The tablet the session is running on (shown on wider terminals). |
| `STATE` | The session's command/state, for example `Query` or `Query/running`. |
| `DURATION` | How long the session has been running its current work. |
| `USER` | The session's MySQL user. |
| `DB` | The session's current database. |
| `QUERY` | A preview of the current statement. |

### Inspecting a session

Press `enter` on a row to open the detail view. It shows the session's full metadata — `pid`,
`tablet`, `state`, `duration`, `user`, `database`, `client_addr`, `connection_id`, and `query_id` —
followed by the complete statement text, scrollable and never truncated. Press `esc` to go back, and
`?` at any time for the in-app key reference.

### Capture and replay

You can record a session to a trace file and review it later:

```bash theme={null}
# record while you watch
pscale branch connections top <database> <branch> --capture trace.jsonl

# or record headlessly, e.g. during an incident
pscale branch connections top <database> <branch> --capture trace.jsonl --duration 30m

# replay the trace in the same UI
pscale branch connections top --replay trace.jsonl
```

In the live view, press `C` to start or stop capturing on the fly. The same `[ ] { }` history keys work
in replay to move through the recording.

## Take action on a connection

Vitess sessions support two actions:

| Action | TUI key | What it does |
| :- | :- | :- |
| **Cancel query** | `c` | Runs `KILL QUERY` against the session's `query_id`. The connection stays open; only the running statement is interrupted. |
| **Terminate** | `shift+K` | Runs `KILL` against the session's `connection_id`. The whole connection is dropped. |

In the TUI, the action applies to the selected session and asks for confirmation (`y`/`N`) before it
runs. There is no transaction-level kill for Vitess.

## Inspect and act from scripts or AI agents

For automation — including AI agents that cannot drive an interactive UI — use `show` with
`--format json`, then act with the IDs it returns.

```bash theme={null}
pscale branch connections show <database> <branch> --keyspace commerce --shard -80 --format json
```

For a Vitess branch, the envelope reports `"database_kind": "mysql"` and a `topology` object with the
`keyspace`, `shard`, and `tablet` the rows came from. Each connection carries tablet-qualified
`connection_id` and `query_id` values (for example `zone1-1001-101`). Pass those to the action
commands:

```bash theme={null}
pscale branch connections kill <database> <branch> <query_id> --query   # KILL QUERY
pscale branch connections kill <database> <branch> <connection_id>      # KILL
```

> [!WARNING]
>
> The action sub-commands take effect immediately and have **no confirmation prompt** — the confirmation only exists in
> the interactive TUI. Always target a session by the `query_id` or `connection_id` from a recent `show`.

## Permissions

Access to Connections is tied to your user account and your role on the database, and what you can do
depends on whether the branch is a [production branch](https://planetscale.com/docs/vitess/schema-changes/branching.md). It is
available to signed-in users (for the CLI, authenticate with `pscale auth login`), not to service
tokens.

There are two levels of access:

* **View** — see the connection list and the `top` view.
* **Act** — cancel a query or terminate a connection.

Production branches are gated more tightly than development branches:

| Role | View dev | Act dev | View production | Act production |
| :- | :-: | :-: | :-: | :-: |
| Organization Member | ✓ | ✓ | | |
| Organization Analyst | ✓ | ✓ | ✓ | |
| Organization Administrator | ✓ | ✓ | ✓ | ✓ |
| Database Administrator (for that database) | ✓ | ✓ | ✓ | ✓ |

In short: any organization member can view and act on development branches; viewing a production branch requires Analyst or higher; acting on a production branch requires Administrator. `Database Administrator` access can be granted directly or through a [team](https://planetscale.com/docs/security/teams.md) — everyone on a team that includes the database has `Database Administrator` access to it.

If you do not have the required role, the command returns a permission error (HTTP 403) for the action you attempted. See [Access control](https://planetscale.com/docs/security/access-control.md) for the full role and team model.

## How fresh the data is

`connections` polls about once per second. Each refresh runs `SHOW FULL PROCESSLIST` on the primary
tablet, so on a very busy primary you can raise `--interval` to poll less often. The `captured_at`
timestamp, and the freshness indicator in the TUI header, always tell you how old the current snapshot
is.

## What the data maps to

If you know MySQL, these map to what you would expect:

* A **connection** (or session) is a MySQL thread, identified by its `PID`.
* A **query** is the statement that connection is currently running. Cancel it with `kill --query`
  (`KILL QUERY`).
* A **tablet** is the primary serving the keyspace and shard you targeted. The `connection_id` and
  `query_id` are qualified by it.

## Related documentation

> [card] [connections CLI reference](https://planetscale.com/docs/cli/connections.md)

> [card] [Query Insights](https://planetscale.com/docs/vitess/monitoring/query-insights.md)

> [card] [PlanetScale CLI environment setup](https://planetscale.com/docs/cli/planetscale-environment-setup.md)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
