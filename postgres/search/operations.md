---
url: https://planetscale.com/docs/postgres/search/operations
title: "Operations"
description: ""
access_date: 2026-12-20T19:33:35.793Z
current_date: 2026-12-20T19:33:35.793Z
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

# Operational guidance

> Best practices running TIN in production.

This page covers Postgres.

## Memory for index builds

A TIN index build runs in parallel, and each worker prefers about 1 GB of memory. The budget comes from `maintenance_work_mem`, split evenly across the workers. TIN starts as many workers as `max_parallel_maintenance_workers` allows and the budget can support, so a small `maintenance_work_mem` means fewer workers and a slower build. A worker can run with less than 1 GB, but the index it writes is more fragmented, and that fragmentation slows every query on the index until you `REINDEX` it with more memory.

Before building an index on a large table, raise the budget for that session:

```sql theme={null}
SET maintenance_work_mem = '8GB';
SET max_parallel_maintenance_workers = 8;
CREATE INDEX posts_body_tin ON posts USING tin (body);
```

Keep the total inside the memory of your cluster size. As a rule of thumb, plan on 1 GB for each core you want the build to use, on top of `shared_buffers` and the memory your normal traffic needs. On [network-attached storage clusters](https://planetscale.com/docs/plans/planetscale-skus.md#network-attached-storage), a PS-160 has 16 GB of RAM and a PS-1280 has 128 GB, so an 8 GB build budget fits comfortably on the larger size and not at all on the smaller one. Both settings are also available under [Parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md) when you want a cluster-wide default rather than a session setting.

## Storage

PlanetScale clusters run on network-attached storage (AWS gp3, Amazon Elastic Block Store) or on [PlanetScale Metal](https://planetscale.com/docs/metal.md), which uses locally attached NVMe drives.

Network-attached storage supports [storage autoscaling](https://planetscale.com/docs/postgres/cluster-configuration/cluster-storage.md) and comes with an IOPS and throughput allowance that you can raise. Every read that misses the cache pays network latency, and a search over a cold index is many such reads. TIN reads index pages as sequentially as it can and returns matching rows in heap order within each segment, which keeps its I/O pattern friendly to network-attached storage and to Postgres' caching. Metal has no IOPS limit and much lower latency per read, and its drive size is fixed when the cluster is created. For a search index that does not fit in memory, Metal is the faster choice, and it is the one to prefer when search latency matters.

`effective_io_concurrency` matters on network-attached storage. When it is positive, TIN issues readahead hints for some index reads. Keep it positive when the index is read from disk, and set it to `0` when the index fits in `shared_buffers`, where the hints are pure overhead.

## Parallel query

TIN splits an index into segments at build time, one per core by default, and a query can use one parallel worker per segment. Postgres caps the workers with `max_parallel_workers_per_gather` and `max_parallel_workers`, both available under [Parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md). As an index grows, the work per query grows with it, and TIN spreads that work across the cores it is given, so a multi-terabyte index performs best on a cluster size with more vCPUs. If you build on one cluster size and serve on another, set `initial_segment_count` for the serving size, because the segment count is fixed at build. See [Index options](https://planetscale.com/docs/postgres/search/reference/indexes.md#index-options-with).

## Prepared statements

Most drivers send parameterized queries as prepared statements, and some, such as postgres.js, prepare every query by default. Connection poolers such as Hyperdrive and PgBouncer keep those statements alive across requests. Under the default `plan_cache_mode = auto`, Postgres plans the first five executions of a prepared statement with the actual parameter values, which is called a custom plan. After that it can switch to a generic plan, which is built once without the parameter values and reused for every later execution.

A generic plan is a poor fit for search. When the TINQL query is a parameter, the generic plan is made without seeing the query, so TIN cannot plan for it, and the reused plan can be far slower than the one the same query gets when its value is known. The symptom is a query that is fast in `psql` or under `EXPLAIN ANALYZE` with a literal query string, and slow from the application once a connection has run it a few times.

Set `plan_cache_mode = force_custom_plan` for the role your application connects as:

```sql theme={null}
ALTER ROLE app_user SET plan_cache_mode = force_custom_plan;
```

Postgres then plans every execution with its parameter values. The setting applies to connections opened after the change, so connections already held by a pool keep the old behavior until they reconnect. To change it for the current session only, use `SET plan_cache_mode = force_custom_plan`. Planning on every execution costs a little CPU per query, which is small next to the work of a search.

To see the difference for a query, compare the two plans for the same prepared statement:

```sql theme={null}
PREPARE search(text, int) AS
  SELECT id, title, tin.score(ctid) AS score
  FROM posts
  WHERE body ==> $1
  ORDER BY score DESC
  LIMIT $2;

SET plan_cache_mode = force_generic_plan;
EXPLAIN ANALYZE EXECUTE search('espresso', 10);

SET plan_cache_mode = force_custom_plan;
EXPLAIN ANALYZE EXECUTE search('espresso', 10);
```

## Read replicas

Set `hot_standby_feedback = on` on every replica that serves TIN queries. TIN's background maintenance frees index pages once no transaction on the primary needs them, and the feedback is what tells the primary that a query on a replica still does. Without it, replica queries that overlap with maintenance are cancelled with SQLSTATE `40001` more often. Results on a replica are always exact. Under heavy replication traffic a query can still be cancelled with `40001`, and the application should retry it. `hot_standby_feedback` is available under [Parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md). See also [Replicas](https://planetscale.com/docs/postgres/scaling/replicas.md).

## Vacuum

When a row is updated or deleted, Postgres keeps the old version in the table until `VACUUM` removes it, and the row's entry stays in the TIN index. TIN learns that the entry is dead only when `VACUUM` runs on the table. Until then, a query that reaches the entry has to check the row in the heap to find out whether it is still visible.

`count(*)` is affected most. A count over a TIN predicate is normally answered from counts stored in the index. TIN trusts those stored counts only where it knows of no dead entries and Postgres's visibility map marks every row visible. Rows deleted or updated since the last `VACUUM` break both conditions, so the count falls back to checking rows in the heap. On a table with steady update or delete traffic, count performance degrades between vacuums and recovers after each one.

`VACUUM` also drives background maintenance. It marks deleted entries dead in the index, and once a segment's dead fraction crosses `dead_percent_threshold` (default `0.5`), background maintenance rewrites the segment without them. BM25 statistics keep counting deleted rows until that rewrite. See [Visibility](https://planetscale.com/docs/postgres/search/scoring.md#visibility).

A long-running transaction delays `VACUUM`, so dead heap rows and dead TIN index entries remain until that transaction ends.

### Autovacuum settings

By default Postgres does not vacuum a table until 20% of its rows have changed (`autovacuum_vacuum_scale_factor = 0.2`, plus `autovacuum_vacuum_threshold = 50` rows). On a large table that is millions of dead rows, and a TIN index over that table carries them the whole time. For tables you search with TIN, and especially when `count(*)` is part of the workload, lower the trigger for that table:

```sql theme={null}
ALTER TABLE posts SET (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_vacuum_threshold = 1000
);
```

With these values autovacuum runs after about 1% of the table plus 1,000 rows have changed. Set them per table so that tables you do not search keep the defaults. The cluster-wide `autovacuum_vacuum_scale_factor` can also be changed under [Parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md).

## Postgres settings TIN uses

TIN has few settings of its own. Most of its behavior follows ordinary Postgres settings, which you can change under [Parameters](https://planetscale.com/docs/postgres/cluster-configuration/parameters.md) or, for the session-level ones, with `SET`.

| Setting | How TIN uses it |
| - | - |
| `maintenance_work_mem` | The memory budget for an index build, split evenly across the build workers, and the budget for folding new writes into the index. Together with `tin.rss_baseline` it decides how many build workers can run. |
| `max_parallel_maintenance_workers` | The upper bound on build workers. |
| `max_worker_processes` | The pool that background maintenance, parallel builds, and the end-of-build WAL pass draw from. When the pool is exhausted, maintenance runs inline in the writing session and builds proceed with fewer workers. |
| `max_parallel_workers_per_gather`, `max_parallel_workers` | The cap on parallel workers for a query. TIN uses up to one worker per segment within that cap. |
| `work_mem` | Memory for deduplicating and sorting row identifiers when a query combines several predicates, for example an `OR` between a text predicate and a btree lookup. Larger sets spill to disk. |
| `shared_buffers` | Where index pages are cached. Size it to hold the part of the index your queries touch. |
| `effective_io_concurrency` | When positive, TIN issues readahead hints for some index reads. Keep it positive when the index is read from disk and `0` when the index fits in `shared_buffers`. |
| `seq_page_cost`, `random_page_cost`, `cpu_tuple_cost`, `cpu_operator_cost`, `parallel_setup_cost`, `parallel_tuple_cost`, `effective_cache_size` | TIN's cost model measures the work of each candidate plan in physical units and prices them with these settings, so they decide between serial and parallel plans and between index paths. The defaults describe spinning disk. On a cluster whose index fits in memory, `seq_page_cost = 0.1`, `random_page_cost = 0.1`, and an accurate `effective_cache_size` produce better plans. |
| `wal_level` | Changes to a TIN index are written to WAL under the same rule as built-in indexes. Only `minimal`, with an index created in the current transaction, skips logging. |
| `wal_compression` | The last phase of an index build writes the whole index to WAL. `lz4` or `zstd` reduces that WAL volume at the cost of CPU that is usually idle by then. |
| `plan_cache_mode` | Set to `force_custom_plan` when queries reach TIN as prepared statements, so each execution is planned with its TINQL query. See [Prepared statements](#prepared-statements). |
| `hot_standby_feedback` | Required on replicas that serve TIN queries. See [Read replicas](#read-replicas). |
| `autovacuum_vacuum_scale_factor`, `autovacuum_vacuum_threshold` | Decide how soon dead rows are reported to TIN. See [Vacuum](#vacuum). |

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
