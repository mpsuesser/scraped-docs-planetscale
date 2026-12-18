---
url: https://planetscale.com/docs/vitess/integrations/stitch
title: "Stitch"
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

# Stitch integration

> With PlanetScale Connect, you can extract data from your PlanetScale database and safely load it into other destinations for analysis, transformation, and more.

This page covers Vitess.

We implemented an [Stitch Singer Tap](https://stitchdata.com/) as the pipeline between your PlanetScale source and selected destination. This document will walk you through how to connect your PlanetScale database to Stitch.

## How to connect

### Step 1 : Setup an Import API integration in Stitch.

PlanetScale's Stitch tap outputs records and metadata to stdout so that the `http tap` can import them into Stitch via [Stitch Import API](https://www.stitchdata.com/docs/developers/import-api/).

**Step 1**

Sign up for a [StitchData](https://app.stitchdata.com/signup) account

**Step 2**

Once you've signed up, create an Integration by clicking on **Add Integration**.

**Step 3**

On the marketplace screen, type in **import** to narrow the list down to the **Import API**

![Add Stitch Integration](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/integrations/stitch/integration.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=be1a33ff18aa41d7efa0df7d057e8293)

**Step 4**

On the next screen, configure your integration name and destination.

![Configure Stitch Integration](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/integrations/stitch/configure.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=35bc876bf5c8f251be4ac6bc6cf67a5d)

**Step 5**

Once the integration is created, save the access token for use with the PlanetScale tap.

![Save Stitch API Token](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/integrations/stitch/api-token.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=3605a6820d1265d306b1c9d1cfd60f36)

### Step 2 : Configure the PlanetScale Stitch Tap

In this step, we will connect your PlanetScale database to the PlanetScale Singer Tap.

**Step 1**

Click on the database and branch you want to connect to.

**Step 2**

Click "Connect", and select "Stitch source" from the "Connect with" dropdown.

**Step 3**

Leave this tab open, as you'll need to copy these credentials shortly.

![Stitch Source config](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/integrations/stitch/connect.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=8d0374a8f67f7e3e4963c8ca8d7254cb)

**Step 4**

Copy the contents of `source.json` as a file on your local file system, and save it as `source.json`. This will now act
as the `PlanetScale source config` when connecting the `PlanetScale Stitch Tap` to your database.

### Step 3: Run the PlanetScale Stitch Tap

**Step 1**

Install the PlanetScale Singer tap by running:

```bash theme={null}
brew install planetscale/tap/ps-singer-tap
```

**Step 2**

Install the PlanetScale Http tap by running

```bash theme={null}
brew install planetscale/tap/ps-http-tap
```

**Step 3**

Save the schema for your PlanetScale database.

```bash theme={null}
ps-singer-tap --config source.json  --discover > schema.json
```

**Step 4**

The `schema.json` file you saved in the previous step is a JSON document
that describes all tables & columns available in your PlanetScale database. By default, no tables/columns are selected.
You can select a column or table by setting its `selected` property in the table's `metadata` element in the JSON document to be true.
Here's an example of selecting the `dept_no` property in a table.

```json theme={null}
{
  "metadata": {
    "selected": true,
    "inclusion": "available",
    "breadcrumb": ["properties", "dept_no"]
  }
}
```

**Step 5**

Sync your PlanetScale database to Stitch by running the following command:

```bash theme={null}
ps-singer-tap --config source.json  --catalog schema.json | ps-http-tap  --api-token $(cat access_token)
```

**Step 6**

You should see an output similar to this:

```bash expandable theme={null}
PlanetScale Tap : INFO : Syncing records for PlanetScale database : import-on-scaler
PlanetScale Tap : INFO : syncing rows from stream "departments" from shard "-"
PlanetScale Tap : INFO : [departments shard : -] peeking to see if there's any new rows
PlanetScale Tap : INFO : new rows found, syncing rows for 1m0s
PlanetScale Tap : INFO : [departments shard : -] syncing rows with cursor [shard:"-" keyspace:"import-on-scaler"]
PlanetScale Tap : INFO : Syncing with cursor position : [], using last known PK : false, stop cursor is : [MySQL56/e42292e8-e28f-11ec-9c5b-d680f5d655b3:1-705,e4e20f06-e28f-11ec-8d20-8e7ac09cb64c:1-26,eba743a8-e28f-11ec-9227-62aa711d33c6:1-20]
PlanetScale Tap : INFO : [departments shard : -] Continuing with cursor after server timeout
PlanetScale Tap : INFO : [departments shard : -] peeking to see if there's any new rows
HTTP Tap : INFO : flushing [20] messages for stream "departments"
PlanetScale Tap : INFO : [departments shard : -] no new rows found, exiting
HTTP Tap : INFO : Server response status : "OK", message : "Batch accepted"
HTTP Tap : INFO : flushing [1] messages for stream "departments"
HTTP Tap : INFO : Server response status : "OK", message : "Batch accepted"
HTTP Tap : INFO : saving state to path : state/state-1656850746251.json
```

**Step 7**

Any state outputted by the PlanetScale Tap will be saved and you can look at the logs for the location.
Here is an example of outputted state:

```bash theme={null}
HTTP Tap : INFO : saving state to path : state/state-1656850746251.json
```

**Step 8**

In this example, you should see that Stitch loaded `21` records to be replicated.

![Completed Stitch import](https://mintcdn.com/planetscale-2/UzFO5Pe10M0-W-uW/images/assets/docs/integrations/stitch/success.png?fit=max\&auto=format\&n=UzFO5Pe10M0-W-uW\&q=85\&s=b85556b691d67b684879617e081bbd50)

**Step 9**

To incrementally sync from this last sync position, pass the path to last saved state in step 7 as the `--state` argument when you run sync.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
