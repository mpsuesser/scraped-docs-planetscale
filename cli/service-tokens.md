---
url: https://planetscale.com/docs/cli/service-tokens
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

> PlanetScale provides the ability to create service tokens for your PlanetScale organization via the CLI or directly in the UI.

## Overview

Service tokens provide an alternate authentication method to be used with the PlanetScale CLI and API. They are typically used in automated scenarios where `pscale auth login` cannot be used. Service tokens are also required for any calls to the API, as well as minting OAuth tokens for API use.

## Create service tokens using the PlanetScale dashboard

To create a service token using the dashboard, log into your organization, go to the [**"Settings"** > **"Service tokens"**](https://app.planetscale.com/~/settings/service-tokens) page, and click the **"New service token"** button.

Give the token a name (this is used for your reference only) and choose an expiration date. Every service token requires an expiration date, defaulting to 30 days (up to 90 days in the dashboard), and stops working once that date is reached. Tokens created without an expiration date before November 30, 2026 continue to work indefinitely unless edited, which requires setting an expiration. For supported CI/CD and agent workflows, consider [OpenID Connect (OIDC)](https://planetscale.com/docs/api/oidc.md). Click **"Create service token"** to proceed.

The modal will update, displaying your service token where the Name field was. Copy the ID and token values as you'll need them moving forward. Click **"Edit token permissions"** to proceed.

> [!TIP]
>
> Be sure to copy the service token after you create it. There's no way to retrieve the token value once you leave this page.

![Service token detail page](https://mintcdn.com/planetscale-2/GA0k5H-MolPvBjDk/images/assets/docs/concepts/service-tokens/modal-with-service-token-2.png?fit=max\&auto=format\&n=GA0k5H-MolPvBjDk\&q=85\&s=1f18f07b836f9395cc035223cfc9e437)

## Assign service token permissions

Service tokens are configured with granular permissions, both for the organization that owns them as well as on a per database level. Before you can use a service token, these permissions must be added.

### Add organization permissions

Organization permissions are required when performing operations that are specific to the organization and not for an individual database. To enable a service token for performing these operations, locate the **Organization access** section and click **"Add organization permissions"**.

In the **Organization access permissions** modal, check the box next to each of the permission scopes that you want to assign to the token. Click **"Save permissions"** once finished.

For a full list of organization access permissions, see the [API documentation for service tokens](https://planetscale.com/docs/api/reference/service-tokens.md#organization-access-permissions).

### Add database permissions

In order to perform operations specific to a database, permissions can be assigned per-database. To do this, locate the section titled **Database access** and click **"Add database access"** to open the **Database access permissions** modal.

Select the database you want to grant access to and check the box next to each permission option you need to grant. Once you are done, click **"Save permissions"**.

For a full list of database access permissions, see the [API documentation for service tokens](https://planetscale.com/docs/api/reference/service-tokens.md#database-access-permissions).

![The Database access permissions modal.](https://mintcdn.com/planetscale-2/GA0k5H-MolPvBjDk/images/assets/docs/concepts/service-tokens/db-access-permissions-2.png?fit=max\&auto=format\&n=GA0k5H-MolPvBjDk\&q=85\&s=2f2a5fae0c095305dc848397de6962a5)

### Add permissions for all databases

Organization admins can grant database permissions to all current and future databases. This is available in the **Permissions for all databases** section.
Any permission added to all databases will not be able to be disabled on an individual basis.

## Service tokens and deploy requests approvals

When a database requires administrator approval for deploy requests (located in your database's **Settings** page), a service token cannot approve a deploy request created by the same service token. Also, users can't approve a deploy request created by a service token that they created.

## Use a service token with the PlanetScale CLI

To use service tokens with the PlanetScale CLI, set the following environment variables in your terminal:

```bash theme={null}
export PLANETSCALE_SERVICE_TOKEN=<YOUR_SERVICE_TOKEN>
export PLANETSCALE_SERVICE_TOKEN_ID=<YOUR_SERVICE_TOKEN_ID>
```

When you execute commands using the PlanetScale CLI, it will automatically parse those values and use them to access the service. However, you’ll also need to pass in your organization name using the `--org` flag like so:

```bash theme={null}
pscale branch create <DB_NAME> <BRANCH_NAME> --org <ORG_NAME>
```

If you don’t want to set environment variables, you may also pass in the Service Token and Service Token ID by using the [`--service-token` and `--service-token-id` flags](service-token.md) respectively:

```bash theme={null}
pscale branch create <DB_NAME> <BRANCH_NAME> --org <ORG_NAME> --service-token <SERVICE_TOKEN> --service-token-id <SERVICE_TOKEN_ID>
```

## Use a service token with the PlanetScale API

In order to execute a request to the PlanetScale API, you'll need a service token to execute requests directly or for minting OAuth tokens. Both the ID and token are required in the `Authorization` header without a scheme. Below is an example of how to use a service token to list details about the organizations the token can access:

```bash theme={null}
curl --request GET \
     --url 'https://api.planetscale.com/v1/organizations' \
     --header 'Authorization: <SERVICE_TOKEN_ID>:<SERVICE_TOKEN>'
```

Refer to the [API docs](https://planetscale.com/docs/api/reference/getting-started-with-planetscale-api.md) for more details on how to use the API.

## Modify service token permissions

If you want to modify the permissions granted to a service token, start by opening the service token from the settings pane. Select the three dots next to the organization or database name permissions you want to modify and click **"Edit permissions"**.

![The location of the Edit permissions option for organization permissions.](https://mintcdn.com/planetscale-2/GA0k5H-MolPvBjDk/images/assets/docs/concepts/service-tokens/edit-org-perms-2.png?fit=max\&auto=format\&n=GA0k5H-MolPvBjDk\&q=85\&s=2ff592a3bac8993002f800c5b41ad4b0)

This will open a modal that allows you to modify the permissions the service token has to access that organization.

## Delete a service token

You can delete a service token at any time from the service token detail page. Simply click the **"Delete service token"** button.

![Delete service token.](https://mintcdn.com/planetscale-2/GA0k5H-MolPvBjDk/images/assets/docs/concepts/service-tokens/delete-service-token-2.png?fit=max\&auto=format\&n=GA0k5H-MolPvBjDk\&q=85\&s=81a02e008e79a793ba15464b09e3b759)

## Manage service tokens using the PlanetScale CLI

Service tokens can also be created and managed directly from the [PlanetScale CLI](https://planetscale.com/docs/cli/service-token.md).

### Create a new service token

Use the following command to create a service token. The `--ttl` flag is required and sets the token's time to live (TTL) in seconds. The token will be invalid once the TTL has passed:

```bash theme={null}
pscale service-token create --ttl 2592000
```

You can optionally specify a name for the service token using the `--name` flag:

```bash theme={null}
pscale service-token create --name "My Token" --ttl 2592000
```

This command will return a service token ID, value, and expiration time for your use.

Limit the token to IPv4 addresses or CIDR ranges with `--cidrs`. Repeat the flag or separate values with commas. Omit it to allow any address.

```bash theme={null}
pscale service-token create --name "My Token" --ttl 2592000 --cidrs 10.0.0.0/8,192.168.1.1
```

See [IP restrictions](https://planetscale.com/docs/api/service-tokens.md#ip-restrictions) for the address rules. `list`, `show`, and `create` include the addresses in a `cidrs` column.

### Duplicate a service token

To create a copy of an existing service token with a new name, run the following command. The `--ttl` flag is required and sets the copy's time to live in seconds. The copy doesn't take the original token's expiration:

```bash theme={null}
pscale service-token duplicate <SERVICE_TOKEN_ID> --name "My Token Copy" --ttl 2592000
```

This command returns the new service token ID and value, the same as `create`. The copy keeps the original token's permissions and IP restrictions.

### Update a service token's name, expiry, or IP restrictions

To rename a service token, change its expiration, or replace its IP restrictions without rotating its value, use the `update` command with `--name`, `--ttl`, `--cidrs`, or any combination:

```bash theme={null}
pscale service-token update <SERVICE_TOKEN_ID> --name "Renamed Token" --ttl 3600
```

Replace the allowed addresses with `--cidrs`. An empty value removes all restrictions:

```bash theme={null}
pscale service-token update <SERVICE_TOKEN_ID> --cidrs 203.0.113.0/24
pscale service-token update <SERVICE_TOKEN_ID> --cidrs ""
```

### Add database access permissions

You can add database access permissions to your service token for each database in your organization.

To add database access permissions, use the command:

```bash theme={null}
pscale service-token add-access <SERVICE_TOKEN_ID> <ACCESS_PERMISSION> --database <DB_NAME>
```

For example, to give a service token the ability to create, read, and delete branches on a specific database, use the following command:

```bash theme={null}
pscale service-token add-access <SERVICE_TOKEN_ID> read_branch delete_branch create_branch --database <DB_NAME>
```

A complete list of service token access permissions can be found in the [PlanetScale API documentation](https://planetscale.com/docs/api/reference/service-tokens.md#access-permissions).

### Remove database access permissions

You can also remove database access permissions for a service token.

Use the following command to remove one or more permissions:

```bash theme={null}
pscale service-token delete-access <SERVICE_TOKEN_ID> <ACCESS_PERMISSION> --database <DB_NAME>
```

### Delete a service token

To delete a service token, run the following command:

```bash theme={null}
pscale service-token delete <SERVICE_TOKEN_ID>
```

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
