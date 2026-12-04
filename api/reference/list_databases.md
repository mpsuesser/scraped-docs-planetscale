---
url: https://planetscale.com/docs/api/reference/list_databases
title: "List_databases"
description: ""
access_date: 2026-12-04T14:46:44.744Z
current_date: 2026-12-04T14:46:44.744Z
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

# List databases

> 
### Authorization
A service token or OAuth token must have at least one of the following access or scopes in order to use this API endpoint:

**Service Token Accesses**
 `read_database`, `delete_database`, `write_database`, `read_branch`, `delete_branch`, `create_branch`, `rename_branch`, `promote_branches`, `demote_branches`, `delete_production_branch`, `connect_branch`, `connect_production_branch`, `connect_production_read_only_branch`, `delete_branch_password`, `delete_production_branch_password`, `delete_production_read_only_branch_password`, `read_deploy_request`, `create_deploy_request`, `approve_deploy_request`, `read_comment`, `create_comment`, `restore_backup`, `restore_production_branch_backup`, `read_backups`, `write_backups`, `delete_backups`, `delete_production_branch_backups`, `write_branch_vschema`, `write_production_branch_vschema`, `write_branch_topology`, `write_production_branch_topology`, `read_workflow`, `write_workflow`, `delete_workflow`, `read_insights_agent`, `write_insights_agent`

**OAuth Scopes**

 | Resource | Scopes |
| :------- | :---------- |
| Organization | `read_databases` |
| Database | `read_database` |

Available for Vitess and Postgres.


## OpenAPI

````yaml get /organizations/{organization}/databases
openapi: 3.0.1
info:
  title: PlanetScale API
  description: |-

    <p>PlanetScale API</p>
    &copy; 2026 PlanetScale, Inc.
  version: v1
  x-copyright: '&copy; 2026 PlanetScale, Inc.'
servers:
  - url: https://api.planetscale.com/v1
security:
  - oauth2: []
  - service_token: []
