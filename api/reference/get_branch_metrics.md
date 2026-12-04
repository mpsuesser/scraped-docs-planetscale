---
url: https://planetscale.com/docs/api/reference/get_branch_metrics
title: "Get_branch_metrics"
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

# Get time-series metrics

> Retrieve time-series metrics for a database branch.

```sh
curl --get \
  --header "Authorization: $PLANETSCALE_SERVICE_TOKEN" \
  --data-urlencode "metrics=queries" \
  --data-urlencode "period=15m" \
  "https://api.planetscale.com/v1/organizations/acme/databases/app-db/branches/main/metrics"
```

Each series contains its metric name, display label, identifying labels, and sampled `[Unix timestamp, value]` points:

```json
{
  "type": "MetricSeries",
  "start_date": "2026-09-09T17:00:00Z",
  "end_date": "2026-09-09T17:15:00Z",
  "interval": 60,
  "series": [
    {
      "type": "TimeSeries",
      "metric": "queries",
      "label": "Queries",
      "labels": { "tablet_type": "primary" },
      "points": [[1788973200, 42.0]]
    }
  ]
}
```

### Authorization
A service token or OAuth token must have at least one of the following access or scopes in order to use this API endpoint:

**Service Token Accesses**
 `read_branch`, `delete_branch`, `create_branch`, `connect_production_branch`, `connect_branch`

**OAuth Scopes**

 | Resource | Scopes |
| :------- | :---------- |
| Organization | `read_branches` |
| Database | `read_branches` |
| Branch | `read_branch` |

Available for Vitess and Postgres.


## OpenAPI

