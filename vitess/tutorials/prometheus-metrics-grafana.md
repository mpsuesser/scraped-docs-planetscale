---
url: https://planetscale.com/docs/vitess/tutorials/prometheus-metrics-grafana
title: "Prometheus Metrics Grafana"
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

# Grafana Dashboard for PlanetScale Branches

> In this tutorial, you'll learn how to set up Grafana and connect it to a Prometheus instance to see metrics about your PlanetScale database.

This page covers Vitess.

## Introduction

This guide requires that you've set up a Prometheus instance from our documentation.

If you're already running Grafana in production and you're just looking for our standard dashboard template, you can find it [on GitHub](https://github.com/planetscale/grafana-dashboard).

## Install Grafana

Grafana's [installation documentation](https://grafana.com/docs/grafana/latest/setup-grafana/installation/) contains information for their supported platforms. For this guide, we'll be setting this up locally on a macOS machine.

If you're using a hosted Grafana option such as [Grafana Cloud](https://grafana.com/products/cloud/) or [AWS Managed Grafana](https://aws.amazon.com/grafana/) you can skip this step.

On macOS, Grafana is availabile via [homebrew](https://brew.sh/), and I can install it with:

```bash theme={null}
$ brew install grafana
```

This will download and install Grafana, and I can start it with:

```bash theme={null}
$ brew services start grafana
```

When that succeeds, I can go to `http://localhost:3000/` and I should see the Grafana welcome page:

![Grafana Welcome Page](https://mintcdn.com/planetscale-2/qp-ZKr_vKb0iLpeb/images/metrics-grafana-welcome.png?fit=max\&auto=format\&n=qp-ZKr_vKb0iLpeb\&q=85\&s=d8fc1003e38cf51f2abe3d7b06aceec8)

The default username and password for a new install is `admin` and `admin`. Grafana will ask you to change the password the first time you log in, please pick something more secure than `admin`.

### Adding a Prometheus Endpoint

You can skip this step as well if you're already running a managed Prometheus or have added your datasource to Grafana already.

If you're running Prometheus locally, you'll need to add that as a datasource. To do this:

**Step 1**

Open the menu in the top left and click "Connections"

**Step 2**

Search for "Prometheus" and pick the plain "Prometheus" option

**Step 3**

Click "Add new data source" in the top right of the page

Now, you should look see a page that looks like this:

![Grafana Add Datasource](https://mintcdn.com/planetscale-2/qp-ZKr_vKb0iLpeb/images/metrics-add-prometheus-connection.png?fit=max\&auto=format\&n=qp-ZKr_vKb0iLpeb\&q=85\&s=c4af401d1b96e7d7b9c8a4a08298560c)

You can call this whatever you want, we'll use the following:

* Name: "PlanetScale"
* Prometheus server URL: `http://localhost:9090/`

![Grafana Prometheus Configuration](https://mintcdn.com/planetscale-2/qp-ZKr_vKb0iLpeb/images/metrics-prometheus-configuration.png?fit=max\&auto=format\&n=qp-ZKr_vKb0iLpeb\&q=85\&s=fb82e6048d85fc8bb54a2151ea0c98e4)

Because this is running on your local machine, we do not need to use any Authentication or TLS

Scroll down to the "Interval behaviour" section and set the "Scrape interval" to `1m`.

Finally, scroll to the bottom and click "Save & test".

## Import the PlanetScale Dashboard

Now that we have our datasource added, let's import the PlanetScale Dashboard. This is a starter dashboard that PlanetScale has produced which shows an overview of your branch with the metrics that we expose.

From the Grafana homepage, go to the top left menu and pick "Dashboards".

In the top right, click "New" and then Import":

PlanetScale maintains the latest version of the dashboard located here:

[https://github.com/planetscale/grafana-dashboard/blob/main/overview.json](https://github.com/planetscale/grafana-dashboard/blob/main/overview.json)

Download this file to your computer, and then click "Upload dashboard JSON file".

Find the JSON file you downloaded in the previous step, and configure it with the Prometheus datasource that we added in an earlier:

![Grafana Prometheus Configuration](https://mintcdn.com/planetscale-2/qp-ZKr_vKb0iLpeb/images/metrics-prometheus-configuration.png?fit=max\&auto=format\&n=qp-ZKr_vKb0iLpeb\&q=85\&s=fb82e6048d85fc8bb54a2151ea0c98e4)

Click 'Import' and you should be directed to the dashboard, configured to query your local Prometheus with the data it's been scraping!

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
