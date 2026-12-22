---
url: https://planetscale.com/docs/vitess/tutorials/planetscale-serverless-driver
title: "Planetscale Serverless Driver"
description: ""
access_date: 2026-12-22T19:14:58.247Z
current_date: 2026-12-22T19:14:58.247Z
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

# PlanetScale serverless driver for JavaScript

This page covers Vitess.

> [!NOTE]
>
> This driver is for Vitess (MySQL) databases. To run Postgres queries over HTTP, use the [Neon serverless driver](https://planetscale.com/docs/postgres/connecting/neon-serverless-driver.md).

## Why use the PlanetScale serverless driver

Before learning how to use the PlanetScale serverless driver for JavaScript, it’s worth understanding why you should use this over other MySQL packages available in the directory. Some serverless and edge function hosts do not permit arbitrary outbound TCP connections, which is how many MySQL clients operate.

Using the PlanetScale serverless driver for JavaScript provides a means of accessing your database and executing queries over an HTTP connection, which is generally not blocked by cloud providers. If you encounter issues using MySQL packages with PlanetScale, use the serverless driver instead.

> [!NOTE]
>
> Be sure to check out our [F1 Championship Stats demo application](https://github.com/planetscale/f1-championship-stats) to find examples for use with Cloudflare Workers, Vercel Edge Functions, and Netlify Edge Functions.

## Add and use the PlanetScale serverless driver for JavaScript to your project

If you use Node.js, version 2 of the driver requires Node.js 22 or later.

```bash theme={null}
npm install @planetscale/database
```

### Connect to the database

The first step to using the PlanetScale serverless driver for JavaScript is to connect to your database.

You can get your connection string in the PlanetScale dashboard by clicking on your database, clicking "**Connect**", and selecting `database-js` from the "Select your language or framework" section.

![Database-js selection priority](https://mintcdn.com/planetscale-2/AJPY38bILe2zenXX/images/assets/docs/tutorials/planetscale-serverless-driver/connect-serverless-credentials-database-js.png?fit=max\&auto=format\&n=AJPY38bILe2zenXX\&q=85\&s=5c2e3614d9bbca1970191da46306d547)

Scroll down to the env variables. You'll need this to connect to your database.

Import `connect` and pass it your connection settings.

```js theme={null}
import { connect } from '@planetscale/database'

const config = {
  host: 'aws.connect.psdb.cloud',
  username: '<PS_USERNAME>',
  password: '<PS_PASSWORD>'
}
const conn = connect(config)
```

### Executing queries

Pass a complete SQL string to `execute`. The returned object includes the rows from a `SELECT` query.

```js theme={null}
const { rows } = await conn.execute('SELECT * FROM hotels')
console.log(rows)
```

### Queries with dynamic values

In version 2, `execute` no longer replaces `?` or `:name` placeholders. Its second argument is for query options. Passing an array of values or a named parameter object throws an error.

For queries with dynamic values, use [`sql-escaper`](https://github.com/mysqljs/sql-escaper) to escape the values and format the SQL before calling `execute`.

```bash theme={null}
npm install sql-escaper
```

Use one `?` for each value and pass the values to `format` in the same order.

```js theme={null}
import { format } from 'sql-escaper'

const hotel = {
  name: 'The Galt House',
  address: '140 N Fourth St, Louisville, KY 40202',
  stars: 4.2
}

const query = format(
  'INSERT INTO hotels (name, address, stars) VALUES (?, ?, ?)',
  [hotel.name, hotel.address, hotel.stars]
)

const { rowsAffected, insertId } = await conn.execute(query)
console.log(rowsAffected, insertId)
```

Keep the SQL template fixed. Never concatenate user input into the SQL string.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
