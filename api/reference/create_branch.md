---
url: https://planetscale.com/docs/api/reference/create_branch
title: "Create_branch"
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

# Create a branch

> 


Available for Vitess and Postgres.

This endpoint also facilitates backup restores: pass a `backup_id` (from a backup in the `success` state) together with a required `cluster_size` to restore that backup's schema and data into the new branch. There is no separate restore endpoint. When `backup_id` is set, `region` is ignored — restored branches use the backup's region.

Do not hard-code cluster size SKU names — discover valid, enabled sizes with `list_cluster_size_skus`.

After creation, poll `get_branch` until `ready` is `true` before connecting, and — for branches restored from a backup — before deleting the source backup or any scratch resources.
For Postgres, a branch created without `backup_id` starts empty, with no schema or data. To branch with the parent's schema and data, create a backup with `create_backup`, wait for it with `get_backup`, then pass its `backup_id` here.
A restored Postgres branch keeps the original owners of its tables. Run migrations as the role that owns them, or as a role that inherits `postgres` when `postgres` owns them. Any other role fails with `must be owner of table`. To move ownership, use `reassign_role_objects`.


## OpenAPI

````yaml post /organizations/{organization}/databases/{database}/branches
openapi: 3.1.2
info:
  title: PlanetScale API
  description: PlanetScale API - Copyright Planetscale, Inc.
  version: v1
  x-copyright: Copyright Planetscale, Inc.
servers:
  - url: https://api.planetscale.com/v1
security:
  - oauth2: []
  - service_token: []
