---
url: https://planetscale.com/docs/neki/constraints-relationships
title: "Constraints Relationships"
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

# Constraints and relationships

> Constraints, foreign keys, triggers, and table co-location in Neki

Neki routes queries and distributes data according to the [topology](https://planetscale.com/docs/neki/data-topology.md).
Each shard keeps its portion of the data and a copy of the catalog
(database metadata) describing databases, schemas, tables, and other Postgres objects.

The routers facilitate query execution across shards, and shard catalogs are
synchronized using the [authoritative shard group](https://planetscale.com/docs/neki/data-topology.md#authoritative-shard-group) as the source of truth.
However, a shard executes queries (or parts of a distributed query) independently
of other shards. As a result, constraints are evaluated separately by each
shard using its own portion of the data. Similarly, triggers fire locally on each
shard receiving the statement or containing the row, not globally on the router.

When designing constraints, foreign key hierarchies, or triggers for Neki tables, think of
each shard as an independent Postgres instance representing a slice of the cluster's dataset.
The logic of such objects should apply only to the data within that slice and shouldn't depend on
(or try to modify) data from other slices.

## Generic constraints

Generic `CHECK` and `NOT NULL` constraints act as validation filters for row values.
Neki evaluates those constraints on the shards, not on the routers, and the check
only sees data available on the shard where it fired. A constraint that reads only
the columns of the row being written, using built-in or deterministic functions,
behaves as it does on a single Postgres server.

When a function-based constraint is created, Neki rejects certain patterns described in [error codes](https://planetscale.com/docs/neki/error-codes.md).
Changes in the function body aren't revalidated afterward, and Neki doesn't
check whether a function is deterministic or which tables it reads.

As a best practice, keep `CHECK` expressions deterministic, limited to the row's own columns, and not dependent on data from other shards.

## Foreign keys

A foreign key constraint is enforced if the parent and child rows route to the same shard.
This rule is met in relationships between:

* Unsharded tables stored on the same shard.
* Sharded tables in the same shard group using the same shard key.
* Reference parent tables and sharded child tables stored in the same shard group.
  A constraint won't function correctly in the opposite direction (sharded parent, reference child):
  each shard holds all the children (a full copy of a reference table) but only
  some of the parents (a slice of a sharded table), so some children won't find their parents.

> [!NOTE]
>
> **Same shard key** doesn't have to be the same shard index identifier in the Neki topology.
> Different shard indexes using the same hash type on columns storing the same
> logical data yield the same hash values and satisfy this requirement.

> [!WARNING]
>
> Tables in different shard groups can initially map their key ranges to the same
> shards, but each shard group can be resharded independently. Over time, their
> mappings can diverge, and then parent and child rows stop resolving to the
> same shard. Keep tables related by a foreign key in the same shard group.

To demonstrate a sharded table scenario, consider these tables mentioned in the [example schema](https://planetscale.com/docs/neki/example-schema.md).
A foreign key constraint is declared on `orders` so that each order is bound to a user:

```sql theme={null}
CREATE TABLE public.users (
    user_id    bigint PRIMARY KEY, -- foreign key parent
    name       varchar(255) NOT NULL,
    email      varchar(255) NOT NULL,
    created_at timestamp NOT NULL DEFAULT now()
);

CREATE TABLE public.orders (
    order_id     bigint PRIMARY KEY,
    user_id      bigint NOT NULL REFERENCES users (user_id), -- foreign key child
    order_date   date NOT NULL,
    total_amount numeric(10, 2),
    status       varchar(50),
    created_at   timestamp NOT NULL DEFAULT now()
);
```

For this constraint to hold, both tables should route to the same shard for the
same values of `user_id`, so both tables should be sharded by `user_id`.
If `users` were sharded by `user_id` but `orders` were sharded by `order_id`,
user-order row pairs belonging to the same user wouldn't always resolve to the same shard.
Some child rows wouldn't find their parents, and you'd see constraint violation errors during inserts.

> [!WARNING]
>
> In a scenario with mismatched foreign key and shard key columns, some parent-child
> row pairs still resolve to the same shard, but only by coincidence.
> Evaluate foreign key constraints by their formal definition and not by the
> observed placement of row samples.

### Cascading updates

Alignment between foreign key and shard key columns is also necessary to ensure
that cascaded updates don't try to modify shard key values in child tables.

Consider the following data model expanding upon the previous example:

```sql theme={null}
CREATE TABLE public.users (
    user_id    bigint PRIMARY KEY, -- shard key
    name       varchar(255) NOT NULL,
    email      varchar(255) NOT NULL,
    created_at timestamp NOT NULL DEFAULT now()
);

CREATE TABLE public.orders (
    order_id     bigint PRIMARY KEY,
    user_id      bigint NOT NULL REFERENCES users (user_id), -- shard key
    order_date   date NOT NULL,
    total_amount numeric(10, 2),
    status       varchar(50),
    created_at   timestamp NOT NULL DEFAULT now()
);

CREATE TABLE public.order_items (
    order_id     bigint NOT NULL
                 REFERENCES orders (order_id) ON UPDATE CASCADE, -- shard key
    item_id      bigint NOT NULL,
    quantity     int,
    unit_amount  numeric(10, 2),
    UNIQUE (order_id, item_id)
);
```

The `order_items` table links orders with store items. The `users` and `orders` tables
are still sharded by `user_id`, but there's no `user_id` column in `order_items`.
It may seem reasonable to shard `order_items` by `order_id`, but this would
require cascading updates on `order_items.order_id`, which is the table's shard key.

Neki blocks updates to shard key values, including cascaded updates. This scenario
can be solved in a number of ways:

1. Add a `user_id` column to `order_items` and shard by it, which is logically redundant but supports the constraint.
2. Limit the constraint to two tables instead of three, and shard those two tables by the same key.
   Perhaps the application doesn't remove users frequently (if ever), and you can handle the `users`-`orders` relationship in the application code.
   The foreign key between `orders` and `order_items` stays, both tables sharded by `order_id`.
3. Implement relationships in the application code to relax shard key choices.

The final choice also depends on query join patterns: if you frequently join all three tables,
it's best to use the same shard key for all of them (option 1 above).

### Cascading deletes

If the constraint follows design principles described in [foreign keys](#foreign-keys)
and [cascading updates](#cascading-updates), the `ON DELETE CASCADE`
clause behaves as it does on a single Postgres server because parent and child rows are bound to the same shards:

* Child rows must exist on the same shards as their parents, firstly because of Neki
  routing and secondly because the constraint blocks the insertion of orphans.
* With no room for unintentional cascaded updates, children couldn't have had their
  parent identifiers updated after insertion. Parent-child row chains are therefore
  unbroken and there are no orphans that could be left behind by a cascading delete.

## Constraints on reference tables

Constraints on reference tables are evaluated on each shard holding a copy of the table.
If all shard-local copies of a reference table are in sync, then a constraint on
that table behaves the same way as a constraint on an unsharded table.

Reference table copies stay in sync unless some copies were accidentally modified, for example,
using [shard targeting](https://planetscale.com/docs/neki/shard-targeting-fanout.md#targeting-one-shard-directly).
A reference table with divergent copies is an atypical scenario, and you should
remediate it by resolving the differences.

A transaction that produces a constraint violation on some but not all reference
table copies aborts and rolls back. Neki does not reconcile the differences or fill in the gaps.

## Uniqueness

For unsharded and reference tables, `UNIQUE` and `PRIMARY KEY` constraints work
as they do on a single Postgres server. Unsharded tables are a trivial case because all their data is stored on a single shard.
Reference tables behave in the same way when all shard-local copies of the table are in sync.
See [constraints on reference tables](#constraints-on-reference-tables) to learn more.

When you create a `UNIQUE` or `PRIMARY KEY` constraint on a sharded table, Neki does not create a
unique index structure with a global (cluster-level) scope. As with other constraints,
uniqueness is evaluated by each shard based on the data it stores.

There are two main ways to implement uniqueness in Neki.

### Shard key constraints

This technique uses the shard key column as part of a composite (multi-column) constraint.
Consider the `order_items` table from earlier:

```sql theme={null}
CREATE TABLE public.order_items (
    order_id     bigint NOT NULL
                 REFERENCES orders (order_id) ON UPDATE CASCADE, -- shard key
    item_id      bigint NOT NULL,
    quantity     int,
    unit_amount  numeric(10, 2),
    UNIQUE (order_id, item_id)
);
```

The table links orders with items, so `(order_id, item_id)` is a natural combination
of values that must be unique.

The table is sharded by `order_id` and has a unique constraint on `(order_id, item_id)`.
The shard key ensures that rows with the same value of `order_id` resolve to
the same shard, so any combination of `(SAME order_id, ANY item_id)` routes to the same shard.
As a result, the constraint holds locally on each shard (per Postgres rules)
as well as globally across shards (due to Neki routing).

Use this technique when the shard key is a natural part of a composite
value that must be unique. The order in which columns are listed in the constraint doesn't affect uniqueness.

### Lookup table constraints

This technique uses a lookup table to implement a mapping between values
stored in a sharded table. Consider this table mentioned in the [example schema](https://planetscale.com/docs/neki/example-schema.md):

```sql theme={null}
CREATE TABLE public.accounts (
    account_id bigint PRIMARY KEY,
    label      text,
    email      text NOT NULL,
    phone      text NOT NULL,
    category   integer
);
```

Assume that the table is sharded by `account_id` but you also want account emails and phone numbers to be unique.
Using a shard key constraint isn't feasible because neither `(account_id, email)`
nor `(account_id, phone)` is a natural composite value that could be usefully constrained.
Every account gets a different ID, so unique constraints such as those would never reject a duplicate email or phone number.

To solve this scenario, you can create unsharded lookup tables with a primary key
on the value you want to constrain:

```sql theme={null}
CREATE TABLE public.accounts_by_email (
    email      text PRIMARY KEY,
    account_id bigint NOT NULL
);

CREATE TABLE public.accounts_by_phone (
    phone      text PRIMARY KEY,
    account_id bigint NOT NULL
);
```

Then list the lookup tables as [global secondary indexes](https://planetscale.com/docs/neki/reference-tables-and-gsis.md#global-uniqueness)
in the Neki topology:

```json theme={null}
"global_secondary_indexes": {
    "by_email": {
        "schema": "public",
        "table": "accounts_by_email",
        "owner_table": "accounts",
        "columns": ["email"],
        "unique": true,
        "enabled": true
    },
    "by_phone": {
        "schema": "public",
        "table": "accounts_by_phone",
        "owner_table": "accounts",
        "columns": ["phone"],
        "unique": true,
        "enabled": true
    }
}
```

See the [example schema](https://planetscale.com/docs/neki/example-schema.md) for the complete DDL and topology code.

A lookup table is tied to its owner table, and Neki rejects direct access to it:

```sql theme={null}
SELECT * FROM accounts_by_email;
```

Error output:

```text theme={null}
ERROR:  relation public.accounts_by_email is a global secondary index lookup table and cannot be accessed directly through the router
```

Uniqueness is achieved through write propagation:

1. The application issues a write on the main (owner) table.
2. Neki propagates the write to the lookup table that contains a unique constraint.
3. If the lookup table returns a constraint violation, Neki catches it and aborts the main write.

Inserting a record that doesn't violate a lookup table constraint works normally:

```sql theme={null}
INSERT INTO accounts (account_id, label, email, phone) 
VALUES (1, 'Account 1', 'email1@example.com', '(111) 111-1111');
```

Successful output:

```text theme={null}
INSERT 0 1
```

Attempting to insert another account record with the same email returns an error
naming the exact value violating the constraint:

```sql theme={null}
INSERT INTO accounts (account_id, label, email, phone) 
VALUES (2, 'Account 2', 'email1@example.com', '(222) 222-2222');
```

Error output:

```text theme={null}
ERROR:  secondary index propagation to public.accounts_by_email failed: duplicate key value violates unique constraint "accounts_by_email_pkey"
DETAIL:  Key (email)=(email1@example.com) already exists.
```

This technique is suitable for constraints that can't be combined with the shard key value,
and where the write propagation overhead is acceptable.

You can also use a sharded lookup table as long as the shard key is part of the constraint.
However, if you can design a composite constraint that includes a shard key column,
a [constraint that includes the shard key](#shard-key-constraints)
offers better performance with less overhead.

## Triggers

Triggers are a relationship mechanism in the sense that they make changes to rows
based on the mutations of other rows. Triggers can fire on statements or on row changes,
and they execute on shards, not routers.

**Statement-level triggers** fire once per statement on every shard that sees the statement:

* A statement trigger on an unsharded table fires once on the single shard holding the table.
* A statement trigger on a reference table fires once on each shard holding a copy of the table.
* A statement trigger on a sharded table fires once on every shard that receives the statement,
  whether or not the shard contains any rows affected by the statement. For example,
  a statement without a shard key predicate that fans out to all shards but only finds
  a matching row on one shard will fire the trigger on all shards.

> [!NOTE]
>
> Neki fans out DDL statements to all shards. A `TRUNCATE` trigger executed for
> a specific table fires on all shards, including those not listed in the table's shard group definition.

**Row-level triggers** fire once per row touched, on each shard containing the row:

* For unsharded and sharded tables, the trigger fires for each touched row on the shard that holds that row.
* For reference tables, the trigger fires for each touched row on every shard holding a copy of the table.
  In a reference table stored on four shards, a single row change fires the trigger four times, once per shard.

Be mindful of trigger behavior on reference tables and avoid triggers that can
produce nondeterministic results, or different results depending on the shard they run on.
For example, a `BEFORE` trigger on a reference table that sets a column value to `random()`
yields a different value on each shard, causing table copies to diverge.

## Co-location

The examples above explain the importance of row placement in the context of
constraints and table relationships, and why mismatched shard key and foreign key
columns should be avoided. A constraint binding a chain of rows only holds
if all rows along the chain resolve to the same shard. This arrangement is often
described as [co-location](https://planetscale.com/docs/neki/data-topology.md#single-shard-and-multi-shard-queries).

Rows are co-located according to the table type and the [topology](https://planetscale.com/docs/neki/data-topology.md),
and Neki doesn't require a separate, explicit co-location declaration for tables.
Reference tables maintain a full data copy on all shards the table is assigned to,
so naturally a reference table is fully co-located with other rows stored on the same shards.

When tables are [resharded](https://planetscale.com/docs/neki/data-migration.md#reshard-existing-tables), the co-location
arrangement is maintained as long as the tables move together and their routing rules don't diverge.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
