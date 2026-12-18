---
url: https://planetscale.com/docs/postgres/extensions/pgvector
title: "Pgvector"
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

# Extensions: pgvector

> Open-source vector similarity search for Postgres, Store embeddings and run nearest-neighbor queries

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/vectors.md)

## Overview

[pgvector](https://github.com/pgvector/pgvector) adds a `vector` column type, distance operators, and approximate nearest-neighbor indexes (HNSW and IVFFlat) to PostgreSQL. Use it to store embeddings alongside relational data and query by similarity.

PlanetScale Postgres also supports [pgvectorscale](https://github.com/timescale/pgvectorscale), a companion extension for higher-performance approximate search. See the [supported extensions](https://planetscale.com/docs/postgres/extensions.md#supported-community-extensions) table for available versions.

## Enabling pgvector

pgvector does not require a cluster restart. Install it with a role that has superuser privileges:

```sql theme={null}
CREATE EXTENSION IF NOT EXISTS vector;
```

Confirm the extension is installed:

```sql theme={null}
SELECT extname, extversion
FROM pg_extension
WHERE extname = 'vector';
```

## Usage

Create a table with a vector column, insert embeddings, and query by distance:

```sql theme={null}
CREATE TABLE items (
  id bigserial PRIMARY KEY,
  content text,
  embedding vector(3)
);

INSERT INTO items (content, embedding) VALUES
  ('red', '[1,0,0]'),
  ('green', '[0,1,0]'),
  ('blue', '[0,0,1]');

-- Nearest neighbors by L2 distance
SELECT id, content
FROM items
ORDER BY embedding <-> '[1,0.2,0]'
LIMIT 5;
```

Common distance operators:

| Operator | Meaning |
| - | - |
| `<->` | L2 distance |
| `<#>` | Negative inner product |
| `<=>` | Cosine distance |

Add an HNSW index when you need approximate search at scale:

```sql theme={null}
CREATE INDEX ON items USING hnsw (embedding vector_l2_ops);
```

## External documentation

For indexing options, half-precision and sparse vectors, and language clients, see the [official pgvector documentation](https://github.com/pgvector/pgvector).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
