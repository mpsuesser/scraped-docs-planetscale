---
url: https://planetscale.com/docs/api/reference/oauth
title: "Oauth"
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

# OAuth

> Using PlanetScale OAuth enables your users to connect their accounts to PlanetScale.

## Overview

Creating an OAuth application within PlanetScale allows your application to access your users’ PlanetScale accounts.

With PlanetScale OAuth applications, you can choose what access your application needs, and a user will allow (or deny) your application those accesses on their PlanetScale account. The organization that you create the OAuth application in is the "owner" of the application.

## Getting started

### 1. Creating an OAuth application in PlanetScale

1. To create a new OAuth application, log into your organization and click **Settings > OAuth applications**.
2. Create a new OAuth application by clicking **Create new application**.
3. You will need to fill out the following fields:

* **Name**: A user-friendly name for your OAuth application.
* **Domain**: The full URL to your application's domain.
* **Redirect URI**: The full URL PlanetScale should redirect users on completion of the authorization flow, also known as the callback URL. It must have the same domain as the domain above.
* **Avatar**: An image that represents your OAuth application. (Optional but recommended.)

> [!WARNING]
>
> You will also be agreeing, on behalf of your organization, to prominently display a privacy policy and obtain consent to your organization's terms of use from all users of your products and services.

### 2. Credentials to copy to your application code

Once you have created your OAuth application in PlanetScale, you will need the following credentials to use the OAuth authorization flow:

* **ID**: Your OAuth application's ID.
* **Client ID**: Your OAuth application's client ID.
* **Redirect URL**: The full URL PlanetScale should redirect users on completion of the authorization flow, also known as the callback URL.
* **Client secret**: Your OAuth application's client secret, used to exchange authorization codes for access tokens. (This will only be shown once, make sure to save it!)

Later in this document, we will go through how you use each of these credentials. We recommend saving them as environment variables.

### 3. OAuth application access scopes

Every OAuth application in PlanetScale will request from its users a specific set of permissions in the users' databases. We call these permissions "access scopes." They are broken into:

* User access
* Organization access
* Database access
* Branch access

Access is scoped to a resource. For example, selecting `write_branches` on an organization allows you to write branches across all databases in organizations the user gives permission to, while `write_branches` on a database enables you to only write branches in databases the user gives permission to.

The API reference for each endpoint will say what scope is needed.

In this step, select the access scopes you think your application will need on a user's account and click the **Save access scopes** button.

![OAuth access scopes selection interface](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/images/reference/31ea0ef-CleanShot_2024-02-01_at_15.32.27.jpg?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=dc6795cb7acae69e9110f5dc4e083ffc)

View OAuth access scopes documentation

