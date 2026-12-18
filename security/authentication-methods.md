---
url: https://planetscale.com/docs/security/authentication-methods
title: "Authentication Methods"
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

# Authentication methods

> There are three ways to authenticate with PlanetScale: _email address and password_, _single sign-on_, and _OAuth via GitHub_.

## Overview

Let's break down how each of these work.

## Email address and password

This is the only authentication mechanism where PlanetScale maintains user credentials.

Additionally, users can opt to configure [two-factor authentication (2FA)](https://planetscale.com/docs/security/multi-factor-authentication.md). This asks for your password and something you have: an authenticator app, a passkey, or a hardware security key. If your passkey confirms it's you with Face ID, Touch ID, or a PIN, it can also sign you in without a password. Recovery codes are a backup if you lose access to your authenticator app or keys.

## Single sign-on

Users can authenticate with their chosen corporate identity provider *(i.e. Okta)* instead of maintaining passwords with PlanetScale.

Once [SSO](https://planetscale.com/docs/security/sso.md) is enabled for an `organization`, all members are redirected through that identity provider's authentication flow. Moving forward, they must pass through SSO to access their PlanetScale account.

## OAuth via GitHub

Users can authenticate with PlanetScale using their GitHub account.

> [!WARNING]
>
> PlanetScale doesn't maintain the passwords for these accounts. Losing access to your GitHub account prevents accessing
> your PlanetScale account.

> [!NOTE]
>
> Enabling SSO removes OAuth access for all members of your *organization*, meaning they will no longer be able
> to sign in with their GitHub credentials.

### Switch to email and password

You can stop signing in with GitHub and sign in with your email address and a password instead.

**Step 1**

Go to your [PlanetScale account settings](https://app.planetscale.com/settings/account) page.

**Step 2**

In the **Sign in with GitHub** section, click **"Disconnect GitHub"**.

**Step 3**

Click **"Confirm on GitHub"** and approve the sign-in on GitHub.

**Step 4**

Enter and confirm a new password, then click **"Disconnect GitHub"**.

Signing in with GitHub stops working for your account, and you are signed out of PlanetScale in your other browsers. Your account then works like any other email and password account, including [multi-factor authentication](https://planetscale.com/docs/security/multi-factor-authentication.md).

> [!NOTE]
>
> Accounts that belong to an organization using SSO can't disconnect GitHub.

## Revoke all sessions

If you lose a device, or think someone else might be signed in to your account, you can revoke all of your sessions. This:

* Signs you out of PlanetScale in every other browser. The browser you use to revoke your sessions stays signed in.
* Revokes your pscale CLI logins.
* Revokes the OAuth applications you authorized, such as MCP clients.

It also cancels any CLI login or application authorization you approved that hasn't finished yet. Organization [service tokens](https://planetscale.com/docs/api/service-tokens.md) aren't affected, because they belong to the organization.

**Step 1**

Go to your [PlanetScale account settings](https://app.planetscale.com/settings/account) page.

**Step 2**

In the **Revoke all sessions** section, click **"Revoke all sessions"**.

**Step 3**

If you're asked to confirm access to your account, confirm it.

**Step 4**

Select the checkbox to confirm that your other browsers, CLI logins, and applications will need to sign in again, then click **"Revoke all sessions"**.

To keep using the CLI, run `pscale auth login`. Reauthorize any applications you still use. The event is recorded in your [security log](https://planetscale.com/docs/security/security-log.md).

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