````yaml get /organizations/{organization}/databases/{database}/branches/{branch}/metrics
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
  /organizations/{organization}/databases/{database}/branches/{branch}/metrics:
    get:
      tags:
        - Metrics
      summary: Get time-series metrics
      description: >-
        Retrieve time-series metrics for a database branch.


        ```sh

        curl --get \
          --header "Authorization: $PLANETSCALE_SERVICE_TOKEN" \
          --data-urlencode "metrics=queries" \
          --data-urlencode "period=15m" \
          "https://api.planetscale.com/v1/organizations/acme/databases/app-db/branches/main/metrics"
        ```


        Each series contains its metric name, display label, identifying labels,
        and sampled `[Unix timestamp, value]` points:


        ```json

        {
          "type": "MetricSeries",
          "start_date": "2026-09-09T17:00:00Z",
          "end_date": "2026-09-09T17:15:00Z",
          "interval": 60,
          "series": [
            {
              "type": "TimeSeries",
              "metric": "queries",
              "label": "Queries",
              "labels": { "tablet_type": "primary" },
              "points": [[1788973200, 42.0]]
            }
          ]
        }

        ```


        ### Authorization

        A service token or OAuth token must have at least one of the following
        access or scopes in order to use this API endpoint:


        **Service Token Accesses**
         `read_branch`, `delete_branch`, `create_branch`, `connect_production_branch`, `connect_branch`

        **OAuth Scopes**

         | Resource | Scopes |
        | :------- | :---------- |

        | Organization | `read_branches` |

        | Database | `read_branches` |

        | Branch | `read_branch` |
      operationId: get_branch_metrics
      parameters:
        - name: organization
          in: path
          required: true
          description: 'Organization name slug from `list_organizations`. Example: `acme`.'
          schema:
            type: string
        - name: database
          in: path
          required: true
          description: 'Database name slug from `list_databases`. Example: `app-db`.'
          schema:
            type: string
        - name: branch
          in: path
          required: true
          description: 'Branch name from `list_branches`. Example: `main`.'
          schema:
            type: string
        - name: metrics
          in: query
          description: >-
            Metric names to retrieve. Pass as `metrics[]=name` (repeat for
            multiple), `metrics=name`, or a comma-separated list
            (`metrics=name,other`). Time range is `period` (for example `15m`)
            or ISO 8601 `from`/`to`.
          style: form
          explode: false
          schema:
            type: array
            items:
              type: string
              enum:
                - avg_parallel_workers
                - avg_shard_queries
                - block_cache_hit_ratio
                - blocks_dirtied
                - blocks_hit
                - blocks_read
                - blocks_written
                - connections
                - cpu_duration_millis
                - egress_bytes
                - egress_bytes_per_query
                - ingress_bytes
                - ingress_bytes_per_query
                - io_duration_millis
                - latency_max
                - latency_p50
                - latency_p95
                - latency_p99
                - latency_p999
                - max_egress_bytes
                - max_ingress_bytes
                - max_shard_queries
                - planetscale_dedicated_pgbouncer_cpu_usage
                - planetscale_dedicated_pgbouncer_current_connections
                - planetscale_dedicated_pgbouncer_memory_usage
                - planetscale_edge_bytes_received
                - planetscale_edge_bytes_received_rate
                - planetscale_edge_bytes_sent
                - planetscale_edge_bytes_sent_rate
                - planetscale_neki_router_pods_container_ooms
                - planetscale_neki_router_pods_container_restarts
                - planetscale_neki_router_pods_container_waiting_reason
                - planetscale_neki_router_pods_cpu_util_percentages
                - planetscale_neki_router_pods_mem_util_percentages
                - planetscale_neki_router_pods_status_phase
                - planetscale_neki_router_queries
                - planetscale_neki_router_query_errors
                - planetscale_neki_router_query_latency_avg
                - planetscale_neki_router_query_latency_avg_by_database
                - planetscale_neki_router_query_latency_p50
                - planetscale_neki_router_query_latency_p50_by_database
                - planetscale_neki_router_query_latency_p95
                - planetscale_neki_router_query_latency_p95_by_database
                - planetscale_neki_router_query_latency_p99
                - planetscale_neki_router_query_latency_p99_by_database
                - planetscale_neki_sidecar_pool_capacity
                - planetscale_neki_sidecar_pool_connections_active
                - planetscale_neki_sidecar_pool_connections_available
                - planetscale_neki_sidecar_pool_connections_in_use
                - planetscale_neki_sidecar_pool_connections_waiting
                - planetscale_neki_sidecar_pool_wait_time_avg
                - planetscale_neki_sidecar_pool_waits_rate
                - planetscale_pgbouncer_current_connections
                - planetscale_pgbouncer_pools_client
                - planetscale_pgbouncer_pools_server
                - planetscale_pods_container_ooms
                - planetscale_pods_container_restarts
                - planetscale_pods_container_waiting_reason
                - planetscale_pods_cpu_util_percentages
                - planetscale_pods_iops_total
                - planetscale_pods_mem_util_percentages
                - planetscale_primary_memory_active_cache_bytes
                - planetscale_primary_memory_inactive_cache_bytes
                - planetscale_primary_memory_mmap_bytes
                - planetscale_primary_memory_rss_bytes
                - planetscale_primary_pgbouncer_cpu_util_percentages
                - planetscale_primary_pgbouncer_mem_util_percentages
                - planetscale_primary_pods_cpu_util_percentages
                - planetscale_primary_pods_iops_total
                - planetscale_primary_pods_mem_util_percentages
                - planetscale_primary_pods_status_phase
                - planetscale_primary_postgres_connection_state
                - planetscale_primary_postgres_locks
                - planetscale_primary_storage_usage
                - planetscale_primary_storage_usage_bytes
                - planetscale_primary_volume_usage_percentages
                - planetscale_primary_xact_commit_rate
                - planetscale_replica_lag_seconds
                - planetscale_replica_memory_active_cache_bytes
                - planetscale_replica_memory_inactive_cache_bytes
                - planetscale_replica_memory_mmap_bytes
                - planetscale_replica_memory_rss_bytes
                - planetscale_replica_pgbouncer_cpu_util_percentages
                - planetscale_replica_pgbouncer_current_connections
                - planetscale_replica_pgbouncer_mem_util_percentages
                - planetscale_replica_pods_cpu_util_percentages
                - planetscale_replica_pods_iops_total
                - planetscale_replica_pods_mem_util_percentages
                - planetscale_replica_pods_status_phase
                - planetscale_replica_postgres_connection_state
                - planetscale_replica_postgres_locks
                - planetscale_replica_storage_usage_bytes
                - planetscale_replica_volume_usage_percentages
                - planetscale_replication_slot_max_wal_retained_bytes
                - planetscale_replication_slots_lost
                - planetscale_settings_max_slot_wal_keep_size_bytes
                - planetscale_storage_usage_bytes
                - planetscale_volume_usage_percentages
                - planetscale_wal_archiver_failed_rate
                - planetscale_wal_archiver_lag_bytes
                - planetscale_wal_archiver_last_age_succeeded
                - planetscale_wal_archiver_succeeded_rate
                - planetscale_wal_size_bytes
                - queries
                - query_errors
                - rows_affected_per_query
                - rows_read
                - rows_read_per_query
                - rows_read_per_returned
                - rows_returned
                - rows_returned_per_query
                - rows_written
                - storage_per_table
                - total_duration_millis
                - traffic_control_throttled
                - traffic_control_warnings
                - violations
                - vtgate_cpu_avg_by_az
                - vtgate_cpu_by_az
                - vtgate_latency_p50
                - vtgate_latency_p95
                - vtgate_memory_avg_by_az
                - vtgate_memory_by_az
                - vtgate_requests
        - name: period
          in: query
          description: Named time period to retrieve. Defaults to 12h.
          schema:
            type: string
            enum:
              - 15m
              - 1h
              - 3h
              - 6h
              - 12h
              - 1d
              - 2d
              - 7d
              - 8d
        - name: from
          in: query
          description: Start of a custom time range as an ISO 8601 timestamp
          schema:
            type: string
        - name: to
          in: query
          description: End of a custom time range as an ISO 8601 timestamp
          schema:
            type: string
        - name: steps
          in: query
          description: Number of data points to return
          schema:
            type: integer
        - name: tablet_type
          in: query
          description: Filter by tablet type
          schema:
            type: string
            enum:
              - primary
              - replica
              - rdonly
        - name: keyspace
          in: query
          description: Filter by keyspace
          schema:
            type: string
        - name: shard
          in: query
          description: Filter by shard
          schema:
            type: string
        - name: shard_config_profile
          in: query
          description: Filter by configuration profile name
          schema:
            type: string
        - name: router
          in: query
          description: Filter by router
          schema:
            type: string
        - name: role
          in: query
          description: Filter by Postgres role
          schema:
            type: string
        - name: container
          in: query
          description: Filter by container
          schema:
            type: string
        - name: pod
          in: query
          description: Filter by pod
          schema:
            type: string
        - name: pods
          in: query
          description: Filter by pods
          style: form
          explode: false
          schema:
            type: array
            items:
              type: string
        - name: query_ids
          in: query
          description: Filter by query pattern IDs
          style: form
          explode: false
          schema:
            type: array
            items:
              type: string
        - name: fingerprint
          in: query
          description: Filter by query fingerprint
          schema:
            type: string
        - name: budget_id
          in: query
          description: Filter by traffic budget ID
          schema:
            type: string
        - name: rule_id
          in: query
          description: Filter by traffic rule ID
          schema:
            type: string
        - name: q
          in: query
          description: Filter by search terms
          schema:
            type: string
      responses:
        '200':
          description: Returns time-series metrics
          headers: {}
          content:
            application/json:
              schema:
                type: object
                properties:
                  type:
                    type: string
                    description: The metrics response type
                  start_date:
                    type: string
                    description: The start of the time range for the metric series
                  end_date:
                    type: string
                    description: The end of the time range for the metric series
                  interval:
                    type: integer
                    description: The step interval in seconds between data points
                  series:
                    type: array
                    items:
                      type: object
                      properties:
                        type:
                          type: string
                          description: The time-series response type
                        metric:
                          type: string
                          description: The name of the metric
                        label:
                          type: string
                          description: A human-readable label for the time series
                        labels:
                          type: object
                          additionalProperties: true
                          description: >-
                            Key/value labels, also known as tags, identifying
                            the time series
                        points:
                          items:
                            type: array
                            items:
                              type: number
                          type: array
                          description: Sampled data points as [Unix timestamp, value] pairs
                      required:
                        - type
                        - metric
                        - label
                        - labels
                        - points
                required:
                  - type
                  - start_date
                  - end_date
                  - interval
                  - series
        '400':
          description: Malformed metrics parameter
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
        '503':
          description: Metrics service unavailable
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
