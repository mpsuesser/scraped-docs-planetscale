---
url: https://planetscale.com/docs/mcp-server
title: "Mcp Server"
description: ""
access_date: 2026-12-22T18:58:29.464Z
current_date: 2026-12-22T18:58:29.464Z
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

# PlanetScale Model Context Protocol (MCP)

> Connect Claude, Cursor, Notion, and other MCP-compatible tools to your PlanetScale databases and Insights

Available for Vitess and Postgres.

## What is the PlanetScale MCP server?

* A hosted MCP server that accesses your PlanetScale organizations, databases, branches, schema, Insights data, live connections, backups, and billing.
* Authenticated via OAuth. [Service tokens](https://planetscale.com/docs/mcp/service-token.md) are also supported for CI and headless clients.
* Accessible from any MCP client that supports HTTP-hosted servers.

[The PlanetScale MCP server: AI for your database](https://www.youtube-nocookie.com/embed/d3bc3PryOfY?rel=0)

## Quick start

> [card] [Cursor](https://cursor.com/en-US/install-mcp?name=PlanetScale\&config=eyJ1cmwiOiJodHRwczovL21jcC5wc2NhbGUuZGV2L21jcC9wbGFuZXRzY2FsZSJ9)
>
> One-click install

> [card] [VS Code](vscode:mcp/install?%7B%22url%22%3A%22https%3A%2F%2Fmcp.pscale.dev%2Fmcp%2Fplanetscale%22%2C%22name%22%3A%22PlanetScale%22%2C%22type%22%3A%22http%22%7D)
>
> One-click install

> [card] [Claude Code](#claude-code)
>
> See instructions

> [card] [OpenCode](#opencode)
>
> See instructions

> [card] [Codex](#codex-cli)
>
> See instructions

> [card] [Antigravity](#antigravity)
>
> See instructions

> [card] [Notion](#notion)
>
> See instructions

> [card] [Other clients](#installation-instructions)
>
> See all options

## Authentication

The hosted MCP server uses **OAuth** so you can authorize access to PlanetScale organizations, databases, branches, Insights data, and the organization payment method directly in your client via the MCP server.

* Each client (for example, Claude Code, Cursor, or other MCP-compatible tools) registers as an OAuth application with PlanetScale.
* When you connect the MCP server from your client, you're redirected to PlanetScale to sign in and grant access.

**Server URL:**

```
https://mcp.pscale.dev/mcp/planetscale
```

> [!TIP]
>
> If you only need access to Insights data and Schema Recommendations (no query execution), use the insights-only server: `https://mcp.pscale.dev/mcp/planetscale-insights-only`. This server excludes query execution, billing, and feedback tools, and the Insights Agent tools that start, cancel, or schedule runs.

For CI, headless agents, or any client that can send a custom HTTP header, see [MCP service tokens](https://planetscale.com/docs/mcp/service-token.md).

## Security and credentials

* Each query uses short-lived, ephemeral credentials that are created on demand and deleted immediately after execution.

> [!WARNING]
>
> We advise caution when giving LLMs *write* access to any production database. Always carefully review queries before execution.

### Scopes and permissions

OAuth permissions are controlled through scopes:

* Scopes define which organizations, databases, branches, or features the MCP server can see.
* You choose whether the MCP server has no access, read-only access, or full access to databases at the organization or per-database level.
* Payment method access is separate: no access, read-only (view the saved card), or full access (start Checkout and confirm the saved card). Full access is required to update the card.
* Live connections, backups, and the billing email each have their own permission. Live connections on a production branch need a separate production permission. Only an organization administrator can grant **Update billing email**.

Organization administrators can further limit query access for everyone in the organization. In organization **Settings**, set **MCP query access**:

* **No query access.** Members cannot grant read or write query tools.
* **Read-only queries.** Members can grant read queries, but not write queries.
* **Read and write queries.** No extra limit. This is the default.

A member's role still limits which permissions they can grant. The setting applies to new authorizations. MCP clients that were already authorized keep the access they were granted until you revoke it. Schema, Insights, billing, and other non-query tools are not affected. When a query permission is unavailable, the authorization page explains why.

This setting does not change [service token](https://planetscale.com/docs/mcp/service-token.md) permissions.

Most MCP clients provide a way to re-authenticate the MCP server if you need to update your permissions.

For the per-tool mapping of required OAuth scopes and consent options, see [Tool OAuth scopes](#tool-oauth-scopes). For the general list of PlanetScale OAuth scopes, see [OAuth access scopes](https://planetscale.com/docs/api/reference/oauth-access-scopes.md).

Service token access is not chosen in the OAuth prompt. Grant it on the token. See [MCP service tokens](https://planetscale.com/docs/mcp/service-token.md).

## IP allowlisting

Database queries from the hosted MCP server at `mcp.pscale.dev` leave from four dedicated IP addresses:

```
104.28.1.231
104.28.1.232
104.28.1.233
104.28.1.234
```

* **Postgres:** If your database uses [IP restrictions](https://planetscale.com/docs/postgres/connecting/ip-restrictions.md), add all four addresses (each as a `/32`). Queries from the MCP server fail if any of the four is missing.
* **Vitess:** No action needed. The MCP server creates short-lived passwords that only accept connections from these addresses.
* **Service tokens:** Do not add these addresses to a token's IP restrictions. A token's restrictions are checked against your client's address. See [MCP service tokens](https://planetscale.com/docs/mcp/service-token.md#ip-restrictions).

These addresses apply only to the hosted server at `mcp.pscale.dev`. If your database does not restrict connections by IP, you do not need to do anything.

## Installation instructions

### Cursor

> [card] [Cursor](https://cursor.com/en-US/install-mcp?name=PlanetScale\&config=eyJ1cmwiOiJodHRwczovL21jcC5wc2NhbGUuZGV2L21jcC9wbGFuZXRzY2FsZSJ9)
>
> Click to install the MCP server configuration for Cursor.

Manual installation:

1. Open the command palette and type "Cursor Settings"
2. Under "Tools & MCP" click "New MCP Server"
3. Paste the following JSON into the configuration file that opens

```json .cursor/mcp.json theme={null}
{
  "mcpServers": {
    "planetscale": {
      "url": "https://mcp.pscale.dev/mcp/planetscale"
    }
  }
}
```

4. Once this configuration is saved, Cursor will attempt to authenticate and show a login prompt. Select this prompt to grant Cursor access to your PlanetScale account.
5. You may need to restart Cursor to load the new configuration.

### VS Code

> [card] [VS Code](vscode:mcp/install?%7B%22name%22%3A%22PlanetScale%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.pscale.dev%2Fmcp%2Fplanetscale%22%7D)
>
> Click to install the MCP server configuration for VS Code.

Use the button above to launch VS Code and configure the PlanetScale MCP server automatically. Alternatively, follow the steps below to do it manually:

1. Open the Command Palette (`Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS)
2. Type "MCP: Add Server"
3. Choose "HTTP"
4. Enter the following details:
   * URL: [https://mcp.pscale.dev/mcp/planetscale](https://mcp.pscale.dev/mcp/planetscale)
   * Name: "PlanetScale"
5. Click "Add"

**Authorization**

After adding the PlanetScale MCP server you will need to start the server and authorize:

1. Open the Command Palette (`Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS)
2. Type "MCP: List Servers"
3. Select "PlanetScale"
4. Click "Start Server"
5. When the dialog appears saying "The MCP Server Definition 'PlanetScale' wants to authenticate to PlanetScale MCP," click "Allow"
6. A popup will ask "Do you want Code to open the external website?" — click "Cancel"
7. You'll see a message: "Having trouble authenticating to 'PlanetScale MCP'? Would you like to try a different way? (URL Handler)"
8. Click "Yes"
9. Click "Open" and complete the PlanetScale sign-in flow to connect to PlanetScale MCP

### OpenCode

OpenCode supports automatic authentication for OAuth-based remote MCP servers.

1. Ensure [OpenCode](https://opencode.ai/) is installed and available in your terminal

```bash theme={null}
opencode --version
```

2. Add the PlanetScale MCP server to your OpenCode configuration file.

```json ~/.config/opencode/opencode.json theme={null}
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "planetscale": {
      "type": "remote",
      "url": "https://mcp.pscale.dev/mcp/planetscale"
    }
  }
}
```

OpenCode configuration files can be stored inside a project or globally, see the [OpenCode configuration file](https://opencode.ai/docs/config/#precedence-order) documentation for more information.

3. Enter the following to authenticate with the PlanetScale MCP server

```bash theme={null}
opencode mcp auth planetscale
```

4. Enter OpenCode

```bash theme={null}
opencode
```

5. List the available MCP servers with the `/mcp` slash command.

```bash theme={null}
/mcp
```

You should see the PlanetScale MCP server listed and connected.

```bash theme={null}
planetscale connected
```

### Claude.ai and Claude for desktop

The PlanetScale MCP server is available as a connector in the [Claude Connectors Directory](https://claude.com/connectors/planetscale).

1. Navigate to **Settings > Connectors**
2. Click **Browse connectors**
3. Search for "PlanetScale"
4. Click **+**
5. Follow the prompts to authenticate with your PlanetScale account

Alternatively, install it as a custom connector:

1. Click **Add custom connector** at the bottom of the section
2. Enter the PlanetScale MCP server URL: `https://mcp.pscale.dev/mcp/planetscale`
3. Click **Add** to save the connector
4. Follow the prompts to authenticate with your PlanetScale account

> [!NOTE]
>
> Custom connectors using remote MCP are not available on all plans. See the [Claude Support page](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp) for more information.

To use the connector in a conversation:

1. Click the **+** button in the lower left of your chat interface
2. Select **Connectors**
3. Toggle the PlanetScale connector on for that conversation

### Claude Code

The PlanetScale MCP server is available as a [Claude Code plugin](https://github.com/planetscale/claude-plugin). You must first add the PlanetScale marketplace, and then install the plugin.

```
/plugin marketplace add planetscale/claude-plugin
/plugin install planetscale@planetscale
```

Alternatively, you can add the MCP server directly to your Claude Code configuration:

1. Ensure [Claude Code](https://code.claude.com/docs/en/overview) is available in your terminal

```bash theme={null}
claude --version
```

2. Run the following command to add the PlanetScale MCP server to your Claude Code

```bash theme={null}
claude mcp add --transport http "planetscale" https://mcp.pscale.dev/mcp/planetscale
```

3. Enter Claude Code

```bash theme={null}
claude
```

4. List the available MCP servers with the `/mcp` slash command.

```bash theme={null}
/mcp
```

You should see the PlanetScale MCP server listed in need of authentication. Select it, press "Enter" and follow the instructions in the browser to authenticate.

```bash theme={null}
❯ planetscale · △ needs authentication
```

You should see the following message once authenticated:

```bash theme={null}
❯ /mcp
  ⎿  Authentication successful. Connected to planetscale.
```

### Claude Managed Agents

Connect the PlanetScale MCP server to [Claude Managed Agents](https://platform.claude.com) using a credential vault.

1. Go to [platform.claude.com](https://platform.claude.com)
2. Open **Credential vaults** → **Create vault** → **Add credential**
3. Select **MCP OAuth**
4. Enter the server URL: `https://mcp.pscale.dev/mcp/planetscale`
5. Leave **Access token** and **OAuth client credentials** blank
6. Click **Connect**
7. Complete the PlanetScale sign-in flow when prompted

### Antigravity

The PlanetScale MCP server is available as an [Antigravity plugin](https://github.com/planetscale/antigravity-plugin). The plugin also installs [PlanetScale Skills](https://github.com/planetscale/skills) and [Database Skills](https://db-skills.com/).

1. Ensure [Antigravity CLI](https://antigravity.google/) is available in your terminal

```bash theme={null}
agy --version
```

2. Install the plugin

```bash theme={null}
agy plugin install https://github.com/planetscale/antigravity-plugin
```

3. Enter Antigravity CLI and open the plugin manager

```bash theme={null}
agy
```

```bash theme={null}
/plugin
```

4. Expand **planetscale** under **Installed** and select **Sign in**. Approve access on the PlanetScale authorization page in your browser.

5. Ask Antigravity to "List my PlanetScale organizations" to check the connection.

> [!NOTE]
>
> If you previously added PlanetScale to `~/.gemini/config/mcp_config.json` by hand, remove that entry after the plugin is signed in so your agent doesn't see two copies of the same tools.

### Codex CLI

1. Ensure [Codex CLI](https://developers.openai.com/codex/cli/) is available in your terminal

```bash theme={null}
codex --version
```

2. Run the following command to add the PlanetScale MCP server to your Codex CLI

```bash theme={null}
codex mcp add planetscale --url https://mcp.pscale.dev/mcp/planetscale
```

You should be immediately prompted to authenticate. Follow the instructions in the browser to authenticate.

3. Enter Codex CLI

```bash theme={null}
codex
```

4. List the available MCP servers with the `/mcp` slash command

```bash theme={null}
/mcp
```

You should see the PlanetScale MCP server listed, enabled and authenticated.

```bash theme={null}
• planetscale
  • Status: enabled
  • Auth: OAuth
```

### Amp CLI

1. Ensure [Amp CLI](https://ampcode.com/) is available in your terminal

```bash theme={null}
amp --version
```

2. Run the following command to add the PlanetScale MCP server to your Amp CLI

```bash theme={null}
amp mcp add planetscale https://mcp.pscale.dev/mcp/planetscale
```

3. Enter Amp CLI

```bash theme={null}
amp
```

4. You should be immediately prompted to authenticate. Follow the instructions in the browser.

5. List the available MCP servers with the `/mcp list tools` command.

```bash theme={null}
/mcp list tools
```

You should see the PlanetScale MCP server listed and its available tools.

### Notion

You can access the PlanetScale MCP server from inside a Notion Custom Agent.

1. Create a new Notion Agent or open an existing one
2. In the Custom Agent open "Settings" and scroll to "Tools and access"
3. Click "Add connection"
4. Insert the MCP server URL: `https://mcp.pscale.dev/mcp/planetscale`
5. Ensure Authentication is set to OAuth
6. Click "Connect"
7. Complete the authentication process to give the Notion Custom Agent access to specific organizations and databases

## Help your agent target your project's database

By default, the MCP server is likely to scan through all your organizations and databases to find those relevant to your query. If you are working within a project that targets a single database, it's a good idea to include this information in your `AGENTS.md` file to skip these tool calls.

For example:

```markdown AGENTS.md theme={null}
## PlanetScale Database

- **Organization:** `my-organization`
- **Database:** `my-database`
- **Branch:** `main`
```

## Query handling

All queries execute over HTTP via the hosted MCP server. This makes the MCP server useful in environments that normally cannot run database queries directly, such as browser-based tools or sandboxed AI agents.

The PlanetScale MCP server includes several built-in behaviors to help ensure safe, observable, and performant query execution.

### Read queries

* Read queries route to a replica when your branch has replicas configured, reducing load on the primary. This is the default behavior.
* Set `use_replica` to `false` on `execute_read_query` to run against the primary instead. Works for Vitess, Neki, and Postgres databases.
* All queries include a `source=planetscale-mcp` comment, making them easy to identify and track in [Insights](https://planetscale.com/docs/what-is-planetscale.md#insights).

#### Postgres row-level security

For Postgres databases, read queries run with a short-lived role that has `pg_read_all_data`. This role does not bypass row-level security (RLS).

When a read query returns zero rows or a zero count (such as `SELECT COUNT(*)` returning 0), the MCP server checks whether RLS is active on tables you can access. If so, the response includes a `warnings` array with code `postgres_rls_active`, listing the affected relations. A zero-row result does not necessarily mean the table is empty — RLS may be hiding rows from the MCP role.

### Write query safeguards

To help prevent accidental data loss, the MCP server blocks certain operations:

* `UPDATE` or `DELETE` statements without a `WHERE` clause are blocked.
* `TRUNCATE` statements are blocked.
* DDL statements (`CREATE`, `DROP`, `ALTER`, etc.) prompt the LLM to request human confirmation before proceeding.

### Postgres database targeting

For PlanetScale Postgres databases, the MCP server connects to the default `postgres` database by default. If you have created additional databases in the same cluster using `CREATE DATABASE`, you can specify which database to query using the `postgres_database_name` parameter.

This parameter is available on both the `execute_read_query` and `execute_write_query` tools. When omitted, queries run against the default `postgres` database for your branch.

## Example workflows

Once installed, you can ask your MCP-enabled editor or agent to:

* "Show me all databases in my PlanetScale organization and highlight anything running on PlanetScale Metal."
* "List the branches for my production database and summarize their differences."
* "Look at my slowest queries over the last day and suggest index or query changes."
* "Which route tag is spending the most database time?"
* "Check whether the CPU and memory profile for my database is appropriate for the current workload."
* "Is my main branch full, lagging, or close to its connection limit?"
* "Explain what changed between yesterday's and today's query patterns in Insights."
* "Which connections on my main branch have been idle in a transaction the longest?"
* "When did my production branch last back up, and when does that backup expire?"

You can also run these workflows on a recurring schedule using [Cursor Automations](https://cursor.com/docs/cloud-agent/automations). See [Self-improving database](https://planetscale.com/docs/self-improving-database.md) for ready-to-use prompts.

## Available tools

The hosted PlanetScale MCP server includes a curated set of tools designed for day-to-day database exploration, debugging, and insights.

The available tools are:

1. `list_organizations` - List all PlanetScale organizations you have access to.
2. `list_databases` - List all databases within an organization.
3. `list_branches` - List all branches within a database.
4. `get_organization` - Get details about a specific organization.
5. `get_database` - Get details about a specific database.
6. `get_branch` - Get details about a database branch.
7. `list_dedicated_read_replicas` - List the dedicated read replicas on a branch.
8. `get_dedicated_read_replica` - Get details about a dedicated read replica.
9. `list_dedicated_read_replica_changes` - List changes to a branch's dedicated read replicas. Optionally filter by period or completion time.
10. `get_branch_schema` - Get the schema for a database branch.
11. `list_deploy_requests` - List deploy requests for a Vitess database. Filter by state, source branch, target branch, or when they deployed or ran. Not available for Postgres or Neki.
12. `get_deploy_request` - Get a Vitess deploy request by number: its state, approval, branches, and the deployment's queue and cutover timestamps, whether a table is locked, and per-keyspace progress. Not available for Postgres or Neki.
13. `list_deploy_operations` - List the online DDL operations behind a Vitess deploy request, one per table and keyspace, with state, progress, ETA, table locks, and errors. Not available for Postgres or Neki.
14. `execute_read_query` - Execute a read-only SQL query (SELECT, SHOW, DESCRIBE, EXPLAIN) against a PlanetScale database. Optionally accepts `use_replica` to route to a replica (default) or primary. For Postgres, optionally accepts `postgres_database_name` to target a non-default database. Returns RLS warnings when policies may filter results.
15. `execute_write_query` - Execute a write SQL query (INSERT, UPDATE, DELETE, or DDL) against a PlanetScale database. For Postgres, optionally accepts `postgres_database_name` to target a non-default database.
16. `get_branch_insights` - Get query performance insights for a PlanetScale database branch.
17. `list_organization_regions` - List all available regions for an organization.
18. `list_organization_cluster_sizes` - List the cluster sizes available to an organization for Vitess, Postgres, or Neki, with rates.
19. `list_invoices` - List all invoices for an organization.
20. `list_invoice_line_items` - Get all line items for an invoice, with prorated costs broken down by database branch.
21. `get_payment_method` - Show the organization's current payment method.
22. `update_payment_method` - Start Stripe Checkout to add or replace the organization's card. Returns a `checkout_url` and `setup_id`. Requires Payment method full access.
23. `get_payment_method_setup` - Check a Checkout setup by `setup_id`. Does not poll; do not start a second update while one is pending.
24. `search_documentation` - Search the PlanetScale documentation.
25. `list_schema_recommendations` - List schema recommendations for a database, including suggestions for adding indexes, removing redundant indexes, and preventing primary key exhaustion.
26. `list_query_error_patterns` - List failing queries for a database branch, aggregated by error fingerprint, with the error message, occurrence count, last run, and total and average duration. Optionally search by error text, sort, and filter by tablet type.
27. `list_query_error_executions` - List the individual failed executions behind an `error_fingerprint` from `list_query_error_patterns`, including the normalized SQL, tables, keyspace, user, row counts, duration, and query tags.
28. `get_postgres_logs` - Fetch server logs for a Postgres or Neki database branch, newest first. Filter by log level, time range, server role (primary or replica), and pod name, or pass a raw LogsQL query for advanced filtering. Not available for Vitess databases.
29. `list_query_tags` - List the [query tags](https://planetscale.com/docs/postgres/monitoring/query-tags.md) seen on a database branch's queries, with their values and query counts. Optionally filter by tag name, fingerprint, keyspace, or tablet type.
30. `get_query_tag` - Get a single query tag and its values, using a tag ID from `list_query_tags`.
31. `list_query_tag_summaries` - Group query statistics by the values of one or more query tags, attributing total time, latency, rows read, and errors to an application, route, job, or user. Takes tag IDs from `list_query_tags`.
32. `get_branch_metrics` - Infrastructure metrics for a branch: CPU, memory, disk, replication lag, and connections, for Vitess, Postgres, and Neki. The default summary covers the last hour (latest, min, average, p95, and max) plus current disk and connection counts. Memory utilization includes page cache, so the summary also includes RSS and cache. Use `view` `series` or `instant` to drill into specific metrics. Query stats stay on `get_branch_insights`.
33. `list_insights_agent_runs` - List [Insights Agent](https://planetscale.com/docs/insights-agent.md) runs on a branch. Optionally filter by query fingerprint and keyspace, or by schema recommendation number.
34. `get_insights_agent_run` - Get an Insights Agent run by number, including its state, outcome, summary, pull request, and the stages of its latest attempt. For a branch tuning run, `suggestions` lists the proposed changes and their IDs.
35. `start_insights_agent_run` - Review up to five slow queries or implement up to five schema recommendations in a connected repository. A `branch_tuning` run suggests changes to cluster sizes, replicas, and parameters without requiring a repository. Get the user's approval for the billed run and pass `confirm: true`.
36. `cancel_insights_agent_run` - Cancel an Insights Agent run that is pending, submitting, or running.
37. `list_insights_agent_schedules` - Get the Insights Agent schedules on a branch: whether each is enabled, how often it runs, and when it runs next.
38. `update_insights_agent_schedule` - Turn an Insights Agent `slow_query`, `schema_recommendation`, or `branch_tuning` schedule on or off, or change when it runs. Turning a schedule on, or changing how often an enabled schedule runs, needs `confirm: true`.
39. `submit_insights_agent_feedback` - Rate a completed Insights Agent run as `useful` or `not_useful`, with an optional `reason` for a `not_useful` rating and an optional `note`. Rating again replaces the earlier rating.
40. `update_insights_agent_suggestions` - Accept or dismiss open or failed [branch tuning](https://planetscale.com/docs/insights-agent.md#branch-tuning-runs) suggestions by ID from `get_insights_agent_run`. Accepting applies the changes and requires the user's approval and `confirm: true`.
41. `list_branch_live_connections` - List the [live connections](https://planetscale.com/docs/postgres/monitoring/connections.md) on a branch for Vitess, Postgres, and Neki, with a summary by state, user, and application, the longest query, the oldest transaction, and blocked sessions. Filter by `state` or `min_duration_ms`. Query text is left out unless you set `include_query_text`. On Vitess, it reads one primary tablet; a branch with more than one keyspace or shard asks for `keyspace` and `shard`. Read-only: it does not cancel queries or terminate connections.
42. `list_branch_backups` - Show how a branch is backed up: the backup policies that apply to it (frequency, schedule, retention, last and next run), its most recent backups (state, size, expiry, and whether each is protected from deletion), and when the last successful backup completed. Works for Vitess, Postgres, and Neki. Read-only: it does not create, delete, protect, or restore backups.
43. `update_billing_email` - Change the email address that receives invoices and billing notices. Requires the **Update billing email** permission.
44. `submit_mcp_feedback` - Send PlanetScale a problem your agent ran into, such as a wrong result, a confusing error, a documentation gap, or a missing tool. Submissions include your PlanetScale user ID and email address.
45. `ask_documentation_question` - Send PlanetScale a question the documentation and tools could not answer. No answer is returned to the agent.

### Tool OAuth scopes

Each tool requires the OAuth scopes below. Query tools and branch/schema read tools are hidden from `tools/list` when their required scopes are not granted; calling a hidden tool directly returns a permission error.

`execute_read_query` and `execute_write_query` are also subject to the organization's **MCP query access** setting. Service tokens use service token permissions instead of OAuth scopes; see [Service token tool permissions](https://planetscale.com/docs/mcp/service-token.md#tool-permissions).

#### Write tools

| Tools | Required OAuth scopes | OAuth consent option & notes |
| - | - | - |
| `execute_write_query` | Development branch: `manage_passwords`, `read_branches`, and `read_database` (or `read_databases`) Production branch: `manage_passwords`, `manage_production_branch_passwords`, `read_branches`, and `read_database` (or `read_databases`) | **Run write queries** (plus **Including production branches** for production). Hidden from `tools/list` if scopes are missing. |
| `update_payment_method` | `write_payment_method` | **Allow updating the payment method** |
| `update_billing_email` | `write_billing_email` | **Update billing email** (organization admin only; OAuth-only) |
| `start_insights_agent_run`, `cancel_insights_agent_run`, `update_insights_agent_schedule` | `write_insights_agent` (database) or `write_insights_agents` (organization) | **Start Insights Agent runs and change their schedules** |
| `update_insights_agent_suggestions` | `manage_insights_agent_suggestions` | **Accept or dismiss Insights Agent suggestions** |
| `submit_insights_agent_feedback` | `read_database` (database) or `read_databases` (organization) | **Browse databases** |
| `submit_mcp_feedback`, `ask_documentation_question` | None | |

#### Read tools

| Tools | Required OAuth scopes | OAuth consent option & notes |
| - | - | - |
| `execute_read_query` | Development branch: `manage_read_only_passwords` or `manage_passwords` (plus `read_branches`) Production branch: (`manage_read_only_passwords` or `manage_passwords`) and (`manage_production_read_only_passwords` or `manage_production_branch_passwords`), plus `read_branches` | **Run read-only queries** (plus **Including production branches** for production). Hidden from `tools/list` if scopes are missing. |
| `list_branches`, `get_branch`, `list_dedicated_read_replicas`, `get_dedicated_read_replica`, `list_dedicated_read_replica_changes`, `get_branch_schema` | `read_branches` | **Branches & schema**. Hidden from `tools/list` if scope is missing. |
| `get_branch_metrics` | `read_branches` | **Branches & schema** |
| `list_branch_backups` | `read_backups`, `read_database` (or `read_databases`), and `read_branches` | **Backups** |
| `list_branch_live_connections` | `read_live_connections` (development branches); `read_production_live_connections` (production branches) | **Live connections** (plus **Including production branches** for production; OAuth-only) |
| `get_payment_method_setup` | `write_payment_method` and `read_payment_method` | **Allow updating the payment method** |
| `get_payment_method` | `read_payment_method` | **View payment method** |
| `list_organizations` | `read_organizations` | **Browse databases** |
| `get_organization` | `read_organization` | **Browse databases** |
| `list_organization_regions`, `list_organization_cluster_sizes` | `read_organization` | **Regions & cluster sizes** |
| `list_databases`, `get_database` | `read_databases` (organization) or `read_database` (database) | **Browse databases** |
| `list_deploy_requests`, `get_deploy_request`, `list_deploy_operations` | `read_deploy_requests` | **Deploy requests** |
| `list_invoices`, `list_invoice_line_items` | `read_invoices` | **Invoices** |
| `list_schema_recommendations`, `get_branch_insights`, `get_postgres_logs`, `list_query_error_patterns`, `list_query_error_executions`, `list_query_tags`, `get_query_tag`, `list_query_tag_summaries`, `list_insights_agent_runs`, `get_insights_agent_run`, `list_insights_agent_schedules` | `read_insights` and `read_branches` | **Insights & diagnostics** |
| `search_documentation` | None | Queries public PlanetScale docs |

## Troubleshooting

If your MCP client cannot connect or tools fail to run:

1. **Restart your client or CLI tool**

   After installation, you may need to restart your client or CLI tool to load the new MCP configuration.

2. **Check the server URL**

   Make sure the MCP server URL is set to the hosted endpoint (for example, `https://mcp.pscale.dev/mcp/planetscale`).

3. **Re-authorize the MCP server**

   If scopes or tokens have changed, reauthorize the PlanetScale MCP server in your client so it can request fresh tokens.

4. **Verify organization and database access**

   Confirm that your PlanetScale user account has access to the orgs and databases you expect to see.

5. **Using a service token**

   If you authenticated with a service token instead of OAuth, see [MCP service tokens](https://planetscale.com/docs/mcp/service-token.md).

## PlanetScale CLI MCP server

The local-only `pscale mcp` MCP server has been removed. Use the hosted MCP server documented above.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