tags:
  - name: BackupPolicies
    description: |2
                Resources for managing database backup policies.
  - name: Backups
    description: |2
                Resources for managing database branch backups.
  - name: Branch authentication
    description: Resources for managing how roles log in to a Postgres branch.
  - name: Branch authentication OIDC principals
    description: >-
      Resources for managing the IAM principals that can log in to a Postgres
      branch with OIDC.
  - name: Branch changes
    description: |2
                Resources for managing cluster changes.
  - name: Branch config changes
    description: |2
                Resources for managing branch-level configuration change requests.
  - name: Cluster extensions
    description: |2
                Resources for managing cluster extension configuration.
  - name: Branch log signatures
    description: |2
                Resources for retrieving branch log access signatures.
  - name: Cluster parameters
    description: |2
                Resources for managing cluster configuration parameters.
  - name: Branch Vitess parameters
    description: |2
                Returns all editable Vitess parameter definitions with their current effective values for a branch.
  - name: Database branch keyspaces
    description: |2
                Resources for managing keyspaces.
  - name: Database branch passwords
    description: |2
                Resources for managing database branch passwords.
  - name: Database Postgres IP restrictions
    description: |2
                Resources for managing Postgres IP restriction entries for databases.

                Note: This endpoint is only available for PostgreSQL databases. For MySQL databases, use the Database Branch Passwords endpoint.
  - name: Database sleeps
    description: |2
                Sleep and wake a Postgres database.
  - name: Databases
    description: |2
                  Resources for managing databases within an organization.
  - name: InsightsAgentRunFeedback
    description: |2
                Resources for rating whether an Insights Agent run was useful.
  - name: InsightsAgentRuns
    description: |2
                Resources for starting, viewing, and cancelling Insights Agent runs.
  - name: Insights Agent schedules
    description: Resources for managing Insights Agent schedules.
  - name: InsightsAgentSuggestions
    description: |2
                Resources for reviewing and applying the cluster size, replica, and parameter changes a branch tuning run suggests.
  - name: Keyspace config changes
    description: |2
                Resources for managing keyspace-level configuration change requests.
  - name: Keyspace resizes
    description: |2
                Resources for managing keyspace resize requests.
  - name: Keyspace VSchemas
    description: |2
                Resources for managing VSchemas within a keyspace.
  - name: MaintenanceEvents
    description: |2
                Resources for viewing scheduled maintenance for Postgres databases.
  - name: MaintenanceSchedules
    description: |2
                Resources for viewing and updating database maintenance schedules, for PostgreSQL databases and Vitess databases (Enterprise only).
  - name: MaintenanceWindows
    description: |2
                Resources for viewing maintenance windows for a Vitess database (Enterprise only).
  - name: Metrics
    description: |2
                Resources for retrieving database metrics.
  - name: MoveTables
    description: |2
                API endpoints for creating and managing Vitess MoveTables workflows on a branch.
  - name: OAuth applications
    description: |2
                Resources for managing OAuth applications.
  - name: OAuth tokens
    description: |2
                Resources for managing OAuth tokens.
  - name: OIDC tokens
    description: |2
                API endpoints for exchanging OIDC tokens for service tokens.
  - name: Organization custom roles
    description: |2
                Resources for managing custom roles in an organization. Organization members who can list members can list custom roles. Only organization administrators can create, update, and delete them. Service tokens and OAuth applications cannot create, update, or delete custom roles. Every custom role must include the show_organization permission. Custom roles cannot grant custom-role management. A custom role cannot be deleted while an organization member or an active invitation uses it.
  - name: Organization invitations
    description: |2
                Resources for inviting people to an organization. Service tokens with `write_members` can list, send, and cancel invitations, but can only invite people as members. Only organization administrators can invite people as administrators. Members with a custom role can only invite people to a role whose permissions they hold.
  - name: Organization members
    description: |2
                Resources for managing organization members and their roles.
  - name: Organizations
    description: |2
                  Resources for managing organizations.
  - name: Bouncer resizes
    description: |2
                Resources for managing Postgres bouncer resize requests.
  - name: Bouncer restarts
    description: |2
                Resources for restarting the PgBouncers of a Postgres branch in place.
  - name: Bouncers
    description: |2
                Resources for managing postgres bouncers.
  - name: Switchover proxies
    description: |2
                Resources for a proxy that sits in front of an external Postgres database and a branch,
                so data can be copied to the branch and traffic switched between the two.
  - name: Switchovers
    description: |2
                Resources for moving the primary of a Postgres branch.
  - name: QueryPatternComments
    description: |2
                Comments attached to an Insights query pattern.
  - name: Query Insights reports
    description: |2
                Resources for downloading query insights data.
  - name: Dedicated read replicas
    description: |2
                Resources for managing Postgres dedicated read replicas.
  - name: Roles
    description: |2
                Resources for managing role credentials.
  - name: Schema recommendations
    description: |2
                Resources for managing schema recommendations within a database.
  - name: Service tokens
    description: |2
                API endpoints for managing service tokens within an organization.
  - name: Shard config changes
    description: |2
                Resources for managing shard-level configuration change requests.
                Only available for custom-sharded keyspaces.
  - name: Database report subscriptions
    description: |2
                  Subscribe to and unsubscribe from a database's weekly report email.
  - name: Traffic budgets
    description: |2
                Resources for managing traffic budgets.
  - name: Traffic rules
    description: |2
                Resources for managing traffic rules for a traffic budget.
  - name: Users
    description: |2
                Resources for managing users.
  - name: VtctldOperations
    description: |2
                API endpoints for checking the result of asynchronous vtctld operations, such as MoveTables commands.
  - name: Deploy requests
    description: |2
                  Resources for managing deploy requests.
  - name: Webhooks
    description: |2
                  Resources for managing database webhooks.
  - name: AuthAttemptExports
    description: |2
                  Resources for creating and downloading organization auth attempt exports.
  - name: Billing payment method setup
    description: |2
                  Resources for adding an organization's payment method through hosted checkout.
  - name: Billing payment method
    description: |2
                  Resources for managing an organization's payment method.
  - name: Invoices
    description: |2
                  Resources for managing invoices.
  - name: OIDC trust providers
    description: |2
                  Resources for listing the OIDC providers that OIDC trusts can trust and the claims of their tokens.
  - name: OIDC trusts
    description: |2
                  Resources for managing OIDC trusts, which allow tokens from trusted OIDC providers to be exchanged for service tokens.
  - name: Organization region settings
    description: |2
                  Resources for enabling or disabling the regions an organization can create new databases in. Disabling a region does not affect existing databases.
  - name: Organization SSO domains
    description: |2
                  Resources for listing and verifying organization email domains used for SSO.
  - name: Organization SSO
    description: |2
                  Resources for enabling SSO, verifying email domains, and configuring an identity provider.
  - name: Team members
    description: |2
                  Resources for managing team memberships within an organization. Team members inherit access to databases assigned to their team.

                  Note: Teams managed through SSO/directory services cannot have members added or removed via API.
  - name: Organization teams
    description: |2
                  Resources for managing teams within an organization. Teams allow you to group members and grant them access to specific databases.

                  Note: Teams managed through SSO/directory services cannot be modified via API.
