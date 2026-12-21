---
url: https://planetscale.com/docs/postgres/imports/discovery-tool
title: "Discovery Tool"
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

# Discovery Tool

> Assess your PostgreSQL database and cloud infrastructure before migrating to PlanetScale Postgres.

This page covers Postgres.

Vitess version: [Vitess](https://planetscale.com/docs/vitess/imports/discovery-tool.md)

The PlanetScale Discovery Tool analyzes your existing PostgreSQL database and cloud infrastructure to help plan your migration to PlanetScale Postgres. It collects metadata about your database configuration, schema structure, performance characteristics, security settings, and cloud resources. It never reads or stores actual table data.

The Discovery CLI also supports MySQL and MySQL-compatible database discovery. See the [MySQL setup guide](https://github.com/planetscale/ps-discovery/blob/main/docs/mysql.md) for MySQL, Vitess, and PlanetScale-specific details.

![Where ps-discovery looks: cloud and vendor discovery, database discovery, and workload discovery](https://mintcdn.com/planetscale-2/YxnMMno34vnTE3Ub/images/imports/discovery-tool-topology.png?fit=max\&auto=format\&n=YxnMMno34vnTE3Ub\&q=85\&s=f2efb9d5a29c396484b0c677b60e66bf)

The tool produces a structured JSON report that PlanetScale uses to provide migration guidance tailored to your environment. You can upload this report to our [migration assessment tool](https://planetscale.com/liftoff) for instant feedback on your migration readiness.

> [!NOTE]
>
> The discovery tool is open source and available on [GitHub](https://github.com/planetscale/ps-discovery). Essential setup steps are below. Advanced usage, troubleshooting, and detailed reference are available in the [full documentation](https://github.com/planetscale/ps-discovery/tree/main/docs).

## What it discovers

**Database analysis:**

* PostgreSQL version, configuration, and installed extensions
* Schema structure, including schemas, tables, columns, indexes, constraints, and sizes
* Performance statistics such as cache hit ratios, table/index usage, and active locks
* Security configuration: roles, permissions, and SSL settings
* Feature usage: foreign data wrappers, partitioning, PostGIS, and more

**Cloud infrastructure analysis:**

* Database instances, clusters, and their configurations
* Azure Database for PostgreSQL Flexible Servers
* Snowflake Postgres instances
* Supabase, Heroku Postgres, and Neon project metadata
* VPC networking, subnets, security groups, and firewall rules
* Performance metrics from cloud monitoring services
* High availability and replica configurations

## Installation

The discovery tool requires Python 3.10 or later.

**1. Download and extract**

Download the latest release from [GitHub](https://github.com/planetscale/ps-discovery/releases) and extract it:

```bash theme={null}
unzip ps-discovery-2.2.0.zip
cd ps-discovery-2.2.0
```

**2. Run setup**

The setup script verifies your Python version, creates a virtual environment, installs dependencies, and writes a starter `config.yaml`:

```bash theme={null}
chmod +x setup.sh
./setup.sh
```

**3. Configure credentials**

Edit the generated configuration file to include your database and cloud provider credentials:

```bash theme={null}
nano config.yaml
```

At a minimum, configure your database connection. See [Configuration](#configuration) below for the full format.

For advanced installation options, see the [Discovery Tool README](https://github.com/planetscale/ps-discovery/blob/main/README.md).

## Database user setup

Create a dedicated read-only user for the discovery tool. Connect to your PostgreSQL database as a superuser or privileged role and run the following:

```sql theme={null}
-- Create a dedicated user for database discovery
CREATE USER planetscale_discovery WITH PASSWORD 'secure_password_here';

-- Grant basic connection and usage permissions
GRANT CONNECT ON DATABASE your_database TO planetscale_discovery;
GRANT USAGE ON SCHEMA public TO planetscale_discovery;
GRANT USAGE ON SCHEMA information_schema TO planetscale_discovery;

-- Grant read access to all tables and views
GRANT SELECT ON ALL TABLES IN SCHEMA public TO planetscale_discovery;
GRANT SELECT ON ALL TABLES IN SCHEMA information_schema TO planetscale_discovery;
GRANT SELECT ON ALL TABLES IN SCHEMA pg_catalog TO planetscale_discovery;

-- Grant permissions for system catalogs and statistics
GRANT SELECT ON pg_stat_database TO planetscale_discovery;
GRANT SELECT ON pg_stat_user_tables TO planetscale_discovery;
GRANT SELECT ON pg_stat_user_indexes TO planetscale_discovery;
GRANT SELECT ON pg_stat_activity TO planetscale_discovery;
GRANT SELECT ON pg_stat_replication TO planetscale_discovery;
GRANT SELECT ON pg_settings TO planetscale_discovery;
GRANT SELECT ON pg_database TO planetscale_discovery;
GRANT SELECT ON pg_user TO planetscale_discovery;
GRANT SELECT ON pg_roles TO planetscale_discovery;
GRANT SELECT ON pg_user_mappings TO planetscale_discovery;

-- For foreign data wrapper analysis
GRANT SELECT ON pg_foreign_server TO planetscale_discovery;
GRANT SELECT ON pg_foreign_data_wrapper TO planetscale_discovery;

-- For advanced performance analysis (if pg_stat_statements is enabled)
GRANT SELECT ON pg_stat_statements TO planetscale_discovery;

-- For replication analysis
GRANT SELECT ON pg_stat_wal_receiver TO planetscale_discovery;
GRANT SELECT ON pg_stat_subscription TO planetscale_discovery;

-- For PostgreSQL 10+ enhanced privileges (recommended)
GRANT pg_read_all_stats TO planetscale_discovery;
GRANT pg_read_all_settings TO planetscale_discovery;
```

> [!NOTE]
>
> If your database has additional schemas beyond `public`, repeat the `GRANT USAGE ON SCHEMA` and `GRANT SELECT ON ALL TABLES IN SCHEMA` statements for each schema you want analyzed. Table `SELECT` grants (`GRANT SELECT ON ALL TABLES IN SCHEMA ...`) are only required for the optional data size analyzer and can be omitted for default metadata-only discovery.

### PostgreSQL cleanup

> [!WARNING]
>
> After PostgreSQL discovery is complete, remove the `planetscale_discovery` user from your database. This user has read access to your schema and system catalogs and should not be left in place.

```sql theme={null}
DROP USER IF EXISTS planetscale_discovery;
```

If the user owns any objects, reassign ownership first:

```sql theme={null}
REASSIGN OWNED BY planetscale_discovery TO postgres;
DROP OWNED BY planetscale_discovery;
DROP USER planetscale_discovery;
```

## Configuration

The discovery tool uses a YAML configuration file. Running `./ps-discovery` loads `./config.yaml` by default. Configure the `database` block for database discovery and enable any cloud providers you want included:

```yaml theme={null}
engine: postgres

database:
  host: your-db-host.example.com
  port: 5432
  database: your_database
  username: planetscale_discovery
  password: secure_password_here
  ssl_mode: require

providers:
  aws:
    enabled: true
    regions:
      - us-east-1
  gcp:
    enabled: false
  azure:
    enabled: false
  supabase:
    enabled: false
  heroku:
    enabled: false
  neon:
    enabled: false
  snowflake:
    enabled: false

output:
  output_dir: ./discovery_output
```

## Running discovery

Run discovery with the generated `config.yaml`:

```bash theme={null}
./ps-discovery
```

Or point to a specific config file:

```bash theme={null}
./ps-discovery --config config.yaml
```

The tool produces a timestamped JSON file in your configured output directory, such as `planetscale_discovery_results_20260708T072229.json`. Upload this report to the [migration assessment tool](https://planetscale.com/liftoff) for instant feedback, or share it with PlanetScale for migration planning assistance.

> [!NOTE]
>
> Once PostgreSQL discovery is complete, remember to [clean up](#postgresql-cleanup) the `planetscale_discovery` user you created on your source database.

## Cloud provider setup

Each cloud provider requires specific credentials and permissions. Below is a summary of what you need for each. For detailed instructions including IAM policies and API enablement steps, see the [provider documentation](https://github.com/planetscale/ps-discovery/tree/main/docs/providers).

For third-party hosted Postgres providers, the discovery tool supports Snowflake, Supabase, Heroku, and Neon.

### AWS (RDS / Aurora)

The tool discovers RDS instances, Aurora clusters, VPC networking, security groups, and CloudWatch metrics.

**Authentication** (choose one):

* IAM instance profile (recommended when running on EC2)
* Access key and secret key
* IAM role assumption (for cross-account access)

**Required permissions:**

* RDS: `DescribeDBInstances`, `DescribeDBClusters`, `DescribeDBSubnetGroups`
* EC2: `DescribeVpcs`, `DescribeSubnets`, `DescribeSecurityGroups`, `DescribeRouteTables`
* CloudWatch: `GetMetricData`, `ListMetrics`

**Configuration:**

```yaml theme={null}
providers:
  aws:
    enabled: true
    regions:
      - us-east-1
      - us-west-2
    # Authentication - choose one approach:
    # Option 1: Use instance profile or environment variables (recommended)
    # Option 2: Explicit credentials
    access_key_id: AKIA...
    secret_access_key: ...
```

### Google Cloud (Cloud SQL / AlloyDB)

The tool discovers Cloud SQL instances, AlloyDB clusters, VPC networks, firewall rules, and Cloud Monitoring metrics.

**Authentication** (choose one):

* Application Default Credentials (recommended)
* Service account key file

**Required APIs** (must be enabled in your project):

* Cloud SQL Admin API
* Compute Engine API
* Cloud Monitoring API
* AlloyDB API (if using AlloyDB)

**Configuration:**

```yaml theme={null}
providers:
  gcp:
    enabled: true
    project_id: your-project-id
    # Optional: path to service account key
    credentials_file: /path/to/service-account-key.json
```

### Azure (Database for PostgreSQL)

The tool discovers Azure Database for PostgreSQL Flexible Servers, virtual networks, network security groups, and firewall rules.

**Authentication** (choose one):

* Service principal with the Reader role (recommended)
* Azure CLI (`az login`) or a managed identity
* `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID` environment variables

**Required permissions:**

* Built-in Reader role at subscription or resource-group scope
* Resource providers registered on the subscription: `Microsoft.DBforPostgreSQL` and `Microsoft.Network`

**Configuration:**

```yaml theme={null}
providers:
  azure:
    enabled: true
    subscription_id: 22222222-2222-2222-2222-222222222222
    credentials:
      tenant_id: 11111111-1111-1111-1111-111111111111
      client_id: 00000000-0000-0000-0000-000000000000
      client_secret: your-client-secret
    discover_all: true
```

You can also sign in with `az login` and omit the `credentials` block, or focus discovery on specific servers:

```yaml theme={null}
providers:
  azure:
    enabled: true
    subscription_id: 22222222-2222-2222-2222-222222222222
    discover_all: false
    resources:
      postgresql_flexible_servers:
        - pg-prod-01
    regions:
      - eastus
```

When you're ready to migrate from Azure Database for PostgreSQL, see the [pgcopydb migration guide](https://planetscale.com/docs/postgres/imports/postgres-migrate-pgcopydb.md) — it includes an Azure Terraform template for the migration instance and Azure-specific logical replication setup.

### Supabase

The tool discovers project metadata, database configuration, PgBouncer settings, and connection details.

**Authentication:**

* [Personal Access Token](https://supabase.com/dashboard/account/tokens) (recommended, read-only)

**Configuration:**

```yaml theme={null}
providers:
  supabase:
    enabled: true
    access_token: sbp_...
```

### Neon

The tool discovers Neon project metadata, branch topology, compute endpoints, autoscaling configuration, connection pooling, and database names.

**Authentication:**

* API key from Neon. See [Manage API keys](https://neon.com/docs/manage/api-keys) in the Neon docs.
* Or the `NEON_API_KEY` environment variable

**Configuration:**

```yaml theme={null}
providers:
  neon:
    enabled: true
    api_key: your-neon-api-key
    discover_all: true
```

### Heroku

The tool discovers Heroku Postgres add-ons across all your apps, including plan details, database sizes, replica configurations, and connection pooling.

**Authentication:**

* API key from the [Heroku dashboard](https://dashboard.heroku.com/account)
* Or a Heroku CLI authorization token

**Configuration:**

```yaml theme={null}
providers:
  heroku:
    enabled: true
    api_key: your-heroku-api-key
```

### Snowflake

The tool inventories Snowflake Postgres instances with `SHOW POSTGRES INSTANCES` and `DESCRIBE POSTGRES INSTANCE`. Results land under `cloud_results.providers.snowflake`. Full setup is in the [Snowflake provider guide](https://github.com/planetscale/ps-discovery/blob/main/docs/providers/snowflake.md).

**Authentication** (choose one):

These are Snowflake account credentials, not the Postgres instance password.

* Key pair on a `TYPE = SERVICE` user (recommended)
* SSO (`authentication: sso`) for an interactive one-off run
* Password via the `SNOWFLAKE_PASSWORD` environment variable if the account still allows it. Do not put the password in the config file. Snowflake is retiring password-only sign-in.

**Required permissions:**

* `OPERATE` on each Snowflake Postgres instance, including read replicas. Replicas do not inherit grants from their primary.

> [!NOTE]
>
> `OPERATE` can also suspend, resume, and change Postgres settings. Grant it to a dedicated `PS_DISCOVERY` role, run discovery, then drop that role and user.

**Configuration:**

```yaml theme={null}
providers:
  snowflake:
    enabled: true
    account: your-account-locator
    user: PS_DISCOVERY_SVC
    role: PS_DISCOVERY
    authentication: key_pair
    private_key_path: /path/to/rsa_key.p8
    discover_all: true
```

Do not enable `providers.aws` or `providers.gcp` for Snowflake-hosted hostnames. Those tokens in the hostname are location labels. The inventory provider is Snowflake.

You can also focus inventory on specific instances:

```yaml theme={null}
providers:
  snowflake:
    enabled: true
    account: your-account-locator
    user: PS_DISCOVERY_SVC
    role: PS_DISCOVERY
    authentication: key_pair
    private_key_path: /path/to/rsa_key.p8
    discover_all: false
    resources:
      postgres_instances:
        - your_primary_instance
        - your_replica_instance
```

## Performance and safety

The default database analyzers are safe to run against production databases. They use read-only queries against system catalogs and statistics views, with very low performance impact. Run default discovery against the primary so `pg_stat_statements` and table usage statistics reflect your full workload. A read replica only records statistics for queries sent to that replica.

> [!WARNING]
>
> The optional **data size analyzer** performs sampling queries against actual tables and can have a significant performance impact on large databases. If you need this analysis, consider running it against a read replica and starting with a low sampling percentage. This analyzer is disabled by default and must be explicitly opted into via configuration.

## Privacy and security

The discovery tool runs entirely on your infrastructure. No data is sent to external services during analysis.

**Collected:** Schema metadata, database configuration, usage statistics, infrastructure topology, and role names.

**Not collected:** Table contents, row data, application queries, passwords, or secrets. Passwords are used only to establish the database connection and are never included in the output.

## Get an instant migration assessment

Once you have your discovery report, upload it to our [migration assessment tool](https://planetscale.com/liftoff) for immediate feedback. The tool analyzes your report and provides:

* An overview of your existing database and optionally hosting provider
* Extension compatibility issues, schema defects, and any migration blockers
* A recommended migration path with main steps involved and the estimated duration

All analysis happens client-side in your browser — your discovery data is never sent to a server.

> [!NOTE]
>
> Liftoff needs both the database and cloud sections. A cloud-only file cannot be reviewed. If you will upload the output to Liftoff, put a `database` block and an enabled cloud provider in the same config, or run the [`both`](https://github.com/planetscale/ps-discovery/blob/main/docs/advanced-usage.md#selecting-what-runs) subcommand.

## Next steps

If you want tailored guidance from our migration team, [share your discovery report with us](https://planetscale.com/contact). You can also follow one of our migration guides on your own:

> [card] [Migrate using pgdump/restore](https://planetscale.com/docs/postgres/imports/postgres-migrate-dumprestore.md)

> [card] [Migrate using WAL streaming](https://planetscale.com/docs/postgres/imports/postgres-migrate-walstream.md)

> [card] [Migrate from Heroku](https://planetscale.com/docs/postgres/imports/heroku.md)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
