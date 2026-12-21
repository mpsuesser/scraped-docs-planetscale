---
url: https://planetscale.com/docs/api/oidc
title: "Oidc"
description: ""
access_date: 2026-12-21T14:59:37.018Z
current_date: 2026-12-21T14:59:37.018Z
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

# PlanetScale API with OpenID Connect

> Authenticate to the PlanetScale API with OpenID Connect

## Overview

With OpenID Connect (OIDC), trusted issuers can create signed, short-lived JSON Web Tokens (JWTs) with a verified set of claims to define the context of a workflow (such as a GitHub repository ID and the ref it runs on).
Organization admins can configure a trust policy with the expected set of claims and permissions to grant workflows.
Workflows can then exchange that OIDC token with the PlanetScale API for a short-lived service token, replacing the need for long-lived credentials.

## Create an OIDC trust using the PlanetScale dashboard

To create an OIDC trust using the dashboard, log into your organization, go to the [**"Settings"** > **"OpenID Connect"**](https://app.planetscale.com/~/settings/oidc) page, and click the **"New policy"** button.

Choose a policy name, an identity provider, a service token lifetime, the required claims, and the permissions to grant to the short-lived service tokens minted for this policy.

Additional claims are recommended to scope a policy to a specific workflow, environment, or branch depending on the scenario.

## Create an OIDC trust using the PlanetScale CLI

You can also manage OIDC trusts with the [`pscale oidc-trust`](../cli/oidc-trust.md) commands. List the available providers and the claims in their tokens:

```bash theme={null}
pscale oidc-trust providers list --org <ORGANIZATION_NAME>
pscale oidc-trust providers show github_actions --org <ORGANIZATION_NAME>
```

Then create the trust:

```bash theme={null}
pscale oidc-trust create \
  --org <ORGANIZATION_NAME> \
  --name "Deploy from main" \
  --provider github_actions \
  --max-ttl 900 \
  --condition repository_id=<REPOSITORY_ID> \
  --condition repository_owner_id=<OWNER_ID> \
  --database-access <DATABASE_NAME>:read_branch
```

The output includes the trust ID to pass to `planetscale/auth-action`.

## Manage OIDC trusts with a service token

You can manage OIDC trusts through the PlanetScale API and CLI with a service token using two organization access permissions:

* `read_oidc_trusts` — [List](https://planetscale.com/docs/api/reference/list_oidc_trusts.md) and [get](https://planetscale.com/docs/api/reference/get_oidc_trust.md) OIDC trusts, and [list OIDC trust providers](https://planetscale.com/docs/api/reference/list_oidc_trust_providers.md).
* `write_oidc_trusts` — [Create](https://planetscale.com/docs/api/reference/create_oidc_trust.md), [update](https://planetscale.com/docs/api/reference/update_oidc_trust.md), and [delete](https://planetscale.com/docs/api/reference/delete_oidc_trust.md) OIDC trusts.

A service token can only grant permissions on an OIDC trust that it already has. OIDC trusts cannot grant `write_service_tokens` or `write_oidc_trusts` to minted tokens.

For a full list of organization access permissions, see the [API documentation for service tokens](https://planetscale.com/docs/api/reference/service-tokens.md#organization-access-permissions).

## Providers

PlanetScale supports configuring OIDC with [GitHub Actions](https://docs.github.com/en/actions/concepts/security/openid-connect), [Depot CI](https://depot.dev/docs/ci/oidc), [Buildkite](https://buildkite.com/docs/pipelines/security/oidc), [Cursor Cloud Agents](https://cursor.com/docs/cloud-agent/identity), and [AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_getting_started.html).
Refer to their respective documentation for information on the claims they support.

## Exchanging an OIDC token

### GitHub Actions and Depot CI

A workflow in GitHub Actions or Depot CI with the `id-token: write` permission can request an OIDC token.
Use the `planetscale/auth-action` action in a Depot CI or GitHub Actions workflow job with the `id-token: write` permission to request
an OIDC token from the provider and exchange it for a service token:

```yaml theme={null}
name: CI

on:
  push:
    branches: [ main ]

jobs:
  main:
    runs-on: ubuntu-latest
    permissions:
      id-token: write

    steps:
    - uses: planetscale/auth-action@v1
      id: auth
      with:
        organization: "${{ vars.PLANETSCALE_ORGANIZATION }}"
        oidc-trust: ${{ vars.PLANETSCALE_OIDC_TRUST_ID }}

    - name: Read organization
      env:
        ORGANIZATION: ${{ vars.PLANETSCALE_ORGANIZATION }}
        SERVICE_TOKEN_ID: ${{ steps.auth.outputs.service-token-id }}
        SERVICE_TOKEN: ${{ steps.auth.outputs.service-token }}
      run: |
        curl --fail-with-body --silent --show-error \
          --header "Authorization: $SERVICE_TOKEN_ID:$SERVICE_TOKEN" \
          --header "Accept: application/json" \
          "https://api.planetscale.com/v1/organizations/$ORGANIZATION" \
          | jq '{name, created_at}'
```

The source of [`planetscale/auth-action`](https://github.com/planetscale/auth-action) is a useful reference if you want to implement the exchange in your own tooling.

### Buildkite

In Buildkite, request a token with [`buildkite-agent oidc request-token`](https://buildkite.com/docs/agent/v3/cli-oidc) and exchange it with the PlanetScale API.

```yaml .buildkite/pipeline.yml theme={null}
steps:
  - label: "Read organization"
    command: .buildkite/planetscale.sh
    env:
      PLANETSCALE_ORGANIZATION: "<organization>"
      PLANETSCALE_OIDC_TRUST_ID: "<OIDC trust ID>"
```

```bash .buildkite/planetscale.sh theme={null}
#!/usr/bin/env bash
set -euo pipefail

oidc_token="$(buildkite-agent oidc request-token --audience "planetscale:${PLANETSCALE_OIDC_TRUST_ID}")"

service_token="$(jq -n --arg token "$oidc_token" '{token: $token}' | curl --fail-with-body --silent --show-error \
  --header "Content-Type: application/json" \
  --header "Accept: application/json" \
  --data @- \
  "https://api.planetscale.com/v1/organizations/${PLANETSCALE_ORGANIZATION}/oidc-trusts/${PLANETSCALE_OIDC_TRUST_ID}/token")"

PLANETSCALE_SERVICE_TOKEN_ID="$(jq -r .id <<<"$service_token")"
PLANETSCALE_SERVICE_TOKEN="$(jq -r .token <<<"$service_token")"
buildkite-agent redactor add <<<"$PLANETSCALE_SERVICE_TOKEN"
export PLANETSCALE_SERVICE_TOKEN_ID PLANETSCALE_SERVICE_TOKEN

curl --fail-with-body --silent --show-error \
  --header "Authorization: ${PLANETSCALE_SERVICE_TOKEN_ID}:${PLANETSCALE_SERVICE_TOKEN}" \
  --header "Accept: application/json" \
  "https://api.planetscale.com/v1/organizations/${PLANETSCALE_ORGANIZATION}" \
  | jq '{name, created_at}'
```

### Cursor

A Cursor Cloud Agent requests an OIDC token from a local socket on its machine ([Cursor docs](https://cursor.com/docs/cloud-agent/identity)) and exchanges it with the API.
The trust must have a `team_id` condition with your Cursor team ID, which is the `teamId` in the URL of the [Cursor dashboard](https://cursor.com/dashboard). Additional conditions to scope to a specific Agent usecase are recommended.

Add this to the agent's prompt or to the repository's `AGENTS.md`, with your organization name and trust ID:

```text theme={null}
To use the PlanetScale API or `pscale`, first get a PlanetScale service token. Organization: your-organization. OIDC trust ID: your-trust-id.

1. Request an OIDC token from the Cursor agent socket: POST http://cursor-agent/v1/tokens/oidc over the Unix socket in $CURSOR_AGENT_SOCKET, with the JSON body {"aud":"planetscale:<trust id>"}. The token is in the "token" field of the response.
2. Exchange it: POST https://api.planetscale.com/v1/organizations/<organization>/oidc-trusts/<trust id>/token with the JSON body {"token":"<OIDC token>"}. The response has "id" and "token".
3. Authenticate API requests with the header "Authorization: <id>:<token>". For `pscale`, set PLANETSCALE_SERVICE_TOKEN_ID and PLANETSCALE_SERVICE_TOKEN.

Do these steps in the same shell command that uses the token, because shell variables may not persist between commands. Never print the OIDC token or the service token. If the API returns 401, get a new token.
```

### AWS

AWS workloads can authenticate using [AWS outbound identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_getting_started.html) (`sts:GetWebIdentityToken`).

Before exchanging tokens:

1. Enable outbound identity federation for your AWS account (`aws iam enable-outbound-web-identity-federation`), which provides your account's issuer URL (`https://<id>.tokens.sts.global.api.aws`).
2. Grant the IAM role or user the `sts:GetWebIdentityToken` permission.
3. Create an AWS OIDC trust in PlanetScale with your account's issuer URL and a `sub` condition matching the IAM role or user ARN (for example, `arn:aws:iam::123456789012:role/deploy`). With the PlanetScale CLI (`pscale`), pass `--provider aws` and `--issuer-url https://<id>.tokens.sts.global.api.aws`.

Request a token from a regional STS endpoint with `--signing-algorithm` set to `ES384` or `RS256` (`GetWebIdentityToken` is not supported on the legacy global STS endpoint), then exchange it with the PlanetScale API:

```bash theme={null}
#!/usr/bin/env bash
set -euo pipefail

PLANETSCALE_ORGANIZATION="<organization>"
PLANETSCALE_OIDC_TRUST_ID="<OIDC trust ID>"

oidc_token="$(aws sts get-web-identity-token \
  --region us-east-1 \
  --audience "planetscale:${PLANETSCALE_OIDC_TRUST_ID}" \
  --signing-algorithm ES384 \
  --query WebIdentityToken \
  --output text)"

service_token="$(jq -n --arg token "$oidc_token" '{token: $token}' | curl --fail-with-body --silent --show-error \
  --header "Content-Type: application/json" \
  --header "Accept: application/json" \
  --data @- \
  "https://api.planetscale.com/v1/organizations/${PLANETSCALE_ORGANIZATION}/oidc-trusts/${PLANETSCALE_OIDC_TRUST_ID}/token")"

PLANETSCALE_SERVICE_TOKEN_ID="$(jq -r .id <<<"$service_token")"
PLANETSCALE_SERVICE_TOKEN="$(jq -r .token <<<"$service_token")"
export PLANETSCALE_SERVICE_TOKEN_ID PLANETSCALE_SERVICE_TOKEN

curl --fail-with-body --silent --show-error \
  --header "Authorization: ${PLANETSCALE_SERVICE_TOKEN_ID}:${PLANETSCALE_SERVICE_TOKEN}" \
  --header "Accept: application/json" \
  "https://api.planetscale.com/v1/organizations/${PLANETSCALE_ORGANIZATION}" \
  | jq '{name, created_at}'
```

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