paths:
  /organizations/{organization}/databases:
    get:
      tags:
        - Databases
      summary: List databases
      description: >-

        ### Authorization

        A service token or OAuth token must have at least one of the following
        access or scopes in order to use this API endpoint:


        **Service Token Accesses**
         `read_database`, `delete_database`, `write_database`, `read_branch`, `delete_branch`, `create_branch`, `rename_branch`, `promote_branches`, `demote_branches`, `delete_production_branch`, `connect_branch`, `connect_production_branch`, `connect_production_read_only_branch`, `delete_branch_password`, `delete_production_branch_password`, `delete_production_read_only_branch_password`, `read_deploy_request`, `create_deploy_request`, `approve_deploy_request`, `read_comment`, `create_comment`, `restore_backup`, `restore_production_branch_backup`, `read_backups`, `write_backups`, `delete_backups`, `delete_production_branch_backups`, `write_branch_vschema`, `write_production_branch_vschema`, `write_branch_topology`, `write_production_branch_topology`, `read_workflow`, `write_workflow`, `delete_workflow`, `read_insights_agent`, `write_insights_agent`

        **OAuth Scopes**

         | Resource | Scopes |
        | :------- | :---------- |

        | Organization | `read_databases` |

        | Database | `read_database` |
      operationId: list_databases
      parameters:
        - name: organization
          in: path
          required: true
          description: 'Organization name slug from `list_organizations`. Example: `acme`.'
          schema:
            type: string
        - name: q
          in: query
          description: Search term to filter databases by name
          schema:
            type: string
        - name: kind
          in: query
          description: Filter databases by kind
          schema:
            type: string
            enum:
              - mysql
              - postgresql
              - neki
        - name: page
          in: query
          description: If provided, specifies the page offset of returned results
          schema:
            type: integer
            default: 1
        - name: per_page
          in: query
          description: If provided, specifies the number of returned results
          schema:
            type: integer
            default: 25
      responses:
        '200':
          description: Retrieves the databases for an organization
          headers: {}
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
                    type: integer
                    description: The next page number, or null when this is the last page
                    nullable: true
                  next_page_url:
                    type: string
                    description: >-
                      The next page of results, or null when this is the last
                      page
                    nullable: true
                  prev_page:
                    type: integer
                    description: >-
                      The previous page number, or null when this is the first
                      page
                    nullable: true
                  prev_page_url:
                    type: string
                    description: >-
                      The previous page of results, or null when this is the
                      first page
                    nullable: true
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
                          description: The ID of the database
                        url:
                          type: string
                          description: The URL to the database API endpoint
                        branches_url:
                          type: string
                          description: >-
                            The URL to retrieve this database's branches via the
                            API
                        branches_count:
                          type: integer
                          description: The total number of database branches
                        open_schema_recommendations_count:
                          type: integer
                          description: The total number of schema recommendations
                        development_branches_count:
                          type: integer
                          description: The total number of database development branches
                        development_branches_limit:
                          type: integer
                          description: >-
                            The current maximum number of development branches.
                            Change it with development_branches_limit on the
                            database PATCH endpoint, up to 5000.
                        production_branches_count:
                          type: integer
                          description: The total number of database production branches
                        issues_count:
                          type: integer
                          description: The total number of ongoing issues within a database
                          nullable: true
                        multiple_admins_required_for_deletion:
                          type: boolean
                          description: >-
                            If the database requires multiple admins for
                            deletion
                        ready:
                          type: boolean
                          description: If the database is ready to be used
                        at_backup_restore_branches_limit:
                          type: boolean
                          description: >-
                            If the database has reached its backup restored
                            branch limit
                        at_development_branch_usage_limit:
                          type: boolean
                          description: >-
                            If the database has reached its development branch
                            limit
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
                              items:
                                type: string
                              type: array
                              description: Public IP addresses for the region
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
                              description: >-
                                Whether the region supports MySQL/Vitess
                                databases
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
                              type: boolean
                              description: >-
                                Whether new databases can be created in the
                                region
                              nullable: true
                            availability_zones:
                              type: array
                              items:
                                type: object
                                properties:
                                  name:
                                    type: string
                                    description: >-
                                      Provider availability zone name in the
                                      account where the database is deployed
                                      (e.g. us-east-1a)
                                  id:
                                    type: string
                                    description: >-
                                      Provider availability zone ID when
                                      available (e.g. AWS use1-az1).
                                    nullable: true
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
                              nullable: true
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
                        html_url:
                          type: string
                          description: >-
                            The URL to see this database's branches in the web
                            UI
                        name:
                          type: string
                          description: Name of the database
                        state:
                          type: string
                          enum:
                            - pending
                            - importing
                            - sleep_in_progress
                            - sleeping
                            - awakening
                            - import_ready
                            - ready
                          description: State of the database
                        sharded:
                          type: boolean
                          description: If the database is sharded
                        default_branch_shard_count:
                          type: integer
                          description: Number of shards in the default branch
                        default_branch_read_only_regions_count:
                          type: integer
                          description: Number of read only regions in the default branch
                        default_branch_table_count:
                          type: integer
                          description: Number of tables in the default branch schema
                        default_branch:
                          type: string
                          description: The default branch for the database
                        require_approval_for_deploy:
                          type: boolean
                          description: >-
                            Whether an approval is required to deploy schema
                            changes to this database
                        deletion_protected:
                          type: boolean
                          description: >-
                            Whether deletion protection is enabled for the
                            database
                        resizing:
                          type: boolean
                          description: True if a branch is currently resizing
                        resize_queued:
                          type: boolean
                          description: True if a branch has a queued resize request
                        config_changing:
                          type: boolean
                          description: True if a config change is in progress
                        config_change_queued:
                          type: boolean
                          description: >-
                            True if a config change is queued for maintenance
                            window
                        allow_data_branching:
                          type: boolean
                          description: >-
                            Whether seeding branches with data is enabled for
                            all branches
                        foreign_keys_enabled:
                          type: boolean
                          description: Whether foreign key constraints are enabled
                        automatic_migrations:
                          type: boolean
                          description: >-
                            Whether to automatically manage Rails migrations
                            during deploy requests.
                          nullable: true
                        restrict_branch_region:
                          type: boolean
                          description: Whether to restrict branch creation to one region
                        prefer_instant:
                          type: boolean
                          description: >-
                            Whether deploy requests default to instant deploy
                            when it is available
                        insights_raw_queries:
                          type: boolean
                          description: Whether raw SQL queries are collected
                        plan:
                          type: string
                          description: The database plan
                        insights_enabled:
                          type: boolean
                          description: True if query insights is enabled for the database
                        production_branch_web_console:
                          type: boolean
                          description: >-
                            Whether web console is enabled for production
                            branches
                        migration_table_name:
                          type: string
                          description: Table name to use for copying schema migration data.
                          nullable: true
                        migration_framework:
                          type: string
                          description: Framework used for applying migrations.
                          nullable: true
                        created_at:
                          type: string
                          description: When the database was created
                        updated_at:
                          type: string
                          description: When the database was last updated
                        schema_last_updated_at:
                          type: string
                          description: When the default branch schema was last changed.
                          nullable: true
                        kind:
                          type: string
                          enum:
                            - mysql
                            - postgresql
                            - neki
                          description: The kind of database
                        encryption_key_id:
                          type: string
                          description: >-
                            Beta: the ARN of the multi-region KMS key that
                            encrypts the database's backups and EBS volumes (on
                            Metal, backups only)
                          x-experimental: true
                          nullable: true
                      required:
                        - id
                        - url
                        - branches_url
                        - branches_count
                        - open_schema_recommendations_count
                        - development_branches_count
                        - development_branches_limit
                        - production_branches_count
                        - multiple_admins_required_for_deletion
                        - ready
                        - at_backup_restore_branches_limit
                        - at_development_branch_usage_limit
                        - region
                        - html_url
                        - name
                        - state
                        - sharded
                        - default_branch_shard_count
                        - default_branch_read_only_regions_count
                        - default_branch_table_count
                        - default_branch
                        - require_approval_for_deploy
                        - deletion_protected
                        - resizing
                        - resize_queued
                        - config_changing
                        - config_change_queued
                        - allow_data_branching
                        - foreign_keys_enabled
                        - restrict_branch_region
                        - prefer_instant
                        - insights_raw_queries
                        - plan
                        - insights_enabled
                        - production_branch_web_console
                        - created_at
                        - updated_at
                        - schema_last_updated_at
                        - kind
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
components:
  securitySchemes:
    oauth2:
      type: oauth2
      flows:
        authorizationCode:
          authorizationUrl: https://app.planetscale.com/oauth/authorize
          tokenUrl: https://auth.planetscale.com/oauth/token
          scopes:
            email: Read user email
            openid: OpenID Connect scope
            profile: Read user profile
            read_databases: Read organization databases
            read_user: Read user
            read_organization: Read organization
            write_databases: Write organization databases
            write_user: Write user
            write_organization: Write organization
            branch:delete_backups: Delete backups
            branch:delete_branch: Delete a database branch
            branch:manage_passwords: Read, write, and delete branch passwords
            branch:manage_read_only_passwords: Read, write, and delete read only branch passwords
            branch:manage_topology: Manage shard primaries and tablet serving for this branch
            branch:read_backups: Read backups
            branch:read_branch: Read a database branch
            branch:restore_backups: Restore this branch's backups to new branches
            branch:write_backups: Create and update backups
            branch:write_branch: Write a database branch
            database:approve_deploy_requests: Approve deploy requests in a database
            database:delete_backups: Delete backups
            database:delete_branches: Delete database branches
            database:delete_database: Delete a database
            database:delete_members: Delete members
            database:delete_production_branch_backups: Delete production backups
            database:delete_production_branches: Delete a production database branch
            database:demote_branches: Demote production database branches
            database:deploy_deploy_requests: Deploy deploy requests in a database
            database:manage_branch_topologies: >-
              Manage shard primaries and tablet serving for development branches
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
            database:read_live_connections: Read live connections
            database:read_members: Read members
            database:read_production_live_connections: Read live connections on production branches
            database:read_workflows: Read database workflows
            database:restore_backups: Restore backups to new branches
            database:restore_production_branch_backups: Restore production branch backups to new branches
            database:write_backups: Create and update backups
            database:write_branches: Write database branches
            database:write_comments: Create deploy request comments in a database
            database:write_database: Write database
            database:write_deploy_requests: Create and update deploy requests in a database
            database:write_insights_agent: Start Insights Agent runs and change their schedules
            database:write_members: Write members
            database:write_workflows: Create and manage database workflows
            organization:approve_deploy_requests: Approve deploy requests in an organization
            organization:create_databases: Create organization databases
            organization:delete_backups: Delete backups in an organization
            organization:delete_branches: Delete branches in an organization
            organization:delete_databases: Delete organization databases
            organization:delete_members: Delete members in an organization
            organization:delete_organization: Delete organization
            organization:delete_production_branch_backups: Delete production backups in an organization
            organization:delete_production_branches: Delete a production branch in an organization
            organization:deploy_deploy_requests: Deploy deploy requests in an organization
            organization:manage_branch_topologies: >-
              Manage shard primaries and tablet serving for development branches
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
            organization:read_backups: Read backups in an organization
            organization:read_branches: Read branches in an organization
            organization:read_comments: Read deploy request comments in an organization
            organization:read_databases: Read organization databases
            organization:read_deploy_requests: Read deploy requests in an organization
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
            organization:write_workflows: Create and manage workflows in an organization
            user:read_organizations: Read a user's organizations
            user:read_user: Read user
            user:write_user: Write user
    service_token:
      type: apiKey
      name: Authorization
      in: header
      description: >-
        A service token, sent as `Bearer <SERVICE_TOKEN>`. Older service tokens
        are sent as `<SERVICE_TOKEN_ID>:<SERVICE_TOKEN>` instead.

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
