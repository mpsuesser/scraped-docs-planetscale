---
url: https://planetscale.com/docs/postgres/search/reference/functions
title: "Functions"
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

# Functions

> SQL functions in the `tin` schema.

This page covers Postgres.

## `tin.score(ctid [, dense_ratio [, k1 [, b [, term_add [, term_replace]]]]])`

`tin.score(tid, real, real, real, text[], text[]) → real`

Returns the BM25 relevance of the current row, leaving out dense terms. See [Scoring](https://planetscale.com/docs/postgres/search/scoring.md).

## `tin.full_score(ctid [, k1, b])`

`tin.full_score(tid) → real`\
`tin.full_score(tid, real, real) → real`

Returns the BM25 relevance of the current row with every query term kept in the sum. See [Scoring](https://planetscale.com/docs/postgres/search/scoring.md).

## `tin.max_score(ctid)`

`tin.max_score(tid) → real`

Returns the highest score among the query's matches. The value is the same on every row. See [Scoring](https://planetscale.com/docs/postgres/search/scoring.md).

## `tin.score_inspect(index, query [, dense_ratio [, term_add [, term_replace]]])`

`tin.score_inspect(regclass, text, real, text[], text[]) → setof (term text, weight real)`

Returns the terms a `tin.score` call with the same arguments would score, with their boost weights. See [Scoring](https://planetscale.com/docs/postgres/search/scoring.md).

## `tin.highlight(text [, begin_tag [, end_tag [, query]]])`

`tin.highlight(text, text, text, text) → text`

Returns the document text with matched spans wrapped in tags. See [Highlighting](https://planetscale.com/docs/postgres/search/highlighting.md).

## `tin.highlight_ansi(text [, wrap_to [, query]])`

`tin.highlight_ansi(text, integer, text) → text`

Returns the document text with matched spans in ANSI colors. See [Highlighting](https://planetscale.com/docs/postgres/search/highlighting.md).

## `tin.tokenize(text [, …])`

`tin.tokenize(text) → setof text`

Returns the tokens the analysis pipeline produces for a string. Optional named arguments match the [index tokenization options](https://planetscale.com/docs/postgres/search/reference/indexes.md#index-options-with) and use the same defaults (`tokenizer`, `case_folding`, `accent_folding`, `long_tokens`, `max_token_bytes`, `graphemes`, `position_gaps`, `stemmer`). `stemmer` defaults to unset (no stemming). Useful when debugging why a query does or does not match.

```sql theme={null}
SELECT * FROM tin.tokenize('Jalapeño 😀');
SELECT * FROM tin.tokenize('Jalapeño 😀', accent_folding => 'preserve');
SELECT * FROM tin.tokenize('runs running runner', stemmer => 'en');
```

## `tin.maybe_quote(text)`

`tin.maybe_quote(text) → text`

Quotes a term for safe use inside a TINQL string when it would otherwise be parsed as a keyword or special form.

```sql theme={null}
SELECT tin.maybe_quote('AND');
-- "AND"
```

## `tin.fsck(index [, heapcheck])`

`tin.fsck(regclass, boolean) → setof record`

Runs a read-only structural check of a TIN index. An empty result means the index passed. It never writes or repairs. Rebuild with `REINDEX`. Requires ownership of the index.

| Argument | Type | Default | Notes |
| - | - | - | - |
| `index` | `regclass` | — | TIN index to validate. |
| `heapcheck` | `boolean` | `false` | When `true`, also cross-checks index TIDs against the heap. |

```sql theme={null}
SELECT * FROM tin.fsck('posts_body_tin');
SELECT * FROM tin.fsck('posts_body_tin', heapcheck => true);
```

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
