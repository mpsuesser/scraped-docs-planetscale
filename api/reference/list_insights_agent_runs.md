---
url: https://planetscale.com/docs/api/reference/list_insights_agent_runs
title: "List_insights_agent_runs"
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

# List Insights Agent runs

> 




## OpenAPI

````yaml get /organizations/{organization}/databases/{database}/branches/{branch}/insights/agent/runs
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
  /organizations/{organization}/databases/{database}/branches/{branch}/insights/agent/runs:
    get:
      tags:
        - Insights Agent runs
      summary: List Insights Agent runs
      description: |+

      operationId: list_insights_agent_runs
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
        - name: branch
          description: 'Branch name from `list_branches`. Example: `main`.'
          in: path
          required: true
          schema:
            type: string
        - description: Only return runs for the slow query with this fingerprint
          name: fingerprint
          in: query
          schema:
            type: string
        - description: >-
            Only return runs for the slow query in this keyspace. Requires
            :fingerprint to also be set
          name: keyspace
          in: query
          schema:
            type: string
        - description: Only return runs for the schema recommendation with this number
          name: schema_recommendation
          in: query
          schema:
            type: integer
        - description: Only return runs in one of these states
          name: state
          in: query
          style: form
          explode: false
          schema:
            type: array
            items:
              type: string
              enum:
                - pending
                - submitting
                - running
                - completed
                - failed
                - cancelled
                - skipped
        - description: >-
            Only return completed runs with one of these outcomes. Runs that are
            not completed are not filtered by outcome
          name: outcome
          in: query
          style: form
          explode: false
          schema:
            type: array
            items:
              type: string
              enum:
                - changed
                - no_change
                - suggestions
        - description: >-
            Only return runs whose suggestions were all superseded by a newer
            run
          name: superseded
          in: query
          schema:
            type: boolean
        - description: >-
            Only return runs with an open pull request or an open or failed
            branch tuning suggestion
          name: actionable
          in: query
          schema:
            type: boolean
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
          description: Returns Insights Agent runs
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
                          description: The Insights agent run ID
                        number:
                          type: integer
                          description: The number of the Insights agent run
                        run_type:
                          type: string
                          enum:
                            - schema_recommendation
                            - slow_query
                            - branch_tuning
                            - anomaly
                          description: The work performed by the run
                        state:
                          type: string
                          enum:
                            - pending
                            - submitting
                            - running
                            - completed
                            - failed
                            - cancelled
                            - skipped
                          description: The run state
                        outcome:
                          type:
                            - string
                            - 'null'
                          enum:
                            - changed
                            - no_change
                            - suggestions
                            - null
                          description: >-
                            What a completed run produced: changed code, branch
                            tuning suggestions, or no change
                        superseded_by_run_number:
                          type:
                            - integer
                            - 'null'
                          description: >-
                            The number of the newer branch tuning run on the
                            same branch that superseded all of the run's
                            suggestions
                        suggestion_states:
                          type: array
                          description: >-
                            The states of the run's suggestions, each listed
                            once
                          items:
                            type: string
                            enum:
                              - open
                              - queued
                              - applying
                              - applied
                              - dismissed
                              - expired
                              - superseded
                              - failed
                              - skipped
                        title:
                          type:
                            - string
                            - 'null'
                          description: The agent result title
                        summary:
                          type:
                            - string
                            - 'null'
                          description: The summary of the run
                        html_summary:
                          type:
                            - string
                            - 'null'
                          description: The summary rendered as sanitized HTML
                        failure_message:
                          type:
                            - string
                            - 'null'
                          description: Why the run failed or was cancelled
                        deploy_request_error:
                          type:
                            - string
                            - 'null'
                          description: >-
                            Why no deploy request could be opened for the
                            migration in the run's pull request
                        html_url:
                          type: string
                          description: The PlanetScale app URL for the run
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
                          description: >-
                            The user or service token that started the run, or
                            the PlanetScale bot for scheduled runs
                        branch:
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
                          description: The branch the run belongs to
                        schedule:
                          type:
                            - object
                            - 'null'
                          properties:
                            id:
                              type: string
                              description: The schedule ID
                            run_type:
                              type: string
                              enum:
                                - schema_recommendation
                                - slow_query
                                - branch_tuning
                              description: The scheduled run type
                            enabled:
                              type: boolean
                              description: Whether the schedule is enabled
                            frequency_unit:
                              type: string
                              enum:
                                - day
                                - week
                                - month
                              description: The cadence unit
                            schedule_time:
                              type: string
                              description: The local time of day in HH:MM format
                            time_zone:
                              type: string
                              description: The IANA time zone
                            day_of_week:
                              type:
                                - integer
                                - 'null'
                              description: >-
                                The day of the week for weekly schedules, from 0
                                (Sunday) to 6 (Saturday)
                            day_of_month:
                              type:
                                - integer
                                - 'null'
                              description: >-
                                The day of the month for monthly schedules, from
                                1 to 31. Shorter months run on their last day.
                            next_run_at:
                              type:
                                - string
                                - 'null'
                              description: When the schedule will run next
                            paused_at:
                              type:
                                - string
                                - 'null'
                              description: >-
                                When the schedule was paused after repeated
                                publish failures. Enabling the schedule clears
                                it.
                            open_pull_request_limit_reached:
                              type: boolean
                              description: >-
                                Whether scheduled runs are skipped until some of
                                the database's open Insights Agent pull requests
                                are merged or closed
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
                              description: Who created the schedule
                          required:
                            - id
                            - run_type
                            - enabled
                            - frequency_unit
                            - schedule_time
                            - time_zone
                            - day_of_week
                            - day_of_month
                            - next_run_at
                            - paused_at
                            - open_pull_request_limit_reached
                            - actor
                          description: The schedule that started the run
                        repository:
                          type:
                            - object
                            - 'null'
                          additionalProperties: true
                          description: >-
                            The repository snapshot and analyzed commit, null
                            when the run has no repository
                        query_patterns:
                          type: array
                          description: The slow query patterns the run reviews
                          items:
                            type: object
                            properties:
                              fingerprint:
                                type: string
                                description: The fingerprint of the query pattern
                              keyspace:
                                type: string
                                description: The keyspace the query pattern runs against
                              normalized_sql:
                                type:
                                  - string
                                  - 'null'
                                description: >-
                                  The query pattern's normalized SQL, once it
                                  has been read from Insights
                              normalized_sql_highlighted:
                                type:
                                  - string
                                  - 'null'
                                description: >-
                                  The query pattern's normalized SQL rendered as
                                  syntax-highlighted HTML
                              html_url:
                                type: string
                                description: >-
                                  The PlanetScale app URL for the query
                                  pattern's insights
                              url:
                                type: string
                                description: >-
                                  The PlanetScale API URL for the query
                                  pattern's insights
                            required:
                              - fingerprint
                              - keyspace
                              - normalized_sql
                              - normalized_sql_highlighted
                              - html_url
                              - url
                        schema_recommendations:
                          type: array
                          description: The schema recommendations the run implements
                          items:
                            type: object
                            properties:
                              id:
                                type: string
                                description: The ID of the schema recommendation
                              number:
                                type: integer
                                description: The number of the schema recommendation
                              title:
                                type: string
                                description: The title of the schema recommendation
                              state:
                                type: string
                                enum:
                                  - open
                                  - applied
                                  - dismissed
                                  - stale
                                description: The state of the schema recommendation
                              html_url:
                                type: string
                                description: >-
                                  The PlanetScale app URL for the schema
                                  recommendation
                            required:
                              - id
                              - number
                              - title
                              - state
                              - html_url
                        pull_request:
                          type:
                            - object
                            - 'null'
                          properties:
                            number:
                              type: integer
                              description: The pull request number
                            url:
                              type: string
                              description: The pull request URL
                            state:
                              type: string
                              enum:
                                - open
                                - merged
                                - closed
                                - inaccessible
                              description: The pull request state
                            merged_at:
                              type:
                                - string
                                - 'null'
                              description: When the pull request was merged
                            closed_at:
                              type:
                                - string
                                - 'null'
                              description: When the pull request was closed
                            deploy_request:
                              type:
                                - object
                                - 'null'
                              properties:
                                id:
                                  type: string
                                  description: The ID of the deploy request
                                number:
                                  type: integer
                                  description: The number of the deploy request
                                html_url:
                                  type: string
                                  description: >-
                                    The PlanetScale app address for the deploy
                                    request
                              required:
                                - id
                                - number
                                - html_url
                              description: >-
                                The deploy request opened for the pull request's
                                migration
                          required:
                            - number
                            - url
                            - state
                            - merged_at
                            - closed_at
                            - deploy_request
                          description: The pull request the run opened
                        suggestions:
                          type: array
                          description: >-
                            The configuration changes a branch tuning run
                            suggests
                          items:
                            type: object
                            properties:
                              id:
                                type: string
                                description: The ID of the suggestion
                              kind:
                                type: string
                                enum:
                                  - cluster_size
                                  - replicas
                                  - parameter
                                description: What the suggestion changes
                              target:
                                type: object
                                properties:
                                  type:
                                    type: string
                                    enum:
                                      - cluster
                                      - keyspace
                                      - shard
                                      - vtgate
                                    description: The kind of target
                                  name:
                                    type:
                                      - string
                                      - 'null'
                                    description: >-
                                      The keyspace name, for keyspace and shard
                                      targets
                                  shard:
                                    type:
                                      - string
                                      - 'null'
                                    description: The shard name, for shard targets
                                required:
                                  - type
                                  - name
                                  - shard
                                description: >-
                                  The cluster, keyspace, shard, or VTGates the
                                  suggestion changes
                              parameter:
                                type:
                                  - object
                                  - 'null'
                                properties:
                                  namespace:
                                    type: string
                                    description: The parameter namespace
                                  name:
                                    type: string
                                    description: The parameter name
                                required:
                                  - namespace
                                  - name
                                description: >-
                                  The parameter's namespace and name, for
                                  parameter suggestions
                              current_value:
                                type:
                                  - string
                                  - 'null'
                                description: The value when the suggestion was last checked
                              proposed_value:
                                type: string
                                description: >-
                                  The suggested value. A cluster size name, a
                                  replica count, or a parameter value.
                              current_cluster:
                                type:
                                  - object
                                  - 'null'
                                properties:
                                  display_name:
                                    type: string
                                    description: The cluster size's display name
                                  sort_order:
                                    type: integer
                                    description: >-
                                      Where the cluster size sorts among sizes,
                                      smallest first
                                  metal:
                                    type: boolean
                                    description: >-
                                      Whether the cluster size uses PlanetScale
                                      Metal storage
                                required:
                                  - display_name
                                  - sort_order
                                  - metal
                                description: >-
                                  The current cluster size, for cluster size
                                  suggestions
                              proposed_cluster:
                                type:
                                  - object
                                  - 'null'
                                properties:
                                  display_name:
                                    type: string
                                    description: The cluster size's display name
                                  sort_order:
                                    type: integer
                                    description: >-
                                      Where the cluster size sorts among sizes,
                                      smallest first
                                  metal:
                                    type: boolean
                                    description: >-
                                      Whether the cluster size uses PlanetScale
                                      Metal storage
                                required:
                                  - display_name
                                  - sort_order
                                  - metal
                                description: >-
                                  The suggested cluster size, for cluster size
                                  suggestions
                              rationale:
                                type: string
                                description: Why the agent suggests the change
                              html_rationale:
                                type: string
                                description: The rationale rendered as sanitized HTML
                              evidence:
                                type: array
                                description: The measurements behind the suggestion
                                items:
                                  type: object
                                  properties:
                                    metric:
                                      type: string
                                      description: The measured metric
                                    statistic:
                                      type: string
                                      enum:
                                        - avg
                                        - p50
                                        - p95
                                        - max
                                        - count
                                        - total
                                      description: How the metric was aggregated
                                    value:
                                      type: number
                                      description: The measured value
                                    unit:
                                      type: string
                                      description: The value's unit
                                  required:
                                    - metric
                                    - statistic
                                    - value
                                    - unit
                              risk:
                                type: string
                                enum:
                                  - low
                                  - medium
                                  - high
                                description: The agent's estimate of the change's risk
                              restart_required:
                                type: boolean
                                description: >-
                                  Whether applying the suggestion restarts the
                                  database or fails it over, interrupting open
                                  connections
                              monthly_cost_delta_cents:
                                type:
                                  - integer
                                  - 'null'
                                description: The estimated change in monthly cost, in cents
                              state:
                                type: string
                                enum:
                                  - open
                                  - queued
                                  - applying
                                  - applied
                                  - dismissed
                                  - expired
                                  - superseded
                                  - failed
                                  - skipped
                                description: The suggestion state
                              expires_at:
                                type: string
                                description: When the suggestion can no longer be accepted
                              error:
                                type:
                                  - string
                                  - 'null'
                                description: >-
                                  Why the suggestion was skipped or could not be
                                  applied
                              superseded_by_run_number:
                                type:
                                  - integer
                                  - 'null'
                                description: >-
                                  The number of the newer branch tuning run on
                                  the same branch that superseded the suggestion
                              created_at:
                                type: string
                                description: When the suggestion was created
                              updated_at:
                                type: string
                                description: When the suggestion was last updated
                            required:
                              - id
                              - kind
                              - target
                              - parameter
                              - current_value
                              - proposed_value
                              - current_cluster
                              - proposed_cluster
                              - rationale
                              - html_rationale
                              - evidence
                              - risk
                              - restart_required
                              - monthly_cost_delta_cents
                              - state
                              - expires_at
                              - error
                              - superseded_by_run_number
                              - created_at
                              - updated_at
                        cost:
                          type:
                            - string
                            - 'null'
                          description: The run cost
                        agent_model:
                          type: string
                          description: The model the agent used
                        attempt:
                          type:
                            - integer
                            - 'null'
                          description: >-
                            The run's latest attempt, starting at 1, once it has
                            reported a stage
                        stages:
                          type:
                            - array
                            - 'null'
                          description: >-
                            The stages of the run's latest attempt, in the order
                            they started
                          items:
                            type: object
                            properties:
                              name:
                                type: string
                                enum:
                                  - sandbox
                                  - evidence
                                  - clone
                                  - agent
                                  - check
                                  - publish
                                  - deploy_request
                                description: The stage of the run
                              status:
                                type: string
                                enum:
                                  - running
                                  - succeeded
                                  - failed
                                description: The stage status
                              message:
                                type:
                                  - string
                                  - 'null'
                                description: >-
                                  Why the stage ended the way it did, such as
                                  why a deploy request couldn't be opened
                              started_at:
                                type: string
                                description: When the stage started
                              finished_at:
                                type:
                                  - string
                                  - 'null'
                                description: When the stage finished
                            required:
                              - name
                              - status
                              - message
                              - started_at
                              - finished_at
                        feedback_requested:
                          type:
                            - boolean
                            - 'null'
                          description: Whether the caller can rate the run
                        feedback:
                          type:
                            - object
                            - 'null'
                          properties:
                            rating:
                              type: string
                              enum:
                                - useful
                                - not_useful
                              description: Whether the run was useful
                            reason:
                              type:
                                - string
                                - 'null'
                              enum:
                                - wrong_diagnosis
                                - fix_wont_work
                                - too_risky
                                - already_known
                                - doesnt_fit
                                - other
                                - null
                              description: Why the run was not useful
                            note:
                              type:
                                - string
                                - 'null'
                              description: The user's note about the run
                            created_at:
                              type: string
                              description: When the feedback was first given
                            updated_at:
                              type: string
                              description: When the feedback was last changed
                          required:
                            - rating
                            - reason
                            - note
                            - created_at
                            - updated_at
                          description: The caller's feedback on the run
                        submitted_at:
                          type:
                            - string
                            - 'null'
                          description: When the run was sent to the agent
                        started_at:
                          type:
                            - string
                            - 'null'
                          description: When execution started
                        finished_at:
                          type:
                            - string
                            - 'null'
                          description: When execution finished
                        created_at:
                          type: string
                          description: When the run was created
                        updated_at:
                          type: string
                          description: When the run was last updated
                      required:
                        - id
                        - number
                        - run_type
                        - state
                        - outcome
                        - superseded_by_run_number
                        - suggestion_states
                        - title
                        - summary
                        - html_summary
                        - failure_message
                        - deploy_request_error
                        - html_url
                        - actor
                        - branch
                        - schedule
                        - repository
                        - query_patterns
                        - schema_recommendations
                        - pull_request
                        - suggestions
                        - cost
                        - agent_model
                        - submitted_at
                        - started_at
                        - finished_at
                        - created_at
                        - updated_at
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
            - database:read_database
        - oauth2:
            - database:read_insights
        - oauth2:
            - organization:read_databases
        - oauth2:
            - organization:read_insights
        - service_token:
            - read_insights_agent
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