tags:
  - name: Authentication attempts
    description: Resources for reading and exporting organization authentication attempts.
  - name: Backup policies
    description: Resources for managing database backup policies.
  - name: Backups
    description: Resources for managing database branch backups.
  - name: Billing payment methods
    description: >-
      Resources for managing an organization's payment method, including setup
      through hosted checkout.
  - name: Bouncers
    description: >-
      Resources for managing, resizing, and restarting PgBouncers on Postgres
      branches.
  - name: Branch authentication
    description: Resources for managing how roles log in to a Postgres branch.
  - name: Branch authentication OIDC principals
    description: >-
      Resources for managing the IAM principals that can log in to a Postgres
      branch with OIDC.
  - name: Branch changes
    description: Resources for managing cluster changes.
  - name: Branch config changes
    description: Resources for managing branch-level configuration change requests.
  - name: Branch log signatures
    description: Resources for retrieving branch log access signatures.
  - name: Branch passwords
    description: Resources for managing database branch passwords.
  - name: Branch Vitess parameters
    description: >-
      Returns all editable Vitess parameter definitions with their current
      effective values for a

      branch.
  - name: Cluster extensions
    description: Resources for managing cluster extension configuration.
  - name: Cluster parameters
    description: Resources for managing cluster configuration parameters.
  - name: Database approval requests
    description: >-
      Resources for actions on a database that need approval from a second
      admin.
  - name: Database Postgres IP restrictions
    description: >-
      Resources for managing Postgres IP allowlist (restriction) entries for
      databases.


      Rules are an allowlist that applies to all branches of the database,
      including branches created

      later. With no rules, every connection is allowed. With one or more rules,
      a connection must

      match at least one rule (IP in `cidrs`, matching `role` if set, and
      matching `schema` database

      name if set) or it is blocked — scoping a rule to one role or database
      blocks all other roles

      and databases unless another rule allows them.


      Note: This endpoint is only available for PostgreSQL databases. For MySQL
      databases, use the

      Database Branch Passwords endpoint.
  - name: Database report subscriptions
    description: Subscribe to and unsubscribe from a database's weekly report email.
  - name: Database sleeps
    description: Sleep and wake a Postgres database.
  - name: Databases
    description: Resources for managing databases within an organization.
  - name: Dedicated read replica upgrades
    description: >-
      Resources for upgrading a Postgres dedicated read replica to a new major
      version.
  - name: Dedicated read replicas
    description: Resources for managing Postgres dedicated read replicas.
  - name: Deploy requests
    description: Resources for managing deploy requests.
  - name: Events
    description: Resources for listing database events.
  - name: Insights Agent runs
    description: >-
      Resources for starting, viewing, canceling, and rating Insights Agent
      runs.
  - name: Insights Agent schedules
    description: Resources for managing Insights Agent schedules.
  - name: Insights Agent suggestions
    description: >-
      Resources for reviewing and applying the cluster size, replica, and
      parameter changes a branch

      tuning run suggests.
  - name: Insights Agent triggers
    description: Resources for managing Insights Agent triggers.
  - name: Invoices
    description: Resources for managing invoices.
  - name: Keyspace approval requests
    description: >-
      Resources for deleting a keyspace when deletion needs approval from a
      second admin.
  - name: Keyspace config changes
    description: Resources for managing keyspace-level configuration change requests.
  - name: Keyspace resizes
    description: Resources for managing keyspace resize requests.
  - name: Keyspace VSchemas
    description: Resources for managing VSchemas within a keyspace.
  - name: Keyspaces
    description: Resources for managing keyspaces.
  - name: Maintenance events
    description: Resources for viewing scheduled maintenance for Postgres databases.
  - name: Maintenance schedules
    description: >-
      Resources for viewing and updating database maintenance schedules, for
      PostgreSQL databases

      and Vitess databases (Enterprise only).
  - name: Maintenance windows
    description: >-
      Resources for viewing maintenance windows for a Vitess database
      (Enterprise only).
  - name: Metrics
    description: Resources for retrieving database metrics.
  - name: MoveTables
    description: >-
      API endpoints for creating and managing Vitess MoveTables workflows on a
      branch.
  - name: OAuth applications
    description: Resources for managing OAuth applications.
  - name: OAuth tokens
    description: Resources for managing OAuth tokens.
  - name: OAuth trusted issuers
    description: >-
      Resources for managing the issuers an organization trusts to sign identity
      assertions,

      which Claude exchanges for access tokens for the organization's members.
  - name: OIDC trust providers
    description: >-
      Resources for listing the OIDC providers supported for OIDC trusts and
      their token claims.
  - name: OIDC trusts
    description: >-
      Resources for managing OIDC trusts, which allow tokens from trusted OIDC
      providers to be

      exchanged for service tokens.
  - name: Organization approval requests
    description: >-
      Resources for actions on an organization that need approval from a second
      admin.
  - name: Organization custom roles
    description: >-
      Resources for managing custom roles in an organization. Organization
      members who can list

      members can list custom roles. Only organization administrators can
      create, update, and delete

      them. Service tokens and OAuth applications cannot create, update, or
      delete custom roles.

      Every custom role must include the show_organization permission. Custom
      roles cannot grant

      custom-role management. A custom role cannot be deleted while an
      organization member or an

      active invitation uses it.
  - name: Organization invitations
    description: >-
      Resources for inviting people to an organization. Service tokens with
      `write_members` can

      list, send, and cancel invitations. Only organization administrators can
      invite people as

      administrators. Members with a custom role can only invite people to a
      role whose permissions

      they hold.
  - name: Organization members
    description: Resources for managing organization members and their roles.
  - name: Organization region settings
    description: >-
      Resources for enabling or disabling the regions an organization can create
      new databases in.

      Disabling a region does not affect existing databases.
  - name: Organization security groups
    description: >-
      Resources for registering and managing AWS security groups for an
      organization's PostgreSQL databases.
  - name: Organization SSO
    description: >-
      Resources for enabling SSO, verifying email domains, and configuring an
      identity provider.
  - name: Organization SSO changes
    description: >-
      Records of the role and team changes that SSO sign-in and directory sync
      made to organization members, and why.
  - name: Organization SSO domains
    description: >-
      Resources for listing and verifying organization email domains used for
      SSO.
  - name: Organization teams
    description: >-
      Resources for managing teams within an organization. Teams allow you to
      group members and

      grant them access to specific databases.


      Note: Teams managed through SSO/directory services cannot be modified via
      API.
  - name: Organizations
    description: Resources for managing organizations.
  - name: Per-shard sizing
    description: Resources for managing per-shard sizing on a Vitess keyspace.
  - name: Query Insights reports
    description: Resources for downloading query insights data.
  - name: Query pattern comments
    description: Comments attached to an Insights query pattern.
  - name: Roles
    description: Resources for managing role credentials.
  - name: Schema recommendations
    description: Resources for managing schema recommendations within a database.
  - name: Service tokens
    description: API endpoints for managing service tokens within an organization.
  - name: Shard config changes
    description: >-
      Resources for managing shard-level configuration change requests. Only
      available for

      custom-sharded keyspaces.
  - name: Shard resizes
    description: >-
      Resources for managing per-shard resize requests on Vitess keyspaces with
      per-shard sizing enabled.
  - name: Switchover proxies
    description: >-
      Resources for a proxy that sits in front of an external Postgres database
      and a branch, so

      data can be copied to the branch and traffic switched between the two.
  - name: Switchovers
    description: Resources for moving the primary of a Postgres branch.
  - name: Team members
    description: >-
      Resources for managing team memberships within an organization. Team
      members inherit access

      to databases assigned to their team.


      Note: Teams managed through SSO/directory services cannot have members
      added or removed via

      API.
  - name: Traffic budgets
    description: Resources for managing traffic budgets and their rules.
  - name: Users
    description: Resources for managing users.
  - name: Vtctld operations
    description: >-
      API endpoints for checking the result of asynchronous vtctld operations,
      such as MoveTables

      commands.
  - name: Webhooks
    description: Resources for managing database webhooks.
