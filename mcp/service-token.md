---
url: https://planetscale.com/docs/mcp/service-token
title: "Service Token"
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

# Authenticate the MCP server with a service token

> Use a PlanetScale service token to authenticate the hosted MCP server in CI, headless agents, and clients that send a custom HTTP header

Available for Vitess and Postgres.

OAuth is the default for the [hosted MCP server](https://planetscale.com/docs/mcp-server.md). Use a [service token](https://planetscale.com/docs/api/service-tokens.md) when you cannot complete a browser login, such as CI or a headless agent.

The hosted MCP server accepts the token secret as a Bearer token.

1. Create a service token in your organization settings.
2. Copy the **token** value. It starts with `pscale_tkn_`. Do not use the token ID, and do not send `id:secret`.
3. Grant only the [organization and database permissions](https://planetscale.com/docs/api/service-tokens.md#assign-service-token-permissions) you want the MCP tools to have. Leave the rest off.
4. Set `PLANETSCALE_API_TOKEN` to that token value in the environment where the client runs.
5. Send it as `Authorization: Bearer pscale_tkn_...` to `https://mcp.pscale.dev/mcp/planetscale`.

The same header works for the insights-only server: `https://mcp.pscale.dev/mcp/planetscale-insights-only`.

> [!WARNING]
>
> Use the token secret only. `Authorization: Bearer <id>:<secret>` is rejected. Do not commit the token in a config file.

Claude.ai, Claude for desktop, Claude Managed Agents, and Notion authenticate with OAuth only. They do not accept a service token header.

## IP restrictions

If the token has [IP restrictions](https://planetscale.com/docs/api/service-tokens.md#ip-restrictions), list the addresses your MCP client connects from. The restrictions apply to your client's address, not the MCP server's.

## Permissions

The organization **MCP query access** setting applies when someone authorizes an MCP client with OAuth. It does not limit a service token. The token's own permissions do.

The MCP server calls the PlanetScale API with the token you send. Each tool fails if the token is missing the permission for that API call. Grant the smallest set that covers the tools you want.

Add organization permissions on the token, then add database permissions on each database the token should see, or use [permissions for all databases](https://planetscale.com/docs/api/service-tokens.md#add-permissions-for-all-databases).

### Read-only access

This covers listing organizations, databases, branches, schema, Insights, schema recommendations, and branch metrics. It does not allow SQL execution.

**Organization**

* `read_organization`
* `read_databases`

**Database**

* `read_database`
* `read_branch`

`read_database` returns metadata about a database (name, state, default branch). It does not connect to MySQL or Postgres, and it does not run queries. Connecting and executing SQL requires the `connect_*` permissions below.

`read_databases` lets the token list every database in the organization. If you only want one database, skip `read_databases` and grant `read_database` plus `read_branch` on that database only.

Add `read_deploy_request` on the database if you want the deploy request tools.

Add `read_invoices` on the organization if you want the invoice tools. Add `read_payment_method` to view the saved card, and `write_payment_method` to start Checkout or confirm a setup.

### Read queries

Add these database permissions on top of the read-only set. The MCP server creates a short-lived reader password or Postgres role, runs the query, then deletes the credential.

* `connect_branch` (development branches)
* `connect_production_read_only_branch` (production branches)
* `delete_branch_password` (development branches)
* `delete_production_read_only_branch_password` (production branches)

If you only query production, you can leave off `connect_branch` and `delete_branch_password`. If you only query development branches, leave off the production pair. `delete_production_branch_password` also works for deleting reader credentials on production.

Do not grant `connect_production_branch`. That permission can create write credentials on production.

### Write queries

`execute_write_query` creates an admin or write role, so it needs the full connect permissions, not the read-only ones.

Add these on top of the read-only set:

* `connect_branch`
* `connect_production_branch`
* `delete_branch_password`
* `delete_production_branch_password`

The full connect permissions can also run read queries. You do not need the read-only connect pair if you already grant these.

> [!WARNING]
>
> Write query permissions can run `INSERT`, `UPDATE`, `DELETE`, and DDL. Only grant them on databases where that is acceptable.

### Tool permissions

| Tools | Organization permissions | Database permissions |
| - | - | - |
| `list_organizations` | None. Any valid token can list the organization it belongs to. | |
| `get_organization`, `list_organization_regions`, `list_organization_cluster_sizes` | `read_organization` | |
| `list_databases`, `get_database` | `read_databases` to see every database. Otherwise grant `read_database` on each database. | `read_database` |
| `list_branches`, `get_branch`, `get_branch_schema`, `get_branch_metrics`, `get_postgres_logs` | | `read_branch` |
| `list_dedicated_read_replicas`, `get_dedicated_read_replica`, `list_dedicated_read_replica_changes` | | `read_branch` |
| `list_deploy_requests`, `get_deploy_request`, `list_deploy_operations` | | `read_deploy_request` |
| `list_branch_backups` | `read_backups` also works on the organization | `read_database`, `read_branch`, and `read_backups` |
| `list_branch_live_connections`, `update_billing_email` | Not available with service tokens. Use OAuth. | |
| `get_branch_insights`, `list_schema_recommendations` | `read_databases` also works in place of `read_database` | `read_database` and `read_branch` |
| `list_query_error_patterns`, `list_query_error_executions` | `read_databases` also works in place of `read_database` | `read_database` and `read_branch` |
| `list_query_tags`, `get_query_tag`, `list_query_tag_summaries` | `read_databases` also works in place of `read_database` | `read_database` and `read_branch` |
| `list_invoices`, `list_invoice_line_items` | `read_invoices` | |
| `get_payment_method` | `read_payment_method` | |
| `update_payment_method`, `get_payment_method_setup` | `write_payment_method` | |
| `execute_read_query` | | Read-only set, plus the read-query connect and delete permissions above |
| `execute_write_query` | | Read-only set, plus the write-query connect and delete permissions above |
| `search_documentation`, `submit_mcp_feedback`, `ask_documentation_question` | None | None |
| `list_insights_agent_runs`, `get_insights_agent_run`, `list_insights_agent_schedules`, `submit_insights_agent_feedback` | | `read_insights_agent` |
| `start_insights_agent_run`, `cancel_insights_agent_run`, `update_insights_agent_schedule` | | `write_insights_agent` |

Query, billing, and feedback tools, and the Insights Agent start, cancel, and schedule tools, are on the full MCP server only. The insights-only server still lists and shows Insights Agent runs and schedules.

## Client configuration

> [tab] Cursor
>
> Add the header to `.cursor/mcp.json` or `~/.cursor/mcp.json`. Cursor and the Cursor CLI (`agent`) read `PLANETSCALE_API_TOKEN` from the environment at connect time.
>
> ```json .cursor/mcp.json theme={null}
> {
>   "mcpServers": {
>     "planetscale": {
>       "url": "https://mcp.pscale.dev/mcp/planetscale",
>       "headers": {
>         "Authorization": "Bearer ${env:PLANETSCALE_API_TOKEN}"
>       }
>     }
>   }
> }
> ```

> [tab] Claude Code
>
> ```bash theme={null}
> claude mcp add --transport http "planetscale" https://mcp.pscale.dev/mcp/planetscale \
>   --header "Authorization: Bearer ${PLANETSCALE_API_TOKEN}"
> ```
>
> The shell expands the variable when you run the command, so the token is written into your Claude MCP config. Don't commit that file.

> [tab] Codex
>
> Codex reads the env var name and sends it as a Bearer token. The variable should be the `pscale_tkn_...` secret, not `Bearer ...`.
>
> ```bash theme={null}
> codex mcp add planetscale \
>   --url https://mcp.pscale.dev/mcp/planetscale \
>   --bearer-token-env-var PLANETSCALE_API_TOKEN
> ```
>
> Or in `~/.codex/config.toml`:
>
> ```toml theme={null}
> [mcp_servers.planetscale]
> url = "https://mcp.pscale.dev/mcp/planetscale"
> bearer_token_env_var = "PLANETSCALE_API_TOKEN"
> ```

> [tab] VS Code
>
> Add the header to `.vscode/mcp.json`. VS Code reads `PLANETSCALE_API_TOKEN` from the environment at connect time.
>
> ```json .vscode/mcp.json theme={null}
> {
>   "servers": {
>     "planetscale": {
>       "type": "http",
>       "url": "https://mcp.pscale.dev/mcp/planetscale",
>       "headers": {
>         "Authorization": "Bearer ${env:PLANETSCALE_API_TOKEN}"
>       }
>     }
>   }
> }
> ```

> [tab] Antigravity
>
> ```bash theme={null}
> agy mcp add --type http \
>   --header "Authorization: Bearer ${PLANETSCALE_API_TOKEN}" \
>   planetscale https://mcp.pscale.dev/mcp/planetscale
> ```
>
> The shell expands the variable when you run the command, so the token is written into `~/.gemini/config/mcp_config.json`. Don't commit that file.

> [tab] OpenCode
>
> Set `oauth` to `false` so OpenCode uses the header instead of starting a browser login.
>
> ```json ~/.config/opencode/opencode.json theme={null}
> {
>   "$schema": "https://opencode.ai/config.json",
>   "mcp": {
>     "planetscale": {
>       "type": "remote",
>       "url": "https://mcp.pscale.dev/mcp/planetscale",
>       "oauth": false,
>       "headers": {
>         "Authorization": "Bearer {env:PLANETSCALE_API_TOKEN}"
>       }
>     }
>   }
> }
> ```

## Troubleshooting

If a tool returns `invalid_token`, the header is the wrong shape. Send `Authorization: Bearer pscale_tkn_...` (the token secret only). The token ID, or `id:secret`, is rejected.

If a tool returns permission denied, the token is missing the grant for that API call. Add the permission from the table above.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
