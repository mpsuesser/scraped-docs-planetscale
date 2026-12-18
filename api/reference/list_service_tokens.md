---
url: https://planetscale.com/docs/api/reference/list_service_tokens
title: "List_service_tokens"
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

# List service tokens

> List service tokens for an organization.




## OpenAPI

````yaml get /organizations/{organization}/service-tokens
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
  /organizations/{organization}/service-tokens:
    get:
      tags:
        - Service tokens
      summary: List service tokens
      description: |
        List service tokens for an organization.
      operationId: list_service_tokens
      parameters:
        - name: organization
          description: 'Organization name slug from `list_organizations`. Example: `acme`.'
          in: path
          required: true
          schema:
            type: string
        - name: page
          description: If provided, specifies the page offset of returned results
          in: query
          schema:
            type: integer
            default: 1
        - name: per_page
          description: If provided, specifies the number of returned results
          in: query
          schema:
            type: integer
            default: 25
      responses:
        '200':
          headers: {}
          description: Returns the organization's service tokens
          content:
            application/json:
              schema:
                type: object
                properties:
                  type:
                    type: string
                    description: The response type. Always "list" for paginated responses.
                  current_page:
                    type: integer
                    description: The current page number
                  per_page:
                    type: integer
                    description: The maximum number of results per page
                  next_page:
                    type:
                      - integer
                      - 'null'
                    description: The next page number, or null when this is the last page
                  next_page_url:
                    type:
                      - string
                      - 'null'
                    description: >-
                      The next page of results, or null when this is the last
                      page
                  prev_page:
                    type:
                      - integer
                      - 'null'
                    description: >-
                      The previous page number, or null when this is the first
                      page
                  prev_page_url:
                    type:
                      - string
                      - 'null'
                    description: >-
                      The previous page of results, or null when this is the
                      first page
                  total_count:
                    type: integer
                    description: The total number of matching results
                  total_pages:
                    type: integer
                    description: The total number of pages of matching results
                  data:
                    type: array
                    items:
                      type: object
                      properties:
                        id:
                          type: string
                          description: The ID of the service token
                        name:
                          type:
                            - string
                            - 'null'
                          description: The name of the service token
                        cidrs:
                          type:
                            - array
                            - 'null'
                          items:
                            type: string
                          description: >-
                            List of IP addresses or CIDR ranges that can use
                            this service token. Empty means unrestricted.
                        display_name:
                          type: string
                          description: The display name of the service token
                        token:
                          type:
                            - string
                            - 'null'
                          description: The plaintext token. Available only after create.
                        plain_text_refresh_token:
                          type:
                            - string
                            - 'null'
                          description: >-
                            The plaintext refresh token. Available only after
                            create.
                        avatar_url:
                          type: string
                          description: The image source for the avatar of the service token
                        created_at:
                          type: string
                          description: When the service token was created
                        updated_at:
                          type: string
                          description: When the service token was last updated
                        expires_at:
                          type:
                            - string
                            - 'null'
                          description: When the service token will expire
                        last_used_at:
                          type:
                            - string
                            - 'null'
                          description: When the service token was last used
                        last_used_ip:
                          type:
                            - string
                            - 'null'
                          description: The IP address from the service token's latest use
                        last_used_location:
                          type:
                            - string
                            - 'null'
                          description: The location of the service token's latest use
                        last_used_asn:
                          type:
                            - integer
                            - 'null'
                          description: >-
                            The autonomous system number for the service token's
                            latest use
                        last_used_asn_organization:
                          type:
                            - string
                            - 'null'
                          description: >-
                            The autonomous system organization for the service
                            token's latest use
                        actor_id:
                          type:
                            - string
                            - 'null'
                          description: >-
                            The ID of the actor on whose behalf the service
                            token was created
                        actor_display_name:
                          type:
                            - string
                            - 'null'
                          description: >-
                            The name of the actor on whose behalf the service
                            token was created
                        actor_type:
                          type:
                            - string
                            - 'null'
                          description: >-
                            The type of the actor on whose behalf the service
                            token was created
                        service_token_accesses:
                          type:
                            - array
                            - 'null'
                          description: The accesses issued to this service token
                          items:
                            type: object
                            properties:
                              id:
                                type: string
                                description: The ID of the service token access
                              access:
                                type: string
                                description: The name of the service token access
                              description:
                                type: string
                                description: The description of the service token access
                              resource_name:
                                type: string
                                description: >-
                                  The name of the resource the service token
                                  access gives access to
                              resource_id:
                                type: string
                                description: >-
                                  The ID of the resource the service token
                                  access gives access to
                              resource_type:
                                type: string
                                description: >-
                                  The type of the resource the service token
                                  access gives access to
                              resource:
                                type: object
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
                                description: >-
                                  The resource the service token access grants
                                  access to
                            required:
                              - id
                              - access
                              - description
                              - resource_name
                              - resource_id
                              - resource_type
                              - resource
                        oauth_accesses_by_resource:
                          type:
                            - object
                            - 'null'
                          properties:
                            database:
                              type: object
                              properties:
                                databases:
                                  type: array
                                  description: Databases the token can access
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                        description: >-
                                          the name of the database the token has
                                          access to
                                      id:
                                        type: string
                                        description: >-
                                          the id of the database the token has
                                          access to
                                      organization:
                                        type: string
                                        description: the name of the database's organization
                                      url:
                                        type: string
                                        description: the planetscale app url for the database
                                    required:
                                      - name
                                      - id
                                      - organization
                                      - url
                                accesses:
                                  type: array
                                  description: Accesses the token has on the resources
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                        description: The name of the access scope
                                      description:
                                        type: string
                                        description: The scope description
                                    required:
                                      - name
                                      - description
                              required:
                                - databases
                                - accesses
                              description: Database access for the token
                            organization:
                              type: object
                              properties:
                                organizations:
                                  type: array
                                  description: Organizations the token can access
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                        description: the name of the organization
                                      id:
                                        type: string
                                        description: the id of the organization
                                      url:
                                        type: string
                                        description: >-
                                          the planetscale app url for the
                                          organization
                                    required:
                                      - name
                                      - id
                                      - url
                                accesses:
                                  type: array
                                  description: Accesses the token has on the resources
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                        description: The name of the access scope
                                      description:
                                        type: string
                                        description: The scope description
                                    required:
                                      - name
                                      - description
                              required:
                                - organizations
                                - accesses
                              description: Organization access for the token
                            branch:
                              type: object
                              properties:
                                branches:
                                  type: array
                                  description: Branches the token can access
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                        description: the name of the branch
                                      id:
                                        type: string
                                        description: the id of the branch
                                      database:
                                        type: string
                                        description: >-
                                          the name of the database the branch
                                          belongs to
                                      organization:
                                        type: string
                                        description: >-
                                          the name of the organization the branch
                                          belongs to
                                      url:
                                        type: string
                                        description: the planetscale app url for the branch
                                    required:
                                      - name
                                      - id
                                      - database
                                      - organization
                                      - url
                                accesses:
                                  type: array
                                  description: Accesses the token has on the resources
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                        description: The name of the access scope
                                      description:
                                        type: string
                                        description: The scope description
                                    required:
                                      - name
                                      - description
                              required:
                                - branches
                                - accesses
                              description: Branch access for the token
                            user:
                              type: object
                              properties:
                                users:
                                  type: array
                                  description: Users the token can access
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                        description: the name of the user
                                      id:
                                        type: string
                                        description: the id of the user
                                    required:
                                      - name
                                      - id
                                accesses:
                                  type: array
                                  description: Accesses the token has on the resources
                                  items:
                                    type: object
                                    properties:
                                      name:
                                        type: string
                                        description: The name of the access scope
                                      description:
                                        type: string
                                        description: The scope description
                                    required:
                                      - name
                                      - description
                              required:
                                - users
                                - accesses
                              description: User access for the token
                          required:
                            - database
                            - organization
                            - branch
                            - user
                          description: The oauth accesses issued to this service token
                      required:
                        - id
                        - name
                        - cidrs
                        - display_name
                        - avatar_url
                        - created_at
                        - updated_at
                        - expires_at
                        - last_used_at
                        - last_used_ip
                        - last_used_location
                        - last_used_asn
                        - last_used_asn_organization
                        - actor_id
                        - actor_display_name
                        - actor_type
                required:
                  - type
                  - current_page
                  - per_page
                  - next_page
                  - next_page_url
                  - prev_page
                  - prev_page_url
                  - total_count
                  - total_pages
                  - data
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
        - service_token:
            - read_service_tokens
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
