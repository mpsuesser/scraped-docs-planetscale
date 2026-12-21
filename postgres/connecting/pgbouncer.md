---
url: https://planetscale.com/docs/postgres/connecting/pgbouncer
title: "Pgbouncer"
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

# PgBouncer

> PgBouncer provides connection pooling for your Postgres database.

This page covers Postgres.

## When to use PgBouncer

PgBouncer is generally recommended for OLTP workloads. All application connections should be routed through PgBouncer whenever possible. Learn more about the pros and cons of the different connection methods on the [connections overview page](https://planetscale.com/docs/postgres/connecting.md).

PlanetScale provides several options for using PgBouncer, including local PgBouncers, dedicated primary PgBouncers, and dedicated replica PgBouncers.

PgBouncer connections operate in transaction mode, which means pooled server connections are assigned to client connections on a per-transaction level. This provides excellent performance for OLTP workloads but limits certain PostgreSQL features that require persistent connections. Learn more at the [PgBouncer documentation](https://www.pgbouncer.org/features.html).

## When to NOT use PgBouncer

For use cases that require long-running operations, direct connections on port `5432` are recommended. For example:

* Schema changes and DDL
* OLAP, analytics, reporting, or batch processing
* Session-specific features: Custom session variables, temporary tables
* ETL processes and data streaming
* Long-running transactions or queries that span multiple transactions
* Creating a local backup with `pg_dump`

## Local PgBouncer

Every PlanetScale Postgres database includes an instance of PgBouncer running on the same node as the primary Postgres database (local PgBouncer). To connect to PgBouncer, use the same credentials as a direct connection, but use port `6432` instead of the Postgres default of `5432`. For example:

```bash theme={null}
psql 'host=xxxxxxxxxx-useast1-1.horizon.psdb.cloud port=6432 user=postgres.xxxxxxxxxx password=pscale_pw_xxxxxxxxxxxxxxxxxx dbname=my_database sslnegotiation=direct sslmode=verify-full sslrootcert=system'
```

> [!NOTE]
>
> The local PgBouncer does not support routing queries to replicas. All connections through the local PgBouncer are automatically routed to the primary database, regardless of the username specification. Use a [dedicated replica PgBouncer](#dedicated-replica-pgbouncers) for replica access.

## Dedicated replica PgBouncers

Dedicated replica PgBouncers can be created to run on nodes separate from the Postgres servers. This is useful for applications that send significant read traffic to replicas and need connection pooling. This offers similar high-availability benefits as the local PgBouncer but is used for read-only replica traffic.

### Creating a dedicated replica PgBouncer

You must be a database or organization administrator to create PgBouncers.

1. From the PlanetScale organization dashboard, select the desired database
2. Navigate to the **Clusters** page from the menu on the left
3. Choose the branch where you want to add a PgBouncer in the "**Branch**" dropdown
4. Select the **PgBouncers** tab
5. Scroll down to the "**Dedicated replica PgBouncers**" section
6. Click the "**Add a replica PgBouncer**" button

![Dedicated replica PgBouncer](https://mintcdn.com/planetscale-2/o_cHHlFu3sW-NBEp/postgres/connecting/dedicated-replica-pgbouncer-darkmode.png?fit=max\&auto=format\&n=o_cHHlFu3sW-NBEp\&q=85\&s=c4fe58ffe61cf43cd00bf19e30e7b3c8)

7. In the pop-up dialog, give the new PgBouncer a descriptive name. Note that names can not be modified after creation.
8. Select a size based on your connection pooling needs (see [PgBouncer pricing](https://planetscale.com/docs/postgres/pricing.md#pgbouncer-pricing) for available sizes)
9. Choose how many PgBouncers to run in each availability zone (see [PgBouncers per availability zone](#pgbouncers-per-availability-zone))

![Create a PgBouncer](https://mintcdn.com/planetscale-2/o_cHHlFu3sW-NBEp/postgres/connecting/create-pgbouncer-darkmode.png?fit=max\&auto=format\&n=o_cHHlFu3sW-NBEp\&q=85\&s=fb8b7b3c7ab9b4b4860d1b30c8adea74)

10. Click "**Create replica PgBouncer**"
11. Wait a few minutes for the creation to complete

A new entry for the PgBouncer will appear in the Dedicated replica PgBouncers section once provisioning is complete.

Multiple replica PgBouncers can be created if needed. This is useful for adding additional PgBouncer capacity or for having distinct bouncers for different client applications to manage connection pooling with more precision.

#### Availability zone affinity

Dedicated replica PgBouncers can be configured to prefer routing to the Postgres replica servers inside their own availability zone. Applications deployed across several zones can benefit from lower replica query latency in this configuration. However, if your application is deployed to a single zone, this mode may direct most queries to one replica server while replicas in other zones receive little traffic. Allowing the bouncer to load balance across availability zones, without preferring its own zone, will spread the query volume across the replica servers for single-zone applications.

Select the **Prefer routing to replicas in the same availability zone** checkbox to enable affinity.

### Connecting to dedicated replica PgBouncers

Connect to dedicated replica PgBouncers by appending `|pgbouncer-name` to the username of any [role you have created](https://planetscale.com/docs/postgres/connecting/roles.md). For example, if your username is `user1.abcdefghi` and the dedicated replica PgBouncer is named `read-bouncer`, the connection username should be `user1.abcdefghi|read-bouncer`.

The hostname and password remain the same. Use port `6432` for dedicated PgBouncer connections:

```bash theme={null}
psql 'host=xxxxxxxxxx-useast1-1.horizon.psdb.cloud \
      port=6432 \
      user=postgres.xxxxxxxxxx|read-bouncer \
      password=pscale_pw_xxxxxxxxxxxxxxxxxx \
      dbname=my_database \
      sslnegotiation=direct \
      sslmode=verify-full \
      sslrootcert=system'
```

## Dedicated primary PgBouncers

A dedicated primary PgBouncer provides connection pooling for your primary database while running on nodes separate from the Postgres servers. Traffic flows from the dedicated primary PgBouncer to the local PgBouncer on the primary node, and then to Postgres. This extra layer lets client connections persist through cluster resizes, upgrades, and most failover scenarios, providing improved high availability. Primary bouncers are configured in the same way as replica bouncers.

For production OLTP workloads requiring maximum availability, see the [connection resilience guide](https://planetscale.com/docs/postgres/connection-resilience.md).

> [!NOTE]
>
> A dedicated pool runs multiple PgBouncers spread across availability zones for resiliency (see [PgBouncers per availability zone](#pgbouncers-per-availability-zone)). Connection-count settings such as `max_client_conn` and `default_pool_size` apply to each PgBouncer in the pool, so the pool's effective totals are the sum across all of them: the client-connection ceiling shown in the dashboard is the total across every PgBouncer (for example, three PgBouncers each with `max_client_conn = 100` give a ceiling of 300), and the server connections the pool can open add up the same way. See [Configuring PgBouncers](#configuring-pgbouncers).

### Connecting to dedicated primary PgBouncers

Connect to dedicated primary PgBouncers by appending `|pgbouncer-name` to the username of any [role you have created](https://planetscale.com/docs/postgres/connecting/roles.md). For example, if your username is `user1.abcdefghi` and the dedicated primary PgBouncer is named `write-pool`, the connection username should be `user1.abcdefghi|write-pool`.

The hostname and password remain the same. Use port `6432` for dedicated PgBouncer connections. For dedicated primary PgBouncers, requests route through the dedicated primary PgBouncer first, then the local PgBouncer, and finally Postgres:

```bash theme={null}
psql 'host=xxxxxxxxxx-useast1-1.horizon.psdb.cloud \
      port=6432 \
      user=postgres.xxxxxxxxxx|write-pool \
      password=pscale_pw_xxxxxxxxxxxxxxxxxx \
      dbname=my_database \
      sslnegotiation=direct \
      sslmode=verify-full \
      sslrootcert=system'
```

## Configuring PgBouncers

Each PgBouncer on the "PgBouncers" tab can be individually configured with a section like this under each PgBouncer:

![Configure a PgBouncer](https://mintcdn.com/planetscale-2/o_cHHlFu3sW-NBEp/postgres/connecting/pgbouncer-settings-darkmode.png?fit=max\&auto=format\&n=o_cHHlFu3sW-NBEp\&q=85\&s=72389b7ec1f889a41cedc22bff0ad3f2)

The basic settings are at the top, with advanced settings available as an option. Adjusting advanced settings is not recommended unless there is a good understanding of how PgBouncer works.

### PgBouncers per availability zone

Dedicated PgBouncers run in every availability zone of the associated database cluster or [dedicated read replica](https://planetscale.com/docs/postgres/scaling/dedicated-read-replicas.md). Each zone runs the same number of PgBouncers by default. You can also set a different number for each zone, for example when most of your connections arrive in one zone.

New connections are routed to a PgBouncer in the zone where they arrive. They are routed to another zone only if that zone has no PgBouncer ready.

In the dashboard, set **PgBouncers per availability zone** when you create a PgBouncer, or later in its settings. Choose **Use same number for every zone** or **Specify number for each zone**, and enter numbers from 1 to 64.

Before you change this:

* Adding PgBouncers only impacts new connections. Existing ones stay in their existing PgBouncer.
* When a PgBouncer is removed, it stops accepting new connections. It closes client connections that are idle for an hour, and any that remain after 24 hours. See [Connection lifetime](https://planetscale.com/docs/postgres/connection-resilience.md#connection-lifetime).
* The number you set is per zone. Switching from a single node to an HA cluster takes you from one zone to three, so 2 PgBouncers per zone becomes 6 in total.

#### Setting the number for each zone with the API

Use the `replicas_per_zone` field (Beta) when you [create a PgBouncer](https://planetscale.com/docs/api/reference/create_bouncer.md) or [resize one](https://planetscale.com/docs/api/reference/update_bouncer_resize_request.md). For example, in a resize request:

```json theme={null}
{
  "replicas_per_zone": [
    { "zone": "us-west-2a", "replicas": 4 },
    { "zone": "us-west-2b", "replicas": 4 },
    { "zone": "us-west-2c", "replicas": 1 }
  ]
}
```

* Always include an entry for every zone PgBouncers are currently active in. Since this is a wholesale replacement, leaving a zone out will set its PgBouncer count to `replicas_per_cell`, the default for each zone.
* Send `[]` to clear every saved number, setting all zones to `replicas_per_cell`.
* Name only zones the PgBouncers currently run in, once each, with a number from 1 to 64. You can view the zones in your PlanetScale dashboard.

### Applying configuration changes

When you save a change to a PgBouncer's [parameters](#configurable-parameters), PlanetScale applies it with a live reload. PgBouncer re-reads the updated configuration without a process restart.

In normal operation, existing client connections are preserved during this reload, so applying parameter changes does not introduce downtime or a connection reset event. Changing a dedicated PgBouncer's size or availability zone affinity, or lowering the number of PgBouncers, closes existing connections over time. See [PgBouncers per availability zone](#pgbouncers-per-availability-zone).

### Configurable parameters

The following parameters can be configured for both the local and dedicated replica PgBouncers.

#### Basic settings

| Parameter | Description |
| - | - |
| default\_pool\_size | How many server connections to allow per user/database pair. Total server connections scale by active roles multiplied by databases and must stay below the upstream limit (`max_connections` on Postgres, or `max_client_conn` on the local PgBouncer for a dedicated primary PgBouncer). Default: `20` |
| min\_pool\_size | Add more server connections to pool if below this number. Improves behavior when load returns after inactivity. Default: `0` |
| max\_client\_conn | Maximum number of client connections allowed, per PgBouncer. Default: `100` |
| server\_lifetime | The pooler will close unused server connections that have been connected longer than this. 0 means use once then close. Default: `3600` seconds |
| server\_idle\_timeout | Close server connections idle longer than this many seconds. 0 disables this timeout. Default: `600` seconds |

#### Advanced settings

Advanced parameters should only be adjusted with a thorough understanding of PgBouncer internals.

| Parameter | Description |
| - | - |
| **Connection Limits** | |
| max\_prepared\_statements | When non-zero, PgBouncer tracks protocol-level named prepared statements in transaction and statement pooling mode. Default: `200` |
| max\_db\_connections | Do not allow more than this many server connections per database (regardless of user). 0 is unlimited. Default: `0` |
| max\_db\_client\_connections | Do not allow more than this many client connections per database (regardless of user). 0 is unlimited. Default: `0` |
| max\_user\_connections | Do not allow more than this many server connections per user (regardless of database). 0 is unlimited. Default: `0` |
| max\_user\_client\_connections | Do not allow more than this many client connections per user (regardless of database). 0 is unlimited. Default: `0` |
| reserve\_pool\_size | How many additional connections to allow to a pool. 0 disables. Default: `0` |
| reserve\_pool\_timeout | If a client has not been serviced in this time, use additional connections from the reserve pool. 0 disables. Default: `5` seconds |
| **Timeouts** | |
| query\_timeout | Cancel queries running longer than this. Use with smaller server-side statement\_timeout for network problems. Default: `0` seconds |
| query\_wait\_timeout | Maximum time queries wait for execution. Client disconnected if query not assigned to server in time. 0 disables. Default: `120` seconds |
| client\_idle\_timeout | Close client connections idle longer than this. Should be larger than client-side lifetime settings. Default: `0` seconds |
| client\_login\_timeout | Disconnect clients that don't log in within this time. Prevents dead connections stalling SUSPEND and restart. Default: `60` seconds |
| idle\_transaction\_timeout | If a client has been in "idle in transaction" state longer, it will be disconnected. Default: `0` seconds |
| cancel\_wait\_timeout | Maximum time cancel requests wait for execution. Client disconnected if not assigned to server in time. 0 disables. Default: `10` seconds |
| autodb\_idle\_timeout | How long database pools stay cached after last use. After timeout, unused pools are freed and stats reset. Default: `3600` seconds |
| suspend\_timeout | How long to wait for buffer flush during SUSPEND or reboot (-R). Connection dropped if flush fails. Default: `10` seconds |
| **Server Health** | |
| server\_check\_query | Simple query to check if server connection is alive. Empty string disables sanity checking. Default: `select 1` |
| server\_check\_delay | How long to keep released connections available for immediate re-use without running server\_check\_query. 0 always runs check. Default: `30` seconds |
| **Logging** | |
| log\_connections | Log successful logins. Default: `1` (enabled) |
| log\_disconnections | Log disconnections with reasons. Default: `1` (enabled) |
| log\_pooler\_errors | Log error messages the pooler sends to clients. Default: `1` (enabled) |
| **Parameter Handling** | |
| ignore\_startup\_parameters | Allow additional startup parameters that PgBouncer normally rejects. Specify here so PgBouncer knows admin handles them. Default: `extra_float_digits` |
| track\_extra\_parameters | Additional parameters to track per client beyond the defaults. Maintained in client cache and restored when client active. Default: `IntervalStyle` |
| **Low-Level Performance** | |
| pkt\_buf | Internal buffer size for packets. Affects TCP packet size and memory usage. No need to set large for libpq packets. Default: `4096` bytes |
| sbuf\_loopcnt | How many times to process data on one connection before proceeding. Prevents big result sets stalling PgBouncer. 0 = no limit. Default: `5` |
| disable\_pqexec | Disable Simple Query protocol (PQexec). Improves security by preventing some SQL injection attacks. 0 = enabled, 1 = disabled. Default: `0` |
| **Infrastructure (Local PgBouncer only)** | |
| Number of processes | Sets the number of PgBouncer processes that will run on each node in this branch's cluster. `max_client_conn` and `default_pool_size` are split across processes rather than multiplied. Default: `1` |

Learn more about PgBouncer configuration [on their official website](https://www.pgbouncer.org/features.html).

## Restarting PgBouncers

PgBouncers can be restarted without restarting Postgres. The **Restart PgBouncer…** item is available in the cluster actions menu, below the switchover item. Postgres and direct connections on port `5432` are not affected; only connections to the selected bouncer are dropped.

### What happens during a restart

* During a dedicated PgBouncer restart, the PgBouncers in the pool restart one at a time. This allows PgBouncer to continue accepting new connections throughout the restart process. Existing connections have 2 minutes to finish their work.
* After 2 minutes, all remaining connections to that PgBouncer instance are terminated and any transactions running on them are interrupted. Your application should reconnect and retry interrupted work. See the [connection resilience guide](https://planetscale.com/docs/postgres/connection-resilience.md) for how to handle this safely.
* Traffic through [dedicated primary PgBouncers](#dedicated-primary-pgbouncers) also passes through the local PgBouncer, so restarting the local PgBouncer can interrupt transactions sent through them too.

How long a restart takes depends on the number of PgBouncers in the pool.

### Restarting from the dashboard

You must be a database or organization administrator to restart PgBouncers.

1. On the branch page, open the cluster actions menu and select **Restart PgBouncer…**
2. Choose the PgBouncer to restart. **Built-in PgBouncer** is the local PgBouncer on the primary. Dedicated PgBouncers are listed by name.
3. Click **Restart PgBouncer**.

While the restart runs, the PgBouncer's card on the branch page shows that it is restarting. Restarts appear in the branch's changes history and as events on the metrics graphs.

A PgBouncer accepts one restart at a time. You can't restart a dedicated PgBouncer during a configuration change or resize. You can't restart any PgBouncer while the branch is not ready or is asleep.

### Restarting with the API

See the [create bouncer restart API reference](https://planetscale.com/docs/api/reference/create_bouncer_restart.md) for details.

## How PgBouncer works

Connection reuse is the key mechanism that makes PgBouncer effective. When a client completes a transaction, PgBouncer returns the server connection to the pool rather than closing it. The next client transaction can immediately reuse that existing connection without incurring the overhead of spawning a new Postgres process. This allows a single pooled connection to serve hundreds or thousands of client connections over its lifetime, enabling applications to scale far beyond the constraints of direct connections.

### Pooling modes

PgBouncer supports three pooling modes, but PlanetScale-managed PgBouncers operate in transaction pooling mode only.

* **Transaction pooling**: Assigns client connections to pooled server connections on a per-transaction level and allows multi-statement transactions. This mode provides the multiplexing benefits PlanetScale optimizes for and is the default on every PgBouncer we run.

* **Statement pooling**: Assigns client connections to pooled server connections on a per-query basis. This mode does not allow multi-statement transactions, which is unsuitable for most use cases.

* **Session pooling**: Each client connection is given a dedicated connection from the PgBouncer pool for its entire duration. Because the mapping stays 1:1, Postgres connection counts do not decrease, connection limits are reached at the same rate, and PgBouncer adds another proxy layer that introduces latency. If your workload needs persistent sessions, connect directly to Postgres on port `5432` instead of adding a PgBouncer hop.

If you are worried about exhausting connection limits by connecting directly, switching to session pooling reaches the same limit while still adding another proxy layer.

### Limitations of transaction pooling

PgBouncer's transaction pooling mode provides excellent performance for OLTP workloads but limits certain PostgreSQL features that require persistent connections:

* Prepared statements that persist across transactions (protocol-level prepared statements work with `max_prepared_statements` configured)
* Temporary tables
* `LISTEN`/`NOTIFY`
* Session-level advisory locks
* `SET` commands that persist beyond a transaction

For operations requiring these features, use a direct connection instead (see the [connections overview](https://planetscale.com/docs/postgres/connecting.md#direct-primary-connections)).

### Benefits during maintenance operations

Using PgBouncer provides improved availability during configuration changes. When modifying Postgres Parameters, some changes require the server to be restarted. When these restarts happen, any direct connections to Postgres will be terminated. However, when using PgBouncer, client connections are maintained and PgBouncer handles reconnecting to Postgres after it restarts. The [operations philosophy documentation](https://planetscale.com/docs/postgres/operations-philosophy.md) covers more details on how connections are managed during various database lifecycle operations.

### Scaling PgBouncer

PgBouncer itself is a lightweight process, but high connection volumes or high query throughput can eventually exhaust its capacity. PlanetScale offers multiple PgBouncer sizes to handle different workload demands. Each size provides increased CPU and memory resources, allowing PgBouncer to handle more concurrent client connections and higher query throughput without becoming a bottleneck. See [PgBouncer pricing](https://planetscale.com/docs/postgres/pricing.md#pgbouncer-pricing) for available sizes.

### PgBouncer error messages

PgBouncer has custom error messages that may be encountered in addition to standard Postgres errors. The [PgBouncer config documentation](https://www.pgbouncer.org/config.html) describes these errors and can be a helpful resource for troubleshooting connection issues.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
