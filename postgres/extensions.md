---
url: https://planetscale.com/docs/postgres/extensions
title: "Extensions"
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

# Extensions

> PostgreSQL extensions are add-on modules that extend the functionality of your database beyond the core features. They provide additional data types, functions, operators, indexes, and other capabilities without requiring modifications to the PostgreSQL source code.

This page covers Postgres.

> [!NOTE]
>
> You can submit and vote for the extensions you want us to support next at [ps-extensions.io](https://ps-extensions.io/).

Extensions work by packaging related database objects (functions, data types, operators, etc.) into a single installable unit. When you install an extension, PostgreSQL loads the necessary code and creates the required database objects in your database schema. This modular approach allows you to add only the functionality you need while keeping your database lightweight and maintainable.

## Types of Extensions

PostgreSQL extensions generally fall into two main categories:

### Native Extensions

These are extensions that ship with PostgreSQL itself and are maintained by the PostgreSQL core team. Examples include:

* **Data type extensions**: `citext`, `hstore`, `uuid-ossp` for specialized data types
* **Index extensions**: `btree_gin`, `btree_gist` for advanced indexing capabilities
* **Text search extensions**: `unaccent`, `pg_trgm` for full-text search enhancements
* **Utility extensions**: `pgcrypto` for cryptographic functions, `tablefunc` for table manipulation

### Community Extensions

These are developed and maintained by the community or third-party organizations. Popular examples include:

* **Vector search**: `pgvector` for AI/ML vector operations
* **Query optimization**: `pg_hint_plan` for query plan hints
* **Partitioning**: `pg_partman` for automated table partitioning

> [!WARNING]
>
> Extensions that modify shared memory settings, background worker processes, or core database functionality typically require a restart. You can only enable these extensions through the [Dashboard](#configuring-extensions-in-the-dashboard).
>
> Most simple extensions like data types or functions can be installed without a restart.

## Managing Extensions

> [!NOTE]
>
> Some extensions may require that you use a role with superuser privileges to enable them on your PlanetScale Postgres database. See [supported extensions](#supported-extensions) for more information.

### Installing an Extension

To install an extension in your database, use the `CREATE EXTENSION` command:

```sql theme={null}
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

### Removing an Extension

To remove an extension from your database, use the `DROP EXTENSION` command:

```sql theme={null}
DROP EXTENSION IF EXISTS pgcrypto;
```

### Updating an Extension

To update an extension to a newer version, use the `ALTER EXTENSION` command:

```sql theme={null}
ALTER EXTENSION pgcrypto UPDATE;
```

Some extensions, including [TIN](https://planetscale.com/docs/postgres/search.md), also need a [cluster update](https://planetscale.com/docs/postgres/cluster-configuration/updates.md) so the new library is on the server before `ALTER EXTENSION ... UPDATE` can expose new options.

### Viewing Installed Extensions

To see all extensions currently installed in your database, use this query:

```sql theme={null}
SELECT name, default_version, installed_version, comment
FROM pg_available_extensions
WHERE installed_version IS NOT NULL
ORDER BY name;
```

To view all available extensions (both installed and available for installation):

```sql theme={null}
SELECT name, default_version, comment
FROM pg_available_extensions
ORDER BY name;
```

### Installing Extensions in Specific Schemas

By default, extensions are installed in the `public` schema. To install an extension in a specific schema:

```sql theme={null}
CREATE EXTENSION IF NOT EXISTS pgcrypto SCHEMA my_schema;
```

To move an existing extension to a different schema:

```sql theme={null}
ALTER EXTENSION pgcrypto SET SCHEMA new_schema;
```

> [!NOTE]
>
> Not all extensions support being installed in non-public schemas. Most utility and data type extensions work fine, but some system-level extensions must remain in the public schema.

## Configuring Extensions in the Dashboard

![Configuring Extensions](https://mintcdn.com/planetscale-2/o_cHHlFu3sW-NBEp/postgres/extensions/configure-extensions.png?fit=max\&auto=format\&n=o_cHHlFu3sW-NBEp\&q=85\&s=6f4a305debf0d9e406e3655873ec3c97)

Some extensions require explicit configuration through the PlanetScale dashboard and may consume additional resources on your database instances. Configuring these extensions may require a database restart.
The extensions that require a restart are marked with a ✅ in the "Restart required" column. For `Production` clusters, these reboots are applied in a rolling cadence through the cluster's instances.

For detailed configuration instructions and parameter descriptions for each extension, please refer to their individual documentation pages via the 📝 links in the "Additional Notes" column.

## Troubleshooting

### Common Extension Issues

#### Extension not found

```sql theme={null}
ERROR: extension "extension_name" is not available
```

This means the extension is not installed on the server or not supported. Check the [supported extensions list](#supported-extensions) below.

#### Permission denied

```sql theme={null}
ERROR: permission denied to create extension "extension_name"
```

Extensions typically require database owner or superuser privileges. Contact support if you encounter permission issues.

#### Extension already exists

```sql theme={null}
ERROR: extension "extension_name" already exists
```

Use `CREATE EXTENSION IF NOT EXISTS extension_name;` to avoid this error, or check installed extensions first.

#### Dependency conflicts

```sql theme={null}
ERROR: required extension "dependency_name" is not installed
```

Some extensions depend on others. Install the required dependency first, then retry installing your desired extension.

## Supported Extensions

### Table Column Legend

> [!NOTE]
>
> Newer Postgres versions ship with newer versions of extensions. When upgrading to a newer Postgres version, make sure to test your application for compatibility with those extension versions.\*
>
> Postgres 19.0 is currently available as a preview release for testing and is not recommended for production. Extension availability and versions on Postgres 19.0 may differ from the generally available versions listed below.

* **Extension**: Extension name with link to official documentation
* **Description**: Brief description of extension functionality
* **Version**: Version number available in PlanetScale (or *TBD* if placeholder)
* **Superuser required**: ⭐ = Extension requires superuser privileges to use its functionality
* **Restart required**: ✅ = Must be enabled through PlanetScale dashboard first because the extension requires shared libraries and a restart (blank = install directly with `CREATE EXTENSION`)
* **Additional Notes**: 📝 = Link to detailed configuration documentation

### Supported Native PostgreSQL Extensions

#### Postgres 18.7

| Extension | Description | Version | Superuser required | Restart required | Additional Notes |
| - | - | - | - | - | - |
| [autoinc](https://www.postgresql.org/docs/current/contrib-spi.html#CONTRIB-SPI-AUTOINC) | Functions for autoincrementing fields | 1.0 | ⭐ | | |
| [auto\_explain](https://www.postgresql.org/docs/current/auto-explain.html) | Logs execution plans for statements, including slow queries | 1.0 | | | [📝](https://planetscale.com/docs/postgres/extensions/auto_explain.md) |
| [bloom](https://www.postgresql.org/docs/current/bloom.html) | Bloom filter index access method | 1.0 | ⭐ | | |
| [btree\_gin](https://www.postgresql.org/docs/current/btree-gin.html) | Provides GIN operator classes that implement B-tree equivalent behavior for various data types | 1.3 | | | |
| [btree\_gist](https://www.postgresql.org/docs/current/btree-gist.html) | Provides GiST index operator classes that implement B-tree equivalent behavior | 1.8 | | | |
| [citext](https://www.postgresql.org/docs/current/citext.html) | Provides case-insensitive character string type | 1.8 | | | |
| [cube](https://www.postgresql.org/docs/current/cube.html) | Data type for representing multidimensional cubes | 1.5 | | | |
| [dict\_int](https://www.postgresql.org/docs/current/dict-int.html) | Text search dictionary template for integers | 1.0 | | | |
| [dict\_xsyn](https://www.postgresql.org/docs/current/dict-xsyn.html) | Text search dictionary for extended synonym processing | 1.0 | ⭐ | | |
| [earthdistance](https://www.postgresql.org/docs/current/earthdistance.html) | Calculate great circle distances on the surface of the Earth | 1.2 | ⭐ | | |
| [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html) | Functions for determining similarities and distance between strings | 1.2 | | | |
| [hstore](https://www.postgresql.org/docs/current/hstore.html) | Data type for storing sets of key/value pairs within a single PostgreSQL value | 1.8 | | | |
| [insert\_username](https://www.postgresql.org/docs/current/contrib-spi.html#CONTRIB-SPI-INSERT-USERNAME) | Functions for tracking who changed a table | 1.0 | ⭐ | | |
| [intagg](https://www.postgresql.org/docs/current/intagg.html) | Integer aggregator and enumerator (deprecated) | 1.1 | ⭐ | | |
| [intarray](https://www.postgresql.org/docs/current/intarray.html) | Functions and operators for manipulating null-free arrays of integers | 1.5 | | | |
| [isn](https://www.postgresql.org/docs/current/isn.html) | Data types for international product numbering standards | 1.3 | | | |
| [lo](https://www.postgresql.org/docs/current/lo.html) | Support for managing Large Objects (also called BLOBs) | 1.2 | | | |
| [ltree](https://www.postgresql.org/docs/current/ltree.html) | Data type for representing labels of data stored in hierarchical tree-like structures | 1.3 | | | |
| [moddatetime](https://www.postgresql.org/docs/current/contrib-spi.html#CONTRIB-SPI-MODDATETIME) | Functions for tracking last modification time | 1.0 | ⭐ | | |
| [pg\_stat\_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) | Provides a means for tracking planning and execution statistics of all SQL statements | 1.12 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_stat_statements.md) |
| [pg\_trgm](https://www.postgresql.org/docs/current/pgtrgm.html) | Functions and operators for determining the similarity of alphanumeric text based on trigram matching | 1.6 | | | |
| [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html) | Cryptographic functions for PostgreSQL | 1.4 | | | |
| [pg\_prewarm](https://www.postgresql.org/docs/current/pgprewarm.html) | Provides a means for preloading relation data into the operating system buffer cache | 1.2 | ⭐ | | |
| [pgrowlocks](https://www.postgresql.org/docs/current/pgrowlocks.html) | Show row-level locking information | 1.2 | ⭐ | | |
| [pgstattuple](https://www.postgresql.org/docs/current/pgstattuple.html) | Obtain tuple-level statistics | 1.5 | ⭐ | | |
| [plpgsql](https://www.postgresql.org/docs/current/plpgsql.html) | Loadable procedural language for the PostgreSQL database system | 1.0 | | | |
| [postgres\_fdw](https://www.postgresql.org/docs/current/postgres-fdw.html) | Foreign data wrapper for remote PostgreSQL servers | 1.2 | ⭐ | | |
| [seg](https://www.postgresql.org/docs/current/seg.html) | Data type for representing line segments or floating-point intervals | 1.4 | | | |
| [tablefunc](https://www.postgresql.org/docs/current/tablefunc.html) | Functions that return tables (multiple rows) | 1.0 | | | |
| [tcn](https://www.postgresql.org/docs/current/tcn.html) | Provides a trigger function that notifies listeners of changes to any table | 1.0 | | | |
| [tsm\_system\_rows](https://www.postgresql.org/docs/current/tsm-system-rows.html) | Table sampling method SYSTEM\_ROWS which can be used in TABLESAMPLE clause | 1.0 | | | |
| [tsm\_system\_time](https://www.postgresql.org/docs/current/tsm-system-time.html) | Table sampling method SYSTEM\_TIME which can be used in TABLESAMPLE clause | 1.0 | | | |
| [unaccent](https://www.postgresql.org/docs/current/unaccent.html) | Text search dictionary for removing accents (diacritic signs) from lexemes | 1.1 | | | |
| [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html) | Functions to generate universally unique identifiers (UUIDs) | 1.1 | | | |

#### Postgres 17.12

| Extension | Description | Version | Superuser required | Restart required | Additional Notes |
| - | - | - | - | - | - |
| [autoinc](https://www.postgresql.org/docs/current/contrib-spi.html#CONTRIB-SPI-AUTOINC) | Functions for autoincrementing fields | 1.0 | ⭐ | | |
| [auto\_explain](https://www.postgresql.org/docs/current/auto-explain.html) | Logs execution plans for statements, including slow queries | 1.0 | | | [📝](https://planetscale.com/docs/postgres/extensions/auto_explain.md) |
| [bloom](https://www.postgresql.org/docs/current/bloom.html) | Bloom filter index access method | 1.0 | ⭐ | | |
| [btree\_gin](https://www.postgresql.org/docs/current/btree-gin.html) | Provides GIN operator classes that implement B-tree equivalent behavior for various data types | 1.3 | | | |
| [btree\_gist](https://www.postgresql.org/docs/current/btree-gist.html) | Provides GiST index operator classes that implement B-tree equivalent behavior | 1.7 | | | |
| [citext](https://www.postgresql.org/docs/current/citext.html) | Provides case-insensitive character string type | 1.6 | | | |
| [cube](https://www.postgresql.org/docs/current/cube.html) | Data type for representing multidimensional cubes | 1.5 | | | |
| [dict\_int](https://www.postgresql.org/docs/current/dict-int.html) | Text search dictionary template for integers | 1.0 | | | |
| [dict\_xsyn](https://www.postgresql.org/docs/current/dict-xsyn.html) | Text search dictionary for extended synonym processing | 1.0 | ⭐ | | |
| [earthdistance](https://www.postgresql.org/docs/current/earthdistance.html) | Calculate great circle distances on the surface of the Earth | 1.2 | ⭐ | | |
| [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html) | Functions for determining similarities and distance between strings | 1.2 | | | |
| [hstore](https://www.postgresql.org/docs/current/hstore.html) | Data type for storing sets of key/value pairs within a single PostgreSQL value | 1.8 | | | |
| [insert\_username](https://www.postgresql.org/docs/current/contrib-spi.html#CONTRIB-SPI-INSERT-USERNAME) | Functions for tracking who changed a table | 1.0 | ⭐ | | |
| [intagg](https://www.postgresql.org/docs/current/intagg.html) | Integer aggregator and enumerator (deprecated) | 1.1 | ⭐ | | |
| [intarray](https://www.postgresql.org/docs/current/intarray.html) | Functions and operators for manipulating null-free arrays of integers | 1.5 | | | |
| [isn](https://www.postgresql.org/docs/current/isn.html) | Data types for international product numbering standards | 1.2 | | | |
| [lo](https://www.postgresql.org/docs/current/lo.html) | Support for managing Large Objects (also called BLOBs) | 1.1 | | | |
| [ltree](https://www.postgresql.org/docs/current/ltree.html) | Data type for representing labels of data stored in hierarchical tree-like structures | 1.3 | | | |
| [moddatetime](https://www.postgresql.org/docs/current/contrib-spi.html#CONTRIB-SPI-MODDATETIME) | Functions for tracking last modification time | 1.0 | ⭐ | | |
| [pg\_stat\_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) | Provides a means for tracking planning and execution statistics of all SQL statements | 1.11 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_stat_statements.md) |
| [pg\_trgm](https://www.postgresql.org/docs/current/pgtrgm.html) | Functions and operators for determining the similarity of alphanumeric text based on trigram matching | 1.6 | | | |
| [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html) | Cryptographic functions for PostgreSQL | 1.3 | | | |
| [pg\_prewarm](https://www.postgresql.org/docs/current/pgprewarm.html) | Provides a means for preloading relation data into the operating system buffer cache | 1.2 | ⭐ | | |
| [pgrowlocks](https://www.postgresql.org/docs/current/pgrowlocks.html) | Show row-level locking information | 1.2 | ⭐ | | |
| [pgstattuple](https://www.postgresql.org/docs/current/pgstattuple.html) | Obtain tuple-level statistics | 1.5 | ⭐ | | |
| [plpgsql](https://www.postgresql.org/docs/current/plpgsql.html) | Loadable procedural language for the PostgreSQL database system | 1.0 | | | |
| [postgres\_fdw](https://www.postgresql.org/docs/current/postgres-fdw.html) | Foreign data wrapper for remote PostgreSQL servers | 1.1 | ⭐ | | |
| [seg](https://www.postgresql.org/docs/current/seg.html) | Data type for representing line segments or floating-point intervals | 1.4 | | | |
| [tablefunc](https://www.postgresql.org/docs/current/tablefunc.html) | Functions that return tables (multiple rows) | 1.0 | | | |
| [tcn](https://www.postgresql.org/docs/current/tcn.html) | Provides a trigger function that notifies listeners of changes to any table | 1.0 | | | |
| [tsm\_system\_rows](https://www.postgresql.org/docs/current/tsm-system-rows.html) | Table sampling method SYSTEM\_ROWS which can be used in TABLESAMPLE clause | 1.0 | | | |
| [tsm\_system\_time](https://www.postgresql.org/docs/current/tsm-system-time.html) | Table sampling method SYSTEM\_TIME which can be used in TABLESAMPLE clause | 1.0 | | | |
| [unaccent](https://www.postgresql.org/docs/current/unaccent.html) | Text search dictionary for removing accents (diacritic signs) from lexemes | 1.1 | | | |
| [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html) | Functions to generate universally unique identifiers (UUIDs) | 1.1 | | | |

### Supported Community Extensions

#### Postgres 18.7

| Extension | Description | Version | Superuser required | Restart required | Additional Notes |
| - | - | - | - | - | - |
| [address\_standardizer](https://postgis.net/docs/manual-3.5/Extras.html#Address_Standardizer) | Used to parse an address into constituent elements. Generally used to support geocoding address normalization step. (Part of PostGIS) | 3.6.4 | ⭐ | | |
| [address\_standardizer\_data\_us](https://postgis.net/docs/manual-3.5/Extras.html#Address_Standardizer) | Address Standardizer US dataset example. (Part of PostGIS) | 3.6.4 | ⭐ | | |
| [hypopg](https://github.com/HypoPG/hypopg) (installed by default) | Hypothetical indexes - allows testing the impact of indexes without actually creating them | 1.4.3 | | | |
| [pg\_cron](https://github.com/citusdata/pg_cron) | Simple cron-based job scheduler for PostgreSQL that allows you to run SQL commands on a schedule | 1.6.7 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_cron.md) |
| [pg\_duckdb](https://github.com/duckdb/pg_duckdb) | Embeds DuckDB's analytical database engine directly into PostgreSQL for high-performance analytical queries | 1.1.1 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_duckdb.md) |
| [pg\_hint\_plan](https://github.com/ossc-db/pg_hint_plan) | Provides query plan hints to control the PostgreSQL planner | 1.8.0 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_hint_plan.md) |
| [pg\_partman](https://github.com/pgpartman/pg_partman) | Extension to create and manage both time-based and serial-based table partition sets | 5.5.0 | | | |
| [pg\_partman\_bgw](https://github.com/pgpartman/pg_partman) | Background worker to automatically run partition maintenance for pg\_partman | 5.5.0 | | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_partman_bgw.md) |
| [pg\_squeeze](https://github.com/cybertec-postgresql/pg_squeeze/) | Automatically cleans up unused space in tables (table bloat) | 1.9.1 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_squeeze.md) |
| [pgvector](https://github.com/pgvector/pgvector) | Open-source vector similarity search for PostgreSQL, designed for AI/ML applications | 0.8.5 | ⭐ | | [📝](https://planetscale.com/docs/postgres/extensions/pgvector.md) |
| [pgvectorscale](https://github.com/timescale/pgvectorscale) | Open-source complement to pgvector for PostgreSQL, adding increased compression, additional filtering, and faster indexes for vector search | 0.9.0 | ⭐ | | |
| [postgis](https://postgis.net/) | PostGIS extends the capabilities of the PostgreSQL relational database by adding support for storing, indexing, and querying geospatial data | 3.6.4 | ⭐ | | |
| [postgis\_sfcgal](https://postgis.net/docs/manual-3.5/reference_sfcgal.html) | SFCGAL is a C++ wrapper library around CGAL that provides advanced 2D and 3D spatial functions | 3.6.4 | ⭐ | | |
| [postgis\_tiger\_geocoder](https://postgis.net/docs/manual-3.5/Extras.html#Tiger_Geocoder) | A plpgsql based geocoder written to work with the TIGER (Topologically Integrated Geographic Encoding and Referencing system) / Line and Master Address database export released by the US Census Bureau | 3.6.4 | | | |
| [postgis\_topology](https://postgis.net/docs/manual-3.5/Topology.html) | The PostGIS Topology types and functions are used to manage topological objects such as faces, edges and nodes | 3.6.4 | ⭐ | | |
| [roaringbitmap](https://github.com/ChenHuajun/pg_roaringbitmap) | Compressed bitmap data type for efficient set operations such as union, intersection, difference, and cardinality | 1.2.0 | ⭐ | | |
| [TimescaleDB](https://github.com/timescale/timescaledb) | A time-series database for high-performance real-time analytics packaged as a Postgres extension ([Apache 2 Edition](https://docs.tigerdata.com/about/latest/timescaledb-editions/)) | 2.29.2 | | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/timescaledb.md) |
| [tin](https://planetscale.com/docs/postgres/search.md) | High-performance full-text search index with BM25 ranking and TINQL query language | 1.0.4 | ⭐ | | [📝](https://planetscale.com/docs/postgres/search.md) |
| [wal2json](https://github.com/eulerto/wal2json) | Logical decoding output plugin that produces JSON format change data capture (CDC) output for streaming database changes | 2.6 | ⭐ | | |

#### Postgres 17.12

| Extension | Description | Version | Superuser required | Restart required | Additional Notes |
| - | - | - | - | - | - |
| [address\_standardizer](https://postgis.net/docs/manual-3.5/Extras.html#Address_Standardizer) | Used to parse an address into constituent elements. Generally used to support geocoding address normalization step. (Part of PostGIS) | 3.6.4 | ⭐ | | |
| [address\_standardizer\_data\_us](https://postgis.net/docs/manual-3.5/Extras.html#Address_Standardizer) | Address Standardizer US dataset example. (Part of PostGIS) | 3.6.4 | ⭐ | | |
| [hypopg](https://github.com/HypoPG/hypopg) (installed by default) | Hypothetical indexes - allows testing the impact of indexes without actually creating them | 1.4.3 | | | |
| [pg\_cron](https://github.com/citusdata/pg_cron) | Simple cron-based job scheduler for PostgreSQL that allows you to run SQL commands on a schedule | 1.6.7 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_cron.md) |
| [pg\_duckdb](https://github.com/duckdb/pg_duckdb) | Embeds DuckDB's analytical database engine directly into PostgreSQL for high-performance analytical queries | 1.0.0 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_duckdb.md) |
| [pg\_hint\_plan](https://github.com/ossc-db/pg_hint_plan) | Provides query plan hints to control the PostgreSQL planner | 1.7.1 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_hint_plan.md) |
| [pg\_partman](https://github.com/pgpartman/pg_partman) | Extension to create and manage both time-based and serial-based table partition sets | 5.5.0 | | | |
| [pg\_partman\_bgw](https://github.com/pgpartman/pg_partman) | Background worker to automatically run partition maintenance for pg\_partman | 5.5.0 | | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_partman_bgw.md) |
| [pg\_squeeze](https://github.com/cybertec-postgresql/pg_squeeze/) | Automatically cleans up unused space in tables (table bloat) | 1.9.1 | ⭐ | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/pg_squeeze.md) |
| [pgvector](https://github.com/pgvector/pgvector) | Open-source vector similarity search for PostgreSQL, designed for AI/ML applications | 0.8.5 | ⭐ | | [📝](https://planetscale.com/docs/postgres/extensions/pgvector.md) |
| [pgvectorscale](https://github.com/timescale/pgvectorscale) | Open-source complement to pgvector for PostgreSQL, adding increased compression, additional filtering, and faster indexes for vector search | 0.9.0 | ⭐ | | |
| [postgis](https://postgis.net/) | PostGIS extends the capabilities of the PostgreSQL relational database by adding support for storing, indexing, and querying geospatial data | 3.6.4 | ⭐ | | |
| [postgis\_sfcgal](https://postgis.net/docs/manual-3.5/reference_sfcgal.html) | SFCGAL is a C++ wrapper library around CGAL that provides advanced 2D and 3D spatial functions | 3.6.4 | ⭐ | | |
| [postgis\_tiger\_geocoder](https://postgis.net/docs/manual-3.5/Extras.html#Tiger_Geocoder) | A plpgsql based geocoder written to work with the TIGER (Topologically Integrated Geographic Encoding and Referencing system) / Line and Master Address database export released by the US Census Bureau | 3.6.4 | | | |
| [postgis\_topology](https://postgis.net/docs/manual-3.5/Topology.html) | The PostGIS Topology types and functions are used to manage topological objects such as faces, edges and nodes | 3.6.4 | ⭐ | | |
| [roaringbitmap](https://github.com/ChenHuajun/pg_roaringbitmap) | Compressed bitmap data type for efficient set operations such as union, intersection, difference, and cardinality | 1.2.0 | ⭐ | | |
| [TimescaleDB](https://github.com/timescale/timescaledb) | A time-series database for high-performance real-time analytics packaged as a Postgres extension ([Apache 2 Edition](https://docs.tigerdata.com/about/latest/timescaledb-editions/)) | 2.29.2 | | ✅ | [📝](https://planetscale.com/docs/postgres/extensions/timescaledb.md) |
| [tin](https://planetscale.com/docs/postgres/search.md) | High-performance full-text search index with BM25 ranking and TINQL query language | 1.0.4 | ⭐ | | [📝](https://planetscale.com/docs/postgres/search.md) |
| [wal2json](https://github.com/eulerto/wal2json) | Logical decoding output plugin that produces JSON format change data capture (CDC) output for streaming database changes | 2.6 | ⭐ | | |

### PlanetScale Extensions

These extensions are installed by PlanetScale and cannot be disabled.

| Extension | Description | Version | Additional Notes |
| - | - | - | - |
| pgextwlist | PostgreSQL Extension Allowlist | N/A | |
| pginsights | PlanetScale Insights plugin | N/A | [📝](https://planetscale.com/docs/postgres/extensions/pginsights.md) |
| pg\_pscale\_utils | Utility extension to handle superuser actions in PlanetScale Postgres | N/A | |
| pg\_strict | Block UPDATE and DELETE statements without WHERE clauses to prevent accidental mass mutations | N/A | [📝](https://planetscale.com/docs/postgres/extensions/pg_strict.md) |

## Need Additional Extensions?

If you require an extension that is not currently supported, please [reach out to support](https://planetscale.com/contact?initial=support). We regularly evaluate and add new extensions based on customer needs and security considerations.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