paths:
  /organizations/{organization}/databases/{database}/branches:
    post:
      tags:
        - Database branches
      summary: Create a branch
      description: |+

      operationId: create_branch
      parameters:
        - name: organization
          description: 'Organization name slug from `list_organizations`. Example: `acme`.'
          in: path
          required: true
          schema:
            type: string
        - name: database
          description: 'Database name slug from `list_databases`. Example: `app-db`.'
          in: path
          required: true
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: The name of the branch to create
                deletion_protected:
                  type: boolean
                  description: Whether deletion protection is enabled for the branch
                parent_branch:
                  type: string
                  description: >-
                    The name of the parent branch. Defaults to the database's
                    default branch if not provided.
                backup_id:
                  type: string
                  description: >-
                    If provided, restores the backup's schema and data to the
                    new branch. Must have `restore_production_branch_backup(s)`
                    or `restore_backup(s)` access to do this.
                region:
                  type: string
                  description: >-
                    The region to create the branch in. If not provided, the
                    branch will be created in the default region for its
                    database.
                restore_point:
                  type: string
                  description: >-
                    Restore from a point-in-time recovery timestamp (e.g.
                    2023-01-01T00:00:00Z). Available only for PostgreSQL
                    databases.
                replicas:
                  type: integer
                  description: >-
                    For PostgreSQL branch creation, backup restores, and
                    point-in-time recovery, the number of additional replicas
                    from 0 to 8, subject to the target cluster size. 0 creates a
                    single-node branch. If omitted, the default for the target
                    cluster size is used.
                seed_data:
                  type: string
                  enum:
                    - last_successful_backup
                  description: >-
                    If provided, restores the last successful backup's schema
                    and data to the new branch. Must have
                    `restore_production_branch_backup(s)` or `restore_backup(s)`
                    access to do this, in addition to Data Branching™ being
                    enabled for the branch.
                cluster_size:
                  type: string
                  description: >-
                    The database cluster size. Required if a backup_id is
                    provided (unless keyspace_cluster_sizes covers every
                    keyspace), optional otherwise. Options: PS_10, PS_20, PS_40,
                    ..., PS_2800
                keyspace_cluster_sizes:
                  type: array
                  description: >-
                    For MySQL backup restores, per-keyspace cluster sizes. Each
                    entry is { "keyspace_name": "main", "cluster_size": "PS_40"
                    }. When provided, each restored keyspace must have a size
                    here or via cluster_size.
                  items:
                    type: string
                configuration_profile_sizes:
                  type: array
                  description: >-
                    For Neki backup restores, per-configuration-profile cluster
                    size and replica count. Each entry is { "name": "default",
                    "cluster_size": "PS_40", "replicas": 2 }. Omitted profiles
                    inherit the source size and replica count.
                  items:
                    type: string
                router_sizes:
                  type: array
                  description: >-
                    For Neki backup restores, per-router size and replica count.
                    Each entry is { "name": "default", "router_size": "NKR_20",
                    "replicas_per_cell": 1 }. Omitted routers inherit the source
                    size and replica count.
                  items:
                    type: string
                storage:
                  type: object
                  properties:
                    minimum_storage_bytes:
                      type: integer
                      description: The minimum storage size in bytes.
                    maximum_storage_bytes:
                      type: integer
                      description: The maximum storage size in bytes for autoscaling.
                    storage_iops:
                      type: integer
                      description: >-
                        For PostgreSQL backup restores and point-in-time
                        recovery, the storage IOPS.
                    storage_throughput_mibs:
                      type: integer
                      description: >-
                        For PostgreSQL backup restores and point-in-time
                        recovery, the storage throughput in MiB/s.
                major_version:
                  type: string
                  description: >-
                    For PostgreSQL and Neki databases, the PostgreSQL major
                    version to use for the branch. Defaults to the major version
                    of the parent branch if it exists or the database's default
                    branch major version. Ignored for branches restored from
                    backups.
                minor_version:
                  type: string
                  description: >-
                    For a Neki database, the PostgreSQL minor version to use for
                    the branch. Ignored for branches restored from backup.
                create_database_if_missing:
                  type: boolean
                  description: >-
                    Create a new database for the branch if the database does
                    not exist. Defaults to false.
                kind:
                  type: string
                  enum:
                    - mysql
                    - postgresql
                    - neki
                  description: >-
                    The kind of branch to create. Required when
                    create_database_if_missing is set.
                encryption_key_id:
                  type: string
                  description: >-
                    Beta: for PostgreSQL databases on AWS, the ARN of a
                    multi-region KMS key. Used when create_database_if_missing
                    creates the database; for an existing database, it must
                    match the database's key.
                  x-experimental: true
                security_group_ids:
                  type: array
                  description: >-
                    Beta: for PostgreSQL branch creation, backup restores, and
                    point-in-time recovery on AWS, up to 30 registered security
                    group IDs from `list_organization_security_groups` in the
                    branch's region. Requires an isolated cluster size with
                    Direct-to-DB network peering.
                  items:
                    type: string
                  x-experimental: true
              required:
                - name
      responses:
        '201':
          headers: {}
          description: Returns the created branch
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    description: The ID of the branch
                  name:
                    type: string
                    description: The name of the branch
                  created_at:
                    type: string
                    description: When the branch was created
                  updated_at:
                    type: string
                    description: When the branch was last updated
                  deleted_at:
                    type:
                      - string
                      - 'null'
                    description: When the branch was deleted
                  restore_checklist_completed_at:
                    type:
                      - string
                      - 'null'
                    description: >-
                      When a user last marked a backup restore checklist as
                      completed
                  schema_last_updated_at:
                    type:
                      - string
                      - 'null'
                    description: When the schema for the branch was last updated
                  kind:
                    type: string
                    enum:
                      - mysql
                      - postgresql
                      - neki
                    description: The kind of branch
                  mysql_address:
                    type:
                      - string
                      - 'null'
                    description: The MySQL address for the branch
                  mysql_edge_address:
                    type:
                      - string
                      - 'null'
                    description: The address of the MySQL provider for the branch
                  state:
                    type: string
                    enum:
                      - pending
                      - sleep_in_progress
                      - sleeping
                      - awakening
                      - ready
                    description: The current state of the branch
                  direct_vtgate:
                    type:
                      - boolean
                      - 'null'
                    description: >-
                      True if the branch allows passwords to connect directly to
                      a vtgate, bypassing load balancers
                  vtgate_size:
                    type:
                      - string
                      - 'null'
                    description: The size of the vtgate cluster for the branch
                  vtgate_name:
                    type:
                      - string
                      - 'null'
                    description: The public SKU representing the VTGate size
                  vtgate_count:
                    type:
                      - integer
                      - 'null'
                    description: The number of vtgate instances in the branch
                  vtgate_autoscaling:
                    type:
                      - boolean
                      - 'null'
                    description: Whether VTGate autoscaling is enabled
                  vtgate_max_count:
                    type:
                      - integer
                      - 'null'
                    description: >-
                      The maximum number of VTGate instances when autoscaling is
                      enabled
                  vtgate_target_cpu_utilization:
                    type:
                      - integer
                      - 'null'
                    description: The target CPU utilization for VTGate autoscaling
                  cluster_name:
                    type: string
                    description: The SKU representing the branch's cluster size
                  cluster_iops:
                    type:
                      - integer
                      - 'null'
                    description: IOPS for the cluster
                  ready:
                    type: boolean
                    description: Whether or not the branch is ready to serve queries
                  schema_ready:
                    type:
                      - boolean
                      - 'null'
                    description: Whether or not the schema is ready for queries
                  metal:
                    type: boolean
                    description: Whether or not this is a metal database
                  production:
                    type: boolean
                    description: Whether or not the branch is a production branch
                  safe_migrations:
                    type: boolean
                    description: Whether or not the branch has safe migrations enabled
                  deletion_protected:
                    type: boolean
                    description: Whether deletion protection is enabled for the branch
                  sharded:
                    type: boolean
                    description: Whether or not the branch is sharded
                  shard_count:
                    type:
                      - integer
                      - 'null'
                    description: The number of shards in the branch
                  keyspace_count:
                    type: integer
                    description: The number of keyspaces in the branch
                  stale_schema:
                    type: boolean
                    description: Whether or not the branch has a stale schema
                  actor:
                    type:
                      - object
                      - 'null'
                    properties:
                      id:
                        type: string
                        description: The ID of the actor
                      display_name:
                        type: string
                        description: The name of the actor
                      avatar_url:
                        type: string
                        description: The URL of the actor's avatar
                    required:
                      - id
                      - display_name
                      - avatar_url
                    description: The actor who created the branch
                  restored_from_branch:
                    type:
                      - object
                      - 'null'
                    properties:
                      id:
                        type: string
                        description: The ID for the resource
                      name:
                        type: string
                        description: The name for the resource
                      created_at:
                        type: string
                        description: When the resource was created
                      updated_at:
                        type: string
                        description: When the resource was last updated
                      deleted_at:
                        type:
                          - string
                          - 'null'
                        description: When the resource was deleted, if deleted
                    required:
                      - id
                      - name
                      - created_at
                      - updated_at
                      - deleted_at
                    description: The parent branch from which the branch was restored
                  private_edge_connectivity:
                    type: boolean
                    description: True if private connections are enabled
                  has_replicas:
                    type: boolean
                    description: True if the branch has replica servers
                  has_read_only_replicas:
                    type: boolean
                    description: True if the branch has servers dedicated to read traffic
                  html_url:
                    type: string
                    description: Planetscale app URL for the branch
                  url:
                    type: string
                    description: Planetscale API URL for the branch
                  region:
                    type: object
                    properties:
                      id:
                        type: string
                        description: The ID of the region
                      provider:
                        type: string
                        description: Provider for the region (ex. AWS)
                      enabled:
                        type: boolean
                        description: Whether or not the region is currently active
                      public_ip_addresses:
                        type: array
                        description: Public IP addresses for the region
                        items:
                          type: string
                      display_name:
                        type: string
                        description: Name of the region
                      location:
                        type: string
                        description: Location of the region
                      slug:
                        type: string
                        description: The slug of the region
                      current_default:
                        type: boolean
                        description: >-
                          True if the region is the default for new branch
                          creation
                      mysql_supported:
                        type: boolean
                        description: Whether the region supports MySQL/Vitess databases
                      postgresql_supported:
                        type: boolean
                        description: Whether the region supports PostgreSQL databases
                      neki_supported:
                        type: boolean
                        description: Whether the region supports Neki databases
                      tenancy:
                        type: string
                        enum:
                          - shared
                          - single
                          - managed
                        description: >-
                          Whether the region is shared, or private to the
                          organization (single or managed)
                      available:
                        type:
                          - boolean
                          - 'null'
                        description: Whether new databases can be created in the region
                      availability_zones:
                        type:
                          - array
                          - 'null'
                        description: Availability zones in this region
                        items:
                          type: object
                          properties:
                            name:
                              type: string
                              description: >-
                                Provider availability zone name in the account
                                where the database is deployed (e.g. us-east-1a)
                            id:
                              type:
                                - string
                                - 'null'
                              description: >-
                                Provider availability zone ID when available
                                (e.g. AWS use1-az1).
                            default:
                              type: boolean
                              description: >-
                                Whether this zone is in the caller-stable
                                default selection of three (seeded by the
                                authenticated user or service token)
                          required:
                            - name
                            - id
                            - default
                    required:
                      - id
                      - provider
                      - enabled
                      - public_ip_addresses
                      - display_name
                      - location
                      - slug
                      - current_default
                      - mysql_supported
                      - postgresql_supported
                      - neki_supported
                      - tenancy
                    description: Region in which the branch is deployed
                  parent_branch:
                    type:
                      - string
                      - 'null'
                    description: >-
                      The name of the parent branch from which the branch was
                      created
                  encryption_key_id:
                    type:
                      - string
                      - 'null'
                    description: >-
                      Beta: for PostgreSQL branches, the ARN of the multi-region
                      KMS key that encrypts the database's backups and EBS
                      volumes (on Metal, backups only)
                    x-experimental: true
                  default_configuration_profile:
                    type:
                      - string
                      - 'null'
                    description: >-
                      The name of the default configuration profile for a Neki
                      branch
                  vtgate_options:
                    type:
                      - object
                      - 'null'
                    additionalProperties: true
                    description: VTGate configuration options
                required:
                  - id
                  - name
                  - created_at
                  - updated_at
                  - deleted_at
                  - restore_checklist_completed_at
                  - schema_last_updated_at
                  - kind
                  - state
                  - cluster_name
                  - cluster_iops
                  - ready
                  - metal
                  - production
                  - safe_migrations
                  - deletion_protected
                  - sharded
                  - keyspace_count
                  - stale_schema
                  - actor
                  - restored_from_branch
                  - private_edge_connectivity
                  - has_replicas
                  - has_read_only_replicas
                  - html_url
                  - url
                  - region
                  - parent_branch
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
        '422':
          description: Unprocessable Entity
        '429':
          description: >-
            Too Many Requests. Reduce the frequency of requests and try again
            soon.
        '500':
          description: Internal Server Error
      security:
        - oauth2:
            - branch:restore_backups
        - oauth2:
            - database:restore_backups
        - oauth2:
            - database:restore_production_branch_backups
        - oauth2:
            - database:write_branches
        - oauth2:
            - organization:restore_backups
        - oauth2:
            - organization:restore_production_branch_backups
        - oauth2:
            - organization:write_branches
        - service_token:
            - create_branch
        - service_token:
            - restore_backup
        - service_token:
            - restore_production_branch_backup