[Open](https://planetscale.com/docs/api/reference/oauth-access-scopes.md)

This is only a partial list of the OAuth access scopes. For a full list of scopes, see the OAuth access scopes documentation.

## OAuth Authorization Flow

PlanetScale's OAuth implementation supports the [Authorization Code grant type](https://oauth.net/2/grant-types/authorization-code/). The following diagram walks through the flow.

![OAuth authorization flow diagram](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/images/reference/c46b041-oauth_diagram.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=5a79e6b26ef6501413ca162638a3cfc6)

OAuth authorization flow diagram

### 0. Prerequisites

You must have created an OAuth application in PlanetScale (see step 1 above) and saved your:

* **Client ID**: Your OAuth application's client ID
* **Client Secret**: Your OAuth application's client secret
* **Redirect URI**: The callback URL for your application

These credentials will be used to exchange authorization codes for access tokens.

### 1. User authorizes your OAuth application on their account

Your application should direct your users to the PlanetScale authorization page (see URL below) so that they can grant your application access to their PlanetScale account:

```text Text theme={null}
https://auth.planetscale.com/oauth/authorize?client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&state=STATE
```

### Query parameters:

**client\_id** `string` *required*

Your OAuth application's client id

**redirect\_uri** `string` *required*

The full URL PlanetScale should redirect users on completion of the authorization flow, also known as the callback URL

**state** `string`

You may also optionally pass a state parameter, which exists to prevent third-party attacks. Pass a random string, and PlanetScale will return it in step 2. Compare to ensure the request came from your application.

## 2. The authorization code returns to your application

Upon authorization, PlanetScale will redirect the user to your `redirect_uri` with an authorization code in the query parameters. The authorization code is only good for one use. It will look like the following URL:

```
https://my-redirect-uri.com?code=AUTHORIZATION_CODE&state=STATE
```

### Query parameters:

**code** `string`

An authorization code to be exchanged for an access token

**state** `string`

Compare with the original `state` parameter to ensure they match. Abort the process if they do not because the request may have come from a third party. Only present if you provided one in step 1.

### 3a. Exchange authorization code for an OAuth token

Your application can now exchange the authorization code for an access token.

**POST**

```
https://auth.planetscale.com/oauth/token?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&code=CODE&grant_type=authorization_code&redirect_uri=REDIRECT_URI
```

The `POST` request will need the following:

### Query parameters:

**client\_id** `string` *required*

Your OAuth application's client ID

**client\_secret** `string` *required*

Your OAuth application's client secret

**code** `string` *required*

The code located in the query parameters of the previous step

**grant\_type** `string` *required*

Set to `authorization_code`

**redirect\_uri** `string` *required*

The full URL PlanetScale should redirect users on completion of the authorization flow, also known as the callback URL

The response will look similar to the following:

```json JSON theme={null}
{
  "access_token": "<PLANETSCALE_OAUTH_ACCESS_TOKEN>",
  "token_type": "Bearer",
  "expires_in": 2592000,
  "refresh_token": "<PLANETSCALE_OAUTH_REFRESH_TOKEN>",
  "scope": "read_user read_databases"
}
```

**access\_token** `string`

Your OAuth access token. Use this in the `Authorization: Bearer <access_token>` header to make API calls on behalf of the user.

**token\_type** `string`

`Bearer` by default, or `DPoP` for a [DPoP-bound token](#dpop-bound-tokens)

**expires\_in** `integer`

The number of seconds until the access token expires

**refresh\_token** `string`

A refresh token that can refresh your access token when it expires. See step 3b for more info.

**scope** `string`

Space-separated list of scopes granted to this token

You will need the `access_token` to make API calls on behalf of the user using Bearer authentication.

### 3b. Refreshing an OAuth token

When an OAuth token expires, you can refresh it:

**POST**

```
https://auth.planetscale.com/oauth/token?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&grant_type=refresh_token&refresh_token=REFRESH_TOKEN
```

The `POST` request will need the following:

#### Query parameters:

**client\_id** `string` *required*

Your OAuth application's client ID

**client\_secret** `string` *required*

Your OAuth application's client secret

**refresh\_token** `string` *required*

The refresh token sent in the initial token response in step 3a

**grant\_type** `string` *required*

Set to `refresh_token`

The response will look similar to the response in 3a.

### 4. Using the OAuth token

Now your application can make requests to the PlanetScale API on behalf of the user. To make requests to the API, add the `access_token` in the `Authorization` header as a Bearer token in your HTTP API request using the following format:

```text Text theme={null}
Authorization: Bearer <ACCESS_TOKEN>
```

Here is a cURL example:

```curl cURL theme={null}
curl --request GET 'https://api.planetscale.com/v1/organizations' \
--header 'Authorization: Bearer <ACCESS_TOKEN>'
```

### Revoked access

Your application's tokens stop working if the user [revokes all of their sessions](https://planetscale.com/docs/security/authentication-methods.md#revoke-all-sessions). If an Organization Administrator [revokes the user's tokens](https://planetscale.com/docs/security/access-control.md#revoke-member-tokens) for their organization, your application loses access to that organization and keeps access to the user's other organizations. In both cases, the user has to authorize your application again to restore access.

## DPoP-bound tokens

[DPoP (RFC 9449)](https://datatracker.ietf.org/doc/html/rfc9449) binds an OAuth token to a key pair generated by your application. Every request must include a proof signed by the private key, so a stolen token cannot be used on its own. DPoP is optional. Token requests without a proof return Bearer tokens.

### Create a key pair

Generate an ML-DSA-44 key pair and keep the private key on the client. Use the same key pair for the lifetime of the token, including refreshes.

The supported algorithms are listed in the `dpop_signing_alg_values_supported` field of the [authorization server metadata](https://api.planetscale.com/.well-known/oauth-authorization-server) and the [protected resource metadata](https://api.planetscale.com/.well-known/oauth-protected-resource).

### Create a DPoP proof

A DPoP proof is a JWT signed with your private key and sent in the `DPoP` request header. Create a new proof for every request. PlanetScale rejects a proof that reuses a `jti` value.

The JWT header must contain only these parameters:

| **Parameter** | **Value** |
| :- | :- |
| `typ` | `dpop+jwt` |
| `alg` | `ML-DSA-44` |
| `jwk` | Your public key as `{"kty": "AKP", "alg": "ML-DSA-44", "pub": "<PUBLIC_KEY>"}`, where `pub` is the raw public key, base64url-encoded without padding. Never include the private key. |

Include these claims in the JWT payload:

| **Claim** | **Value** |
| :- | :- |
| `jti` | A unique ID for this proof |
| `htm` | The HTTP method of the request, such as `POST` |
| `htu` | The request URL without the query string, such as `https://api.planetscale.com/v1/organizations` |
| `iat` | The current Unix timestamp, within one minute of server time |
| `ath` | API requests only: the SHA-256 hash of the access token, base64url-encoded without padding |

### Request a DPoP-bound token

Add a `DPoP` header to the [token request in step 3a](#3a-exchange-authorization-code-for-an-oauth-token), setting `htm` to `POST` and `htu` to `https://auth.planetscale.com/oauth/token`. The response has a `token_type` of `DPoP`.

When [refreshing](#3b-refreshing-an-oauth-token) a DPoP-bound token, include a new proof signed by the same key. A proof signed by a different key fails with `invalid_grant`.

If a proof is invalid, the token endpoint returns `400` with an `invalid_dpop_proof` error and the reason in `error_description`.

### Make API requests with a DPoP-bound token

Send the access token using the `DPoP` authorization scheme along with a new proof in the `DPoP` header:

```curl cURL theme={null}
curl --request GET 'https://api.planetscale.com/v1/organizations' \
--header 'Authorization: DPoP <ACCESS_TOKEN>' \
--header 'DPoP: <PROOF>'
```

The API rejects DPoP-bound tokens sent with the `Bearer` scheme or without a valid proof, and rejects Bearer tokens sent with the `DPoP` scheme.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
