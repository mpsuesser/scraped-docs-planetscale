---
url: https://planetscale.com/docs/vitess/imports/postgres-mysql-planetscale-migration-guide
title: "Postgres Mysql Planetscale Migration Guide"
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

# Postgres to MySQL to PlanetScale migration guide

This page covers Vitess.

> [!WARNING]
>
> **PlanetScale now supports Postgres**. This guide is for migrating from Postgres to PlanetScale's Vitess product. You can still use these scripts if you would like to utilize [Vitess](https://planetscale.com/docs/vitess.md). If you prefer to stay on Postgres, refer to the [Postgres import guides](https://planetscale.com/docs/postgres/imports/postgres-imports.md).

This guide covers how to import a Postgres database to PlanetScale for Vitess using an intermediate Aurora MySQL database.
For this, we will be using the [postgres-mysql-planetscale scripts](https://github.com/planetscale/migration-scripts/tree/main/postgres-mysql-planetscale).
This technique is good for larger databases that need a fast import, but requires an intermediate MySQL instance.
If you have a smaller database or don't mind a slower import, consider [an alternate approach](https://planetscale.com/docs/vitess/imports/postgres-planetscale-migration-guide.md).
You are encouraged to modify these scripts to suit your needs if need be.

## Methodology

The scripts in this guide leverage [AWS Database Migration Service](https://aws.amazon.com/dms/) to handle conversions between Postgres and MySQL types.
It also creates a new Aurora MySQL database to use as a go-between for Postgres and PlanetScale.
Even if you are migrating from a non-AWS Postgres provider, such as Neon or Supabase, you will still need an AWS account to perform the migration.

When using this script, your data will take the following path:

* Data flows from your Postgres source into DMS
* DMS does necessary type conversions and copies the data into the Aurora MySQL database
* Using a PlanetScale [database import](https://planetscale.com/docs/vitess/imports/database-imports.md), your data will flow from Aurora MySQL into your destination PlanetScale database
* After the initial copy, changes will continue to flow form Postgres, to Aurora MySQL, to PlanetScale so that your data stays in sync, even if the migration takes several hours or days.

![Import data flow](https://mintcdn.com/planetscale-2/g0AZZQkXmTSBYuKj/images/postgres-mysql-planetscale-darkmode.png?fit=max\&auto=format\&n=g0AZZQkXmTSBYuKj\&q=85\&s=165c4b036dfb0c8b39ac411a34ba36cd)

It is up to you to determine how to handle the cut over between the two in your application.

### Prerequisites

* An AWS account
* An empty PlanetScale database as the target
* The [AWS CLI](https://aws.amazon.com/cli/)

> [!WARNING]
>
> These import scripts create and modify resources in your AWS account.
> Before executing, you should read through the scripts to ensure you are comfortable with the actions they will take.
> You will also be billed in AWS for the resources it creates, which include:
>
> * 1 DMS replication task
> * 1 DMS replication instance
> * 1 DMS replication subnet group
> * 2 DMS endpoints
> * 1 Aurora MySQL database

## Importing a database

### 1. Prepare Postgres for migration

Before beginning a migration to PlanetScale, you should ensure the following flags are set on your Postgres database.

| flag name | flag value |
| - | - |
| logical\_replication | 1 |
| shared\_preload\_libraries | pglogical |

Given the variety of Postgres options and versions, there may be additional flags that you will need to adjust to make the import work.
If you encounter errors when using the script below, it may be caused by other Postgres options not shown here.
You can either update your Postgres configuration based on the error you see, or [contact support](https://planetscale.com/contact?initial=support) for additional assistance.

> [!WARNING]
>
> You should not make any schema changes to the source database during an import.

### 2. Create an EC2 instance

These scripts are designed to be run from an EC2 instance on the same account that you will authenticate into.
Create one, and then log in to the instance.
Ensure that both Postgres and MySQL are installed:

```
sudo apt update
sudo apt install postgresql
sudo apt install mysql-server
```

### 3. Install the AWS CLI

The migration scripts we provide rely on [AWS Database Migration Service](https://aws.amazon.com/dms/).
To use the scripts, you will need to download and install the [AWS CLI](https://aws.amazon.com/cli/).
You will also need to authenticate into the AWS account that you would like to run the migration from.
This step is necessary, even if you are importing from a non-AWS Postgres provider.

Go ahead and download and install the AWS CLI on the EC2 instance you created in the last step.

For example, on **Ubuntu**, you would run:

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

Full instructions can be found on the [AWS documentation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

### 4. Authenticate into AWS

After installing the CLI, you must authenticate into the AWS account that you intend to run the import scripts in.
There are several ways to authenticate.
You can find instructions in the [AWS documentation](https://docs.aws.amazon.com/cli/v1/userguide/cli-chap-authentication.html).
We recommend you authenticate with [short-term credentials](https://docs.aws.amazon.com/cli/v1/userguide/cli-authentication-short-term.html).

The authenticated account will need permissions to both create and modify DMS resources, RDS / Aurora databases, security groups, and parameter groups

### 5. Prepare the import

Check out the [migration-scripts](https://github.com/planetscale/migration-scripts) repository, and navigate to the `postgres-mysql-planetscale` directory.

```
git clone https://github.com/planetscale/migration-scripts
cd migration-scripts/postgres-mysql-planetscale
```

Since these scripts will be running in your AWS account, it is important that you understand what the scripts are doing before executing them.
Before running, look through the scripts and confirm what they will be doing in your AWS account is acceptable to you and your organization.
At a high level, this script does the following:

1. Creates a DMS source using the Postgres credentials you provide
2. Creates a new Aurora MySQL database and sets it as the target for the DMS import
3. Creates a DMS import instance (a server to handle the migration)
4. Sets up rules for how to handle the migration

If there are any concerns, you should modify the scripts to suit your needs.

> [!WARNING]
>
> This script prepares for a migration between your postgres source and a new MySQL database. The MySQL database will be accessible from all IPs.
>
> If you want a tighter security configuration, modify the script to make the database only accessible from the [required PlanetScale IPs](https://planetscale.com/docs/vitess/imports/import-tool-migration-addresses.md).

If you are comfortable proceeding, the next step is to execute the `prepare.sh` script.
You will need to provide this with a unique identifier for this import, as well as the connection credentials for the source Postgres database.

> [!NOTE]
>
> If you are importing from **Supabase**, the scripts will not work with a transaction pooler or session pooler connection.
> You must use a direct connection over ipv4.
> In order to use this, you must be on the pro plan or greater, and pay for the ipv4 connection upgrade.
> After doing so, use the direct connection credentials and host when using `import.sh`.
>
> If you are importing from **Neon**, You must use `--tls` mode when importing from Neon.
> This sets `SSL_MODE="require"` on the connection, a necessity for Neon.

Here's an example of executing this:

```
 sh prepare.sh --identifier "PGtoPSImport01" \
   --source "${PG_USER}:${PG_PASSWORD}@${PG_HOST}/${PG_DB}/${PG_SCHEMA}" \
   --ips "us-east-1"
```

You can choose whatever identifier you want in place of `PGtoPSImport01`.
The variables prefixed with `PG_` are for the Postgres source.

Running the script like this will give you occasional log messages indicating which phase of the import process it is at.
If you want full debug mode, including each command the script executes, add the `--debug` flag:

```
 sh prepare.sh --identifier "PGtoPSImport01" \
   --source "${PG_USER}:${PG_PASSWORD}@${PG_HOST}/${PG_DB}/${PG_SCHEMA}" \
   --ips "us-east-1" \
   --debug
```

This script can take upwards of 15 minutes, particularly because of the step to set up the DMS import server.

When this script completes, it will provide the connection information for the MySQL instance and instructions for next steps.
For example:

```
======================================================================================
SETUP COMPLETED SUCCESSFULLY
======================================================================================

MySQL RDS instance information:
Hostname: TARGET_HOSTNAME
Database: TARGET_DATABASE

Admin user:
Username: TARGET_USERNAME
Password: TARGET_PASSWORD

Migration user (for PlanetScale):
Username: migration_user
Password: MIGRATION_PASSWORD

======================================================================================
NEXT STEPS:
======================================================================================
1. Log into your new MySQL instance using the credentials above
2. Set up your schema manually
3. Once your schema is ready, run the start.sh script with the same identifier:
   sh start.sh --identifier \"$IDENTIFIER\"
```

Notably, this step does not actually begin the migration, but sets up the necessary AWS and DMS resources.

> [!NOTE]
>
> If your database is on a PlanetScale cloud or managed plan, you will need to manually provide your IP addresses.
> For this, use `--ips "manual"` and then give the script a comma-separated list of IPs as instructed by the script.

### 6. Copy your schema

We have configured these scripts so that they do not automatically copy the schema from Postgres to MySQL.
This is intentional, as DMS sometimes does not make good choices for how to convert Postgres types to MySQL.
Therefore, we leave it up to you to copy the schema before we begin the migration via `import.sh`.

There are several ways you can do this, but one option is to use `pg_dump` to get your schema, convert to MySQL types / syntax, the apply it to the MySQL target.
First, you'd run a `pg_dump` command:

```
PGPASSWORD=${PG_PASSWORD} pg_dump -h ${PG_HOST} -U ${PG_USERNAME} ${PG_DATABASE} --schema-only --format=p > schema.sql
```

Next, modify `schema.sql`.
Remove all excessive lines from the dump, and update all column types to use ones supported by MySQL.

Finally, apply this schema to a new database in the MySQL target created by the `prepare.sh` script:

```
echo "CREATE DATABASE ${MYSQL_DATABASE}" | mysql -u ${MYSQL_USER} -p${MYSQL_PASSWORD} -h${MYSQL_HOST}
cat schema.sql | mysql -u ${MYSQL_USER} -p${MYSQL_PASSWORD} -h${MYSQL_HOST} ${MYSQL_DATABASE}
```

Then, log in to the MySQL instance to confirm the schema was applied correctly.

### 7. Migration from Postgres to Aurora MySQL

Next, we need to run `start.sh`.
This initiates the migration between the Postgres source and the Aurora MySQL target.
To start, just run:

```
start.sh --identifier "PGtoPSImport01"
```

You can monitor the progress of the migration by comparing row counts between the source and target database.
The initial data copy may range from several minutes to several hours depending on the size of your database.
After the initial copy, data changes to your Postgres database will replicate to Aurora MySQL.
You do not need to connect to the Aurora MySQL database form your application.
We are only using it as a temporary holding-place while moving into PlanetScale.

### 8. Import into PlanetScale

To get your data into PlanetScale, we will [import](https://planetscale.com/docs/vitess/imports/database-imports.md) the data from the Aurora MySQL instance created in the previous steps into PlanetScale with the `pscale` CLI.

First, create the PlanetScale database you're importing into. For large imports, we recommend using [Metal](https://planetscale.com/docs/metal.md) for improved import speed.

```bash theme={null}
pscale database create <DATABASE_NAME> --region <REGION> --cluster-size <CLUSTER_SIZE> --wait
```

Next, connect the Aurora MySQL instance to your production branch as an external keyspace. Use the credentials that the script printed out, and the username and password for the `migration_user`. Run the command with `--dry-run` first to check the connection and schema:

```bash theme={null}
pscale keyspace create-external <DATABASE_NAME> main aurora_source \
  --host <AURORA_HOST> \
  --source-database <AURORA_DATABASE_NAME> \
  --username migration_user \
  --password <PASSWORD> \
  --ssl-mode required \
  --dry-run
```

If you encounter any errors at this step, look carefully at the error message and address any connection or schema issues as needed. When the check passes, run the same command with `--wait` instead of `--dry-run`.

Then start the import with a MoveTables workflow from the external keyspace into your PlanetScale keyspace, which has the same name as your database:

```bash theme={null}
pscale branch vtctl move-tables create <DATABASE_NAME> main \
  --workflow import_postgres \
  --source-keyspace aurora_source \
  --target-keyspace <DATABASE_NAME> \
  --all-tables \
  --defer-secondary-keys \
  --format json
```

Track the import with `pscale branch vtctl move-tables status`, or on the **Workflows** page in the dashboard.

### 9. Complete the import

This full import flow not only copies data, but does continuous replication of traffic from Postgres, to DMS, to Aurora MySQL, and finally to PlanetScale.
Replication between these continues until you stop the DMS task using `cleanup.sh` and complete the PlanetScale import.

It is up to you to determine how you want to cut over your application to use PlanetScale as your primary database instead of the old Postgres source.
Before doing this, you should ensure all of your queries and/or your ORM are updated to work properly with PlanetScale.
We also recommend doing some performance testing, and adding indexes if you encounter slow queries.

When you're ready, [switch traffic and complete the import](https://planetscale.com/docs/vitess/imports/database-imports.md#step-7-switch-traffic), then delete the `aurora_source` external keyspace.

### 10. Clean up import

After you have switched all of your traffic over to PlanetScale and are comfortable wrapping up the import, you can clean up the resources that the script created.
This includes the DMS migration instance, the Aurora database, and the DMS source / targets.

> [!WARNING]
>
> Do not run this until you are absolutely sure you no longer need the migration set up.

To clean up the resources, you can run:

```
sh cleanup.sh --identifier "PGtoPSImport01"
```

We recommend double checking that all of the resources were properly cleaned up in your AWS console after running this.

## Resolving errors

We have designed these scripts to run as generally as possible and have tested them on a variety of platforms.
Even so, you may encounter errors for a variety of reasons.

In some cases, the `aws` command that fails will produce a useful error message in the script output, which you can take action on as needed.

If the script is able to set up all of the resources without error but the import is not working, we recommend you take a look at the migration task logs.
You can view and search through these in the AWS web console.

Log in to the web console, and go to the AWS DMS service page.
In the sidebar, click on "Database migration tasks."

![AWS DMS landing page](https://mintcdn.com/planetscale-2/xsX1e-5IXCYXbX59/vitess/imports/aws-dms.png?fit=max\&auto=format\&n=xsX1e-5IXCYXbX59\&q=85\&s=4fd7e3116d6ff25ce77b25e868e88dd9)

You should see a migration task in the list with a name that corresponds to the identifier you chose.

![AWS DMS migration tasks](https://mintcdn.com/planetscale-2/xsX1e-5IXCYXbX59/vitess/imports/aws-dms-migration-tasks.png?fit=max\&auto=format\&n=xsX1e-5IXCYXbX59\&q=85\&s=5a83fc179853103d6407e66e3b47fef0)

Click on the migration task, and then click "View logs" in the top right corner.

![AWS DMS migration task choice](https://mintcdn.com/planetscale-2/xsX1e-5IXCYXbX59/vitess/imports/aws-dms-migration-task-choice.png?fit=max\&auto=format\&n=xsX1e-5IXCYXbX59\&q=85\&s=1fa56d1a8c2d4edd7e0867768945c3b9)

This will bring you to your CloudWatch logs for this replication task, and you can search through it for error and warning messages to help you pinpoint the issue.

![AWS DMS migration task logs](https://mintcdn.com/planetscale-2/xsX1e-5IXCYXbX59/vitess/imports/aws-dms-migration-task-logs.png?fit=max\&auto=format\&n=xsX1e-5IXCYXbX59\&q=85\&s=e6718fc701f7354ed1c5bdfa0b7be24f)

## Need help?

Get help from [the PlanetScale Support team](https://planetscale.com/contact?initial=support), or join our [Discord community](https://pscale.link/community) to see how others are using PlanetScale.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