components:
  securitySchemes:
    oauth2:
      type: oauth2
      flows:
        authorizationCode:
          authorizationUrl: https://app.planetscale.com/oauth/authorize
          tokenUrl: https://auth.planetscale.com/oauth/token
          scopes:
            branch:create_branch_keyspace: >-
              Create keyspaces, manage keyspace sharding, resize keyspaces and
              shards, and change branch, keyspace, and shard configuration on
              this branch
            branch:delete_backups: Delete backups
            branch:delete_branch: Delete a database branch
            branch:delete_branch_keyspace: >-
              Delete keyspaces and cancel keyspace deletion requests on this
              branch
            branch:manage_passwords: Read, write, and delete branch passwords
            branch:manage_read_only_passwords: Read, write, and delete read only branch passwords
            branch:manage_topology: Manage shard primaries and tablet serving for this branch
            branch:read_backups: Read backups
            branch:read_branch: Read a database branch
            branch:restore_backups: Restore this branch's backups to new branches
            branch:write_backups: Create and update backups
            branch:write_branch: Write a database branch
            branch:write_vschema: Update VSchemas, routing rules, and data topology on this branch
            database:approve_deploy_requests: Approve deploy requests in a database
            database:create_branch_keyspaces: >-
              Create keyspaces, manage keyspace sharding, resize keyspaces and
              shards, and change branch, keyspace, and shard configuration on
              development branches in a database
            database:create_production_branch_keyspaces: >-
              Create keyspaces, manage keyspace sharding, resize keyspaces and
              shards, and change branch, keyspace, and shard configuration on
              production branches in a database
            database:delete_backups: Delete backups
            database:delete_branch_keyspaces: >-
              Delete keyspaces and cancel keyspace deletion requests on
              development branches in a database
            database:delete_branches: Delete database branches
            database:delete_database: Delete a database
            database:delete_members: Delete members
            database:delete_production_branch_backups: Delete production backups
            database:delete_production_branch_keyspaces: >-
              Delete keyspaces and cancel keyspace deletion requests on
              production branches in a database
            database:delete_production_branches: Delete a production database branch
            database:demote_branches: Demote production database branches
            database:deploy_deploy_requests: Deploy deploy requests in a database
            database:manage_branch_topologies: >-
              Manage shard primaries and tablet serving for development branches
              in a database
            database:manage_event_subscriptions: Subscribe to database events
            database:manage_insights_agent_suggestions: >-
              Accept or dismiss Insights Agent suggestions that change cluster
              sizes, replicas, and parameters, including on production branches,
              in a database
            database:manage_passwords: Read, write, and delete database branch passwords
            database:manage_production_branch_passwords: Read, write, and delete production branch passwords
            database:manage_production_branch_topologies: >-
              Manage shard primaries and tablet serving for production branches
              in a database
            database:manage_production_read_only_passwords: >-
              Read, write, and delete production read only branch passwords in
              an organization
            database:manage_read_only_passwords: >-
              Read, write, and delete read only branch passwords in an
              organization
            database:promote_branches: Promote database branches
            database:read_backups: Read backups
            database:read_branches: Read database branches
            database:read_comments: Read deploy request comments in a database
            database:read_database: Read database information
            database:read_deploy_requests: Read deploy requests in a database
            database:read_insights: >-
              Read Insights query data, schema recommendations, and Insights
              Agent runs
            database:read_live_connections: Read live connections
            database:read_members: Read members
            database:read_production_live_connections: Read live connections on production branches
            database:read_workflows: Read database workflows
            database:restore_backups: Restore backups to new branches
            database:restore_production_branch_backups: Restore production branch backups to new branches
            database:write_backups: Create and update backups
            database:write_branch_vschemas: >-
              Update VSchemas, routing rules, and data topology on development
              branches in a database
            database:write_branches: Write database branches
            database:write_comments: Create deploy request comments in a database
            database:write_database: Write database
            database:write_deploy_requests: Create and update deploy requests in a database
            database:write_insights_agent: Start Insights Agent runs and change their schedules
            database:write_members: Write members
            database:write_production_branch_vschemas: >-
              Update VSchemas, routing rules, and data topology on production
              branches in a database
            database:write_workflows: Create and manage database workflows
            email: Read user email
            openid: OpenID Connect scope
            organization:approve_deploy_requests: Approve deploy requests in an organization
            organization:create_branch_keyspaces: >-
              Create keyspaces, manage keyspace sharding, resize keyspaces and
              shards, and change branch, keyspace, and shard configuration on
              development branches in an organization
            organization:create_databases: Create organization databases
            organization:create_production_branch_keyspaces: >-
              Create keyspaces, manage keyspace sharding, resize keyspaces and
              shards, and change branch, keyspace, and shard configuration on
              production branches in an organization
            organization:delete_backups: Delete backups in an organization
            organization:delete_branch_keyspaces: >-
              Delete keyspaces and cancel keyspace deletion requests on
              development branches in an organization
            organization:delete_branches: Delete branches in an organization
            organization:delete_databases: Delete organization databases
            organization:delete_members: Delete members in an organization
            organization:delete_organization: Delete organization
            organization:delete_production_branch_backups: Delete production backups in an organization
            organization:delete_production_branch_keyspaces: >-
              Delete keyspaces and cancel keyspace deletion requests on
              production branches in an organization
            organization:delete_production_branches: Delete a production branch in an organization
            organization:delete_teams: Delete teams in an organization
            organization:demote_branches: Demote production database branches
            organization:deploy_deploy_requests: Deploy deploy requests in an organization
            organization:manage_branch_topologies: >-
              Manage shard primaries and tablet serving for development branches
              in an organization
            organization:manage_event_subscriptions: Subscribe to events from databases in an organization
            organization:manage_insights_agent_suggestions: >-
              Accept or dismiss Insights Agent suggestions that change cluster
              sizes, replicas, and parameters, including on production branches,
              in an organization
            organization:manage_passwords: Read, write, and delete branch passwords in an organization
            organization:manage_production_branch_passwords: >-
              Read, write, and delete production branch passwords in an
              organization
            organization:manage_production_branch_topologies: >-
              Manage shard primaries and tablet serving for production branches
              in an organization
            organization:manage_production_read_only_passwords: >-
              Read, write, and delete production read only branch passwords in
              an organization
            organization:manage_read_only_passwords: >-
              Read, write, and delete read only branch passwords in an
              organization
            organization:manage_sso: Enable, configure, and disable organization SSO
            organization:promote_branches: Promote branches in an organization
            organization:read_audit_logs: Read organization audit logs
            organization:read_auth_attempts: Read and export authentication attempts in an organization
            organization:read_backups: Read backups in an organization
            organization:read_branches: Read branches in an organization
            organization:read_comments: Read deploy request comments in an organization
            organization:read_databases: Read organization databases
            organization:read_deploy_requests: Read deploy requests in an organization
            organization:read_insights: >-
              Read Insights query data, schema recommendations, and Insights
              Agent runs in an organization
            organization:read_invoices: Read organization invoices
            organization:read_live_connections: Read live connections in an organization
            organization:read_members: Read members in an organization
            organization:read_organization: Read organization
            organization:read_payment_method: Read organization payment method
            organization:read_production_live_connections: Read live connections on production branches in an organization
            organization:read_workflows: Read workflows in an organization
            organization:restore_backups: Restore backups to new branches in an organization
            organization:restore_production_branch_backups: >-
              Restore production branch backups to new branches in an
              organization
            organization:write_backups: Create and update backups in an organization
            organization:write_billing_email: Update the organization billing email
            organization:write_branch_vschemas: >-
              Update VSchemas, routing rules, and data topology on development
              branches in an organization
            organization:write_branches: Write branches in an organization
            organization:write_comments: Create deploy request comments in an organization
            organization:write_databases: Write organization databases
            organization:write_deploy_requests: Create and update deploy requests in an organization
            organization:write_insights_agents: >-
              Start Insights Agent runs and change their schedules in an
              organization
            organization:write_members: Write members in an organization
            organization:write_organization: Write organization
            organization:write_payment_method: Update and delete the organization payment method
            organization:write_production_branch_vschemas: >-
              Update VSchemas, routing rules, and data topology on production
              branches in an organization
            organization:write_teams: >-
              Create and update teams, manage team members, and assign databases
              to teams in an organization
            organization:write_workflows: Create and manage workflows in an organization
            profile: Read user profile
            read_databases: Read organization databases
            read_organization: Read organization
            read_user: Read user
            user:read_organizations: Read a user's organizations
            user:read_user: Read user
            user:write_user: Write user
            write_databases: Write organization databases
            write_organization: Write organization
            write_user: Write user
    service_token:
      type: apiKey
      name: Authorization
      in: header
      description: >-
        A service token, sent as `Bearer <SERVICE_TOKEN>`. Older service tokens
        are sent as `<SERVICE_TOKEN_ID>:<SERVICE_TOKEN>` instead.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
