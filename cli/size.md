---
url: https://planetscale.com/docs/cli/size
title: "Size"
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

# PlanetScale CLI commands: size

Available for Vitess, Neki, and Postgres.

Lists the sizes for various components within PlanetScale.

## Usage

```bash theme={null}
pscale size [command]
```

## Available commands

| **Command** | **Product** | **Description** |
| :- | :- | :- |
| `cluster` | Postgres, Vitess, Neki | List the sizes for PlanetScale databases |

## Flags

| **Flag** | **Description** |
| :- | :- |
| `-h`, `--help` | Help for size |
| `--org string` | The organization for the current user |

### Global flags

| **Command** | **Description** |
| :- | :- |
| `--api-token string` | The API token to use for authenticating against the PlanetScale API |
| `--api-url string` | The base URL for the PlanetScale API. (default "\<[https://api.planetscale.com/>](https://api.planetscale.com/>)") |
| `--config string` | Config file (default is `$HOME/.config/planetscale/pscale.yml`) |
| `--debug` | Enable debug mode |
| `-f`, `--format string` | Show output in a specific format. Possible values: \[human, json, csv] (default "human") |
| `--no-color` | Disable color output |
| `--service-token string` | The service token for authenticating |
| `--service-token-id string` | The service token ID for authenticating |

## The `cluster` sub-command

List the sizes for PlanetScale databases.

**Usage:**

```bash theme={null}
pscale size cluster [command]
```

**Alias:** `clusters`

### Available sub-commands

| **Command** | **Product** | **Description** |
| :- | :- | :- |
| `list` | Postgres, Vitess, Neki | List the sizes that are available for a PlanetScale database |

## The `list` sub-command

List the sizes that are available for a PlanetScale database. Use `--engine` to specify the database engine type.

**Usage:**

```bash theme={null}
pscale size cluster list [flags]
```

**Alias:** `ls`

### Available flags

| **Flag** | **Description** |
| :- | :- |
| `--engine string` | Filter cluster sizes by database engine. Supported values: `mysql`, `postgresql`, `neki`. Omit to list all engines. |
| `--external` | View cluster sizes for external Vitess keyspaces or, with `--engine neki`, for Neki external shard sidecars. Mutually exclusive with `--metal`. Only valid with the MySQL and Neki engines. |
| `-h`, `--help` | Help for list |
| `--metal` | View cluster sizes and rates for clusters with metal storage |
| `--region string` | View cluster sizes and rates for a specific region |

## Examples

### List all available cluster sizes

```bash theme={null}
pscale size cluster list
```

Omitting `--engine` lists Vitess, Neki, and Postgres sizes.

### List Vitess cluster sizes explicitly

```bash theme={null}
pscale size cluster list --engine mysql
```

### List PostgreSQL cluster sizes

```bash theme={null}
pscale size cluster list --engine postgresql
```

### List Neki cluster sizes

```bash theme={null}
pscale size cluster list --engine neki
```

Neki admin and router SKUs are listed separately with `pscale branch admin sizes` and `pscale branch router sizes`. See [Neki cluster sizing](https://planetscale.com/docs/neki/cluster-configuration/cluster-sizing.md).

### List cluster sizes for a specific organization

```bash theme={null}
pscale size cluster list --org <ORG_NAME>
```

### List cluster sizes for a specific region

```bash theme={null}
pscale size cluster list --region <REGION_NAME>
```

### List PostgreSQL cluster sizes for a specific region

```bash theme={null}
pscale size cluster list --engine postgresql --region us-east
```

### List Metal cluster sizes

```bash theme={null}
pscale size cluster list --metal
```

For Postgres or Neki Metal clusters, use:

```bash theme={null}
pscale size cluster list --engine postgresql --metal
pscale size cluster list --engine neki --metal
```

### List external keyspace cluster sizes

```bash theme={null}
pscale size cluster list --external
```

`--cluster-size` is optional on `create-external`. Use these sizes with `pscale keyspace create-external --cluster-size` and `pscale keyspace resize --cluster-size` for [external keyspaces](https://planetscale.com/docs/cli/keyspace.md#create-an-external-keyspace). `--external` is not available for Postgres.

### List Neki external shard sizes

```bash theme={null}
pscale size cluster list --engine neki --external
```

Use these sizes (for example, `PS-20E`) with `pscale branch external-shard create --cluster-size` and `pscale branch external-shard update --cluster-size` for [external shards](https://planetscale.com/docs/cli/branch.md#external-shards). The default is `PS-10E`. The full `name` from this list, such as `PS_20E_AWS_X86_NEKI`, is also accepted.

For more information about PlanetScale cluster sizes and pricing, see:

* [PlanetScale Vitess plans documentation](https://planetscale.com/docs/planetscale-plans.md)
* [Neki pricing](https://planetscale.com/docs/neki/pricing.md)
* [PlanetScale Postgres pricing](https://planetscale.com/docs/postgres/pricing.md)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
