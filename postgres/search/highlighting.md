---
url: https://planetscale.com/docs/postgres/search/highlighting
title: "Highlighting"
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

# Highlighting

> Mark the text that produced a match in your application or terminal

This page covers Postgres.

`tin.highlight` adds configurable markers around the text that produced the match. A match on `pineapple` returns `'<b>pineapple</b>'`. `tin.highlight_ansi` does the same with ANSI colors for a terminal.

## `tin.highlight(text [, begin_tag [, end_tag [, query]]])`

`tin.highlight(text, begin_tag, end_tag, query) → text`

| Argument | Type | Default | Notes |
| - | - | - | - |
| `text` | `text` | — | Document text to highlight (usually the indexed column). |
| `begin_tag` | `text` | `'<b>'` | Opening tag wrapped around each match. May contain the placeholders described under [Tag placeholders](#tag-placeholders). |
| `end_tag` | `text` | `'</b>'` | Closing tag wrapped around each match. |
| `query` | `text` | `NULL` | TINQL used to find match spans. When omitted, the `==>` predicate on the same column in the statement's `WHERE` clause is used. |

Returns document text with matched spans wrapped in tags. Highlighting marks exactly the text that produced the match. For `a BEFORE b`, only the `b` occurrences that satisfy the relation are wrapped. Stemmed matches wrap the complete original word, so a query for `runs` highlights `running` as `<b>running</b>`.

Calls on a searched column use that index's analysis options, including `stemmer`. Standalone calls accept the same analysis arguments as [`tin.tokenize`](reference/functions.md). Supplied options must match the selected index when highlighting a searched column.

When `query` is omitted, the predicate is found anywhere in the same statement, including subqueries, CTEs, and DML (`RETURNING`, `MERGE` actions, `ON CONFLICT`).

```sql theme={null}
-- Query taken from the ==> predicate on body
SELECT id, tin.highlight(body)
FROM posts
WHERE body ==> 'apple'
LIMIT 20;

-- Witnessing spans only
SELECT tin.highlight('b a b', query => 'a BEFORE b');
--  b <b>a</b> <b>b</b>      (the leading b precedes no a — unmarked)

-- Automatic query in DML RETURNING
UPDATE posts SET reviewed = true
WHERE body ==> 'urgent'
RETURNING id, tin.highlight(body);

-- Explicit tags + query
SELECT tin.highlight(body, '<mark>', '</mark>', 'apple')
FROM posts
WHERE id = 1;

-- Stemming highlights the original word
SELECT tin.highlight('run runs running runner', query => 'runs', stemmer => 'en');
-- <b>run</b> <b>runs</b> <b>running</b> runner
```

## Tag placeholders

`begin_tag` can carry two placeholders that TIN fills in for each highlighted span.

| Placeholder | Replaced with |
| - | - |
| `$QUERY_PART` | The part of the query that matched the span, HTML-escaped. For a wildcard or regular expression this is the pattern that matched, such as `MATCHES email.*`. |
| `$QUERY_LABEL` | The same information as a token that is safe in a CSS class: lowercased, with punctuation collapsed to `-`. |

```sql theme={null}
SELECT tin.highlight('send email now', '<b title="$QUERY_PART">', '</b>', 'email*');
--  send <b title="MATCHES email.*">email</b> now

-- One CSS class per query part
SELECT id, tin.highlight(body, '<mark class="hl-$QUERY_LABEL">', '</mark>')
FROM posts
WHERE body ==> 'apple OR "fuji apple"';
```

When two matches overlap or touch, they merge into one highlight whose placeholders list every query part involved, so tags never nest or interleave.

## `tin.highlight_ansi(text [, wrap_to [, query]])`

`tin.highlight_ansi(text, wrap_to, query) → text`

| Argument | Type | Default | Notes |
| - | - | - | - |
| `text` | `text` | — | Document text to highlight. |
| `wrap_to` | `integer` | `NULL` | When set to a positive width, rewraps the text before highlighting. |
| `query` | `text` | `NULL` | TINQL used to find match spans. When omitted, the `==>` predicate on the same column in the statement's `WHERE` clause is used. |

Returns document text with ANSI color highlighting for matched spans.

```sql theme={null}
SELECT tin.highlight_ansi(body)
FROM posts
WHERE body ==> 'apple'
LIMIT 5;
```

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
