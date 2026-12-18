---
url: https://planetscale.com/docs/api/reference/list_deploy_requests
title: "List_deploy_requests"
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

# List deploy requests

> List deploy requests for a database


This page covers Vitess.


## OpenAPI

````yaml get /organizations/{organization}/databases/{database}/deploy-requests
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
  /organizations/{organization}/databases/{database}/deploy-requests:
    get:
      tags:
        - Deploy requests
      summary: List deploy requests
      description: |
        List deploy requests for a database
      operationId: list_deploy_requests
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
        - description: Filter by state of the deploy request
          name: state
          in: query
          schema:
            type: string
            enum:
              - open
              - closed
              - deployed
        - description: Filter by the name of the branch the deploy request is created from
          name: branch
          in: query
          schema:
            type: string
        - description: >-
            Filter by the name of the branch the deploy request will be merged
            into
          name: into_branch
          in: query
          schema:
            type: string
        - description: >-
            Filter deploy requests by the date they were deployed. (e.g.
            2023-01-01T00:00:00Z..2023-01-31T23:59:59Z)
          name: deployed_at
          in: query
          schema:
            type: string
        - description: >-
            Filter deploy requests by the date they were running. (e.g.
            2023-01-01T00:00:00Z..2023-01-31T23:59:59Z)
          name: running_at
          in: query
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
          description: Returns a list of deploy requests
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
                          description: The ID of the deploy request
                        number:
                          type: integer
                          description: The number of the deploy request
                        actor:
                          type: object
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
                          description: The actor who created the deploy request
                        closed_by:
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
                          description: >-
                            The actor who closed the deploy request. Excluded
                            from the slim view.
                        branch:
                          type: string
                          description: >-
                            The name of the branch the deploy request was
                            created from
                        branch_id:
                          type: string
                          description: >-
                            The ID of the branch the deploy request was created
                            from
                        branch_deleted:
                          type: boolean
                          description: Whether or not the deploy request branch was deleted
                        branch_deleted_by:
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
                          description: >-
                            The actor who deleted the deploy request branch.
                            Excluded from the slim view.
                        branch_deleted_at:
                          type:
                            - string
                            - 'null'
                          description: When the deploy request branch was deleted
                        into_branch:
                          type: string
                          description: >-
                            The name of the branch the deploy request will be
                            merged into
                        into_branch_sharded:
                          type: boolean
                          description: >-
                            Whether or not the branch the deploy request will be
                            merged into is sharded
                        into_branch_shard_count:
                          type: integer
                          description: >-
                            The number of shards the branch the deploy request
                            will be merged into has
                        into_branch_keyspace_count:
                          type: integer
                          description: >-
                            The number of keyspaces the branch the deploy
                            request will be merged into has
                        approved:
                          type: boolean
                          description: Whether or not the deploy request is approved
                        state:
                          type: string
                          enum:
                            - open
                            - closed
                          description: Whether the deploy request is open or closed
                        deployment_state:
                          type: string
                          enum:
                            - pending
                            - ready
                            - no_changes
                            - queued
                            - submitting
                            - in_progress
                            - pending_cutover
                            - in_progress_vschema
                            - in_progress_cancel
                            - in_progress_cutover
                            - complete
                            - complete_cancel
                            - complete_error
                            - complete_pending_revert
                            - in_progress_revert
                            - in_progress_revert_vschema
                            - complete_revert
                            - complete_revert_error
                            - cancelled
                            - error
                          description: The deployment state of the deploy request
                        deployment:
                          type: object
                          properties:
                            id:
                              type: string
                              description: The ID of the deployment
                            auto_cutover:
                              type: boolean
                              description: >-
                                Whether or not to automatically cutover once
                                deployment is finished
                            auto_delete_branch:
                              type: boolean
                              description: >-
                                Whether or not to automatically delete the head
                                branch once deployment is finished
                            aggressive_cutover:
                              type: boolean
                              description: >-
                                Whether this deploy request opted in to
                                aggressive cutover. When enabled, Vitess kills
                                blocking queries and transactions on the first
                                cutover attempt. A false value does not disable
                                a database-wide aggressive cutover setting.
                            created_at:
                              type: string
                              description: When the deployment was created
                            cutover_at:
                              type:
                                - string
                                - 'null'
                              description: >-
                                When the cutover for the deployment was
                                initiated
                            cutover_expiring:
                              type: boolean
                              description: >-
                                Whether or not the deployment cutover will
                                expire soon
                            deploy_check_errors:
                              type:
                                - string
                                - 'null'
                              description: Deploy check errors for the deployment.
                            finished_at:
                              type:
                                - string
                                - 'null'
                              description: When the deployment was finished
                            force_cutover_requested_at:
                              type:
                                - string
                                - 'null'
                              description: >-
                                When force cutover was triggered for the
                                deployment
                            retry_requested:
                              type: boolean
                              description: >-
                                Whether a retry of failed operations was
                                requested within the retry window
                            retry_requested_at:
                              type:
                                - string
                                - 'null'
                              description: >-
                                When a retry of failed operations was last
                                requested
                            queued_at:
                              type:
                                - string
                                - 'null'
                              description: When the deployment was queued
                            ready_to_cutover_at:
                              type:
                                - string
                                - 'null'
                              description: When the deployment was ready for cutover
                            started_at:
                              type:
                                - string
                                - 'null'
                              description: When the deployment was started
                            state:
                              type: string
                              enum:
                                - pending
                                - ready
                                - no_changes
                                - queued
                                - submitting
                                - in_progress
                                - pending_cutover
                                - in_progress_vschema
                                - in_progress_cancel
                                - in_progress_cutover
                                - complete
                                - complete_cancel
                                - complete_error
                                - complete_pending_revert
                                - in_progress_revert
                                - in_progress_revert_vschema
                                - complete_revert
                                - complete_revert_error
                                - cancelled
                                - error
                              description: The state the deployment is in
                            submitted_at:
                              type:
                                - string
                                - 'null'
                              description: When the deployment was submitted
                            updated_at:
                              type: string
                              description: When the deployment was last updated
                            into_branch:
                              type: string
                              description: >-
                                The name of the base branch the deployment will
                                be merged into
                            deploy_request_number:
                              type: integer
                              description: >-
                                The number of the deploy request associated with
                                this deployment
                            deployable:
                              type: boolean
                              description: Whether the deployment is deployable
                            preceding_deployments:
                              type: array
                              description: The deployments ahead of this one in the queue
                              items:
                                type: object
                                additionalProperties: true
                            deploy_operations:
                              type: array
                              description: >-
                                The schema operations the deployment will
                                perform
                              items:
                                type: object
                                properties:
                                  id:
                                    type: string
                                    description: The ID for the deploy operation
                                  state:
                                    type: string
                                    enum:
                                      - pending
                                      - queued
                                      - in_progress
                                      - complete
                                      - cancelled
                                      - error
                                    description: The state of the deploy operation
                                  keyspace_name:
                                    type: string
                                    description: >-
                                      The keyspace modified by the deploy
                                      operation
                                  table_name:
                                    type: string
                                    description: >-
                                      The name of the table modifed by the
                                      deploy operation
                                  operation_name:
                                    type: string
                                    description: The operation name of the deploy operation
                                  eta_seconds:
                                    type:
                                      - number
                                      - 'null'
                                    description: >-
                                      The estimated seconds until completion for
                                      the deploy operation
                                  progress_percentage:
                                    type:
                                      - number
                                      - 'null'
                                    description: >-
                                      The percent completion for the deploy
                                      operation
                                  deploy_error_docs_url:
                                    type:
                                      - string
                                      - 'null'
                                    description: >-
                                      A link to documentation explaining the
                                      deploy error, if present
                                  ddl_statement:
                                    type: string
                                    description: The DDL statement for the deploy operation
                                  syntax_highlighted_ddl:
                                    type: string
                                    description: >-
                                      A syntax-highlighted DDL statement for the
                                      deploy operation
                                  created_at:
                                    type: string
                                    description: When the deploy operation was created
                                  updated_at:
                                    type: string
                                    description: When the deploy operation was last updated
                                  throttled_at:
                                    type:
                                      - string
                                      - 'null'
                                    description: >-
                                      When the deploy operation was last
                                      throttled
                                  can_drop_data:
                                    type: boolean
                                    description: >-
                                      Whether or not the deploy operation is
                                      capable of dropping data
                                  table_locked:
                                    type: boolean
                                    description: >-
                                      Whether or not the table modified by the
                                      deploy operation is currently locked
                                  table_recently_used:
                                    type: boolean
                                    description: >-
                                      Whether or not the table modified by the
                                      deploy operation was recently used
                                  table_recently_used_at:
                                    type:
                                      - string
                                      - 'null'
                                    description: >-
                                      When the table modified by the deploy
                                      operation was last used
                                  removed_foreign_key_names:
                                    type:
                                      - array
                                      - 'null'
                                    items:
                                      type: string
                                    description: >-
                                      Names of foreign keys removed by this
                                      operation
                                  deploy_errors:
                                    type:
                                      - string
                                      - 'null'
                                    description: Deploy errors for the deploy operation
                                  lock_failure_phase:
                                    type:
                                      - string
                                      - 'null'
                                    enum:
                                      - copy_start
                                      - cut_over
                                      - foreign_key_shadow
                                      - null
                                    description: >-
                                      The phase that failed waiting on a table
                                      lock: copy_start, cut_over or
                                      foreign_key_shadow. Null when the failure
                                      was not a lock wait timeout
                                  locked_table:
                                    type:
                                      - string
                                      - 'null'
                                    description: >-
                                      The table the failed lock wait was for.
                                      Null when the failure was not a lock wait
                                      timeout
                                required:
                                  - id
                                  - state
                                  - keyspace_name
                                  - table_name
                                  - operation_name
                                  - eta_seconds
                                  - progress_percentage
                                  - deploy_error_docs_url
                                  - ddl_statement
                                  - syntax_highlighted_ddl
                                  - created_at
                                  - updated_at
                                  - throttled_at
                                  - can_drop_data
                                  - table_locked
                                  - table_recently_used
                                  - table_recently_used_at
                                  - removed_foreign_key_names
                                  - deploy_errors
                                  - lock_failure_phase
                                  - locked_table
                            deploy_operation_summaries:
                              type: array
                              description: >-
                                The summary of schema operations the deployment
                                will perform
                              items:
                                type: object
                                properties:
                                  id:
                                    type: string
                                    description: The ID for the deploy operation summary
                                  created_at:
                                    type: string
                                    description: >-
                                      When the deploy operation summary was
                                      created
                                  deploy_errors:
                                    type: array
                                    description: >-
                                      Deploy errors for the deploy operation
                                      summary
                                    items:
                                      type: object
                                      properties:
                                        shard:
                                          type: string
                                          description: The shard the deploy error occurred on
                                        message:
                                          type: string
                                          description: The deploy error message
                                        docs_url:
                                          type:
                                            - string
                                            - 'null'
                                          description: >-
                                            A link to documentation explaining the
                                            deploy error, if present
                                        lock_failure_phase:
                                          type:
                                            - string
                                            - 'null'
                                          enum:
                                            - copy_start
                                            - cut_over
                                            - foreign_key_shadow
                                            - null
                                          description: >-
                                            The phase that failed waiting on a table
                                            lock: copy_start, cut_over or
                                            foreign_key_shadow. Null when the
                                            failure was not a lock wait timeout
                                        locked_table:
                                          type:
                                            - string
                                            - 'null'
                                          description: >-
                                            The table the failed lock wait was for.
                                            Null when the failure was not a lock
                                            wait timeout
                                      required:
                                        - shard
                                        - message
                                        - docs_url
                                        - lock_failure_phase
                                        - locked_table
                                  ddl_statement:
                                    type: string
                                    description: >-
                                      The DDL statement for the deploy operation
                                      summary
                                  eta_seconds:
                                    type:
                                      - integer
                                      - 'null'
                                    description: >-
                                      The estimated seconds until completion for
                                      the deploy operation summary
                                  keyspace_name:
                                    type: string
                                    description: >-
                                      The keyspace modified by the deploy
                                      operation summary
                                  operation_name:
                                    type: string
                                    description: >-
                                      The operation name of the deploy operation
                                      summary
                                  progress_percentage:
                                    type: number
                                    description: >-
                                      The percent completion for the deploy
                                      operation summary
                                  state:
                                    type: string
                                    enum:
                                      - pending
                                      - in_progress
                                      - complete
                                      - cancelled
                                      - error
                                    description: The state of the deploy operation summary
                                  syntax_highlighted_ddl:
                                    type: string
                                    description: >-
                                      A syntax-highlighted DDL statement for the
                                      deploy operation summary
                                  table_name:
                                    type: string
                                    description: >-
                                      The name of the table modifed by the
                                      deploy operation summary
                                  table_recently_used_at:
                                    type:
                                      - string
                                      - 'null'
                                    description: >-
                                      When the table modified by the deploy
                                      operation summary was last used
                                  throttled_at:
                                    type:
                                      - string
                                      - 'null'
                                    description: >-
                                      When the deploy operation summary was last
                                      throttled
                                  removed_foreign_key_names:
                                    type: array
                                    description: >-
                                      Names of foreign keys removed by this
                                      operation summary
                                    items:
                                      type: string
                                  shard_count:
                                    type: integer
                                    description: >-
                                      The number of shards in the keyspace
                                      modified by the deploy operation summary
                                  shard_names:
                                    type: array
                                    description: >-
                                      Names of shards in the keyspace modified
                                      by the deploy operation summary
                                    items:
                                      type: string
                                  can_drop_data:
                                    type: boolean
                                    description: >-
                                      Whether or not the deploy operation
                                      summary is capable of dropping data
                                  table_recently_used:
                                    type: boolean
                                    description: >-
                                      Whether or not the table modified by the
                                      deploy operation summary was recently used
                                  sharded:
                                    type: boolean
                                    description: >-
                                      Whether or not the keyspace modified by
                                      the deploy operation summary is sharded
                                  operations:
                                    type: array
                                    description: >-
                                      The individual deploy operations that make
                                      up this summary
                                    items:
                                      type: object
                                      properties:
                                        id:
                                          type: string
                                          description: The ID for the deploy operation
                                        shard:
                                          type: string
                                          description: >-
                                            The shard the deploy operation is being
                                            performed on
                                        state:
                                          type: string
                                          enum:
                                            - pending
                                            - queued
                                            - in_progress
                                            - complete
                                            - cancelled
                                            - error
                                          description: The state of the deploy operation
                                        progress_percentage:
                                          type:
                                            - number
                                            - 'null'
                                          description: >-
                                            The percent completion for the deploy
                                            operation
                                        eta_seconds:
                                          type:
                                            - integer
                                            - 'null'
                                          description: >-
                                            The estimated seconds until completion
                                            for the deploy operation
                                      required:
                                        - id
                                        - shard
                                        - state
                                        - progress_percentage
                                        - eta_seconds
                                required:
                                  - id
                                  - created_at
                                  - deploy_errors
                                  - ddl_statement
                                  - eta_seconds
                                  - keyspace_name
                                  - operation_name
                                  - progress_percentage
                                  - state
                                  - syntax_highlighted_ddl
                                  - table_name
                                  - table_recently_used_at
                                  - throttled_at
                                  - removed_foreign_key_names
                                  - shard_count
                                  - shard_names
                                  - can_drop_data
                                  - table_recently_used
                                  - sharded
                                  - operations
                            lint_errors:
                              type: array
                              description: >-
                                Schema lint errors preventing the deployment
                                from completing
                              items:
                                type: object
                                additionalProperties: true
                            sequential_diff_dependencies:
                              type: array
                              description: The schema dependencies that must be satisfied
                              items:
                                type: object
                                additionalProperties: true
                            lookup_vindex_operations:
                              type: array
                              description: Lookup Vitess index operations
                              items:
                                type: object
                                additionalProperties: true
                            throttler_configurations:
                              type:
                                - object
                                - 'null'
                              additionalProperties: true
                              description: Deployment throttling configurations.
                            deployment_revert_request:
                              type:
                                - object
                                - 'null'
                              additionalProperties: true
                              description: >-
                                The request to revert the schema operations in
                                this deployment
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
                              description: The actor that initiated the deployment.
                            cutover_actor:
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
                              description: >-
                                The actor that initiated the cutover for the
                                deployment.
                            cancelled_actor:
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
                              description: The actor that cancelled the deployment.
                            schema_last_updated_at:
                              type:
                                - string
                                - 'null'
                              description: >-
                                When the schema was last updated for the
                                deployment
                            table_locked:
                              type: boolean
                              description: Whether or not the deployment has a table locked
                            locked_table_name:
                              type:
                                - string
                                - 'null'
                              description: >-
                                The name of the table that is locked by the
                                deployment.
                            instant_ddl:
                              type: boolean
                              description: >-
                                Whether or not the deployment is an instant DDL
                                deployment
                            instant_ddl_eligible:
                              type: boolean
                              description: >-
                                Whether or not the deployment is eligible for
                                instant DDL
                            queue_paused:
                              type: boolean
                              description: >-
                                Whether the deploy queue for the target branch
                                is currently paused
                            queue_pause_reason:
                              type:
                                - string
                                - 'null'
                              description: >-
                                A human-readable reason the deploy queue is
                                paused, if known
                          required:
                            - id
                            - auto_cutover
                            - auto_delete_branch
                            - aggressive_cutover
                            - created_at
                            - cutover_at
                            - cutover_expiring
                            - finished_at
                            - force_cutover_requested_at
                            - retry_requested
                            - retry_requested_at
                            - queued_at
                            - ready_to_cutover_at
                            - started_at
                            - state
                            - submitted_at
                            - updated_at
                            - into_branch
                            - deploy_request_number
                            - deployable
                            - preceding_deployments
                            - deploy_operations
                            - deploy_operation_summaries
                            - lint_errors
                            - sequential_diff_dependencies
                            - lookup_vindex_operations
                            - deployment_revert_request
                            - schema_last_updated_at
                            - table_locked
                            - instant_ddl
                            - instant_ddl_eligible
                            - queue_paused
                            - queue_pause_reason
                          description: The deployment for the deploy request
                        num_comments:
                          type: integer
                          description: The number of comments on the deploy request
                        html_url:
                          type: string
                          description: The PlanetScale app address for the deploy request
                        notes:
                          type: string
                          description: Notes on the deploy request
                        html_body:
                          type: string
                          description: The HTML body of the deploy request
                        created_at:
                          type: string
                          description: When the deploy request was created
                        updated_at:
                          type: string
                          description: When the deploy request was last updated
                        closed_at:
                          type:
                            - string
                            - 'null'
                          description: When the deploy request was closed
                        deployed_at:
                          type:
                            - string
                            - 'null'
                          description: When the deploy request was deployed
                      required:
                        - id
                        - number
                        - actor
                        - branch
                        - branch_id
                        - branch_deleted
                        - branch_deleted_at
                        - into_branch
                        - into_branch_sharded
                        - into_branch_shard_count
                        - into_branch_keyspace_count
                        - approved
                        - state
                        - deployment_state
                        - deployment
                        - num_comments
                        - html_url
                        - notes
                        - html_body
                        - created_at
                        - updated_at
                        - closed_at
                        - deployed_at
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
        - oauth2:
            - database:read_deploy_requests
        - oauth2:
            - organization:read_deploy_requests
        - service_token:
            - read_deploy_request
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
