---
url: https://planetscale.com/docs/security/access-control
title: "Access Control"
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

# Access control

Available for Vitess and Postgres.

## Organization access control

When you set up your PlanetScale account, you're asked to create an **Organization**.

An organization is essentially a container for your databases, settings, and members. You can create multiple organizations in the same account for different applications or use cases.

Within each organization, you can add members and assign them different roles. This document covers the different roles, the ways you can assign roles, permissions associated with those roles.

## Roles and permissions

We currently support four predefined roles in your organization:

* `Organization Administrator`
* `Organization Analyst`
* `Organization Member`
* `Database Administrator`

Organization Administrators can also create [custom roles](#custom-roles) and assign them to members instead of a predefined role.

### Organization Administrator

An `Organization Administrator` can perform all actions in an organization, as well as all actions on *every* database within that organization.

Organization Administrators can also [require multi-factor authentication](https://planetscale.com/docs/security/multi-factor-authentication.md#require-mfa-for-an-organization) for every member of the organization.

### Organization Analyst

An `Organization Analyst` can perform read-only operations on production database branches. This role is designed for team members who need to view production data for analysis and reporting without full administrative access. Analysts can create and manage read-only credentials for production branches.

### Organization Member

An `Organization Member` can only perform limited actions within an organization and on all databases in that organization. By default, all users added to an organization have this role.

### Database Administrator

A `Database Administrator` can perform all actions on the database for which they were assigned the `Databases Administrator` role.

This role is assigned at the **database level** and gives elevated permissions for the particular database that an organization member is the `Database Administrator` of. If you want to [grant a member *full* access to manage one or several databases](#assign-roles-at-a-database-level) but not full `Organization Administrator` access, then this is the role you want. Please note, a user that is granted this role must be a member of the organization of which the database exists in, so they will have the permissions associated with `Organization Member` as well.

### Custom roles

Organization Administrators can create custom roles and assign them to members instead of a predefined role. Each organization member has one organization role.

Only Organization Administrators can create, edit, and delete custom roles.

Every custom role starts with only **View organization** and does not inherit `Organization Member` permissions. Custom roles cannot include permission to manage custom roles.

#### Custom role slugs

PlanetScale generates a slug from the role name when you create the role. The slug does not change if you rename the role. On the custom roles page, open the role's overflow menu and click **Copy slug**.

Use the slug to assign the role through the API or your identity provider. The `role` field accepts a predefined name (`admin`, `member`, or `analyst`) or a custom role slug.

#### Create a custom role

**Step 1**

In the [PlanetScale dashboard](https://app.planetscale.com), click on the **Settings** tab in the top navigation.

**Step 2**

Click on **Members** in the sidebar on the left, then open the **Custom roles** tab.

**Step 3**

Click **Create custom role**.

**Step 4**

Enter a role name, an optional description, and the permissions to include. Then click **Create role**.

You cannot delete a custom role while a member or a pending invitation uses it.

The API can [list](https://planetscale.com/docs/api/reference/list_organization_custom_roles.md) custom roles.

#### Assign a custom role

Assign a custom role from the **Role** menu on the Members page, or when you [invite someone](#assign-organization-roles-to-members). Organization Administrators can assign any role.

You cannot change or revoke access for a user with more permissions than you.

To assign a custom role through the API, set `role` on [update membership](https://planetscale.com/docs/api/reference/update_organization_membership.md) or [create invitation](https://planetscale.com/docs/api/reference/create_organization_invitation.md) to the custom role slug. To assign a custom role from an identity provider, see [SSO](https://planetscale.com/docs/security/sso.md#custom-roles).

## Organization-level permissions

Each role has a set of permissions assigned to it, which determines what actions that role is allowed to take within an organization or database.

The following table describes permissions assigned at the organization level for `Organization Administrators`, `Organization Analysts`, and `Organization Members`. Because `Database Administrators` don't have any organization-level permissions, they are not included in this table.

| Action | Description | Member | Analyst | Administrator |
| - | - | - | - | - |
| View branches | View a database branch | | | |
| Create branches | Create a database branch | | | |
| Delete non-production branches | Delete a non-production database branch | | | |
| View databases | View one or all databases | | | |
| Create databases | Create a new database | | | |
| Create and run deploy requests | Create, comment on, close, run, cancel, or revert a deploy request | | | |
| Manage service tokens | Create, view, or delete service tokens | | | |
| Manage service token grants | Create, view, update, or delete service token grants | | | |
| View organization members | View one or all organization members | | | |
| View database members | View one or all database members | | | |
| View organization | View an organization | | | |
| View query statistics | View query statistics for an organization's databases | | | |
| Connect to development branches | Create passwords or use pscale shell for development branches | | | |
| Connect to production branches (read-only) | Create read-only passwords or use pscale shell for production branches | | | |
| Connect to production branches | Create passwords or use pscale shell for production branches | | | |
| Approve deploy requests | Approve deploy requests when administrator approval is required | | | |
| Delete production branches | Delete a production database branch | | | |
| Promote branches | Promote a branch to production | | | |
| Modify VSchema (Vitess only) | Edit the VSchema of a keyspace | | | |
| Manage databases | Delete, update settings, or import a database | | | |
| Manage beta features | Opt-in or opt-out of a beta feature | | | |
| Create production service token grants | Create a service token grant to connect or delete a production database branch | | | |
| Update an integration | Update a third-party integration | | | |
| Manage invitations | View, create, or cancel organization invitations | | | |
| Manage invoices | View or download organization invoices | | | |
| Manage billing | View or update billing plans and payment methods | | | |
| View audit logs | View all audit logs | | | |
| Manage organization members | Update member roles, revoke member tokens, or delete organization members | | | |
| Manage database members | Update member roles, add, or remove database members | | | |
| Manage organization | Update organization settings, SSO, or delete organization | | | |

## Database-level permissions

The following table describes the permissions assigned at the **database level** for `Organization Administrators`, `Organization Analysts`, `Organization Members`, and `Database Administrators`.

For `Organization Administrators`, `Organization Analysts`, and `Organization Members`, these permissions apply to every database in the organization. Because the `Database Administrator` role is assigned at the database level, the permissions are for the specific database(s) for which they have the `Database Administrator` role.

| Action | Description | Member | Analyst | Administrator |
| - | - | - | - | - |
| Create and view branches | Create or view a database branch | | | |
| Delete non-production branches | Delete a non-production branch of a specific database | | | |
| View database | View a database in an organization | | | |
| Create and run deploy requests | Create, comment on, close, run, cancel, or revert a deploy request on a specific database | | | |
| View database members | View one or all database members | | | |
| View query statistics | View query statistics for an organization's databases | | | |
| Restore non-production backups | Restore the backup of a development branch | | | |
| Connect to development branches | Create passwords or use pscale shell for development branches | | | |
| Connect to production branches (read-only) | Create read-only passwords or use pscale shell for production branches | | | |
| Connect to production branches | Create passwords or use pscale shell for production branches | | | |
| Approve deploy requests | Approve deploy requests when administrator approval is required | | | |
| Manage billing | Update the billing plan of a specific database | | | |
| Delete production branches | Delete a production database branch of a specific database | | | |
| Promote branches | Promote a branch of a specific database to production | | | |
| Manage database | Delete, update settings, or import a database | | | |
| Manage beta features | Opt-in or opt-out of a beta feature for a database | | | |
| Manage database members | Update database member roles, add, or remove database members | | | |
| Restore production backups | Restore the backup of a production branch | | | |

An organization may have several databases, and an `Organization Member` may have different access to each database depending on whether or not they also have the `Database Administrator` role.

## Assign organization roles to members

You can follow the steps below to assign roles to your members, including [custom roles](#custom-roles).

* In the [PlanetScale dashboard](https://app.planetscale.com), click on the Settings tab in the top navigation.
* Click on "Members" in the sidebar on the left.
* From here, you can click on the dropdown on the right under the "Role" column to select the role you want to apply to each member.

You can also invite new members to your organization and choose their role before sending the invitation. If you don't pick a role, they'll join as an [`Organization Member`](#organization-member) by default.

You cannot change or revoke access for a user with more permissions than you.

Changing a member's organization role does not revoke database passwords or Postgres roles they previously created. Those credentials belong to the branch. Rotate or delete them manually to revoke access. Open deploy requests the member created remain open, and deploy request approvals the member previously gave still count. To require a fresh review, close the deploy request or update its schema changes.

> [!NOTE]
>
> Member role management is issued at the organization level. Each organization in your account may have different
> members with different access levels.

## Assign roles at a database level

There are two ways to assign database-level roles to Organization members:

1. Individually using the `Database Administrator` role.
2. Creating a Team, adding member(s), and adding database(s) to that team.

### Individually assign the `Database Administrator` role

To assign a member the role of `Database Administrator`, follow the steps outlined below. You must be an Organization Administrator or an existing Database Administrator to manage the `Database Administrator` role.

> [!NOTE]
>
> Members that create a database are automatically assigned the role of `Database Administrator` for that database.

**Step 1**

In the [PlanetScale dashboard](https://app.planetscale.com), click on the name of the database you want to add a Database Administrator to.

**Step 2**

Click on the "**Settings**" tab in the top navigation.

**Step 3**

Click on "**Administrators**" in the sidebar on the left.

**Step 4**

To add an administrator, click on the "**Add administrator**" button and select the member you wish to add as a Database Administrator.

**Step 5**

From here, you can also remove a Database Administrator by clicking the "**Remove**" button next to their name.

### Add Database Administrator role via Teams

If you wish to give several members the Database Administrator role, you may want to [create a Team](https://planetscale.com/docs/security/teams.md#create-and-manage-teams). This will allow you to manage the access to that database all in one place.

For instructions, see our [Teams documentation](https://planetscale.com/docs/security/teams.md).

## Revoke member tokens

Organization Administrators can revoke a member's pscale CLI logins and the OAuth applications they authorized without removing them from the organization, for example if the member loses a device.

**Step 1**

In the [PlanetScale dashboard](https://app.planetscale.com), click on the "**Settings**" tab in the top navigation, then click on "**Members**" in the sidebar on the left.

**Step 2**

Open the actions menu at the end of the member's row and click "**Revoke tokens**".

**Step 3**

Select the checkbox to confirm that the member will need to sign in to the CLI and reapprove applications, then click "**Revoke tokens**".

The member's pscale CLI logins and the OAuth applications they authorized lose access to this organization. Their access to other organizations doesn't change.

PlanetScale emails the member to let them know. To keep using the CLI and those applications with this organization, the member runs `pscale auth login` and reapproves the applications. The action is recorded in the organization's [audit log](https://planetscale.com/docs/security/audit-log.md).

Revoking a member's tokens doesn't sign them out of their browser sessions and doesn't affect the organization's [service tokens](https://planetscale.com/docs/api/service-tokens.md). To remove a member's access entirely, remove them from the organization.

> [!NOTE]
>
> You can't revoke your own tokens from the members list. To revoke your own CLI logins and applications, [revoke all sessions](https://planetscale.com/docs/security/authentication-methods.md#revoke-all-sessions) from your account settings instead. That revokes them for every organization and signs you out of your other browsers.

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
