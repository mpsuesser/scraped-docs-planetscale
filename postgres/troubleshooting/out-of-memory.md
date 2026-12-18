---
url: https://planetscale.com/docs/postgres/troubleshooting/out-of-memory
title: "Out Of Memory"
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

# Out of memory (OOM)

> Understanding and resolving out of memory events on PlanetScale Postgres clusters.

This page covers Postgres.

An out of memory (OOM) event occurs when Postgres processes consume more memory than is available on the cluster. When this happens, the impacted instance is automatically restarted to free up memory.

When an OOM happens, we email organization admins. At most one email is sent per database branch per day, even if multiple OOMs happen.

## Impact and risks

When an OOM event occurs:

* **Database restart required** — The impacted instance must be restarted to recover from the OOM event.
* **Downtime** — The instance that OOMed will be unavailable while it restarts. If the primary instance OOMs continuously, an automatic failover will be made.
* **Connections terminated** — Direct connections and connections through the local PgBouncer are dropped during the restart, since the local PgBouncer runs on the same node as Postgres. See the [connection resilience guide](https://planetscale.com/docs/postgres/connection-resilience.md) for details.
* **Transactions rolled back** — Any in-progress transactions that were not committed will be rolled back.

## Primary resolution: Upgrade cluster size

The most direct solution to OOM events is to increase your cluster size to provide more memory. Each cluster size includes a defined amount of memory. See [cluster pricing](https://planetscale.com/docs/postgres/pricing.md#cluster-pricing) for available sizes and their specifications.

Resizing is performed with minimal downtime. See [cluster configuration](https://planetscale.com/docs/postgres/cluster-configuration.md) for more details.

## Understanding memory usage

High memory usage does not necessarily indicate a problem. Whether memory usage is concerning depends on the *type* of memory being used.

The [Metrics](https://planetscale.com/docs/postgres/monitoring/metrics.md) page includes a memory chart that breaks down the different types of memory your cluster is using. Understanding these categories helps you determine if action is needed:

* **Active cache** — Memory used to cache frequently accessed table and index data. This is *good* memory usage — it improves query performance by reducing disk reads. The operating system manages this cache automatically and can release clean pages when needed. High active cache usage does not by itself indicate OOM risk.

* **Inactive cache** — Memory used to cache data that hasn't been accessed recently. Like active cache, this memory is managed by the operating system and its clean pages can be released when needed. High inactive cache usage does not by itself indicate OOM risk.

* **RSS (Resident Set Size)** — Memory actively used by Postgres processes, including connection overhead and query working memory. This memory cannot be reclaimed while processes are running. High RSS usage, especially when combined with many connections, can lead to OOM events.

* **Memory mapped** — Memory mapped files used by Postgres. This is typically stable and managed by the system.

When evaluating memory usage, look at RSS as well as cache memory. If your cluster shows high total memory usage but most of it is clean active or inactive cache, the cluster is usually healthy. Clean cache can be released if Postgres needs the memory for other operations, but dirty pages must be written to disk first, and shared memory and huge pages are not released on demand.

The memory percentage on the [Metrics](https://planetscale.com/docs/postgres/monitoring/metrics.md) page excludes reclaimable cache. See the Memory panel for a breakdown that includes cache. It is not OOM headroom; OOM events are shown as annotations on the memory chart.

## Common causes of high memory usage

### Too many connections

Postgres uses a connection-per-process architecture. Each connection made to a Postgres server [spawns a new process](https://planetscale.com/blog/processes-and-threads), which consumes system resources including memory and CPU. While the base overhead per connection is modest (a few megabytes), the real memory risk comes from `work_mem` allocations — each query operation (sorts, joins, aggregations) can allocate up to `work_mem` of memory, and a single complex query may perform multiple such operations simultaneously.

If your application opens many connections — either intentionally or due to connection leaks — memory can be exhausted quickly, especially on smaller cluster sizes.

**Recommendations:**

* **Use connection pooling** — [PgBouncer](https://planetscale.com/docs/postgres/connecting/pgbouncer.md) maintains a small pool of connections to Postgres while accepting many client connections, significantly reducing memory usage. All PlanetScale Postgres databases include a local PgBouncer on port `6432`.
* **Monitor active connections** — Use the [Metrics](https://planetscale.com/docs/postgres/monitoring/metrics.md) dashboard to track connection counts.
* **Review application connection handling** — Ensure your application properly closes connections and uses connection pooling libraries.
* **Configure connection limits** — Set appropriate values for `max_connections` in your [Postgres parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md).

### Memory-intensive queries

Certain query patterns can consume large amounts of memory:

| Query Pattern | Why It Uses Memory |
| - | - |
| Large `ORDER BY` operations | Sorts require memory to hold and reorder rows |
| `GROUP BY` on large datasets | Aggregations build hash tables in memory |
| `DISTINCT` on large result sets | Requires storing unique values for deduplication |
| Hash joins on large tables | Hash tables for join keys are built in memory |
| CTEs (Common Table Expressions) | May materialize entire result sets in memory |
| Large `IN` clauses | Arrays and lists are stored in memory |
| `array_agg()` or similar functions | Accumulates data in memory |
| JSON operations on large documents | Parsing and manipulating JSON requires loading entire documents into memory |

**Recommendations:**

* **Add appropriate indexes** — Indexes can eliminate the need for in-memory sorts by returning data in the correct order.
* **Use `LIMIT`** — Restrict result set sizes when you don't need all rows.
* **Break large operations into batches** — Process data in smaller chunks rather than all at once.
* **Optimize query plans** — Use `EXPLAIN (ANALYZE, VERBOSE, BUFFERS, MEMORY)` to understand how queries use memory.
* **Monitor query performance** — Use [Query Insights](https://planetscale.com/docs/postgres/monitoring/query-insights.md) to identify memory-heavy queries.

### Postgres memory configuration

Several Postgres parameters control memory allocation:

| Parameter | Description |
| - | - |
| `work_mem` | Memory allocated per operation for sorts, hash tables, and similar operations. A single query with multiple operations can allocate this amount multiple times, potentially using several times `work_mem` in total. |
| `maintenance_work_mem` | Memory for maintenance operations like `VACUUM`, `CREATE INDEX`, and `ALTER TABLE`. |
| `shared_buffers` | Memory for caching table and index data. |

These parameters are configured automatically based on your cluster size, but custom configurations via [Postgres parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md) may need adjustment if you experience OOM events.

> [!WARNING]
>
> Increasing `work_mem` too high can cause OOM events if many queries run concurrently, as each query operation can allocate up to this amount.

## Monitoring and prevention

To prevent OOM events:

1. **Monitor memory usage** — Use the [Metrics](https://planetscale.com/docs/postgres/monitoring/metrics.md) dashboard to track memory utilization over time.
2. **Set up alerts** — Use external monitoring tools to alert when memory usage exceeds thresholds or on OOM-related container restarts. See [Prometheus integration](https://planetscale.com/docs/postgres/monitoring/prometheus-postgres.md) for scraping metrics into your monitoring system.
3. **Review connection counts** — High connection counts often correlate with memory pressure.
4. **Analyze slow queries** — Memory-intensive queries often appear in slow query logs. Use [Query Insights](https://planetscale.com/docs/postgres/monitoring/query-insights.md) to identify them.
5. **Right-size your cluster** — Ensure your cluster has adequate memory for your workload, with headroom for traffic spikes.

> [!NOTE]
>
> Some queries can spike memory usage so quickly that the increase is not captured in the metrics graph. If you see OOM annotations on the graph but no corresponding memory spike, the OOM did occur — the memory increase simply happened too fast to be recorded. In these cases, review [Query Insights](https://planetscale.com/docs/postgres/monitoring/query-insights.md) to identify queries that ran around the time of the OOM event.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
