---
url: https://planetscale.com/docs/api/reference/service-tokens
title: "Service Tokens"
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

# Service tokens

> Using service tokens with the PlanetScale API.

## Overview

This document will show you how to create a service token for the API in PlanetScale. All PlanetScale API endpoints require one. You can read more about using service tokens outside of the API in the [PlanetScale service token documentation](https://planetscale.com/docs/api/reference/service-tokens.md).

## Authorization header

To make requests to the API, send the service token as a Bearer token in the `Authorization` header:

```text Text theme={null}
Authorization: Bearer <SERVICE_TOKEN>
```

Here is a cURL example:

```curl cURL theme={null}
curl --request GET 'https://api.planetscale.com/v1/organizations' \
--header 'Authorization: Bearer <SERVICE_TOKEN>'
```

The API also accepts the service token ID and the token together, with no scheme: `Authorization: <SERVICE_TOKEN_ID>:<SERVICE_TOKEN>`. Older service tokens only work in this form, so if an active token returns `401` with `Bearer`, send it this way instead. Sending the token on its own, without `Bearer` or the ID, returns `401`.

## Creating a service token

To create a service token using the dashboard, log into your organization and click **Settings > Service tokens > New service token**.

Give the token a descriptive name (this is used for your reference only) and click **Create service token**.

You can also limit the token to IPv4 addresses or CIDR ranges from the same dialog, or later from the token page. See [IP restrictions](https://planetscale.com/docs/api/service-tokens.md#ip-restrictions).

### Service token ID

Copy this value to use as `SERVICE_TOKEN_ID`.

The ID is also visible on the service token page after you continue to token permissions.

### Service token

The token is generated immediately after the service token is created.

Copy this value to use as `SERVICE_TOKEN`.

![Modal showing service token ID and token secret](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/images/reference/ef1a137-new-service-token.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=107e7a31cb40468829705d77578a6a54)

Modal showing service token ID and token secret

## Access permissions

You can access your specific service token page from your organization's **Settings > Service token** page.

Service tokens are configured with granular permissions for both organizations and databases access. On the page for your specific service token you can add one or many of the following permissions.

![Showing the UI for organization and database access with buttons to add what access permissions](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/images/reference/858081d-service-token-accesses.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=212e3bfb2ce7c8ec931826464010b8cf)

Showing the UI for organization and database access with buttons to add what access permissions.

Please note that you may only add service token accesses that you are also authorized to do. For example, as an organization member, you can't create a service token with `create_databases` access.

### Organization access permissions

A service token can have granular permissions across an organization with one or multiple of the following access permissions.

Check the box next to each permission option you need to grant. Once you are done, click **Save permissions**.

| Access permissions | Description |
| :- | :- |
| read\_organization | Get information about an organization |
| read\_invoices | Get invoices for an organization |
| read\_audit\_logs | Get audit logs for an organization |
| read\_databases | Get information about an organization's databases |
| create\_databases | Create organization databases |
| delete\_databases | Delete organization databases |
| read\_oauth\_applications | Get information about an organization's OAuth applications and their tokens |
| read\_oauth\_tokens | Get OAuth tokens for an OAuth application |
| write\_oauth\_tokens | Create and refresh OAuth grants and tokens for an OAuth application |
| delete\_oauth\_tokens | Delete OAuth tokens for an OAuth application |
| read\_service\_tokens | Get information about service tokens |
| write\_service\_tokens | Create and update service tokens |
| delete\_service\_tokens | Delete service tokens |
| write\_teams | Create and update teams |
| read\_metrics\_endpoints | Get information about branch metrics endpoints |
| read\_oidc\_trusts | List and get OIDC trusts |
| write\_oidc\_trusts | Create, update, and delete OIDC trusts |

### Database access permissions

A service token can have granular permissions across a database with one or multiple of the following access permissions.

Select the database you want to grant access for and check the box next to each permission option you need to grant. Once you are done, click **Save permissions**.

| Access permissions | Description |
| :- | :- |
| read\_database | Get information about a database |
| write\_database | Update information about a database |
| delete\_database | Delete a database |
| create\_branch | Create a database branch |
| read\_branch | Read a database branch |
| delete\_branch | Delete a database branch |
| delete\_production\_branch | Delete a production database branch |
| connect\_branch | Connect to a database branch |
| connect\_production\_branch | Connect to a production database branch |
| delete\_branch\_password | Delete a password for a non-production branch |
| delete\_production\_branch\_password | Delete a password for a production branch |
| create\_deploy\_request | Create a deploy request |
| read\_deploy\_request | Read a deploy request |
| approve\_deploy\_request | Approve a deploy request |
| create\_comment | Create a deploy request comment |
| read\_comment | Read a deploy request comment |
| read\_backups | List backups |
| write\_backups | Create and update backups |
| delete\_backups | Delete development branch backups |
| delete\_production\_branch\_backups | Delete production branch backups |
| restore\_backup | Restore a development branch backup |
| restore\_production\_branch\_backup | Restore a production branch backup |
| write\_branch\_vschema | Update the VSchema for a database branch |
| write\_production\_branch\_vschema | Update the VSchema for a production database branch |
| read\_insights\_agent | Read and rate Insights Agent runs, and read schedules |
| write\_insights\_agent | Start Insights Agent runs and change their schedules |

> [!TIP]
>
> When a service token with `create_databases` organization access creates a database, it is automatically granted database access permissions for that database. See [Creating databases with service tokens](https://planetscale.com/docs/api/service-tokens.md#creating-databases-with-service-tokens) for more information.

## Service tokens and deploy requests approvals

When a database requires administrator approval for deploy requests (located in your database's Settings page), a service token cannot approve a deploy request created by the same service token. Also, users can't approve a deploy request created by a service token that they created.

## Example

### Creating a PlanetScale branch with service tokens

Creating a database branch is one of the many API endpoints documented in our [PlanetScale API docs](https://planetscale.com/docs/api/reference/create_branch.md).

The following steps are required to make a successful API request:

**Step 1**

Create a service token as described at the top of this page. Make sure to copy and paste the service token ID and service token somewhere safe.

**Step 2**

You need to make sure your service token has the correct access permissions. Each endpoint documentation describes the service token access permissions it needs in the `Authorization` section. For example, in the create a branch endpoint you will need to grant the service token the `create_branch` access for your database:

![Service token access permissions for create\_branch](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/images/reference/675ebf8-H0I9wF2.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=05690326dc352864b43cfb62a955672f)

**Step 3**

After your permissions are set, you can now use the service token in a cURL request:

```curl cURL theme={null}
curl --request POST \
     --url https://api.planetscale.com/v1/organizations/ORGANIZATION_NAME/databases/DATABASE_NAME/branches \
     --header 'Authorization: Bearer SERVICE_TOKEN' \
     --header 'accept: application/json' \
     --header 'content-type: application/json'
     --data '{"name": "BRANCH_NAME","parent_branch": "PARENT_BRANCH_NAME"}'
```

Make sure to fill in the `ORGANIZATION_NAME`, `DATABASE_NAME`, `BRANCH_NAME`, `PARENT_BRANCH_NAME`, `SERVICE_TOKEN_ID`, and `SERVICE_TOKEN` variables.

**Step 4**

You will get a response with the following data, as described in the specific API endpoints documentation:

```json JSON expandable theme={null}
{
  "id": "xsvewamrebwz",
  "type": "Branch",
  "name": "new-feature",
  "created_at": "2023-01-10T23:31:01.573Z",
  "updated_at": "2023-01-10T23:31:01.573Z",
  "restore_checklist_completed_at": null,
  "access_host_url": "xsvewamrebwz.us-east-1.psdb.cloud",
  "schema_last_updated_at": "2023-01-10T23:31:01.573Z",
  "mysql_address": "us-east.connect.psdb.cloud",
  "mysql_provider_address": "aws.connect.psdb.cloud",
  "initial_restore_id": null,
  "mysql_edge_address": "aws.connect.psdb.cloud",
  "ready": false,
  "production": false,
  "sharded": false,
  "shard_count": 0,
  "actor": {
    "id": "g2dr4sbhz6ag",
    "type": "User",
    "display_name": "Taylor Barnett",
    "avatar_url": "https://www.gravatar.com/avatar/2a44999e8816311f19eea3d7516d9204?d=https%3A%2F%2Fapp.planetscale.com%2Fgravatar-fallback.png&s=64"
  },
  "restored_from_branch": null,
  "html_url": "https://app.planetscale.com/taylorhackyplace/example-test/new-feature",
  "url": "https://api.planetscale.com/v1/organizations/taylorhackyplace/databases/example-test/branches/new-feature",
  "region": {
    "id": "kc0e1ij8juzp",
    "type": "Region",
    "provider": "AWS",
    "enabled": true,
    "public_ip_addresses": [
      "23.23.187.137",
      "52.6.141.108",
      "52.70.2.89",
      "50.17.188.76",
      "52.2.251.189",
      "52.72.234.74",
      "35.174.68.24",
      "52.5.253.172",
      "54.156.81.4",
      "34.200.24.255",
      "35.174.79.154",
      "44.199.177.24"
    ],
    "display_name": "AWS us-east-1",
    "location": "Northern Virginia",
    "slug": "us-east"
  },
  "multiple_admins_required_for_demotion": false,
  "parent_branch": "main"
}
```

### Potential errors

If you get a `{"code":"not_found","message":"Not Found"}` response, it is likely you either did not change the variables in the example cURL request or you did not set the access permissions correctly for the service token.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
