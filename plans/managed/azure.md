---
url: https://planetscale.com/docs/plans/managed/azure
title: "Azure"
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

# PlanetScale Managed on Azure overview

> A single-tenant deployment of PlanetScale in a dedicated Azure subscription that you own and PlanetScale operates.

## Overview

PlanetScale Managed on Microsoft Azure runs the PlanetScale data plane in a dedicated Azure subscription that you own and PlanetScale operates. You continue to use the PlanetScale dashboard, API, and CLI while your database infrastructure and data remain in your Azure environment.

## Architecture

PlanetScale deploys the data plane to a dedicated subscription in your Microsoft Entra tenant. The database runs on Azure Kubernetes Service (AKS), distributed across three availability zones in regions that support them.

The subscription also contains the networking, managed identities, Azure Key Vaults, Azure Container Registry, storage accounts, and other resources required to operate the deployment. Backups are encrypted and stored in Azure Blob Storage in the same subscription.

PlanetScale's control plane runs outside your Azure subscription. It provides the PlanetScale dashboard, API, automation, and operational workflows used to manage your databases.

PlanetScale receives access only to the dedicated subscription. It does not receive administrative access to your Microsoft Entra tenant or other Azure subscriptions.

## Subscription ownership and management

The subscription must be dedicated to PlanetScale Managed and must not contain existing workloads. You retain ownership of the subscription, Microsoft Entra tenant, and Azure billing relationship.

PlanetScale manages all resources inside the subscription after the initial bootstrap. Do not modify, remove, or manage those resources with your own infrastructure-as-code tooling. [Contact support](https://planetscale.com/contact?initial=support) to discuss configuration changes or customization.

The one-time [Azure bootstrap](https://planetscale.com/docs/plans/managed/azure/getting-started.md) creates customer-owned managed identities for PlanetScale automation and support. The bootstrap uses federated credentials rather than client secrets.

## Security and compliance

The dedicated subscription is the security and operational boundary for the deployment. PlanetScale automation receives the subscription-scoped permissions required to provision and operate the data plane. PlanetScale does not require tenant-wide Microsoft Entra administrator roles.

PlanetScale Managed is designed for organizations with additional security, compliance, and isolation requirements. PlanetScale maintains [security and compliance](https://planetscale.com/docs/security.md) programs including SOC 2 Type 2 and PCI DSS 4.0 Level 1 Service Provider compliance.

> [!NOTE]
>
> If you have questions about the security or compliance of PlanetScale Managed on Azure, contact your PlanetScale Solutions Engineer.

## Private database connectivity

Database connections use public, TLS-encrypted endpoints by default. PlanetScale Managed on Azure supports private connectivity through [Azure Private Link](https://planetscale.com/docs/plans/managed/azure/private-link.md).

Azure Private Link exposes only the database service through a customer-owned Private Endpoint. It does not provide routed access between the PlanetScale Managed virtual network and your application virtual networks.

VNet peering is not currently supported. Contact your Solutions Engineer if you need VNet peering. Non-overlapping IP ranges between the PlanetScale Managed subscription and any peered application subscriptions are required. The IP ranges to use in the PlanetScale subscription must be coordinated with your Solutions Engineer before PlanetScale provisions resources in the managed Azure subscription.

## Billing

Azure bills the resources in the dedicated Managed subscription directly to your Azure billing account. Azure also bills Private Endpoint resources to the subscription where you create them.

PlanetScale pricing is defined in your Enterprise agreement. Contact your PlanetScale account team with billing questions.

## Get started

Follow the [Azure setup guide](https://planetscale.com/docs/plans/managed/azure/getting-started.md) to prepare a dedicated subscription and grant PlanetScale access.

If you are interested in PlanetScale Managed on Azure, [contact us](https://planetscale.com/contact) to discuss your requirements.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
