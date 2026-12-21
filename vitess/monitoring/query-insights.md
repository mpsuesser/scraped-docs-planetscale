---
url: https://planetscale.com/docs/vitess/monitoring/query-insights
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

This page covers Vitess.

Postgres version: [Postgres](https://planetscale.com/docs/postgres/monitoring/query-insights.md)

Neki version: [Neki](https://planetscale.com/docs/neki/monitoring/query-insights.md)

## Overview

This in-dashboard tool allows you to identify queries that are running too often, too long, returning too much data, producing errors, and more. You can scroll through the performance graph to detect the time that a query was impacted and, if applicable, the [Deploy Request](https://planetscale.com/docs/vitess/schema-changes/deploy-requests.md) that affected it.

You can also see a [list of all queries](#queries-overview) performed on your database in the last 24 hours. For further analysis, you can sort these by metrics like amount of rows read, time per query, and more.

With this built-in tool, you can easily diagnose issues with your queries, allowing you to optimize individual queries without much digging. We will also alert you of any active issues your database may be having in the [Anomalies](https://planetscale.com/docs/vitess/monitoring/anomalies.md) page. This feature flags queries that are running significantly slower than expected.

Insights will also automatically recommend schema changes to improve database performance, reduce memory and storage, and improve your schema based on production database traffic. Read more about the supported recommendations and how to use them in the [schema recommendations documentation](https://planetscale.com/docs/vitess/monitoring/schema-recommendations.md).

[Insights Agent](https://planetscale.com/docs/insights-agent.md) combines Insights data with your application's repository and opens pull requests that speed up slow queries and apply schema recommendations. Start a run with the **Fix with agent** button on a query or recommendation, or schedule runs from **Insights** > **Agent**.

## Insights page overview

To view Insights for your database, head to the [PlanetScale dashboard](https://app.planetscale.com), select your database, and click the "**Insights**" tab.

The dropdown on the top left lets you select which branch you want to analyze. You can also choose which servers you want to view insights for: primary or replicas.

![PlanetScale Insights overview page](https://mintcdn.com/planetscale-2/GA0k5H-MolPvBjDk/images/assets/docs/concepts/query-insights/query-insights-overview.png?fit=max\&auto=format\&n=GA0k5H-MolPvBjDk\&q=85\&s=3f1d4d7528a976ec1fc943fc96bf7172)

Use the calendar bar above the graph to page back a week at a time or drag and resize the selected time window. Aggregated query statistics are retained for up to two years, and individual query samples and error details are retained for 30 days. To further narrow down query analysis, you can select a time range by clicking on the graph and dragging the cursor across. This will zoom in on the selected timeframe.

You also have the option to save a screenshot of the graph by clicking "Save".

If any deploy requests were deployed during the selected period, you will also see an overlay with a link to the deploy request. This can help you quickly assess any impact a deploy request had on your database.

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

The remaining sections of this doc walk through how to interpret and act on the data in each graph. If you'd like to see a practical example of how to use Insights to debug a performance issue, check out our [Announcing Insights blog post](https://planetscale.com/blog/introducing-planetscale-insights-advanced-query-monitoring) or [this YouTube video](https://www.youtube.com/watch?v=kkjAxSViOAA) walking you through an example.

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

You may see some placeholder values in the queries, such as `:v1`. This is because we consider the actual data private and normalize it away.

> [!NOTE]
>
> You have the option to [opt in to complete query collection](#complete-query-collection) to see the full SQL statements.

You may also see one or more orange icons next to some queries.

* A shard icon indicates that the query requires execution across multiple shards.
* An exclamation point icon indicates that the query is not currently using an index and requires a full table scan.

Hovering over the icon will show a tooltip with information about the meaning of the icon.

> [!NOTE]
>
> The queries table may also show internal PlanetScale queries that are used to monitor the state of your cluster.

This query overviews table shows the same data for all graphs on this page. For information about [Anomalies](https://planetscale.com/docs/vitess/monitoring/anomalies.md) and [Errors](https://planetscale.com/docs/vitess/monitoring/errors.md), refer to those pages.

### Available query statistics

You can customize the metrics that show up on the Queries list by selecting columns in the "View options" dropdown.

* **Query** - The query that was run.
* **Keyspace** — The default keyspace associated with the connection that issued the query, if set.
* **Qualified table** — The table(s) referenced in the query, in the format `keyspace_name.table_name`.
* **Table keyspace** — The keyspace(s) associated with the tables referenced in the query. (This may differ from the connection keyspace.)
* **Table** — The table(s) being queried or modified.
* **% of runtime** — The percent of the total runtime the query pattern is responsible for (query pattern time divided by the cumulative time of all query patterns on your database).
* **Count** — The number of times this query has run.
* **Total time (s)** — The total time the query has run in seconds.
* **`p50` latency** — The `p50` latency for the query in milliseconds. This means that 50% of requests completed faster than the time listed.
* **`p99` latency** — The `p99` latency for the query in milliseconds. This means that 99% of requests completed faster than the time listed.
* **Max latency** — The maximum observed latency for the query in milliseconds.
* **Rows returned** — The total number of rows fetched by a `SELECT` statement. This includes all times the query has run in the displayed time frame.
* **Rows read** — The total number of rows read. This includes all times the query has run in the displayed time frame.
* **Rows read/rows returned** — The result of dividing total rows read by rows returned in a query. A high number can indicate that your database is reading unnecessary rows, and the query may be improved by adding an index.
* **Rows affected** — The total number of rows modified by an `INSERT`, `UPDATE`, or `DELETE` statement. This includes all times the query has run in the displayed time frame.
* **Bytes returned** — The total number of bytes returned to clients in query responses. This includes all times the query has run in the displayed time frame.
* **Bytes returned per query** — The average number of bytes returned to clients per query execution.
* **Max bytes returned per query** — The largest response, in bytes, returned by any single execution of the query.
* **Bytes received** — The total number of bytes received from clients, which includes the statement and any parameters sent with it. This includes all times the query has run in the displayed time frame.
* **Bytes received per query** — The average number of bytes received from clients per query execution.
* **Max bytes received per query** — The largest request, in bytes, received from a client for any single execution of the query.
* **Tablet calls per query** (only visible for databases with at least one sharded keyspace) — The average number of VTTablet calls/queries for each execution of the query pattern. Calculated as the sum of VTTablet calls divided by the number of queries issued by the client in the selected time period. Query patterns where this value is equal to the number of shards are known as "scatter gather queries".
* **Last run** — The last time a query was run.

The bytes columns cover both directions of network traffic for a query pattern: "Bytes returned" measures the responses your database sends back to clients, and "Bytes received" measures the requests clients send to your database. Together they help you find the queries responsible for the most network traffic.

You can also sort the columns for quick analysis by clicking on the title at the top of each column.

If `Show sparklines` is selected, numeric columns in the queries table show a time series graph of the value within the selected time period. Click a sparkline to open that query pattern's [deep dive](#query-deep-dive) with the same metric graphed full size.

### Query filtering

The filter field accepts free text and named terms. Select **SYNTAX** beside the field to see the operators the dashboard supports.

```text theme={null}
statement_type:<select>
table:<table>
table_keyspace:<keyspace>
keyspace:<keyspace>
multishard:<true>
indexed:<false>
query_count:><count>
p50:<<ms>
p99:><ms>
max_latency:><ms>
index:<table>.<index>
```

`multishard:` is available on sharded branches.

#### Filter on tables and keyspaces

Named terms filter on the tables and keyspaces a pattern referenced. `table:` matches case-insensitively. `table_keyspace:` and `keyspace:` require an exact, case-sensitive value. `keyspace:` and `table_keyspace:` are the Vitess names; `schema:` and `table_schema:` are aliases of the same terms.

| Term | Matches |
| - | - |
| `table:orders` | Any table named `orders`, in any keyspace. |
| `table:commerce.orders` | A table whose qualified name ends in `commerce.orders`. |
| `table_keyspace:commerce` | Patterns that referenced a table in the `commerce` keyspace. This can differ from the connection keyspace. |
| `keyspace:commerce` | The default keyspace on the connection that issued the query. |

#### Free text

A term with no name matches the normalized SQL with a case-insensitive substring comparison. Free text does not search table metadata, so `commerce.orders` finds only patterns whose SQL text contains that string. Use `table:` or `table_keyspace:` for the table instead.

#### Other filter behavior

Latency filter values are in milliseconds. Wrap text in double quotes for an exact string match, and prefix a term with `!` to exclude it. Combine terms to narrow the list. When [query tags](https://planetscale.com/docs/vitess/monitoring/query-tags.md) are enabled for the branch, you can also filter by tag presence (`tag:action`) or value (`tag:action:analytics`).

### Weekly Insights report

The weekly Insights email recaps the last week of activity on the database. It highlights query performance issues, schema recommendations, and the queries that used the most cumulative time.

To filter the **Most expensive queries** list, open the database **Settings** > **Weekly report** page and save a query filter. The filter uses the same search syntax as Insights and applies to everyone who receives the database's weekly report.

With a filter saved, the list header shows **(Filter applied)**. Without one, it shows **(Add query filters)**. Both link to the Weekly report settings page.

### Query deep dive

Clicking on a query in the Queries list will open a new page with more information about that query.

You'll first see the full query pattern, which displays the query with data normalized away. This query may run several times with different values, which Insights combines into a single query pattern.

You can display an LLM-generated summary of the query by clicking "Summarize query."  [Learn more about how PlanetScale uses AI here](https://planetscale.com/docs/how-we-use-ai.md).

You can also display a [query `EXPLAIN` plan](https://planetscale.com/blog/how-read-mysql-explains) by clicking "Show explain plan", which generates the [execution plan](https://dev.mysql.com/blog-archive/mysql-explain-analyze/) for the selected query. You may have to fill in some sample values designated with placeholders like `:v1`. We use placeholders in the patterns both so you can look at whole patterns at once and so the literal values remain private.

Note, if you're viewing the `EXPLAIN` plan on a production branch, this button will be disabled unless you enable production web console access in your database Settings page.

If you'd like to further interact with the query, click "Open query in web console", and you'll be taken to your in-dashboard web console, where you can run the `EXPLAIN` plan.

#### Additional query information

Beneath the query pattern is a graph with more information about the query. The set of available metrics/tabs include: Query latency, Queries, Rows read, Rows written, Errors and Indexes, along with a final tab that graphs [any query metric](#any-query-metric) you select. A Vindexes tab is also available for queries against a [sharded keyspace](https://planetscale.com/docs/vitess/sharding.md). The Indexes graph (which is not shown on the database-level page) shows the percentage of queries that used each of the listed indexes in each time bucket. (Currently only `SELECT` queries show index usage information.) The Vindexes graph (also not shown on the database-level page) shows the percentage of queries that used each of the listed [vindexes](https://planetscale.com/docs/vitess/sharding/vindexes.md) in each time bucket.

Beneath the time series graphs you will see summary statistics for the query pattern. These data are scoped to the same time period shown in the main query pattern graphs. The available metrics have the same definitions as the query statistics listed in the main insights page.

`SELECT` queries include a horizontal bar graph that shows the cumulative usage of each index over the complete time period shown in the main query pattern graphs. Additionally, for *all* queries against a sharded keyspace, another horizontal bar graph shows the cumulative percentage of queries that used each vindex over the time period.

To change the time period reflected in the graphs and summary statistics, click and drag to restrict the time window, or click on one of the day icons above the graph to select a different day.

#### Notable queries

Underneath the graph, you'll see a table with more information about notable instances of the query, which are defined as queries that took longer than 1s, read more than 10,000 rows, or produced an error.

If any of the selected queries have [query tags](https://planetscale.com/docs/vitess/monitoring/query-tags.md) attached, you'll see the key-value pairs in the table under `Tags`. See [Query tags](https://planetscale.com/docs/vitess/monitoring/query-tags.md) for how to add tags to your queries.

The table also surfaces when the query started, rows returned, rows read, rows affected, the time it took the query to run (in ms), and the user associated with the query.

### Complete query collection

If you would prefer to view the raw query data using Insights, you can enable this option in your database settings page. In the dashboard, select your database, click "**Settings**", scroll down until you see "**Complete query collection**", and click "**Enable**" to opt in.

With this enabled, Insights will gather the complete raw SQL statements and display them when a query deep dive is selected and in the `EXPLAIN` plan. For example, if you select a query from the table on the Insights page, the query pattern and the selected queries below it will display the full query.

Enabling complete query collection is beneficial when performance varies significantly within the same query pattern, and you need to see the full SQL statement, without placeholders, to identify the correct source of the performance issue.

However, full queries may contain personally identifiable information, so it's important to consider this before opting in to the feature. Because of this, only [Organization Administrators](https://planetscale.com/docs/security/access-control.md#organization-administrator) can choose to opt a database into complete query collection. Please read our [Privacy Policy](https://planetscale.com/legal/privacy) for more information on how we collect, process, and disclose your personally identifiable information.

#### Complete query collection and prepared statements

With prepared statements, complete query collection will not display the query values. That is because the MySQL query that is collected is parameterized at the database level, and we cannot extract the bind variables. PlanetScale does not recommend using prepared statements, we recommend disabling them in order to use complete query collection.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
