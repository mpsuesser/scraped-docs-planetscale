---
url: https://planetscale.com/docs/postgres/monitoring/query-insights
title: "Query Insights"
description: ""
access_date: 2026-12-21T14:59:37.018Z
current_date: 2026-12-21T14:59:37.018Z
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

# Query Insights

> PlanetScale Insights gives you a detailed look into **all active queries** running against your database.

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/monitoring/query-insights.md)

Neki version: [Neki](https://planetscale.com/docs/neki/monitoring/query-insights.md)

## Overview

This in-dashboard tool allows you to identify queries that are running too often, too long, returning too much data, producing errors, and more. You can scroll through the performance graph to detect the time of impacted performance, quickly identifying any recent issues.

You can also see a [list of all queries](#queries-overview) performed on your database in the last 24 hours. For further analysis, you can sort these by metrics like amount of rows read, time per query, and more.

With this built-in tool, you can easily diagnose issues with your queries, allowing you to optimize individual queries without much digging. We will also alert you of any active issues your database may be having in the [Anomalies](https://planetscale.com/docs/postgres/monitoring/anomalies.md) page. This feature flags queries that are running significantly slower than expected.

[Fix Database Faults with PlanetScale Insights](https://www.youtube-nocookie.com/embed/OAPHvq51hWU?rel=0)

## Insights page overview

To view Insights for your database, head to the [PlanetScale dashboard](https://app.planetscale.com), select your database, and click the "**Insights**" tab.

The dropdown on the top left lets you select which branch you want to analyze. You can also choose which servers you want to view insights for: primary or replicas.

![PlanetScale Insights overview page](https://mintcdn.com/planetscale-2/NAfHErQ6-kE8SaMw/postgres/monitoring/query-insights-overview.png?fit=max\&auto=format\&n=NAfHErQ6-kE8SaMw\&q=85\&s=95790fa60341d086b21ba14466419680)

Use the calendar bar above the graph to page back a week at a time or drag and resize the selected time window. Aggregated query statistics are retained for up to two years, and individual query samples, error details, and explain plans are retained for 30 days. To further narrow down query analysis, you can select a time range by clicking on the graph and dragging the cursor across. This will zoom in on the selected timeframe.

You also have the option to save a screenshot of the graph by clicking "Save".

### Queries overview table

The table underneath the graph shows all queries performed on your database in the selected timeframe (last 24 hours by default).

For more information about how to read and interpret this data, see the [Queries overview](#queries-overview) section.

### Insights graphs

Once you have selected the branch and server you want to analyze, you can begin exploring the insights for them in the following sections:

> [card] [Query latency](#query-latency)

> [card] [Queries](#queries)

> [card] [Rows read](#rows-read)

> [card] [Rows written](#rows-written)

> [card] [Any query metric](#any-query-metric)

The remaining sections of this doc walk through how to interpret and act on the data in each graph. If you'd like to see a practical example of how to use Insights to debug a performance issue, check out our [Problem solving with PlanetScale Insights blog post](https://planetscale.com/blog/problem-solving-with-insights) or [this YouTube video](https://www.youtube.com/watch?v=OAPHvq51hWU) walking you through an example.

### Database Traffic Control

[Database Traffic Control](https://planetscale.com/docs/postgres/traffic-control.md) also lives within the Insights tab. It lets you define resource budgets that limit how much CPU, I/O, or connection time specific queries or workloads can consume. You can create budgets directly from query patterns surfaced in Insights, making it easy to put guardrails around problematic queries. See the [Database Traffic Control documentation](https://planetscale.com/docs/postgres/traffic-control.md) for full details.

### MCP server access

Query Insights data is also available through the [PlanetScale MCP server](https://planetscale.com/docs/mcp-server.md). This lets MCP-compatible tools like Cursor, Claude, and VS Code query your Insights data directly — useful for analyzing slow queries, spotting pattern changes, or getting index recommendations without leaving your editor. See the [MCP server documentation](https://planetscale.com/docs/mcp-server.md) for setup instructions.

### Insights Agent

[Insights Agent](https://planetscale.com/docs/insights-agent.md) combines Insights data with your application's repository and opens pull requests that speed up slow queries. Start a run with the **Fix with agent** button on a query's detail page, or schedule runs from **Insights** > **Agent**.

## Query latency

The default graph depicts your database's query latency in milliseconds over the last 24 hours.

By default, the graph contains two line charts showing `p50` and `p95` latency. This means 50% and 95% of requests, respectively, completed faster than the time listed. You can also click on the `p99` and `p99.9` pills to toggle those on, or click `p50` or `p95` to toggle those off.

## Queries

The Queries graph displays insights about all active running queries in your database. The graph displays total queries per second against the specified time period.

## Rows read

The Rows read graph displays the total number of rows read per second across the selected time period.

## Rows written

The Rows written graph displays the total number of rows written per second across the selected time period.

## Any query metric

The last graph tab plots any single query metric you choose across the selected time period. This tab is named after the metric you have selected, so it reads "Total time" or "Bytes returned" rather than a fixed title.

To graph a metric:

1. Click the chevron on the last graph tab to open the metric list.
2. Select a metric. The graph redraws with that metric plotted over the time period you already have selected.

The list offers the same metrics you can add as columns in the queries table, described in [Available query statistics](#available-query-statistics). It includes only the metrics your branch collects, so the options vary from branch to branch.

Sparklines in the queries table lead to the same graphs. Clicking a sparkline opens that query pattern's [deep dive](#query-deep-dive) with the matching metric already selected, which takes you from every query on the database to one query pattern in a single click.

## Queries overview

The table underneath the graph shows queries performed on your database in the selected timeframe (last 24 hours by default).

> [!NOTE]
>
> The queries table does not show following statements types: `BEGIN`, `COMMIT`, `RELEASE`, `ROLLBACK`, `SAVEPOINT`, `SAVEPOINT_ROLLBACK`, `SET`.

Queries are listed with literals replaced by ordinal placeholder values (e.g. \$1). Normalizing queries in this way allows them to be grouped together into patterns, irrespective of the specific parameters used in the underlying query.

You may also see one or more orange icons next to some queries.

* An exclamation point icon indicates that the query is not currently using an index and requires a full table scan.

Hovering over the icon will show a tooltip with information about the meaning of the icon.

This query overviews table shows the same data for all graphs on this page. For information about [Anomalies](https://planetscale.com/docs/postgres/monitoring/anomalies.md) and [Errors](https://planetscale.com/docs/postgres/monitoring/errors.md), refer to those pages.

### Available query statistics

You can customize the metrics that show up on the Queries list by selecting columns in the "View options" dropdown.

| Statistic | Description |
| - | - |
| **Query** | The query that was run. |
| **Schema** | The default database and schema associated with the connection that issued the query, in the format `database.schema`. |
| **Table schema** | The schema(s) associated with the tables referenced in the query, in the format `database.schema`. (This may differ from the connection schema.) |
| **Qualified table** | The table(s) referenced in the query, in the format `database.schema.table_name`. |
| **Table** | The table(s) being queried or modified. |
| **% of runtime** | The percent of the total runtime the query pattern is responsible for (query pattern time divided by the cumulative time of all query patterns on your database). |
| **% of CPU time** | The percent of the total CPU time the query pattern is responsible for (query pattern CPU time divided by the cumulative CPU time of all query patterns on your database). |
| **% of IO time** | The percent of the total I/O time the query pattern is responsible for (query pattern I/O time divided by the cumulative I/O time of all query patterns on your database). This column is only present if `track_io_timing` parameter is set in your database's cluster configuration. |
| **Count** | The number of times this query has run. |
| **Total time** | The total time the query has run, in seconds. |
| **CPU time** | The cumulative CPU time the query has consumed, in seconds. |
| **I/O time** | The cumulative I/O time the query has consumed, in seconds. This column is only present if `track_io_timing` parameter is set in your database's cluster configuration. |
| **p50 latency** | The p50 latency for the query in milliseconds. This means that 50% of requests completed faster than the time listed. |
| **p99 latency** | The p99 latency for the query in milliseconds. This means that 99% of requests completed faster than the time listed. |
| **Max latency** | The maximum observed latency for the query in milliseconds. |
| **Rows read** | The total number of rows read. This includes all times the query has run in the displayed time frame. |
| **Rows read per query** | The average number of rows read per execution of the query. |
| **Rows returned** | The total number of rows fetched by a `SELECT` statement. This includes all times the query has run in the displayed time frame. |
| **Rows returned per query** | The average number of rows returned per execution of the query. |
| **Rows affected** | The total number of rows modified by an `INSERT`, `UPDATE`, or `DELETE` statement. This includes all times the query has run in the displayed time frame. |
| **Rows affected per query** | The average number of rows affected per execution of the query. |
| **Rows read / returned** | The result of dividing total rows read by rows returned in a query. A high number can indicate that your database is reading unnecessary rows, and the query may be improved by adding an index. |
| **Block cache hit ratio** | The percentage of blocks read from the shared buffers cache for this query during its execution, avoiding more costly disk reads. |
| **Blocks hit** | The total number of blocks read from the shared buffers cache when executing this query. |
| **Blocks read** | The total number of blocks read from disk when executing this query. |
| **Blocks dirtied** | The total number of blocks modified (but not necessarily flushed to disk) during query execution. |
| **Blocks written** | The total number of blocks written to disk during query execution. |
| **Bytes returned** | The total number of bytes returned to clients in query responses. |
| **Bytes returned per query** | The total number of bytes returned to clients in query responses divided by the number of queries. |
| **Last run** | The last time a query was run. |

You can also sort the columns for quick analysis by clicking on the title at the top of each column.

If `Show sparklines` is selected, numeric columns in the queries table show a time series graph of the value within the selected time period. Click a sparkline to open that query pattern's [deep dive](#query-deep-dive) with the same metric graphed full size.

#### Enabling I/O columns

The **% of I/O** and **I/O time** columns require the `track_io_timing` PostgreSQL config setting to be set to 'on'. This setting can be changed in the "Parameters" tab of the datatbase's cluster configuration. Note that we only begin collection I/O query performance after `track_io_timing` is enabled. Enabling `track_io_timing` may impact query performance.

### Query filtering

The filter field accepts free text and named terms. Select **SYNTAX** beside the field to see the operators the dashboard supports.

```text theme={null}
statement_type:<select>
table:<table>
table_schema:<database>.<schema>
schema:<database>.<schema>
catalog:<database>
indexed:<false>
query_count:><count>
p50:<<ms>
p99:><ms>
max_latency:><ms>
index:<index>
```

#### Filter on tables and schemas

Named terms filter on the tables a pattern referenced. `table:` matches case-insensitively. `table_schema:`, `catalog:`, and `schema:` require an exact, case-sensitive value.

| Term | Matches |
| - | - |
| `table:orders` | Any table named `orders`, in any database and schema. |
| `table:public.orders` | A table whose qualified name ends in `public.orders`. A fully qualified value, such as `table:appdb.public.orders`, narrows the match further. |
| `table_schema:appdb.public` | Patterns that referenced a table in the `public` schema of `appdb`. Postgres records this value as `database.schema`, so both halves are required. |
| `catalog:appdb` | The database name. |
| `schema:appdb.public` | The default database and schema on the connection that issued the query, in the format `database.schema`. |

#### Free text

A term with no name matches the normalized SQL with a case-insensitive substring comparison. Free text does not search table metadata, so `appdb.public.orders` finds only patterns whose SQL text contains that string. Use `table:` or `table_schema:` for the table instead.

#### Other filter behavior

Latency filter values are in milliseconds. Wrap text in double quotes for an exact string match, and prefix a term with `!` to exclude it. Combine terms to narrow the list. When [query tags](https://planetscale.com/docs/postgres/monitoring/query-tags.md) are enabled for the branch, you can also filter by tag presence (`tag:action`) or value (`tag:action:analytics`).

### Weekly Insights report

The weekly Insights email recaps the last week of activity on the database. It highlights query performance issues, schema recommendations, and the queries that used the most cumulative time.

To filter the **Most expensive queries** list, open the database **Settings** > **Weekly report** page and save a query filter. The filter uses the same search syntax as Insights and applies to everyone who receives the database's weekly report.

With a filter saved, the list header shows **(Filter applied)**. Without one, it shows **(Add query filters)**. Both link to the Weekly report settings page.

### Query deep dive

Clicking on a query in the Queries list will open a new page with more information about that query.

You'll first see the full query pattern, which displays the query with data normalized away. This query may run several times with different values, which Insights combines into a single query pattern.

You can display an LLM-generated summary of the query by clicking "Summarize query."  [Learn more about how PlanetScale uses AI here](https://planetscale.com/docs/how-we-use-ai.md).

#### Additional query information

Beneath the query pattern is a graph with more information about the query. The set of available metrics/tabs include: Query latency, Queries, Rows read, Rows written, Errors and Indexes, along with a final tab that graphs [any query metric](#any-query-metric) you select. The Indexes graph (which is not shown on the database-level page) shows the percentage of queries that used each of the listed indexes in each time bucket.

Beneath the time series graphs you will see summary statistics for the query pattern. These data are scoped to the same time period shown in the main query pattern graphs. The available metrics have the same definitions as the query statistics listed in the main insights page.

Queries that use an index include a horizontal bar graph that shows the cumulative usage of each index over the complete time period shown in the main query pattern graphs.

To change the time period reflected in the graphs and summary statistics, click and drag to restrict the time window, or click on one of the day icons above the graph to select a different day.

#### Notable queries

Underneath the graph, you'll see a table with more information about notable instances of the query, which are defined as queries that took longer than 1s, read more than 10,000 rows, or produced an error.

If any of the selected queries have [query tags](https://planetscale.com/docs/postgres/monitoring/query-tags.md) attached, you'll see the key-value pairs in the table under `Tags`. See [Query tags](https://planetscale.com/docs/postgres/monitoring/query-tags.md) for how to add tags to your queries.

The table also surfaces when the query started, rows returned, rows read, rows affected, the time it took the query to run (in ms), and the user associated with the query.

#### Explain plans

When a notable query runs, Insights also captures its `EXPLAIN` plan, the plan Postgres used for that execution. You can open a captured plan in two places:

* **On the query pattern page:** click **Show explain plan** next to the **Query pattern** heading. The plan opens under the query, with an **Execution** picker that lists each captured execution by start time and duration. The button is unavailable when no execution in the selected time range has a plan.
* **From the notable queries table:** executions that have a captured plan show an **Explain** link. Click it to open that execution's plan on its own page, under the query, with the same **Execution** picker.

The plan is shown as the JSON output of `EXPLAIN (FORMAT JSON)`. Click the copy button to paste it into a plan visualizer of your choice. Because the plan was captured when the query ran, you can switch between executions to compare plans for the same query pattern. For example, you can see whether a slow execution used a different index than a fast one.

Click **Summarize plan** to display an LLM-generated walkthrough of the plan. It appears next to the plan as numbered annotations that explain each step in plain language. [Learn more about how PlanetScale uses AI here](https://planetscale.com/docs/how-we-use-ai.md).

Not every notable query has a plan:

* Queries that produced an error don't have a plan.
* Plans are captured for queries that ran after this feature was enabled for your database.
* Insights caps how many notable queries it collects in each interval, so some notable executions are not recorded at all.

When [raw query collection](https://planetscale.com/docs/postgres/extensions/pginsights.md) is off, literal values are removed from the plan before it leaves your database, the same as for the query text.

Explain plans are also available to AI agents through the [MCP server](https://planetscale.com/docs/mcp-server.md). When you look up a query pattern, the `get_branch_insights` tool marks each execution that has a captured plan and includes the plans for the three most recent of them.

## Extension configuration

The `pginsights` extension is responsible for sending query telemetry to the PlanetScale Insights pipeline. Its parameters, including raw query collection and schema name normalization, can be changed in the Extensions tab on your database's Clusters page.

For full parameter documentation, see the [pginsights extension reference](https://planetscale.com/docs/postgres/extensions/pginsights.md#parameters).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
