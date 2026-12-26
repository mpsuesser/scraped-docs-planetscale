---
url: https://planetscale.com/docs/neki/query-planning
title: "Query Planning"
description: ""
access_date: 2026-12-26T12:20:45.835Z
current_date: 2026-12-26T12:20:45.835Z
---

A query plan defines where each part of a SQL statement runs. It contains routes that send work to shards and, when needed, router operations that combine shard results.

## How a statement becomes a plan

Incoming queries to a Neki database cluster are planned after being parsed at the router.

The planner builds the plan from four inputs:

- **The SQL statement.** The statement defines the tables, predicates, and operations that the plan must cover.
- **The database schema.** The schema defines the tables, columns, types, and indexes that the statement refers to.
- **The data topology.** The [data topology](data-topology.md) defines which shards hold the rows of each table.
- **Statistics.** Statistics collected from the shards give the planner row estimates to compare alternative plans. See [Cost model, cardinality estimation, and statistics](#cost-model-cardinality-estimation-and-statistics).

### Query plan cache and protocols

The query protocol determines whether two statements can share a plan. With Postgres’s simple query protocol, Neki replaces eligible literal values with parameters before looking up a plan. `user_id = 1337` and `user_id = 999`, for example, both become `user_id = $1` and can share a plan.

The value for `$1` is bound at execution, when it can direct the route to a different shard.

Preparing a statement does not pin its plan. The router looks it up again using the current `search_path` and session role, and may rebuild it if the cached copy was evicted or invalidated by a schema, topology, or statistics change.

### Choosing a planner

Neki has two query planners. Both use the same inputs and the same [cost model](#cost-model-cardinality-estimation-and-statistics). They differ in how many alternative join orders they compare for a statement that joins several tables:

| Planner | How it orders joins |
| --- | --- |
| `fast` (default) | Builds the join order one step at a time, and at each step takes the join that looks cheapest. It plans quickly, but can miss a cheaper order. This approach is known as greedy operator ordering (GOO). |
| `deep` | Searches the join orders of the joined tables and compares complete alternatives by cost before it chooses one. It does more planning work, within fixed limits. It uses an extended version of the DPhyp algorithm, which builds the best plan for a group of tables from the best plans for smaller groups. Along with the join order, it considers where rows that are already sorted can save a later sort, and whether to aggregate rows before a join instead of after it. |

`deep` does not yet plan every statement that `fast` plans. When `deep` cannot plan a statement, Neki plans it with `fast`, so selecting `deep` does not make a query fail.

Select the planner with the `__neki.planner` setting. The simplest way is to set it in the connection string, so every session that the client opens uses that planner. In a connection URI, add it to the `options` parameter, URL-encoded:

```text
postgresql://<USERNAME>:<PASSWORD>@<HOST>:5432/postgres?sslmode=verify-full&sslrootcert=system&options=-c%20__neki.planner%3Ddeep
```

For `psql`, use `PGOPTIONS`:

```shellscript
PGOPTIONS='-c __neki.planner=deep' \
  psql 'host=<HOST> port=5432 user=<USERNAME> password=<PASSWORD> dbname=postgres sslnegotiation=direct sslmode=verify-full sslrootcert=system'
```

To make a planner the default for every session on a database, without changing the connection strings, store it as a database setting, as for any Postgres setting:

```sql
ALTER DATABASE postgres SET "__neki.planner" = 'deep';
```

`ALTER ROLE <ROLE> SET "__neki.planner" = 'deep'` does the same for the sessions of one role. A stored setting applies to sessions that connect after it. Sessions that are already open keep their planner until they reconnect. As in Postgres, a role setting takes precedence over a database setting, and the connection string takes precedence over both. To remove the stored default:

```sql
ALTER DATABASE postgres RESET "__neki.planner";
```

If a stored value names a planner that does not exist, Neki skips that value and logs the session in with a `WARNING`, as Postgres does for a stored setting it cannot apply.

To change the planner inside a session, use `SET`. `SET LOCAL` limits the change to the current transaction, and `RESET` returns to the session’s default:

```sql
SET __neki.planner = 'deep';
RESET __neki.planner;
```

The plan cache keeps the plans of each planner apart, so two sessions with different planners never share a cached plan.

To decide whether `deep` helps a query, compare the plans of both planners in one session:

```sql
EXPLAIN (NEKI_PLAN)
SELECT u.name, count(*)
FROM users AS u
JOIN orders AS o ON o.user_id = u.user_id
GROUP BY u.name;

SET __neki.planner = 'deep';

EXPLAIN (NEKI_PLAN)
SELECT u.name, count(*)
FROM users AS u
JOIN orders AS o ON o.user_id = u.user_id
GROUP BY u.name;

RESET __neki.planner;
```

To compare the actual row counts and timings of the two plans, use `EXPLAIN ANALYZE` instead. See [EXPLAIN in Neki](#explain-in-neki).

## EXPLAIN in Neki

A Neki plan has two levels. At the router level, Neki routes work to shards and combines the results. At the shard level, each shard’s Postgres plans the SQL that Neki sends to it. Neki designs `EXPLAIN` for maximal compatibility with Postgres, so tools that read Postgres `EXPLAIN` output can also read Neki plans. The `EXPLAIN` modes differ in which levels they show:

| Mode | Shows |
| --- | --- |
| `EXPLAIN` | Both levels: Neki’s plan with the Postgres plan of each shard that a route involves (the default) |
| `EXPLAIN (NEKI_PLAN)` | Only the router level: Neki’s routes and router operations |
| `EXPLAIN (PG_PLAN)` | Only the shard level: Postgres’s own `EXPLAIN`, passed through unchanged |

`NEKI_PLAN` and `PG_PLAN` select different levels, so writing both in one `EXPLAIN` is rejected.

The examples in this section use the [example schema](example-schema.md), where `public.orders` belongs to the `user_data` shard group and uses `user_id` as its primary shard index.

### EXPLAIN options

Every mode accepts PostgreSQL’s `EXPLAIN` options, except `NEKI_PLAN`, which renders Neki’s plan alone and accepts only the options the Neki renderer honors. The composition and the `PG_PLAN` passthrough forward the options to the shard-level `EXPLAIN`; under the composition, `SERIALIZE` and `SUMMARY` stay on the router.

`COSTS` works in all modes. `COSTS OFF` removes the cost estimates from Neki’s operators and from the shard-level Postgres plans.

`VERBOSE` adds an `Output` line to Neki’s own operators, the way it adds one to Postgres’s. `Output` names the expression at each column an operator emits, such as `Output: user_id, row_number() OVER ()`. An operator that only forwards its input’s rows repeats that input’s `Output`, so the column chain from a `Route` to the root stays unbroken. Neki prints `Output` only on the operators that own or forward a row layout.

`BUFFERS`, `SETTINGS`, `WAL`, and `MEMORY` have no effect on Neki’s own operators.

Three options make the router do its own work as part of processing:

- `ANALYZE` executes the statement, and the router adds its own actual row counts, remote calls, timings, and bytes.
- `SERIALIZE` re-encodes every result row on the router and reports the serialization time and volume. It requires `ANALYZE`, and `SERIALIZE BINARY` measures the binary format.
- `GENERIC_PLAN` plans the statement with no parameter values, inferring the placeholder types the way Postgres’s `GENERIC_PLAN` does. The shard plans keep `$1`, `$2`, and so on.

All four output formats (`TEXT`, `JSON`, `XML`, and `YAML`) are supported in all modes. The default format is `TEXT`.

### EXPLAIN

A bare `EXPLAIN` serves Neki’s plan together with the Postgres plan of every shard that a route involves. A Postgres plan shows how a shard plans to run the SQL that Neki sends to it, so a workflow that reads Postgres plan output keeps working while the plan also shows the router level.

For each route, Neki sends a plain Postgres `EXPLAIN` to every shard that the route involves:

| Route | Shards that receive the `EXPLAIN` |
| --- | --- |
| Scatter | Every shard in the shard group |
| Equality or `IN` | The shards that hold the listed values |
| Any shard, such as a read from a reference table | Every candidate shard |

Each route shows its shard plans under one of two labels. `All shard plans` (`"ShardPlans": {"All": [...]}` in the structured formats) means that every listed shard runs the route’s SQL. `Any one shard plan` (`"Any"`) means that the route runs on one of the listed shards, selected arbitrarily.

A scatter read from `users` in the [example schema](example-schema.md) shows the plan of both shards in the group:

```sql
EXPLAIN
SELECT user_id, name
FROM users;
```

```text
Collapse  (cost=0.00..3000.00 rows=1000 width=151)
  ->  Route [Scatter]  (cost=0.00..3000.00 rows=1000 width=151)
        Query: SELECT user_id, name FROM public.users
        ShardGroup: user_data
        Unique shard plans
        ->  Shard shard-a, shard-b
              ->  Seq Scan on users  (cost=0.00..1.20 rows=20 width=15)
```

By default, shards that ran the same plan shape share one block, so a scatter over many shards prints one block per shape instead of one per shard. The `Unique shard plans` label introduces such a block; the block’s `Shard` line lists every shard in the group, and the block shows the plan of the shard with the lowest uid. Neki shows at most eight blocks per route; when a route has more shapes, the last block counts the dropped shapes’ shards and executions, under `Shards beyond shown plans` and `Executions beyond shown plans`.

To show every shard’s plan separately, turn the collapse off for the session:

```sql
SET __neki.explain_collapse_shards = false;

EXPLAIN
SELECT user_id, name
FROM users;

RESET __neki.explain_collapse_shards;
```

```text
Collapse  (cost=0.00..3000.00 rows=1000 width=151)
  ->  Route [Scatter]  (cost=0.00..3000.00 rows=1000 width=151)
        Query: SELECT user_id, name FROM public.users
        ShardGroup: user_data
        All shard plans
        ->  Shard shard-a
              ->  Seq Scan on users  (cost=0.00..1.20 rows=20 width=15)
        ->  Shard shard-b
              ->  Seq Scan on users  (cost=0.00..1.30 rows=30 width=15)
```

When the whole statement runs on the shards with no router operations, Neki omits the route node and the output is a Postgres plan:

```sql
EXPLAIN
SELECT order_id
FROM public.orders
WHERE user_id = 1337;
```

```text
Shard shard-a
  Seq Scan on orders  (cost=0.00..2.00 rows=1 width=8)
    Filter: (user_id = 1337)
```

Some routes take values that exist only after the statement starts to run, for example the inner side of a correlated subquery. Without `ANALYZE`, Neki rejects the composition for such a plan; use `EXPLAIN (NEKI_PLAN)` to see only Neki’s plan, or rerun with `ANALYZE`.

With `ANALYZE`, Neki executes the statement. The output adds Neki’s actual row counts and timings, and per-shard statistics for each route. A route whose rows go directly to the client shows each shard’s `EXPLAIN ANALYZE` output. A route whose rows feed a router operation, such as one input of a join, shows a plain Postgres `EXPLAIN` from each shard that the route used. Shards that ran the same plan shape share a block, and the block’s statistics sum the group’s executions.

In the following example, the route’s rows feed the router-side `Aggregate`, so the shards show a plain `EXPLAIN` with their statistics:

```text
Aggregate [Ordered]  (cost=0.00..2002.00 rows=1 width=32) (actual time=0.236..0.238 rows=1 loops=1)
  RowsTotal: 1
  CostAtActualRows: Total=2002 RemoteCalls=2 RowsProcessed=2 NetworkRows=2
  ->  Collapse  (cost=0.00..2002.00 rows=2 width=32) (actual time=0.217..0.220 rows=2 loops=1)
        RowsTotal: 2
        CostAtActualRows: Total=2002 RemoteCalls=2 NetworkRows=2
        ->  Route [Scatter]  (cost=0.00..2002.00 rows=2 width=32) (actual time=0.216..0.217 rows=2 loops=1)
              RowsTotal: 2
              RemoteCalls: 2
              NetworkBytesIn: 102
              AvgWidth: 51
              CostAtActualRows: Total=2002 RemoteCalls=2 NetworkRows=2
              Query: SELECT sum(total_amount) FROM public.orders WHERE created_at > $1::timestamp without time zone
              ShardGroup: user_data
              ->  Shard shard-a, shard-b
                    Shard Stats: Executions=2 TimeMs=0.425 RowsOut=2 BytesIn=102
                    ->  Aggregate  (cost=2.45..2.46 rows=1 width=32)
                          ->  Seq Scan on orders  (cost=0.00..2.40 rows=18 width=5)
                                Filter: (created_at > ('2026-09-09'::cstring)::timestamp without time zone)
Planning Time: 0.192 ms
Execution Time: 0.239 ms
```

`ANALYZE` executes the statement being explained. This is especially risky for data-changing statements: an `INSERT`, `UPDATE`, `DELETE`, or `MERGE` under `ANALYZE` changes rows on every shard that the plan reaches, and the changes stay.

[EXPLAIN output reference](explain-reference.md) shows the complete `NEKI_PLAN` and composition output of a query with router operations, in every format.

### EXPLAIN (NEKI\_PLAN)

`EXPLAIN (NEKI_PLAN)` shows Neki’s plan: the routes that send work to shards, and the router operations that combine their results. Without `ANALYZE`, it does not contact the shards. The output shows only router-level plan nodes. The route node is the boundary: it shows the SQL that runs on the shards, but not the shard-level plans.

An equality predicate on `orders.user_id` produces one route:

```sql
EXPLAIN (NEKI_PLAN)
SELECT order_id
FROM public.orders
WHERE user_id = 1337;
```

```text
Route [EqualUnique]  (cost=0.00..1100.00 rows=100 width=8)
  Query: SELECT order_id FROM public.orders WHERE user_id = $1
  ShardGroup: user_data
  Values: $1
```

The `Query` field uses a reusable parameterized form of the SQL, so the literal `1337` appears as `$1`. `Values: $1` is the parameter the route resolves, and `ShardGroup: user_data` names the topology group that receives the route. `Route [EqualUnique]` is the single-shard routing choice.

An `IN` predicate produces a route for the selected values:

```sql
EXPLAIN (NEKI_PLAN)
SELECT order_id
FROM public.orders
WHERE user_id IN (42, 999);
```

```text
Collapse  (cost=0.00..2500.00 rows=500 width=8)
  ->  Route [IN]  (cost=0.00..2500.00 rows=500 width=8)
        Query: SELECT order_id FROM public.orders WHERE user_id = ANY($1)
        ShardGroup: user_data
        Values: $1
```

`Route [IN]` narrows the query to the shards holding the listed values. It has `multi` [fanout](shard-targeting-fanout.md#controlling-fanout). `Collapse` indicates where Neki turns those responses into one result.

An aggregate without a usable shard-key predicate scatters across the group:

```sql
EXPLAIN (NEKI_PLAN)
SELECT count(*)
FROM public.orders;
```

```text
Aggregate [Ordered]  (cost=0.00..2002.00 rows=1 width=8)
  ->  Collapse  (cost=0.00..2002.00 rows=2 width=8)
        ->  Route [Scatter]  (cost=0.00..2002.00 rows=2 width=8)
              Query: SELECT count(*) FROM public.orders
              ShardGroup: user_data
```

`Route [Scatter]` indicates this is a scatter-gather query, which requires contacting all shards in the shard group to complete the query. Each shard computes a partial count, and the router-side `Aggregate` adds the partial results before returning the final count.

As a shard group grows, the number of shards used by scatter queries increases. This may be acceptable for occasional full-group aggregates and other whole-table operations, but scatter-gather execution of frequent queries should be avoided because it increases utilization of database and network resources. If you expect a query to be single-shard but are seeing `Route [Scatter]` in the query plan, check for a suitable shard-key predicate or consider using a [global secondary index (GSI) lookup](reference-tables-and-gsis.md#gsi-mapping).

### EXPLAIN (PG\_PLAN)

`PG_PLAN` requests one shard’s plan for the query, so it returns a plan only when the Neki plan is a single route. An `EqualUnique` route runs on one shard, and Neki returns that shard’s plan. A scatter or `IN` route reaches several shards, so Neki picks one as the representative and returns its plan.

```sql
EXPLAIN (PG_PLAN)
SELECT order_id
FROM public.orders
WHERE user_id = 1337;
```

```text
Seq Scan on orders  (cost=0.00..2.00 rows=1 width=8)
  Filter: (user_id = 1337)
```

When the Neki plan is not a single route, Neki rejects the statement with SQLSTATE `NK017`:

```text
ERROR:  This statement requires Neki router processing
HINT:  Drop \`PG_PLAN\` to get the default composition, where ANALYZE executes the statement
```

`EXPLAIN (PG_PLAN, ANALYZE)` executes the statement, so it is accepted only when the Neki plan is a single route that runs on one shard. A scatter or `IN` route that reaches several shards is rejected with SQLSTATE `NK017`.

### Cost model, cardinality estimation, and statistics

> *A perfect search over bad estimates is just a very efficient way to find the wrong plan.*

Neki’s query planner uses statistics collected from the shards. The statistics must exist on the shards before Neki can collect them, and keeping them current is your responsibility. Postgres has many kinds of statistics. The [Postgres documentation on planner statistics](https://www.postgresql.org/docs/current/planner-stats.html) describes them.

The planner estimates the number of rows that each part of a plan produces. These cardinality estimates come from the collected statistics. The cost model then uses the estimates to compare the alternative plans and choose the cheapest one.

Neki collects the following statistics from the catalog of each shard’s Postgres. This list grows as Neki collects more kinds of statistics.

- The estimated row count of each table.
- The number of distinct values (`n_distinct`) and the fraction of NULL values (`null_frac`) of each column that is part of an index, or of a primary key, foreign key, or unique constraint.

A collector on each shard reads the catalog periodically and sends changes to the routers. A significant change invalidates the cached plans that depend on the changed statistics.

Postgres writes statistics when `ANALYZE`, autoanalyze, `VACUUM`, or `CREATE INDEX` runs. A freshly loaded table has no statistics until one of these runs. Until then, the planner uses default estimates. `ANALYZE` and `VACUUM` sent through a router run on every shard.

[Data topology](data-topology.md#choosing-a-shard-index) recommends a Postgres index on the shard-key columns, and [Best practices](best-practices.md) recommends that you keep their statistics current. Indexes and current statistics give the planner the estimates it needs to find a good plan. An index also adds its columns to the set whose statistics Neki collects.

`EXPLAIN` shows what the planner does with its inputs. Creating and dropping indexes, and running `ANALYZE`, change what the planner has to work with. Repeat the two steps to keep your queries fast:

1. Inspect the plan with `EXPLAIN`.
2. Change the indexes or refresh the statistics, then inspect the plan again.

Insights helps in this process. Use [Query Insights](monitoring/query-insights.md) to observe the workload, and [schema recommendations](monitoring/schema-recommendations.md) for DDL suggestions based on production telemetry.

## Statement types

Neki plans read queries (`SELECT`) and data-changing statements (`INSERT`, `UPDATE`, `DELETE`, and `MERGE`) the standard way, which [EXPLAIN in Neki](#explain-in-neki) describes. When a plan reaches several shards, Neki sends the shard requests in parallel and combines the responses into one Postgres result.

Some results require more than concatenating rows from each shard. Neki can combine partial aggregates, apply ordering and limits across shards, or complete joins that cannot be pushed into the shards.

Neki plans a statement the same way inside and outside an explicit transaction. The transaction limits only how the plan runs, which [Transactions](transactions.md) describes.

The statement types in the following sections have their own planning.

### DDL

Neki keeps the same schema on every shard, so data definition language (DDL) sent through a router runs on every managed shard. Multi-shard DDL is not atomic across the deployment. A failure can leave the change applied on some shards but not others.

Managed [schema-change workflows](schema-changes.md) add readiness checks and coordinate completion through online or direct execution paths.

### COPY

Neki plans `COPY` on its own path because the rows arrive as a data stream after the statement, not in the statement text. For `COPY FROM` into a sharded table, Neki routes each incoming row to a shard.

`COPY FROM` can route rows into a sharded table when the input includes the columns needed by its primary shard indexes. It is rejected when that table has an enabled GSI because COPY does not maintain GSI lookup rows. Keep the GSI disabled during the copy, then backfill and verify the lookup table before enabling it.

Client `COPY TO STDOUT` works for a sharded table, a reference table, and a materialized view, including binary. File `COPY` remains unsharded-only.

### Cursors

Neki plans the query of a `DECLARE` statement the standard way, then builds the cursor from the plan:

- When the plan is a single route, each shard that the route resolves to opens its own Postgres cursor.
- When the plan has router operations, the router serves the cursor. It runs the plan and returns rows as `FETCH` statements ask for them.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.
